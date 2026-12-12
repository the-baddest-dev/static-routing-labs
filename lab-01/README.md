# Lab 1: Connecting Two Offices with Static Routing

## Overview
A company has two offices, Lagos and Abuja. Each has its own LAN, and the two
offices need to communicate. I connected them with two routers and configured
static routes so devices in both offices can reach each other.

Built in Cisco Packet Tracer.

## Topology
- 2 routers (ISR4331): Router0 (Abuja) and Router1 (Lagos), connected directly
- 1 switch (2960-24TT) behind each router
- 1 PC behind each switch (PC0 in Abuja, PC1 in Lagos)
- PC2 is connected to Router1 with a console cable (used to access the router CLI)

## Networks (2 separate networks)
| Network | Address | Used for |
|---|---|---|
| Abuja LAN | 192.168.10.0/26 | Router0 <-> Switch0 <-> PC0 |
| Lagos LAN | 192.168.10.64/26 | Router1 <-> Switch1 <-> PC1 |

## Result
Ping between PC0 and PC1 now succeeds with 0% packet loss
(see screenshots in this repo).

The replies show `TTL=126`. Windows PCs start at 128, and each router
the packet passes through subtracts 1, so 128 - 2 = 126, which confirms the
packet crossed both routers.

### Successful ping from PC1
![PC1 pinging PC0 successfully](/lab-01/screenshots/result.png)

### Full topology
![Full topology with successful PDUs](/lab-01/screenshots/topology.png)

## Files
- `lab-01.pkt`: Packet Tracer file
- `screenshots/result.png`: PC1 pinging PC0 successfully
- `screenshots/topology.png`: Full topology with successful PDUs

## What I learned
By default, a router only knows about the networks directly connected to it.
Before I added any routes, Router1 had no idea where the Abuja LAN was, so
when PC1 tried to ping PC0, the router had nowhere to send the packet and the
ping failed. A static route fixes this by manually telling a router "to reach
network X, send the packet to this next-hop address." After I added a static
route on each router, the packets could cross between the two offices and the
pings succeeded.
