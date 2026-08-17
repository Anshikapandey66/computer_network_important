# Computer Networks — Deep Important Questions & Answers

> Complete exam-oriented notes for Computer Networks
> Suitable for **B.Tech / BCA / MCA / Diploma / CS students**, viva and interview preparation.

---

# 📚 Table of Contents

1. Computer Network Basics
2. Network Types
3. Network Topologies
4. OSI Model
5. TCP/IP Model
6. Encapsulation & Decapsulation
7. IP Addressing
8. Subnetting
9. IPv4 vs IPv6
10. MAC Address
11. ARP
12. DNS
13. DHCP
14. TCP
15. TCP Three-Way Handshake
16. UDP
17. TCP vs UDP
18. Flow Control
19. Congestion Control
20. HTTP & HTTPS
21. FTP
22. Email Protocols
23. ICMP
24. Hub, Switch & Router
25. Routing
26. Static vs Dynamic Routing
27. RIP
28. OSPF
29. BGP
30. VLAN
31. Ethernet
32. CSMA/CD
33. CSMA/CA
34. Error Detection
35. CRC
36. Error Correction
37. Switching Techniques
38. Circuit vs Packet Switching
39. Firewall
40. VPN
41. Encryption
42. Symmetric vs Asymmetric Encryption
43. Authentication & Authorization
44. Network Attacks
45. DoS & DDoS
46. Proxy Server
47. Socket
48. Port Number
49. Bandwidth, Throughput & Latency
50. Network Security

---

# 1. What is a Computer Network?

## Definition

A **computer network** is a collection of interconnected computers, servers, network devices and other endpoints that communicate with each other to exchange data and share resources.

### Basic Communication

```text
Computer A
    |
    | Data
    ↓
Network Device
    |
    ↓
Computer B
```

A network can allow users to share:

* Files
* Printers
* Applications
* Internet connection
* Storage
* Servers
* Other network resources

### Main Components

1. **Sender** — device that sends data.
2. **Receiver** — device that receives data.
3. **Transmission Medium** — cable or wireless medium.
4. **Network Devices** — switches, routers, access points, etc.
5. **Protocols** — rules that control communication.

### Example

When you open a website:

```text
Your Computer
      ↓
Wi-Fi Router
      ↓
ISP Network
      ↓
Internet
      ↓
Web Server
```

### Advantages

* Resource sharing
* Fast communication
* Centralized management
* Data sharing
* Remote access
* Better scalability

---

# 2. What are LAN, MAN and WAN?

Networks can be classified according to their geographical coverage.

## LAN — Local Area Network

A LAN covers a relatively small area such as:

* Home
* Office
* School
* Computer laboratory
* Building

Example:

```text
PC ──┐
PC ──┼── Switch ── Router
PC ──┘
```

## MAN — Metropolitan Area Network

A MAN generally covers a city or large metropolitan area.

It is larger than a LAN but smaller than a WAN.

## WAN — Wide Area Network

A WAN connects networks over large geographical distances.

Examples include networks connecting:

* Cities
* Countries
* Continents

The Internet is a global interconnection of many networks.

### Difference

| LAN                          | MAN                                | WAN                                   |
| ---------------------------- | ---------------------------------- | ------------------------------------- |
| Small area                   | City/large campus                  | Large geographical area               |
| Usually privately managed    | Can involve multiple organizations | Often uses carrier/ISP infrastructure |
| High local speeds are common | Medium/large scale                 | Long-distance connectivity            |

---

# 3. What is Network Topology?

Network topology describes the arrangement of devices and links in a network.

## Types

### 1. Bus Topology

All devices share a common backbone.

```text
PC ── PC ── PC ── PC
       |
   Shared Cable
```

**Advantages:**

* Simple concept
* Less cable than some centralized designs

**Disadvantages:**

* Backbone failure can affect communication
* Troubleshooting can be difficult
* Shared-medium limitations

---

### 2. Star Topology

All devices connect to a central switch or other central device.

```text
       PC
        |
PC ── Switch ── PC
        |
       PC
```

**Advantages:**

* Easy to manage
* Easy to add/remove devices
* Failure of one end-device link usually affects only that device

**Disadvantage:**

* Central device failure can affect the connected network

---

### 3. Ring Topology

Devices form a logical or physical ring.

```text
PC ── PC
|      |
PC ── PC
```

---

### 4. Mesh Topology

Devices have multiple interconnections.

```text
A ───── B
|\     /|
| \   / |
|  \ /  |
|  / \  |
| /   \ |
C ───── D
```

**Advantage:** High redundancy.

**Disadvantage:** More cabling/configuration complexity.

---

# 4. Explain the OSI Model.

## Definition

OSI stands for **Open Systems Interconnection**.

It is a seven-layer reference model used to understand and standardize network communication functions.

## Seven Layers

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

## Layer 1 — Physical

Responsible for transmission of raw bits over the physical medium.

Examples:

* Electrical signals
* Optical signals
* Radio signals
* Connectors
* Physical media

---

## Layer 2 — Data Link

Provides node-to-node delivery over a link.

Functions include:

* Framing
* MAC addressing
* Error detection
* Media access control

Examples:

* Ethernet
* Wi-Fi MAC mechanisms

---

## Layer 3 — Network

Responsible for logical addressing and routing.

Example:

**IP**

Common device:

**Router**

---

## Layer 4 — Transport

Provides end-to-end transport between applications.

Functions:

* Segmentation
* Reassembly
* Reliability
* Flow control
* Multiplexing
* Congestion control

Examples:

* TCP
* UDP

---

## Layer 5 — Session

Manages logical communication sessions between applications.

Examples of functions include:

* Establishing sessions
* Maintaining sessions
* Terminating sessions

---

## Layer 6 — Presentation

Responsible for data representation-related functions such as:

* Encoding
* Data format conversion
* Compression
* Encryption-related representation

---

## Layer 7 — Application

Provides network services to applications.

Examples:

* HTTP
* DNS
* SMTP
* FTP

### Important Point

The OSI model is a **reference model**. Real Internet protocols do not necessarily map one-to-one onto the seven OSI layers.

---

# 5. Explain TCP/IP Model.

TCP/IP is the protocol architecture underlying the Internet.

A common four-layer representation is:

```text
Application
Transport
Internet
Link
```

### Application Layer

Contains protocols used by applications.

Examples:

* HTTP
* DNS
* SMTP
* FTP

### Transport Layer

Provides process-to-process communication.

Examples:

* TCP
* UDP

### Internet Layer

Responsible for IP packet delivery and routing.

Examples:

* IPv4
* IPv6
* ICMP

### Link Layer

Handles communication over the local network technology.

Examples:

* Ethernet
* Wi-Fi

---

# 6. What is Encapsulation and Decapsulation?

When an application sends data, each networking layer can add its own control information.

This process is called **encapsulation**.

```text
Application Data
      ↓
Transport Header + Data
      ↓
IP Header + Segment
      ↓
Link Header + Packet + Trailer
      ↓
Bits on Medium
```

At the receiving side, headers are processed/removed as the data moves upward.

This is called **decapsulation**.

```text
Bits
 ↓
Frame
 ↓
IP Packet
 ↓
Transport Data
 ↓
Application Data
```

### Why is it important?

Encapsulation allows each layer to perform its specific networking function without requiring the application to understand every lower-level detail.

---

# 7. What is an IP Address?

An IP address is a logical address assigned to a network interface for communication using IP.

## IPv4

IPv4 uses 32-bit addresses.

Example:

```text
192.168.1.10
```

The address consists of four octets.

Each octet contains 8 bits:

```text
32 bits = 8 + 8 + 8 + 8
```

## IPv6

IPv6 uses 128-bit addresses.

Example:

```text
2001:db8::10
```

---

# 8. What is Subnetting?

Subnetting divides an IP network into smaller networks.

### Example

Suppose we have:

```text
192.168.1.0/24
```

A `/24` prefix provides 24 network bits.

The remaining:

```text
32 - 24 = 8 host bits
```

For a simple IPv4 subnetting example, if we divide this into `/26` networks:

```text
192.168.1.0/26
192.168.1.64/26
192.168.1.128/26
192.168.1.192/26
```

Each `/26` subnet contains 64 addresses in total, including network and broadcast addresses.

### Benefits

* Efficient address organization
* Smaller broadcast domains
* Better network management
* Logical separation

---

# 9. IPv4 vs IPv6

| Feature       | IPv4            | IPv6                                     |
| ------------- | --------------- | ---------------------------------------- |
| Address size  | 32-bit          | 128-bit                                  |
| Notation      | Decimal         | Hexadecimal                              |
| Example       | 192.168.1.1     | 2001:db8::1                              |
| Address space | Smaller         | Vastly larger                            |
| Broadcast     | Supported       | No broadcast; multicast/anycast are used |
| Header        | Variable length | Fixed base header size                   |

### Why IPv6?

The main motivation is the exhaustion/scarcity of globally routable IPv4 address space, along with other protocol improvements.

---

# 10. What is a MAC Address?

MAC stands for **Media Access Control**.

A MAC address is a link-layer address associated with a network interface.

Example:

```text
00:1A:2B:3C:4D:5E
```

MAC addresses are used for communication within a local link/network.

### IP vs MAC

```text
IP  → Logical addressing
MAC → Link-layer addressing
```

A router generally forwards packets using IP routing information, while an Ethernet switch forwards frames using MAC addresses.

---

# 11. What is ARP?

ARP stands for **Address Resolution Protocol**.

In IPv4 Ethernet networks, ARP is used to discover the MAC address associated with a known IPv4 address on the local link.

### Working

Suppose:

```text
Host A wants to communicate with
192.168.1.20
```

Host A may send an ARP request asking:

```text
"Who has 192.168.1.20?"
```

The owner responds with its MAC address.

Then Host A can construct the appropriate Ethernet frame.

### Important

ARP is associated with **IPv4**.

IPv6 uses **Neighbor Discovery Protocol (NDP)** instead.

---

# 12. What is DNS?

DNS stands for **Domain Name System**.

DNS provides distributed naming services, including mapping domain names to IP addresses.

### Example

```text
www.example.com
       ↓
     DNS
       ↓
   IP Address
```

### Basic Resolution

```text
User
 ↓
DNS Resolver
 ↓
DNS Servers
 ↓
IP Address
```

### Why DNS?

Humans can remember names more easily than numerical IP addresses.

DNS can also store records for:

* Mail servers
* Name servers
* Aliases
* Service discovery
* Other domain information

---

# 13. What is DHCP?

DHCP stands for **Dynamic Host Configuration Protocol**.

It allows hosts to obtain network configuration automatically.

Typical information can include:

* IP address
* Subnet information
* Default gateway
* DNS servers

### Basic DHCP Process

A common IPv4 DHCP exchange is:

```text
DHCP Discover
      ↓
DHCP Offer
      ↓
DHCP Request
      ↓
DHCP Acknowledgement
```

This is often remembered as **DORA**:

**Discover → Offer → Request → Acknowledge**

---

# 14. What is TCP?

TCP stands for **Transmission Control Protocol**.

TCP provides a connection-oriented byte stream between applications.

### Major Features

* Reliable delivery
* Ordered byte stream
* Error detection
* Retransmission
* Flow control
* Congestion control
* Connection management

TCP uses mechanisms such as:

* Sequence numbers
* Acknowledgements
* Retransmissions
* Receive windows

---

# 15. Explain TCP Three-Way Handshake.

Before sending application data over a new TCP connection, the endpoints establish connection state.

```text
Client                       Server

  SYN  -------------------->

       <-------------------- SYN + ACK

  ACK  -------------------->
```

### Step 1 — SYN

The client sends a SYN segment containing an initial sequence number.

### Step 2 — SYN + ACK

The server acknowledges the client's SYN and sends its own SYN.

### Step 3 — ACK

The client acknowledges the server's SYN.

The connection can then carry application data.

### Purpose

The handshake establishes synchronized sequence-number state and confirms that both endpoints can communicate.

---

# 16. What is UDP?

UDP stands for **User Datagram Protocol**.

UDP is a connectionless transport protocol.

### Features

* Low protocol overhead
* Datagram-based
* No TCP-style connection establishment
* No built-in guarantee of delivery
* No built-in ordering guarantee
* Application can implement its own reliability if required

### Where can UDP be useful?

* DNS queries
* Real-time applications
* Streaming/interactive traffic
* Protocols where low overhead is useful

---

# 17. TCP vs UDP

| TCP                       | UDP                             |
| ------------------------- | ------------------------------- |
| Connection-oriented       | Connectionless                  |
| Reliable byte stream      | Datagram service                |
| Ordered delivery          | No ordering guarantee           |
| Retransmission mechanisms | No TCP-style retransmission     |
| Flow control              | No TCP-style flow control       |
| Congestion control        | No TCP-style congestion control |
| Higher protocol overhead  | Lower overhead                  |

### Important

UDP is not simply "faster TCP". The protocols provide different transport services and are selected based on application requirements.

---

# 18. What is Flow Control?

Flow control prevents a sender from overwhelming a receiver.

In TCP, the receiver advertises a **receive window** indicating how much additional data it can accept.

Conceptually:

```text
Sender  ───────────────►  Receiver
          Data
          
Receiver ───────────────► Sender
        Receive Window
```

Flow control is about the **receiver's capacity**.

---

# 19. What is Congestion Control?

Congestion control manages the amount of traffic injected into a network to reduce overload.

TCP uses mechanisms involving a **congestion window (cwnd)**.

Conceptually:

```text
Too much traffic
      ↓
Network congestion
      ↓
Packet loss/delay
      ↓
Sender reduces sending rate
```

### Flow Control vs Congestion Control

**Flow Control:** protects the receiver.

**Congestion Control:** protects the network from excessive traffic.

---

# 20. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between clients and servers.

### Request-Response Model

```text
Client
  |
  | HTTP Request
  ↓
Server
  |
  | HTTP Response
  ↓
Client
```

A request can contain:

* Method
* Target/resource
* Headers
* Optional body

Common methods include:

* GET
* POST
* PUT
* DELETE
* PATCH

---

# 21. What is HTTPS?

HTTPS is HTTP protected using **TLS**.

TLS provides:

* Confidentiality
* Integrity
* Server authentication

### Basic Flow

```text
Browser
   ↓
TLS
   ↓
HTTP
   ↓
Web Server
```

HTTPS protects HTTP traffic while it travels between the client and server.

---

# 22. What is FTP?

FTP stands for **File Transfer Protocol**.

It is an application-layer protocol for transferring files.

FTP traditionally uses separate control and data connections.

For secure file transfer, alternatives such as SFTP or FTPS may be used depending on the environment.

---

# 23. What are SMTP, POP3 and IMAP?

These protocols are associated with email.

## SMTP

Used primarily for sending and relaying email.

## POP3

Designed mainly for retrieving email from a mail server, traditionally emphasizing downloading messages to a client.

## IMAP

Allows clients to access and manage mail stored on a mail server, making it well suited for multi-device synchronization.

### Simple Flow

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

# 24. What is ICMP?

ICMP stands for **Internet Control Message Protocol**.

It is used for IP-layer control and diagnostic messages.

### Example: Ping

```text
Host A
  |
  | ICMP Echo Request
  ↓
Host B
  |
  | ICMP Echo Reply
  ↓
Host A
```

`ping` can help test reachability and measure round-trip time.

---

# 25. Difference Between Hub, Switch and Router

## Hub

A hub repeats incoming signals to multiple ports.

It does not make forwarding decisions based on MAC addresses.

## Switch

A switch learns MAC addresses and forwards Ethernet frames to appropriate ports.

## Router

A router forwards IP packets between networks using routing information.

### Summary

```text
Hub    → Signal repetition
Switch → MAC-based forwarding
Router → IP-based routing
```

---

# 26. What is Routing?

Routing is the process of selecting paths through a network and forwarding packets toward their destination.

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

Router 1 determines the appropriate next hop for traffic going toward Network B.

### Routing Table

A router can maintain entries containing information such as:

```text
Destination Prefix
Next Hop
Outgoing Interface
Metric
```

---

# 27. Static vs Dynamic Routing

## Static Routing

Routes are manually configured.

### Advantages

* Predictable
* Simple for small networks
* No routing protocol overhead

### Disadvantages

* Manual maintenance
* Poor scalability
* Does not automatically adapt to failures

## Dynamic Routing

Routes are learned and updated using routing protocols.

### Advantages

* Automatic adaptation
* Better scalability
* Useful in changing networks

---

# 28. What is RIP?

RIP stands for **Routing Information Protocol**.

It is a distance-vector interior routing protocol.

### Metric

RIP primarily uses **hop count**.

Maximum usable hop count:

```text
15 hops
```

A route requiring 16 hops is considered unreachable by RIP.

### Disadvantage

RIP converges slowly and does not scale well for many modern networks.

---

# 29. What is OSPF?

OSPF stands for **Open Shortest Path First**.

It is a link-state interior gateway routing protocol.

### Working

Routers exchange link-state information and build a view of the network topology.

They then calculate shortest paths using the **Shortest Path First (SPF)** algorithm.

### Advantages

* Fast convergence
* Supports hierarchical areas
* Scales better than RIP
* Uses a cost-based metric

---

# 30. What is BGP?

BGP stands for **Border Gateway Protocol**.

BGP is the main inter-domain routing protocol of the Internet.

It exchanges routing information between **Autonomous Systems (ASes)**.

BGP makes routing decisions using path attributes and policy, rather than simply selecting the numerically shortest physical path.

### Example

```text
AS 100
   |
  BGP
   |
AS 200
   |
  BGP
   |
AS 300
```

---

# 31. What is VLAN?

VLAN stands for **Virtual Local Area Network**.

A VLAN logically divides a switched network into separate Layer 2 broadcast domains.

### Example

```text
          Switch
        /        \
   VLAN 10      VLAN 20
   Students     Faculty
```

Even though the devices may be connected to the same physical switch infrastructure, VLANs provide logical separation.

### Benefits

* Segmentation
* Better organization
* Reduced broadcast scope
* Improved management

Communication between different VLANs generally requires Layer 3 routing.

---

# 32. What is Ethernet?

Ethernet is a family of wired networking technologies standardized by IEEE 802.3.

It defines aspects such as:

* Frame format
* Physical signaling
* MAC operation
* Link speeds

An Ethernet frame generally contains:

```text
Destination MAC
Source MAC
Type/Length
Payload
FCS
```

The FCS is used for error detection.

---

# 33. What is CSMA/CD?

CSMA/CD stands for:

**Carrier Sense Multiple Access with Collision Detection**

It was used with traditional shared, half-duplex Ethernet.

### Basic Idea

1. Listen before transmitting.
2. Transmit if the medium is available.
3. Detect collision if one occurs.
4. Stop transmission.
5. Wait using a backoff mechanism.
6. Retry.

### Important

Modern switched full-duplex Ethernet normally eliminates collisions on the link, so CSMA/CD is generally not used there.

---

# 34. What is CSMA/CA?

CSMA/CA stands for:

**Carrier Sense Multiple Access with Collision Avoidance**

It is used by IEEE 802.11 wireless LANs.

Wireless devices cannot reliably detect collisions in the same way as traditional shared Ethernet.

Therefore, Wi-Fi uses mechanisms to reduce the probability of collisions.

### Basic idea

```text
Sense channel
     ↓
Wait if busy
     ↓
Random backoff
     ↓
Transmit
```

---

# 35. What is Error Detection?

During transmission, data may be corrupted due to noise or other issues.

Error detection techniques allow the receiver to determine whether received data may contain errors.

Common methods:

* Parity
* Checksum
* CRC

---

# 36. What is CRC?

CRC stands for **Cyclic Redundancy Check**.

It is a widely used error-detection technique.

### Basic Concept

The sender performs polynomial division on the data using a generator polynomial and appends the resulting remainder.

The receiver performs a corresponding calculation.

If the check fails, the received frame is considered corrupted.

### Where used?

CRC is commonly used in link-layer technologies such as Ethernet.

---

# 37. What is Error Correction?

Error correction allows a receiver to recover the original data despite certain errors.

One approach is to add redundant information so that errors can be detected and corrected.

Examples include:

* Hamming codes
* Reed-Solomon codes
* Forward Error Correction techniques

### Detection vs Correction

**Error Detection:** Finds that an error occurred.

**Error Correction:** Attempts to recover the correct data.

---

# 38. What is Circuit Switching?

In circuit switching, a dedicated communication path is established for a session.

Conceptually:

```text
A ===== Dedicated Path ===== B
```

The path remains reserved during the communication.

Traditional telephone networks used circuit-switching concepts extensively.

---

# 39. What is Packet Switching?

In packet switching, data is divided into packets.

Packets share network resources and may be forwarded independently.

```text
Data
 ↓
Packet 1
Packet 2
Packet 3
 ↓
Network
```

The Internet primarily uses packet-switched networking.

### Advantages

* Efficient resource sharing
* Good for bursty data
* Flexible routing

---

# 40. What is a Firewall?

A firewall is a security mechanism that controls network traffic according to defined policies.

It may inspect:

* Source address
* Destination address
* Port
* Protocol
* Connection state
* Application information, depending on firewall type

### Example

```text
Internet
   |
Firewall
   |
Private Network
```

### Purpose

* Block unauthorized traffic
* Restrict access
* Enforce security policies
* Reduce attack surface

---

# 41. What is a VPN?

VPN stands for **Virtual Private Network**.

A VPN establishes a protected tunnel across an underlying network.

### Example

```text
Laptop
  |
Encrypted Tunnel
  |
Internet
  |
Company Network
```

### Uses

* Remote access
* Site-to-site connectivity
* Protecting traffic on untrusted networks

---

# 42. What is Encryption?

Encryption transforms plaintext into ciphertext using a cryptographic algorithm and key.

```text
Plaintext
    ↓
 Encryption
    ↓
Ciphertext
```

Decryption reverses the process for an authorized party.

### Main Goals

Depending on the system, encryption can provide confidentiality and contribute to secure communication.

---

# 43. Symmetric vs Asymmetric Encryption

## Symmetric

Uses a shared secret key.

```text
Key
 ↓
Encrypt → Data → Decrypt
             ↑
           Same Key
```

### Advantage

Fast and efficient for large amounts of data.

---

## Asymmetric

Uses a public/private key pair.

```text
Public Key  → Can be shared
Private Key → Must be protected
```

It is commonly used for:

* Digital signatures
* Authentication
* Key establishment

---

# 44. Authentication vs Authorization

## Authentication

Answers:

> **Who are you?**

Examples:

* Password
* OTP
* Biometrics
* Security keys

## Authorization

Answers:

> **What are you allowed to do?**

Example:

```text
User → Authenticated
          ↓
     Authorization
          ↓
 Read / Write / Admin
```

---

# 45. What is a Network Attack?

A network attack is an attempt to compromise the confidentiality, integrity or availability of network systems/data.

Common examples:

* DoS
* DDoS
* Man-in-the-Middle
* Spoofing
* Sniffing
* Phishing
* Malware
* Unauthorized access

Security controls should be designed according to the threat model and environment.

---

# 46. What is DoS and DDoS?

## DoS

**Denial of Service** is an attack intended to make a service unavailable or significantly degraded.

## DDoS

**Distributed Denial of Service** uses many distributed systems or devices to generate attack traffic.

```text
Attacker-controlled systems
   \   |   |   /
    \  |   |  /
     \ |   | /
      Server
```

### Difference

**DoS:** Usually originates from a smaller number of sources.

**DDoS:** Uses distributed sources.

---

# 47. What is a Proxy Server?

A proxy is an intermediary between a client and another server.

```text
Client
  ↓
Proxy
  ↓
Internet Server
```

A proxy can be used for:

* Access control
* Caching
* Traffic inspection
* Privacy-related functions
* Policy enforcement

The exact behavior depends on the proxy type.

---

# 48. What is a Socket?

A socket is an endpoint used by an application for network communication.

A TCP connection can be identified by a combination involving:

```text
Source IP
Source Port
Destination IP
Destination Port
Protocol
```

### Example

```text
Client:
192.168.1.10:50000

Server:
142.250.x.x:443
```

The port number helps the operating system deliver received data to the appropriate application/process.

---

# 49. What are Bandwidth, Throughput and Latency?

## Bandwidth

The maximum data-carrying capacity of a communication link or path under a given definition.

Usually measured in:

* Mbps
* Gbps

## Throughput

The actual rate of successfully delivered data.

## Latency

The time taken for data to travel through the system/path.

### Example

A link may have:

```text
Bandwidth = 100 Mbps
Throughput = 75 Mbps
Latency = 20 ms
```

High bandwidth does not automatically mean low latency.

---

# 50. What is Network Security?

Network security is the protection of network infrastructure, systems, applications and data against unauthorized access, misuse, attacks and disruption.

## Main Security Goals

### 1. Confidentiality

Only authorized parties should access the information.

### 2. Integrity

Data should not be modified improperly.

### 3. Availability

Systems and services should remain accessible when required.

These are commonly called the **CIA Triad**:

```text
       Confidentiality
          /       \
         /         \
   Integrity ----- Availability
```

## Common Security Measures

* Firewalls
* Encryption
* Authentication
* Access control
* VPN
* Network segmentation
* IDS/IPS
* Security monitoring
* Regular patching
* Backups

---

# ⭐ Most Important 10-Mark Questions

For university exams, prepare these topics especially well:

## 1. Explain OSI Model in detail.

Write:

* Definition
* Need for layered architecture
* Seven layers
* Functions of each layer
* Examples
* Diagram
* Advantages

---

## 2. Explain TCP/IP Model.

Write:

* Definition
* Layers
* Functions
* Protocol examples
* OSI comparison
* Diagram

---

## 3. Explain TCP Three-Way Handshake.

Write:

* TCP introduction
* SYN
* SYN-ACK
* ACK
* Sequence numbers
* Purpose of handshake
* Diagram

---

## 4. Explain IP Addressing and Subnetting.

Write:

* IPv4 address
* Network/host portions
* Prefix length
* Subnet mask
* Subnetting concept
* Example
* Advantages

---

## 5. Explain Routing Protocols.

Prepare:

* Routing definition
* Static routing
* Dynamic routing
* RIP
* OSPF
* BGP
* Comparison

---

## 6. Explain Network Security.

Write:

* Definition
* CIA Triad
* Authentication
* Authorization
* Encryption
* Firewall
* VPN
* IDS/IPS
* Common attacks

---

# 🎤 Important Viva Questions

### Q1. How many layers are in OSI?

**Answer:** 7.

### Q2. Which layer is responsible for routing?

**Answer:** Network Layer in the OSI model.

### Q3. Which protocol provides reliable transport?

**Answer:** TCP.

### Q4. Which protocol is connectionless?

**Answer:** UDP.

### Q5. What does DNS do?

**Answer:** It provides distributed naming services, including mapping domain names to IP addresses.

### Q6. What does DHCP do?

**Answer:** It provides network configuration automatically to clients.

### Q7. What is ARP used for?

**Answer:** In IPv4 local networks, ARP resolves an IPv4 address to a link-layer address such as a MAC address.

### Q8. What is the purpose of a router?

**Answer:** To forward IP packets between networks.

### Q9. What is the purpose of a switch?

**Answer:** To forward Ethernet frames within a local network using MAC addresses.

### Q10. What is HTTPS?

**Answer:** HTTP carried over TLS.

### Q11. What is a VLAN?

**Answer:** A logical Layer 2 segmentation mechanism that creates separate broadcast domains.

### Q12. What is a firewall?

**Answer:** A security mechanism that controls network traffic according to defined policies.

### Q13. What is a VPN?

**Answer:** A mechanism for creating protected communication over an underlying network.

### Q14. What is latency?

**Answer:** The time delay associated with transmitting data through a network/system.

### Q15. What is the CIA Triad?

**Answer:** Confidentiality, Integrity and Availability.

---

# 🧠 Last-Minute Revision Sheet

```text
OSI
7 → Application
6 → Presentation
5 → Session
4 → Transport
3 → Network
2 → Data Link
1 → Physical

TCP → Reliable, ordered byte stream
UDP → Connectionless datagrams

IPv4 → 32-bit
IPv6 → 128-bit

DNS → Naming / resolution
DHCP → Network configuration
ARP → IPv4 address → Link-layer address
ICMP → IP control / diagnostics

Switch → MAC-based frame forwarding
Router → IP packet forwarding

RIP → Distance Vector
OSPF → Link State
BGP → Inter-domain routing

VLAN → Layer 2 segmentation
HTTP → Web protocol
HTTPS → HTTP over TLS

Firewall → Traffic control
VPN → Protected tunnel
CIA → Confidentiality + Integrity + Availability
```

---

# 🚀 GitHub Commit

Save this file as:

```text
README.md
```

Then:

```bash
git add README.md
git commit -m "Add deep Computer Networks notes and important Q&A"
git push origin main
```

---

## 📌 Recommended Next Files

For a clean GitHub repository, split the notes into:

```text
computer-networks/
│
├── README.md
│
├── 01-Network-Basics.md
├── 02-OSI-and-TCP-IP.md
├── 03-IP-Addressing-and-Subnetting.md
├── 04-TCP-and-UDP.md
├── 05-Network-Protocols.md
├── 06-Routing-and-Switching.md
├── 07-Error-Control.md
├── 08-Network-Security.md
└── 09-Viva-Questions.md
```

This structure makes the repository look much more organized and useful for revision.
