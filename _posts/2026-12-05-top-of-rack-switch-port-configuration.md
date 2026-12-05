---
title: "Configuring Top-of-Rack Switch Ports with Metal3"
date: 2026-12-05
draft: false
categories: ["metal3", "bmo", "ironic", "networking"]
author: Allain Legacy
---

A server can boot on the provisioning network and still come up on the wrong
network after installation. Its top-of-rack (ToR) switch port might still be on
the provisioning VLAN, it may have the incorrect MTU, or a second interface
might be missing the tagged VLANs it needs. Keeping those switch settings in
sync with bare metal provisioning has traditionally been a separate task.

Metal3 can now configure those switch ports as part of the host lifecycle.
Bare Metal Operator (BMO) lets you describe which switches are available,
what each port should look like, and which settings each host interface needs.
Ironic applies the settings to the physical switch ports during deployment.

This is an opt-in feature. Enable the `IronicNetworking` feature gate in BMO
and set `spec.networkingService.enabled` to `true` on the `Ironic` resource in
Ironic Standalone Operator (IrSO).

## Register the switch

A `BareMetalSwitch` gives Ironic Networking the information it needs to reach
a switch. Its address is used for management traffic, and its management MAC
address identifies the switch when resolving a host's physical connection.
The device type selects the switch platform in the `generic-switch` driver.

```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalSwitch
metadata:
  name: rack1-tor1
  namespace: metal3
spec:
  address: 192.0.2.10
  macAddress: "00:00:5e:00:53:01"
  deviceType: netmiko_cisco_ios
  credentials:
    name: rack1-tor1-credentials
```

In this example, `rack1-tor1-credentials` is a Secret in the `metal3`
namespace. It contains `username` and either `password` or `ssh-privatekey`.
BMO renders an INI configuration and collects any SSH private keys into
Secrets that the Ironic Networking service mounts. The switch's `Valid`
condition tells you whether BMO included it in the generated configuration.
[BareMetalSwitch API](https://github.com/metal3-io/baremetal-operator/blob/v0.15.0-beta.1/docs/api.md#baremetalswitch)

## Describe the networks a host needs

A `HostNetworkAttachment` describes a reusable switch port configuration.
Suppose a worker's boot interface needs untagged traffic on VLAN 100 after
deployment, and a second interface needs a trunk with native VLAN 200 and
tagged traffic on VLANs 201 through 203. Define the two configurations once
and reference them from each worker that needs the same layout.

```yaml
apiVersion: metal3.io/v1alpha1
kind: HostNetworkAttachment
metadata:
  name: management-access
  namespace: metal3
spec:
  mode: access
  nativeVLAN: 100
---
apiVersion: metal3.io/v1alpha1
kind: HostNetworkAttachment
metadata:
  name: storage-trunk
  namespace: metal3
spec:
  mode: trunk
  nativeVLAN: 200
  allowedVLANs: ["200-203"]
  mtu: 9216
```

An attachment supports `access`, `trunk`, or `hybrid` mode and an optional
MTU. The `nativeVLAN` field specifies the untagged VLAN. For trunk or hybrid
ports, `allowedVLANs` takes individual VLAN IDs or ranges as strings. Ironic
requires `access` mode on PXE-enabled ports, so use a separate interface for
the trunk in this example.

[HostNetworkAttachment API](https://github.com/metal3-io/baremetal-operator/blob/v0.15.0-beta.1/docs/api.md#hostnetworkattachment)
and [Ironic networking driver](https://github.com/openstack/ironic/blob/39.0.0/ironic/drivers/modules/network/ironic_networking.py)

Use the frame size expected by your switch when setting the port MTU. BMO
accepts a maximum of 9216 bytes for this field.  Recall that this field
refers to the Layer2 Ethernet frame size rather than the Layer3 packet
length that would appear in a typical Linux IP interface MTU value.

## Assign those networks to the hosts

Add `networkInterfaces` to the existing `BareMetalHost` spec. Identify each
NIC by name or MAC address, using the values in the host's `HardwareData`.
Attachment references default to the host's namespace, `metal3` in this
example.

```yaml
spec:
  networkInterfaces:
  - name: eno1
    hostNetworkAttachment:
      name: management-access
  - macAddress: "00:00:5e:00:53:21"
    hostNetworkAttachment:
      name: storage-trunk
```

## From a host interface to a physical port

The NIC name or MAC address identifies the server end of the cable. At the
switch end, BMO can use Link Layer Discovery Protocol (LLDP) data collected
during inspection to identify the neighboring switch and port. If the switch
doesn't advertise LLDP, supply `switchPort.switchID` and `switchPort.portID`
on the interface entry. Use the switch's management MAC address and the port
name used by the switch. If you also have LLDP data, check that both sources
identify the same physical port.

```yaml
spec:
  networkInterfaces:
  - name: eno1
    hostNetworkAttachment:
      name: management-access
    switchPort:
      switchID: "00:00:5e:00:53:01"
      portID: GigabitEthernet1/0/1
  - macAddress: "00:00:5e:00:53:21"
    hostNetworkAttachment:
      name: storage-trunk
    switchPort:
      switchID: "00:00:5e:00:53:01"
      portID: GigabitEthernet1/0/2
```

BMO validates the NICs and attachment references and records the result in
the host's `NetworkInterfacesValid` condition. A missing attachment or an
unknown NIC can keep an available host from starting provisioning.

BMO writes the desired switch settings to the `extra.switchport` attribute
on the corresponding Ironic port. BMO writes the physical connection to the
port's `local_link_connection` attribute using the explicit `switchPort` or
discovered LLDP data.

The host's `status.appliedNetworkAttachmentConfigs` records the configuration
handed to Ironic. Ironic Networking uses that configuration to program the
switch. BMO updates the Ironic port configuration while a host is registering or
available, so plan changes for before deployment or after deprovisioning.

## Provider Networks

IrSO exposes `spec.networkingService.providerNetworks` for the networks
Ironic uses at different stages. For example, there you can set a different
network for inspection and provisioning VLAN and use `HostNetworkAttachment`
to specify the network the deployed host should join (i.e., the Ironic
tenant network).
[IrSO API reference](https://github.com/metal3-io/ironic-standalone-operator/blob/v0.12.0/docs/api.md#ironicspecnetworkingservice)

If LLDP will be used to obtain switch port identification then it is
expected that both the "idle" and "inspection" provider networks are
specified in the configurations and that hosts are already configured
on this VLAN prior to enrollment in BMO.

## Try it on one host

The integration is available to try in BMO v0.15.0-beta.1 with IrSO v0.12.0.
Start with a lab host whose switch port already has connectivity for initial
inspection. Define one access VLAN for the deployed host. Check
`NetworkInterfacesValid` before provisioning, then verify the VLAN on the
physical switch port after deployment. When that works, try a second interface
with a trunk. If you try the feature on your hardware, share the switch model
and what you observed with the Metal3 community.
[BMO release](https://github.com/metal3-io/baremetal-operator/releases/tag/v0.15.0-beta.1)
and [Metal3 community](https://github.com/metal3-io/community)
