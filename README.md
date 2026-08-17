# 🌐 Computer Networks — Complete Notes

> **Complete exam-oriented Computer Networks notes** covering important theory, protocols, devices, addressing, routing, switching, security, full forms, viva questions and quick revision.

---

# 📚 Table of Contents

1. [Computer Network Basics](#1-computer-network-basics)
2. [Types of Networks](#2-types-of-networks)
3. [Network Topologies](#3-network-topologies)
4. [Network Models](#4-network-models)
5. [OSI Model](#5-osi-model)
6. [TCP/IP Model](#6-tcpip-model)
7. [Encapsulation and Decapsulation](#7-encapsulation-and-decapsulation)
8. [Network Devices](#8-network-devices)
9. [IP Addressing](#9-ip-addressing)
10. [Subnetting](#10-subnetting)
11. [IPv4 vs IPv6](#11-ipv4-vs-ipv6)
12. [MAC Address](#12-mac-address)
13. [ARP](#13-arp)
14. [DNS](#14-dns)
15. [DHCP](#15-dhcp)
16. [TCP](#16-tcp)
17. [TCP Three-Way Handshake](#17-tcp-three-way-handshake)
18. [UDP](#18-udp)
19. [TCP vs UDP](#19-tcp-vs-udp)
20. [Flow Control](#20-flow-control)
21. [Congestion Control](#21-congestion-control)
22. [HTTP and HTTPS](#22-http-and-https)
23. [FTP](#23-ftp)
24. [Email Protocols](#24-email-protocols)
25. [ICMP](#25-icmp)
26. [Routing](#26-routing)
27. [Routing Protocols](#27-routing-protocols)
28. [Switching](#28-switching)
29. [VLAN](#29-vlan)
30. [STP](#30-stp)
31. [Ethernet](#31-ethernet)
32. [CSMA/CD and CSMA/CA](#32-csmacd-and-csmaca)
33. [Error Detection](#33-error-detection)
34. [CRC](#34-crc)
35. [Error Correction](#35-error-correction)
36. [Circuit vs Packet Switching](#36-circuit-vs-packet-switching)
37. [Network Security](#37-network-security)
38. [Firewall](#38-firewall)
39. [VPN](#39-vpn)
40. [Encryption](#40-encryption)
41. [Authentication and Authorization](#41-authentication-and-authorization)
42. [Network Attacks](#42-network-attacks)
43. [Network Performance](#43-network-performance)
44. [Important Port Numbers](#44-important-port-numbers)
45. [Important Full Forms](#45-important-full-forms)
46. [Important Exam Questions](#46-important-exam-questions)
47. [Viva Questions](#47-viva-questions)
48. [Quick Revision](#48-quick-revision)

---

# 1. Computer Network Basics

## What is a Computer Network?

A **Computer Network** is a collection of interconnected computers, devices and systems that communicate with each other to exchange data and share resources.

### Examples

* Internet
* Office network
* College network
* Home Wi-Fi
* Data center network

### Main Components

* Sender
* Receiver
* Transmission medium
* Network devices
* Protocols

### Advantages

* Resource sharing
* File sharing
* Internet sharing
* Communication
* Centralized management
* Remote access

---

# 2. Types of Networks

## LAN — Local Area Network

Covers a small geographical area.

Examples:

* Home
* Office
* School
* Computer lab

## MAN — Metropolitan Area Network

Covers a city or large metropolitan area.

## WAN — Wide Area Network

Covers a large geographical area such as countries or continents.

The Internet is a global interconnection of many networks.

## PAN — Personal Area Network

Used around an individual user.

Example:

* Bluetooth devices
* Personal devices

### Comparison

| Network | Coverage                |
| ------- | ----------------------- |
| PAN     | Personal area           |
| LAN     | Building/local area     |
| MAN     | City/metropolitan area  |
| WAN     | Large geographical area |

---

# 3. Network Topologies

Network topology describes how devices and communication links are arranged.

## Bus Topology

All devices share a common backbone.

```text
PC ── PC ── PC ── PC
       |
   Shared Medium
```

## Star Topology

All devices connect to a central device.

```text
       PC
        |
PC ── Switch ── PC
        |
       PC
```

## Ring Topology

Devices form a ring.

```text
PC ── PC
|      |
PC ── PC
```

## Mesh Topology

Devices have multiple connections.

```text
A ───── B
|\     /|
| \   / |
|  \ /  |
|  / \  |
| /   \ |
C ───── D
```

### Most Common Modern LAN Topology

**Star topology** is commonly used in switched Ethernet networks.

---

# 4. Network Models

Two important models are:

1. **OSI Model**
2. **TCP/IP Model**

These models divide networking functions into layers.

### Why Layering?

* Simplifies network design
* Makes troubleshooting easier
* Separates responsibilities
* Helps standardization
* Allows technologies to evolve independently

---

# 5. OSI Model

**OSI = Open Systems Interconnection**

The OSI model has **7 layers**.

```text
7. Application
6. Presentation
5. Session
4. Transport
3. Network
2. Data Link
1. Physical
```

### Mnemonic

**Please Do Not Throw Sausage Pizza Away**

---

## Layer 7 — Application

Provides network services to applications.

Examples:

* HTTP
* DNS
* SMTP
* FTP

---

## Layer 6 — Presentation

Deals with data representation.

Functions may include:

* Encoding
* Data conversion
* Compression
* Encryption-related representation

---

## Layer 5 — Session

Manages logical communication sessions.

Functions include:

* Session establishment
* Session management
* Session termination
* Synchronization concepts

---

## Layer 4 — Transport

Provides process-to-process communication.

Examples:

* TCP
* UDP

Functions:

* Segmentation
* Reassembly
* Reliability, when provided
* Flow control
* Multiplexing
* Congestion control for protocols such as TCP

---

## Layer 3 — Network

Provides logical addressing and routing.

Example:

**IP**

Device:

**Router**

Data unit:

**Packet**

---

## Layer 2 — Data Link

Provides local link communication.

Functions:

* Framing
* MAC addressing
* Error detection
* Media access control

Data unit:

**Frame**

---

## Layer 1 — Physical

Transmits raw bits over the physical medium.

Examples:

* Copper
* Fiber
* Radio

Data unit:

**Bits**

---

# 6. TCP/IP Model

A common four-layer representation is:

```text
Application
Transport
Internet
Link
```

### Application Layer

Examples:

* HTTP
* DNS
* SMTP

### Transport Layer

Examples:

* TCP
* UDP

### Internet Layer

Examples:

* IPv4
* IPv6
* ICMP

### Link Layer

Examples:

* Ethernet
* Wi-Fi

---

# 7. Encapsulation and Decapsulation

## Encapsulation

When data moves down the protocol stack, each layer can add control information.

```text
Application Data
       ↓
Transport Segment
       ↓
IP Packet
       ↓
Data Link Frame
       ↓
Bits
```

## Decapsulation

At the receiver, the data is processed as it moves upward.

```text
Bits
 ↓
Frame
 ↓
Packet
 ↓
Segment/Datagram
 ↓
Application Data
```

### PDU Revision

| Layer       | Data Unit          |
| ----------- | ------------------ |
| Application | Data               |
| Transport   | Segment / Datagram |
| Network     | Packet             |
| Data Link   | Frame              |
| Physical    | Bits               |

---

# 8. Network Devices

## Repeater

Regenerates or repeats signals.

**Layer:** Physical

## Hub

Multiport repeater that repeats signals to multiple ports.

**Layer:** Physical

## Bridge

Connects LAN segments and forwards frames using MAC addresses.

**Layer:** Data Link

## Switch

Forwards Ethernet frames using MAC addresses.

**Layer:** Primarily Data Link

## Router

Forwards IP packets between different networks.

**Layer:** Primarily Network

## Gateway

Acts as an intermediary between networks or systems.

## Modem

Provides communication over a particular network access technology.

## Access Point

Provides wireless connectivity to network clients.

## Firewall

Controls network traffic according to security policies.

## NIC

Provides a network interface for a device.

### Easy Revision

```text
Repeater → Signal
Hub      → Repeat
Bridge   → MAC
Switch   → MAC
Router   → IP
AP       → Wireless
Firewall → Security
NIC      → Network Interface
```

---

# 9. IP Addressing

An **IP address** is a logical address used to identify a network interface for IP communication.

## IPv4

IPv4 uses **32-bit addresses**.

Example:

```text
192.168.1.10
```

## IPv6

IPv6 uses **128-bit addresses**.

Example:

```text
2001:db8::10
```

---

## Public IP

An address intended for use in globally routed Internet communication, subject to routing and allocation policies.

## Private IPv4 Addresses

Common private IPv4 ranges are:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

These are intended for private networks and are not directly globally routable on the public Internet.

---

# 10. Subnetting

**Subnetting** means dividing an IP network into smaller logical networks.

Example:

```text
192.168.1.0/24
```

Can be divided into four `/26` subnets:

```text
192.168.1.0/26
192.168.1.64/26
192.168.1.128/26
192.168.1.192/26
```

Each `/26` contains 64 total IPv4 addresses.

### Benefits

* Better address organization
* Smaller broadcast domains
* Improved network management
* Logical separation

---

# 11. IPv4 vs IPv6

| IPv4                  | IPv6                        |
| --------------------- | --------------------------- |
| 32-bit                | 128-bit                     |
| Decimal notation      | Hexadecimal notation        |
| Smaller address space | Vastly larger address space |
| Supports broadcast    | No broadcast                |
| Example: 192.168.1.1  | Example: 2001:db8::1        |

---

# 12. MAC Address

**MAC = Media Access Control**

A MAC address is a link-layer address associated with a network interface.

Example:

```text
00:1A:2B:3C:4D:5E
```

### IP vs MAC

```text
IP  → Logical addressing
MAC → Link-layer addressing
```

Switches commonly use MAC addresses for Ethernet frame forwarding.

---

# 13. ARP

**ARP = Address Resolution Protocol**

ARP is used in IPv4 local networks to discover the link-layer address associated with a known IPv4 address.

Example:

```text
IPv4 Address → MAC Address
```

### ARP Process

```text
"Who has 192.168.1.20?"
          ↓
     ARP Request
          ↓
      ARP Reply
          ↓
       MAC Address
```

### Important

IPv6 uses **NDP (Neighbor Discovery Protocol)** rather than ARP.

---

# 14. DNS

**DNS = Domain Name System**

DNS provides distributed naming services, including mapping domain names to IP addresses.

Example:

```text
www.example.com
       ↓
      DNS
       ↓
   IP Address
```

### Important DNS Records

* A
* AAAA
* CNAME
* MX
* NS
* PTR
* TXT
* SOA

---

# 15. DHCP

**DHCP = Dynamic Host Configuration Protocol**

DHCP automatically provides network configuration to clients.

It can provide:

* IP address
* Subnet information
* Default gateway
* DNS server information

### DORA

```text
Discover
   ↓
Offer
   ↓
Request
   ↓
Acknowledgement
```

---

# 16. TCP

**TCP = Transmission Control Protocol**

TCP provides a connection-oriented, reliable and ordered byte-stream service.

### Features

* Reliable delivery
* Ordered data
* Sequence numbers
* Acknowledgements
* Retransmission
* Flow control
* Congestion control
* Connection management

---

# 17. TCP Three-Way Handshake

TCP establishes a connection using a three-way handshake.

```text
Client                       Server

  SYN  -------------------->

       <-------------------- SYN + ACK

  ACK  -------------------->
```

### Steps

1. Client sends **SYN**
2. Server sends **SYN + ACK**
3. Client sends **ACK**

After this, application data can be exchanged.

### Purpose

* Establish connection state
* Synchronize sequence numbers
* Confirm bidirectional communication

---

# 18. UDP

**UDP = User Datagram Protocol**

UDP is a connectionless transport protocol.

### Features

* Low overhead
* Datagram-based
* No TCP-style connection establishment
* No built-in guarantee of delivery
* No built-in ordering guarantee

### Common Uses

* DNS
* Real-time applications
* Interactive applications
* Applications that implement their own reliability

---

# 19. TCP vs UDP

| TCP                       | UDP                               |
| ------------------------- | --------------------------------- |
| Connection-oriented       | Connectionless                    |
| Reliable service          | No built-in reliability guarantee |
| Ordered byte stream       | Datagram service                  |
| Retransmission mechanisms | No TCP-style retransmission       |
| Flow control              | No TCP-style flow control         |
| Congestion control        | No TCP-style congestion control   |
| More overhead             | Lower overhead                    |

---

# 20. Flow Control

Flow control prevents a sender from overwhelming the receiver.

TCP uses a **receive window** to indicate how much data the receiver can accept.

```text
Sender ─────────────→ Receiver
          Data

Receiver ───────────→ Sender
       Receive Window
```

### Remember

**Flow Control → Receiver protection**

---

# 21. Congestion Control

Congestion control manages how much traffic is injected into a network to reduce overload.

TCP uses mechanisms involving the **congestion window (cwnd)**.

```text
Too much traffic
      ↓
Congestion
      ↓
Delay / Loss
      ↓
Sending rate reduced
```

### Flow vs Congestion

```text
Flow Control
→ Protects Receiver

Congestion Control
→ Protects Network
```

---

# 22. HTTP and HTTPS

## HTTP

**HTTP = Hypertext Transfer Protocol**

Used for communication between web clients and servers.

### Request-Response

```text
Client
  |
  | Request
  ↓
Server
  |
  | Response
  ↓
Client
```

## HTTPS

HTTPS is HTTP carried over **TLS**.

TLS can provide:

* Confidentiality
* Integrity
* Authentication

---

# 23. FTP

**FTP = File Transfer Protocol**

Used for transferring files between systems.

For secure file transfer, technologies such as **SFTP** or **FTPS** may be used.

### Important

```text
FTP   → File Transfer Protocol
SFTP  → SSH File Transfer Protocol
FTPS  → FTP over TLS
```

---

# 24. Email Protocols

## SMTP

**Simple Mail Transfer Protocol**

Primarily used for sending and relaying email.

## POP3

**Post Office Protocol Version 3**

Used for retrieving email.

## IMAP

**Internet Message Access Protocol**

Allows users to access and manage mail stored on a server.

### Basic Flow

```text
Sender
  ↓
SMTP
  ↓
Mail Server
  ↓
IMAP / POP3
  ↓
Receiver
```

---

# 25. ICMP

**ICMP = Internet Control Message Protocol**

Used for IP-layer control and diagnostic messaging.

### Example

`ping` commonly uses ICMP Echo messages.

```text
Host A
  |
  | Echo Request
  ↓
Host B
  |
  | Echo Reply
  ↓
Host A
```

---

# 26. Routing

Routing is the process of selecting paths and forwarding packets toward their destination.

### Routing Table

A routing table may contain:

```text
Destination
Next Hop
Interface
Metric
```

### Example

```text
Network A
   |
Router 1
   |
Router 2
   |
Network B
```

---

# 27. Routing Protocols

## RIP

**Routing Information Protocol**

* Distance-vector protocol
* Uses hop count
* Maximum usable hop count is 15
* Not suitable for many large modern networks

## OSPF

**Open Shortest Path First**

* Link-state protocol
* Uses SPF calculations
* Supports hierarchical areas
* Faster convergence than RIP in typical deployments

## BGP

**Border Gateway Protocol**

* Inter-domain routing protocol
* Used between Autonomous Systems
* Policy-based routing

### Comparison

| RIP                 | OSPF                         | BGP                        |
| ------------------- | ---------------------------- | -------------------------- |
| Distance Vector     | Link State                   | Path Vector / Policy-based |
| Hop Count           | Cost                         | Path attributes/policy     |
| Smaller networks    | Enterprise/interior networks | Internet/inter-domain      |
| Limited scalability | Better scalability           | Internet-scale             |

---

# 28. Switching

Switching is the process of forwarding data through a network.

### Main Types

1. Circuit Switching
2. Packet Switching
3. Message Switching

Modern computer networks, including the Internet, primarily use packet switching.

---

# 29. VLAN

**VLAN = Virtual Local Area Network**

A VLAN logically divides a switched network into separate Layer 2 broadcast domains.

```text
              Switch
             /      \
        VLAN 10     VLAN 20
        Students     Faculty
```

### Advantages

* Network segmentation
* Better organization
* Smaller broadcast domains
* Improved management

Communication between different VLANs generally requires Layer 3 routing.

---

# 30. STP

**STP = Spanning Tree Protocol**

STP prevents Layer 2 switching loops in redundant Ethernet topologies.

### Problem

```text
Switch A -------- Switch B
   \                /
    \              /
     ---- Switch C
```

Redundant links can create loops.

### STP Solution

STP logically blocks selected redundant paths while maintaining them as backup paths.

### Related Protocols

* STP
* RSTP
* MSTP

---

# 31. Ethernet

Ethernet is a family of wired networking technologies standardized under **IEEE 802.3**.

### Ethernet Frame

A simplified frame contains:

```text
Destination MAC
Source MAC
Type/Length
Payload
FCS
```

### FCS

**FCS = Frame Check Sequence**

It is used for error detection.

---

# 32. CSMA/CD and CSMA/CA

## CSMA/CD

**Carrier Sense Multiple Access with Collision Detection**

Used with traditional shared, half-duplex Ethernet.

### Basic Process

```text
Listen
  ↓
Transmit
  ↓
Collision?
  ↓
Backoff
  ↓
Retry
```

Modern switched full-duplex Ethernet generally does not use CSMA/CD.

---

## CSMA/CA

**Carrier Sense Multiple Access with Collision Avoidance**

Used by IEEE 802.11 wireless LANs.

The protocol uses mechanisms such as carrier sensing and random backoff to reduce the probability of collisions.

---

# 33. Error Detection

Data can be corrupted during transmission.

Common error-detection methods:

* Parity
* Checksum
* CRC

### Parity

Adds a parity bit to help detect certain bit errors.

### Checksum

Uses a calculated value to detect changes in transmitted data.

### CRC

Uses polynomial-based calculations and is widely used in data-link technologies.

---

# 34. CRC

**CRC = Cyclic Redundancy Check**

CRC is an error-detection technique.

### Basic Process

```text
Original Data
     ↓
Polynomial Division
     ↓
Remainder
     ↓
Attached to Data
```

The receiver performs a corresponding check.

If the result is invalid, the frame is considered corrupted.

---

# 35. Error Correction

Error correction attempts to recover correct data despite transmission errors.

Examples:

* Hamming codes
* Reed-Solomon codes
* Forward Error Correction

### Difference

```text
Error Detection
→ Detects error

Error Correction
→ Detects + Attempts to recover/correct
```

---

# 36. Circuit vs Packet Switching

## Circuit Switching

A dedicated communication path is established for a session.

```text
A ===== Dedicated Path ===== B
```

## Packet Switching

Data is divided into packets and network resources are shared.

```text
Data
 ↓
Packet 1
Packet 2
Packet 3
 ↓
Network
```

### Comparison

| Circuit Switching             | Packet Switching                    |
| ----------------------------- | ----------------------------------- |
| Dedicated path                | Shared resources                    |
| Predictable path              | Packets can be routed independently |
| Resource reservation          | Efficient for bursty data           |
| Traditional telephone systems | Internet                            |

---

# 37. Network Security

Network security protects network infrastructure, systems and data from unauthorized access, attacks and disruption.

### CIA Triad

## Confidentiality

Only authorized users should access information.

## Integrity

Data should not be improperly modified.

## Availability

Systems should remain accessible when required.

```text
        Confidentiality
          /         \
         /           \
   Integrity ------- Availability
```

### Security Measures

* Firewall
* Encryption
* Authentication
* Authorization
* VPN
* IDS/IPS
* Access control
* Network segmentation
* Monitoring

---

# 38. Firewall

A firewall monitors and controls traffic according to security rules.

```text
Internet
   |
Firewall
   |
Private Network
```

### Types

* Packet Filtering Firewall
* Stateful Firewall
* Proxy/Application Firewall
* Next-Generation Firewall

### Functions

* Allow/block traffic
* Enforce access policies
* Restrict unwanted connections
* Reduce attack surface

---

# 39. VPN

**VPN = Virtual Private Network**

A VPN creates a protected logical tunnel over an underlying network such as the Internet.

### Basic Diagram

```text
Laptop
   |
   | Protected VPN Tunnel
   |
Internet
   |
VPN Gateway
   |
Private Network
```

### Types

## Remote Access VPN

Connects an individual user to a private network.

## Site-to-Site VPN

Connects two or more networks.

### Security Properties

Depending on technology/configuration:

* Confidentiality
* Integrity
* Authentication

### Important VPN Technologies

* IPsec
* TLS-based VPN solutions
* WireGuard

### Advantages

* Secure remote access
* Protected communication
* Network connectivity
* Flexible deployment

### Disadvantages

* Encryption/tunneling overhead
* Configuration complexity
* Depends on underlying connectivity
* Does not provide complete security by itself

---

# 40. Encryption

Encryption converts plaintext into ciphertext using cryptographic algorithms and keys.

```text
Plaintext
    ↓
Encryption
    ↓
Ciphertext
```

Decryption recovers the original data for an authorized party.

### Goals

* Confidentiality
* Secure communication

---

# 41. Authentication and Authorization

## Authentication

Answers:

> **Who are you?**

Examples:

* Password
* OTP
* Biometrics
* Security key
* Certificate

## Authorization

Answers:

> **What are you allowed to do?**

```text
User
 ↓
Authentication
 ↓
Authorization
 ↓
Permissions
```

### Easy Trick

```text
Authentication → Identity
Authorization  → Permission
```

---

# 42. Network Attacks

Common network/security attacks include:

* DoS
* DDoS
* Man-in-the-Middle
* Spoofing
* Sniffing
* Phishing
* Malware
* Unauthorized access

---

## DoS

**Denial of Service**

Attempts to make a service unavailable or significantly degraded.

## DDoS

**Distributed Denial of Service**

Uses distributed sources to generate attack traffic.

### Difference

```text
DoS
→ Smaller/limited sources

DDoS
→ Distributed sources
```

---

# 43. Network Performance

## Bandwidth

The data-carrying capacity of a link/path under a given definition.

Usually measured in:

* Mbps
* Gbps

## Throughput

The actual rate of successfully delivered data.

## Latency

The time delay associated with communication.

## Jitter

Variation in packet delay.

### Example

```text
Bandwidth  = 100 Mbps
Throughput = 80 Mbps
Latency    = 20 ms
```

High bandwidth does not necessarily mean low latency.

---

# 44. Important Port Numbers

| Port | Service     |
| ---: | ----------- |
|   20 | FTP Data    |
|   21 | FTP Control |
|   22 | SSH / SFTP  |
|   23 | Telnet      |
|   25 | SMTP        |
|   53 | DNS         |
|   67 | DHCP Server |
|   68 | DHCP Client |
|   80 | HTTP        |
|  110 | POP3        |
|  123 | NTP         |
|  143 | IMAP        |
|  161 | SNMP        |
|  162 | SNMP Trap   |
|  443 | HTTPS       |
|  993 | IMAPS       |
|  995 | POP3S       |

> Port numbers identify transport-layer endpoints/services. The transport protocol, such as TCP or UDP, also matters.

---

# 45. Important Full Forms

## Basic

```text
CN    → Computer Network
OSI   → Open Systems Interconnection
ISO   → International Organization for Standardization
LAN   → Local Area Network
MAN   → Metropolitan Area Network
WAN   → Wide Area Network
PAN   → Personal Area Network
WLAN  → Wireless Local Area Network
VPN   → Virtual Private Network
ISP   → Internet Service Provider
NIC   → Network Interface Card
MAC   → Media Access Control
IP    → Internet Protocol
```

## Transport

```text
TCP   → Transmission Control Protocol
UDP   → User Datagram Protocol
SCTP  → Stream Control Transmission Protocol
ACK   → Acknowledgement
SYN   → Synchronize
FIN   → Finish
RST   → Reset
RTT   → Round-Trip Time
MTU   → Maximum Transmission Unit
MSS   → Maximum Segment Size
```

## Protocols

```text
HTTP  → Hypertext Transfer Protocol
HTTPS → Hypertext Transfer Protocol Secure
FTP   → File Transfer Protocol
SSH   → Secure Shell
DNS   → Domain Name System
DHCP  → Dynamic Host Configuration Protocol
SMTP  → Simple Mail Transfer Protocol
POP3  → Post Office Protocol Version 3
IMAP  → Internet Message Access Protocol
ICMP  → Internet Control Message Protocol
ARP   → Address Resolution Protocol
NTP   → Network Time Protocol
SNMP  → Simple Network Management Protocol
```

## Routing

```text
RIP   → Routing Information Protocol
OSPF  → Open Shortest Path First
BGP   → Border Gateway Protocol
IGP   → Interior Gateway Protocol
EGP   → Exterior Gateway Protocol
AS    → Autonomous System
SPF   → Shortest Path First
```

## Switching

```text
VLAN  → Virtual Local Area Network
STP   → Spanning Tree Protocol
RSTP  → Rapid Spanning Tree Protocol
MSTP  → Multiple Spanning Tree Protocol
LACP  → Link Aggregation Control Protocol
```

## Addressing

```text
IPv4  → Internet Protocol Version 4
IPv6  → Internet Protocol Version 6
CIDR  → Classless Inter-Domain Routing
VLSM  → Variable Length Subnet Masking
NAT   → Network Address Translation
PAT   → Port Address Translation
```

## Security

```text
TLS   → Transport Layer Security
SSL   → Secure Sockets Layer
IPsec → Internet Protocol Security
IDS   → Intrusion Detection System
IPS   → Intrusion Prevention System
MFA   → Multi-Factor Authentication
2FA   → Two-Factor Authentication
DoS   → Denial of Service
DDoS  → Distributed Denial of Service
ACL   → Access Control List
CIA   → Confidentiality, Integrity and Availability
PKI   → Public Key Infrastructure
CA    → Certificate Authority
```

## Cryptography

```text
AES   → Advanced Encryption Standard
DES   → Data Encryption Standard
RSA   → Rivest–Shamir–Adleman
ECC   → Elliptic Curve Cryptography
SHA   → Secure Hash Algorithm
HMAC  → Hash-based Message Authentication Code
DH    → Diffie–Hellman
```

---

# 46. Important Exam Questions

## Long Answer / 10 Marks

1. Explain the OSI Model with all seven layers.
2. Explain the TCP/IP Model and compare it with OSI.
3. Explain encapsulation and decapsulation.
4. Explain different network devices.
5. Explain IPv4 addressing.
6. Explain subnetting with examples.
7. Explain IPv4 vs IPv6.
8. Explain TCP in detail.
9. Explain TCP three-way handshake.
10. Explain flow control and congestion control.
11. Explain routing and routing protocols.
12. Explain RIP, OSPF and BGP.
13. Explain VLAN and STP.
14. Explain Ethernet and CSMA/CD.
15. Explain CSMA/CA.
16. Explain error detection and CRC.
17. Explain circuit switching and packet switching.
18. Explain network security and CIA Triad.
19. Explain firewall and its types.
20. Explain VPN and its types.

---

# 47. Viva Questions

### Q1. What is OSI?

**Answer:** Open Systems Interconnection.

### Q2. How many layers does OSI have?

**Answer:** Seven.

### Q3. Which layer performs routing?

**Answer:** Network Layer.

### Q4. Which layer uses MAC addresses?

**Answer:** Data Link Layer.

### Q5. Which layer uses IP addresses?

**Answer:** Network Layer.

### Q6. TCP belongs to which layer?

**Answer:** Transport Layer.

### Q7. What is DNS?

**Answer:** Domain Name System.

### Q8. What does DHCP do?

**Answer:** Provides network configuration automatically to clients.

### Q9. What does ARP do?

**Answer:** In IPv4 local networks, it resolves an IPv4 address to a link-layer address.

### Q10. What does a switch use for Ethernet forwarding?

**Answer:** MAC addresses.

### Q11. What does a router use for IP forwarding?

**Answer:** Destination IP address and routing information.

### Q12. What is TCP three-way handshake?

**Answer:** SYN → SYN-ACK → ACK.

### Q13. What is UDP?

**Answer:** A connectionless transport-layer datagram protocol.

### Q14. What is VLAN?

**Answer:** Virtual Local Area Network.

### Q15. What is STP?

**Answer:** Spanning Tree Protocol.

### Q16. What is VPN?

**Answer:** Virtual Private Network.

### Q17. What is a firewall?

**Answer:** A security system that controls network traffic according to policies.

### Q18. What is CRC?

**Answer:** Cyclic Redundancy Check.

### Q19. What is the difference between flow and congestion control?

**Answer:** Flow control protects the receiver; congestion control manages traffic to reduce network overload.

### Q20. What is the CIA Triad?

**Answer:** Confidentiality, Integrity and Availability.

---

# 48. Quick Revision

## 🧠 OSI

```text
7 → Application
6 → Presentation
5 → Session
4 → Transport
3 → Network
2 → Data Link
1 → Physical
```

## 📦 PDU

```text
Application → Data
Transport   → Segment / Datagram
Network     → Packet
Data Link   → Frame
Physical    → Bits
```

## 🌐 Devices

```text
Repeater → Signal
Hub      → Repeat
Switch   → MAC
Router   → IP
AP       → Wireless
Firewall → Security
```

## 🔌 Protocols

```text
TCP   → Reliable Transport
UDP   → Datagram Transport
IP    → Addressing / Routing
DNS   → Name Resolution
DHCP  → Network Configuration
ARP   → IPv4 → Link-Layer Address
ICMP  → Control / Diagnostics
HTTP  → Web
HTTPS → Web + TLS
SMTP  → Email Sending/Relay
FTP   → File Transfer
SSH   → Secure Remote Access
```

## 🛣️ Routing

```text
RIP  → Distance Vector
OSPF → Link State
BGP  → Inter-Domain Routing
```

## 🔐 Security

```text
VPN      → Protected Tunnel
Firewall → Traffic Control
TLS      → Secure Communication
IDS      → Detect
IPS      → Prevent
MFA      → Multiple Factors
CIA      → Confidentiality + Integrity + Availability
```

---

# ⭐ Most Important Topics — Priority Order

If exam preparation time is limited, study in this order:

```text
1.  OSI Model                         ⭐⭐⭐⭐⭐
2.  IP Addressing                     ⭐⭐⭐⭐⭐
3.  Subnetting                        ⭐⭐⭐⭐⭐
4.  TCP / UDP                         ⭐⭐⭐⭐⭐
5.  TCP Three-Way Handshake           ⭐⭐⭐⭐⭐
6.  Routing                           ⭐⭐⭐⭐⭐
7.  Network Devices                   ⭐⭐⭐⭐
8.  DNS / DHCP / ARP / ICMP           ⭐⭐⭐⭐
9.  IPv4 vs IPv6                      ⭐⭐⭐⭐
10. VLAN / STP                        ⭐⭐⭐⭐
11. Error Detection / CRC             ⭐⭐⭐⭐
12. Flow / Congestion Control         ⭐⭐⭐⭐
13. Ethernet / CSMA                   ⭐⭐⭐⭐
14. Switching                         ⭐⭐⭐⭐
15. Network Security                  ⭐⭐⭐⭐
16. Firewall                          ⭐⭐⭐⭐
17. VPN                               ⭐⭐⭐⭐
18. HTTP / HTTPS / FTP                ⭐⭐⭐
19. Email Protocols                   ⭐⭐⭐
20. Network Performance               ⭐⭐⭐
```

---

# 📁 Recommended GitHub Structure

For a proper Computer Networks repository, you can later split this README into separate files:

```text
computer-networks/
│
├── README.md
│
├── 01-Network-Basics.md
├── 02-Network-Topologies.md
├── 03-OSI-Model.md
├── 04-TCP-IP-Model.md
├── 05-Network-Devices.md
├── 06-IP-Addressing.md
├── 07-Subnetting.md
├── 08-IPv4-vs-IPv6.md
├── 09-TCP-and-UDP.md
├── 10-Network-Protocols.md
├── 11-DNS-DHCP-ARP-ICMP.md
├── 12-Routing.md
├── 13-Switching-VLAN-STP.md
├── 14-Ethernet.md
├── 15-Error-Detection.md
├── 16-Flow-and-Congestion-Control.md
├── 17-Network-Security.md
├── 18-VPN-and-Firewall.md
├── 19-Full-Forms.md
└── 20-Viva-Questions.md
```

---

# 🚀 Git Commit

After saving as `README.md`:

```bash
git add README.md
git commit -m "Add complete Computer Networks notes"
git push origin main
```

---

# 🎯 Final Study Strategy

Follow this sequence:

```text
OSI Model
    ↓
TCP/IP Model
    ↓
Network Devices
    ↓
IP Addressing
    ↓
Subnetting
    ↓
TCP / UDP
    ↓
DNS / DHCP / ARP / ICMP
    ↓
Routing
    ↓
Switching / VLAN / STP
    ↓
Ethernet / CSMA
    ↓
Error Detection / CRC
    ↓
Flow / Congestion Control
    ↓
Network Security
    ↓
Firewall / VPN
    ↓
Viva + Full Forms
```

