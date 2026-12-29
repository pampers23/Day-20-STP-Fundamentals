# Day 20 – Spanning Tree Protocol (STP) Fundamentals

## Overview

This lab demonstrates how Spanning Tree Protocol (STP) prevents Layer 2 switching loops in a redundant switched network.

Three Cisco Catalyst 2960 switches are connected in a triangle topology. STP elects a Root Bridge, determines port roles, and blocks a redundant path to prevent switching loops.

The lab also demonstrates STP convergence when a forwarding link fails and when that link is restored.

## Learning Objectives

- Understand the purpose of STP.
- Understand Root Bridge election.
- Identify Root, Designated, and Alternate ports.
- Understand Forwarding and Blocking states.
- Configure STP bridge priority.
- Observe STP convergence after link failure.
- Verify automatic recovery after link restoration.

## Network Topology

### Devices

- SW1 – Cisco Catalyst 2960
- SW2 – Cisco Catalyst 2960
- SW3 – Cisco Catalyst 2960

### Connections

| Switch | Interface | Connected Switch | Interface |
|---|---|---|---|
| SW1 | Gi0/1 | SW2 | Gi0/1 |
| SW2 | Gi0/2 | SW3 | Gi0/1 |
| SW3 | Gi0/2 | SW1 | Gi0/2 |

The three switches form a triangle, creating redundant Layer 2 paths.

## Part 1 – Initial STP Verification

STP was enabled by default on the switches.

Commands used:

```cisco
enable
show spanning-tree
show spanning-tree vlan 1
show interfaces status
```

### Initial Root Bridge Election

Initially, all three switches had the same STP priority of 32768.

STP elected SW3 as the Root Bridge because it had the lowest Bridge ID MAC address.

| Switch | Bridge Priority | MAC Address |
|---|---:|---|
| SW1 | 32768 | 000D.BD26.D247 |
| SW2 | 32768 | 0090.0C43.D1D9 |
| SW3 | 32768 | 0007.EC86.3A43 |

### Initial Port Roles

| Switch | Interface | Role | State |
|---|---|---|---|
| SW1 | Gi0/2 | Root | Forwarding |
| SW1 | Gi0/1 | Designated | Forwarding |
| SW2 | Gi0/2 | Root | Forwarding |
| SW2 | Gi0/1 | Alternate | Blocking |
| SW3 | Gi0/1 | Designated | Forwarding |
| SW3 | Gi0/2 | Designated | Forwarding |

SW3 became the Root Bridge, and SW2 Gi0/1 was placed in Blocking state to prevent a Layer 2 loop.

## Part 2 – Manually Electing SW1 as Root Bridge

To demonstrate Root Bridge election, the STP priority on SW1 was lowered to 4096.

Commands configured on SW1:

```cisco
enable
configure terminal
spanning-tree vlan 1 priority 4096
end
```

Verification:

```cisco
show spanning-tree vlan 1
```

### Result

SW1 successfully became the Root Bridge.

Its displayed priority became 4097 because the VLAN 1 system ID is added to the configured priority.

The Root ID and Bridge ID matched:

- Priority: 4097
- MAC Address: 000D.BD26.D247

### Updated Port Roles

| Switch | Interface | Role | State |
|---|---|---|---|
| SW1 | Gi0/1 | Designated | Forwarding |
| SW1 | Gi0/2 | Designated | Forwarding |
| SW2 | Gi0/1 | Root | Forwarding |
| SW2 | Gi0/2 | Alternate | Blocking |
| SW3 | Gi0/2 | Root | Forwarding |
| SW3 | Gi0/1 | Designated | Forwarding |

## Part 3 – STP Link Failure Test

The direct connection between SW2 and SW1 was intentionally disabled to simulate a network link failure.

Commands configured on SW2:

```cisco
enable
configure terminal
interface gigabitEthernet 0/1
shutdown
end
```

Verification:

```cisco
show spanning-tree vlan 1
```

### Observed Result

SW2 automatically selected its previously blocked Gi0/2 interface as its new Root Port.

The port transitioned through the Learning state before reaching Forwarding.

| Interface | Previous State | New State |
|---|---|---|
| Gi0/1 | Root Forwarding | Down |
| Gi0/2 | Alternate Blocking | Root Learning → Forwarding |

The root path cost increased from 4 to 8 because SW2 now reached SW1 through SW3.

This demonstrated STP's ability to activate a redundant path after a link failure.

## Part 4 – Restoring the Primary Link

The original connection between SW2 and SW1 was restored.

Commands configured on SW2:

```cisco
enable
configure terminal
interface gigabitEthernet 0/1
no shutdown
end
```

Verification:

```cisco
show spanning-tree vlan 1
```

### Observed Result

STP reconverged and returned to the original forwarding arrangement.

| Interface | Final Role | Final State |
|---|---|---|
| Gi0/1 | Root | Forwarding |
| Gi0/2 | Alternate | Blocking |

The root path cost returned from 8 to 4.

## Important STP Concepts

### Root Bridge
The central reference switch selected by STP. The switch with the lowest Bridge ID becomes the Root Bridge.

### Root Port
The port on a non-root switch that provides the best path toward the Root Bridge.

### Designated Port
The forwarding port selected for a network segment.

### Alternate Port
A redundant port that provides an alternative path toward the Root Bridge. In this lab, it remains Blocking until needed.

### Forwarding State
The port forwards normal network traffic and learns MAC addresses.

### Blocking State
The port prevents normal traffic forwarding to eliminate Layer 2 loops.

### Bridge Priority
A configurable value used during Root Bridge election. A lower priority increases the likelihood of becoming the Root Bridge.

## Verification Commands

Commands used throughout the lab:

```cisco
show spanning-tree
show spanning-tree vlan 1
show interfaces status
```

## Conclusion

This lab demonstrated how Spanning Tree Protocol prevents Layer 2 loops while maintaining redundant network paths.

The experiment successfully demonstrated:

1. Automatic Root Bridge election.
2. Manual Root Bridge selection through bridge priority.
3. Root, Designated, and Alternate port roles.
4. Blocking of redundant links.
5. Automatic activation of a backup path after link failure.
6. STP reconvergence after restoring the original link.

**Final Result:** STP successfully prevented a Layer 2 switching loop and maintained network connectivity through a redundant path during the simulated link failure.
