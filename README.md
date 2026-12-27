# Railway Station Network Design

A multi-router railway station network designed and simulated using
**Cisco Packet Tracer**.

## Project Overview

This project presents the design and simulation of a railway station
network that connects six LANs through five routers. It provides network
communication between different railway departments and enables access
to a centralized railway timetable website.

The project demonstrates how multiple routing technologies and network
services can be used together to build an interconnected network.

## Project Objectives

-   Connect six LANs using a five-router network topology.
-   Provide automatic IP address allocation through DHCP.
-   Use DHCP relay to support clients on a remote network.
-   Configure DNS to resolve the railway website domain.
-   Host a railway timetable website using HTTP.
-   Implement multiple routing protocols in different parts of the
    network.
-   Enable communication between routing domains through route
    redistribution.
-   Configure static routing where required for server reachability.

## Network Topology

  Component     Quantity
  ----------- ----------
  Routers              5
  Switches             6
  LANs                 6

## Key Features

### 1. Multi-LAN Connectivity

Six LANs are interconnected through five routers to provide
communication between railway network segments.

### 2. DHCP and DHCP Relay

DHCP provides automatic IP address configuration to client devices. DHCP
relay forwards client requests to a centralized DHCP server where
required.

### 3. DNS

DNS is configured to resolve the railway website domain:

`railway.com`

### 4. HTTP Timetable Website

An HTTP server hosts a railway timetable website that can be accessed by
network clients through a web browser.

### 5. Multiple Routing Protocols

Different routing protocols are used in separate parts of the network:

-   **RIP v2** --- used for station networks.
-   **OSPF** --- used for the Regional Control network.
-   **EIGRP** --- used for the Ticketing network.
-   **Static Routing** --- configured where required for timetable
    server reachability.

### 6. Route Redistribution

Route redistribution enables routes to be exchanged between the
different routing domains, supporting communication across the overall
network.

## Technologies and Tools

-   Cisco Packet Tracer
-   IPv4 Addressing
-   Routers and Switches
-   LAN Connectivity
-   DHCP and DHCP Relay
-   DNS
-   HTTP
-   RIP Version 2
-   OSPF
-   EIGRP
-   Static Routing
-   Route Redistribution

## Project Files

The repository includes the Cisco Packet Tracer simulation file and
project report:

-   `Railway_Station_Network.pkt` --- Network topology and device
    configurations.
-   `Railway_Station_Network_Report.pdf` --- Project documentation and
    implementation details.

## How to Open the Project

1.  Install Cisco Packet Tracer.
2.  Clone or download this repository.
3.  Open `Railway_Station_Network.pkt` in Cisco Packet Tracer.
4.  Review the topology and device configurations.
5.  Refer to the PDF report for project details.

## Learning Outcomes

This project provides practical experience in multi-router network
design, LAN interconnection, DHCP services, DNS and HTTP configuration,
multiple routing protocols, static routing, and route redistribution.

## Author

**Abdur Rehman**

Software Engineering Student

**Project:** Computer Networks --- Railway Station Network Design


*Developed as an academic Computer Networks project using Cisco Packet
Tracer.*

