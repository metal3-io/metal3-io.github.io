---
title: "Check IPPool capacity and free addresses in the status"
date: 2026-12-11
draft: false
categories: ["metal3", "ipam", "announcement"]
author: Migi Jylhä
---

IP Address Manager (IPAM) v1.15.0 adds new fields to the `IPPool` status. They
show how many IP addresses a pool holds and how many of them are free. You no
longer need to count addresses by hand. You can read the numbers from the
resource, and from `kubectl get ippool`.

## The problem

An `IPPool` gives IP addresses to claims. Before this change, the status did
not tell you how full a pool was. To find the free addresses, you had to add up
the size of each range in `spec.pools`. Then you had to subtract the addresses
in the `indexes` map of the status. This is slow, and it is easy to get wrong
when a pool has many ranges or pre-allocated addresses.

## The new status fields

IPAM v1.15.0 adds three fields to the `IPPool` status:

- `capacity` is the total number of addresses in all pools in `spec.pools`.
- `availableIPCount` is `capacity` minus the addresses that are in use.
- `capacityCapped` is `true` when the total is too large to count exactly.

The controller updates these fields on every reconcile.

## Example

This pool has one range of 21 addresses. It also reserves one address with a
pre-allocation.

```yaml
apiVersion: ipam.metal3.io/v1alpha1
kind: IPPool
metadata:
  name: pool1
  namespace: default
spec:
  namePrefix: test1-prov
  pools:
  - start: 192.168.0.10
    end: 192.168.0.30
    prefix: 24
    gateway: 192.168.0.1
  preAllocations:
    claim1: 192.168.0.12
```

Three claims get an address from this pool. The status then looks like this:

```yaml
status:
  capacity: 21
  availableIPCount: 17
  indexes:
    test1-cp-0: 192.168.0.10
    test1-cp-1: 192.168.0.13
    test1-cp-2: 192.168.0.11
```

The pool has 21 addresses. Four are in use: the three claims and the
pre-allocation. So 17 addresses are free.

The same numbers show in the output of `kubectl get ippool`:

```bash
kubectl get ippool -n default
```

```text
NAME    CLUSTER   AGE   CAPACITY   AVAILABLE IPS   CAPACITY CAPPED
pool1             10m   21         17
```

The `CLUSTER` column shows the `cluster.x-k8s.io/cluster-name` label. It is
empty here because this pool has no label. The controller sets the label from
`spec.clusterName`, and this pool does not set `clusterName`. The
`CAPACITY CAPPED` column is empty when the value is `false`.

To use the value in a script, read the field directly:

```bash
kubectl get ippool pool1 -n default -o jsonpath='{.status.availableIPCount}'
```

## What counts as in use

The controller counts these addresses as in use:

- Addresses given to Metal3 `IPClaim` objects.
- Addresses given to Cluster API `IPAddressClaim` objects.
- Addresses in `spec.preAllocations`, while the pool is not being deleted.

`availableIPCount` is never below zero.

## Very large IPv6 pools

A pool can be very large. For example, an IPv6 `/64` subnet has 2^64
addresses. This is more than a 64-bit signed integer can hold.

In this case, the controller does the following:

- It sets `capacity` to the largest 64-bit signed integer.
- It sets `capacityCapped` to `true`.
- It leaves out `availableIPCount`. A very large pool is not empty, so IPAM
  does not show a number that looks like a real count.

```yaml
status:
  capacity: 9223372036854775807
  capacityCapped: true
```

## Pools that IPAM cannot size

IPAM can only count the addresses in a pool that has a known end. For example,
a pool with `start` but no `end` or `subnet` has no known size. In this case,
the controller does not set the counts. The reconcile does not fail, and
IPAM still gives out addresses from the pool.

## Try it and tell us what you think

The change is in IPAM v1.15.0. Please test the new fields with your own pools.
If you spot rough edges or have ideas, the Metal3 community would love your
input: issues, pull requests, and questions are all welcome on the
[IPAM repository](https://github.com/metal3-io/ip-address-manager).
