# LAB 3: STATIC ROUTING WITH SPECIFIC PATHS

## OVERVIEW
In this lab I used static routing to force packets to follow exact paths across a network of six routers. Each path was set by hand, and I used Packet Tracer Simulation Mode to find and fix my mistakes.

## TOPOLOGY
- 6 routers (ISR4331): Router0 (A), Router1 (B), Router2 (C), Router3 (D), Router4 (E), Router6 (F)
- 3 networks: Al-Ameen, Shukrah and SQI
- Each network connects through a switch and has PCs attached

![Topology](topology.png)

## REQUIRED PATHS
- Al-Ameen Network → A → C → E → F → SQI Network
- SQI Network → F → D → A → Al-Ameen Network
- Shukrah Network → A → B → E → F → SQI Network

## EXTRA WORK
The exercise did not ask for a return path from the SQI Network to the Shukrah Network, so I configured that route myself.
- SQI Network → F → E → B → A → Shukrah Network

## MISTAKES AND TROUBLESHOOTING
- I typed 172 instead of 192 in a destination IP address, and I made this mistake twice.
- Simulation Mode let me follow each packet, see where it failed, and find the wrong route.

## FILES
- `lab-03.pkt`: Packet Tracer file
- `topology.png`: topology screenshot
- `recording.webm`: screen recording of the configuration and ping tests (click the file, then download it to watch)

## TOOLS
Cisco Packet Tracer
