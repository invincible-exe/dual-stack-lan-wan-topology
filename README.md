# Dual-Stack Enterprise LAN/WAN Topology

A multi-site, scalable network infrastructure designed and validated using Cisco Packet Tracer. This project demonstrates the implementation of a dual-stack network architecture, ensuring seamless routing for both IPv4 and IPv6 traffic across local and wide area networks.

## Features & Implementation
* **Dual-Stack Architecture:** Configured independent IPv4 and IPv6 routing across all active infrastructure paths.
* **Dynamic Network Services:** Automated endpoint provisioning using Router-managed DHCP allocation pools.
* **Core Routing Framework:** Structured point-to-point Fiber WAN link using isolated transit subnets and explicit static routing tables.
* **Seamless Physical Design:** Cleaned redundancy boundaries and structured multi-device loops into an optimized, loop-free switching topology.

## Architectural Structure

### Left Network Segment (Site A)
* **Wired Core Subnets:** `192.168.1.0/24` | `2001:db8:1::/64`
* **Default Gateway Interfacing:** `192.168.1.1` | `2001:db8:1::1`
* **Infrastructure Nodes:** 1x Core Router, 1x Layer 2 Switch, Dedicated Endpoints & WRT Wireless Extension.

### Right Network Segment (Site B)
* **Wired Core Subnets:** `192.168.2.0/24` | `2001:db8:2::/64`
* **Default Gateway Interfacing:** `192.168.2.1` | `2001:db8:2::1`
* **Infrastructure Nodes:** 1x Core Router, 1x Layer 2 Switch, Dedicated Endpoints & WRT Wireless Extension.

### Inter-Site Point-to-Point WAN (Transit path)
* **Transport Subnets:** `10.0.0.0/30` | `2001:db8:3::/64`
* **Interfaces Assigned:** `GigabitEthernet0/0/2` on both core endpoints.

## Tech Stack & Emulation
* **Software Environment:** Cisco Packet Tracer 
* **Hardware Modules:** Cisco PT8200 Modular Routers, Cisco 2960 Catalyst Switches, WRT300N Wireless Gateways.

## How to Open and Review
1. Clone this repository to your local machine.
2. Open the `.pkt` file using **Cisco Packet Tracer**.
3. Transition to **Simulation Mode** or open any endpoint command line interface to execute cross-site ping verifications.
