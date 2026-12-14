# LAB 2: STATIC ROUTING

## OVERVIEW
In this lab I practiced static routing in Cisco Packet Tracer. I built three small networks, each connected to its own router, and configured the routers so that PCs in any network can ping PCs in the other networks.

## TOPOLOGY
- 3 routers (ISR4321): Router3, Router4, Router5
- Each router connects to a 2960 switch with 4 PCs
- Routers are linked to each other with serial connections
- One PC (PC9) is connected to a router by console cable to configure the routers

![Topology](topology.png)

## WHAT I CONFIGURED
- IP addresses and subnet masks on the serial interfaces
- IP addresses and subnet masks on the GigabitEthernet interfaces
- Static routes on each router to reach the networks that are not directly connected

## NETWORKS
| Router  | LAN Network | GigabitEthernet IP | Serial IP |
|---------|-------------|--------------------|-----------|
| Router3 | 192.168.10.0/26             | 192.168.10.1/26                   | 10.0.0.1           |
| Router4 | 192.168.10.64/26             | 192.168.10.65/26                     | 10.0.0.2 & 10.0.1.1         |
| Router5 | 192.168.10.128/26             | 192.168.10.129/26                    | 10.0.1.2          |

## RESULT
Ping tests were successful between:
- Router3 PCs and Router4 PCs (both directions)
- Router4 PCs and Router5 PCs (both directions)
- Router3 PCs and Router5 PCs (both directions)

## FILES
- `static.pkt`: Packet Tracer file
- `topology.png`: topology screenshot
- `recording.webm`: screen recording of the configuration and ping tests (click the file, then download it to watch)

## TOOLS
Cisco Packet Tracer
