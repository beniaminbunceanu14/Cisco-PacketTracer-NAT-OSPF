# Cisco-PacketTracer-NAT-OSPF
Enterprise network simulation using OSPF dynamic routing and NAT.

# Network Design: OSPF Routing & NAT Implementation

## Project Description
Simulation of an enterprise network infrastructure connecting three different LAN segments to an external network (ISP).

## Technologies & Concepts Used
- **OSPF (Open Shortest Path First):** Dynamic routing for redundancy and optimal path selection.
- **NAT/PAT (Network Address Translation):** Translation of private IP addresses (192.168.x.x) to a public address for internet access.
- **Subnetting:** Organization of local networks and backbone links.
- **Default Routing:** Configuration of the "Gateway of Last Resort" to the ISP.

## Network Topology
![Network Topology](IMAGE.png)

## Key Configurations
- **OSPF Area 0** on all internal routers.
- **NAT Overload (PAT)** on Router1 for the Gig0/2 interface.
