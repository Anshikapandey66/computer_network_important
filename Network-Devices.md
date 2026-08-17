# Network Devices — Computer Networks

> Complete notes on important network devices for exams, viva and interviews.

---

# 1. What are Network Devices?

**Network devices** are hardware components used to connect computers and other devices, forward data, manage network traffic, and provide communication between different networks.

Common network devices include:

* Repeater
* Hub
* Bridge
* Switch
* Router
* Gateway
* Modem
* Wireless Access Point
* Firewall
* Network Interface Card

---

# 2. Repeater

A **Repeater** is a networking device used to regenerate or repeat signals so that communication can travel over a greater distance.

It is mainly associated with the **Physical Layer (Layer 1)**.

### Working

```text
Sender
   |
   | Weak Signal
   ↓
Repeater
   |
   | Regenerated Signal
   ↓
Receiver
```

### Functions

* Regenerates signals
* Extends physical network distance
* Helps overcome signal attenuation

### Advantages

* Extends network reach
* Simple concept
* Useful for physical-layer extension

### Disadvantages

* Does not understand IP addresses
* Does not perform routing
* Does not filter traffic based on MAC addresses

### OSI Layer

**Layer 1 — Physical Layer**

---

# 3. Hub

A **Hub** is a multiport repeater that receives an incoming signal and repeats it out through multiple ports.

It operates at the **Physical Layer**.

### Working

```text
             PC1
              |
              |
PC2 -------- Hub -------- PC3
              |
             PC4
```

If PC1 sends a signal, the hub repeats it to the other ports.

### Characteristics

* No MAC address learning
* No packet/frame forwarding intelligence
* Shared collision domain
* Usually operates in half-duplex environments

### Advantages

* Simple
* Easy to use
* Low complexity

### Disadvantages

* Unnecessary traffic on ports
* Collisions can occur in shared-medium operation
* Lower efficiency than switches
* Rarely used in modern switched Ethernet networks

### OSI Layer

**Layer 1 — Physical Layer**

---

# 4. Bridge

A **Bridge** is a Layer 2 device that connects network segments and forwards frames based on MAC addresses.

### Working

```text
Network A
   |
   |
 Bridge
   |
   |
Network B
```

A bridge can learn which MAC addresses are reachable through which side and make forwarding/filtering decisions.

### Functions

* MAC-based forwarding
* Frame filtering
* Network segmentation

### OSI Layer

**Layer 2 — Data Link Layer**

### Important Point

Modern Ethernet switches essentially perform the functions historically associated with multiport bridges.

---

# 5. Switch

A **Switch** is a network device that connects devices within a LAN and forwards Ethernet frames based on MAC addresses.

It primarily operates at **Layer 2**, although Layer 3 switches can also perform routing.

### Working

```text
             PC1
              |
              |
PC2 -------- Switch -------- PC3
              |
             PC4
```

When a switch receives an Ethernet frame, it examines the destination MAC address and, when known, forwards the frame toward the appropriate port.

### MAC Address Table

A switch maintains a forwarding database containing information such as:

```text id="9r6yqg"
MAC Address        Port
------------------------
AA:AA:AA:AA:AA:01  1
BB:BB:BB:BB:BB:02  2
CC:CC:CC:CC:CC:03  3
```

### Advantages

* Efficient frame forwarding
* Each switch port can provide a separate collision domain in traditional Ethernet
* Supports full-duplex communication
* Better performance than hubs
* Supports VLANs on managed switches

### OSI Layer

**Layer 2 — Data Link Layer**

### Important

A **Layer 3 switch** can also perform IP routing.

---

# 6. Router

A **Router** is a device that forwards IP packets between different networks.

It primarily operates at the **Network Layer (Layer 3)**.

### Example

```text
LAN 1
  |
  |
Router
  |
  |
LAN 2
```

A router examines the destination IP address and uses its routing information to determine where to forward the packet.

### Main Functions

* IP packet forwarding
* Routing
* Connecting different IP networks
* Maintaining routing information
* Supporting features such as ACLs/NAT depending on the device

### Routing Table

A routing table can contain:

```text id="jys1a1"
Destination Network
Next Hop
Outgoing Interface
Metric
```

### Example

```text id="oc0w4x"
PC
 |
Switch
 |
Router
 |
Internet
```

### OSI Layer

**Layer 3 — Network Layer**

---

# 7. Gateway

A **Gateway** is a device or software component that acts as an intermediary between networks or systems and can provide protocol translation or other boundary functions.

The term is used in different ways depending on context.

### Default Gateway

In an IP network, a **default gateway** is typically the router a host sends traffic to when the destination is outside the local subnet.

Example:

```text id="y9p1ag"
Computer
   |
   | Local Network
   |
Default Gateway
   |
Internet
```

### Important

A gateway does **not necessarily mean only Layer 7**. Its functions depend on implementation and context.

---

# 8. Modem

**Modem** stands for **Modulator-Demodulator**.

A modem converts data/signals between forms suitable for the subscriber/network access technology and the user's network equipment.

### Basic Concept

```text id="z9q9fo"
Digital Data
     |
   Modem
     |
Communication Medium
     |
   Modem
     |
Digital Data
```

### Examples

* Cable modem
* DSL modem
* Cellular modem

### Function

It provides access to a communication network using the relevant physical/access technology.

---

# 9. Wireless Access Point (AP)

An **Access Point (AP)** provides wireless network connectivity to client devices and bridges wireless traffic to a wired or other network infrastructure.

### Example

```text id="w1v9fl"
          Laptop
             )))
            )))
          Access Point
             |
             |
           Switch
             |
           Router
             |
          Internet
```

### Functions

* Provides Wi-Fi connectivity
* Connects wireless clients to a network
* Handles wireless association/authentication according to configuration
* Bridges wireless and wired LAN traffic

### Technology

IEEE **802.11** is commonly used for Wi-Fi networks.

---

# 10. Firewall

A **Firewall** is a security system that monitors and controls network traffic according to security policies.

### Basic Diagram

```text id="yn4vcm"
Internet
   |
   |
Firewall
   |
   |
Private Network
```

### Functions

* Allow/block traffic
* Enforce access-control rules
* Filter network connections
* Help reduce unauthorized access

Depending on the firewall, it may inspect:

* IP addresses
* Ports
* Protocols
* Connection state
* Application information

### Types

* Packet-filtering firewall
* Stateful firewall
* Proxy/application firewall
* Next-generation firewall (NGFW)

---

# 11. Network Interface Card (NIC)

**NIC** stands for **Network Interface Card**.

It is the hardware/interface that allows a device to connect to a network.

Examples:

* Ethernet NIC
* Wi-Fi adapter

### Functions

* Provides network connectivity
* Sends and receives network frames/signals
* Has a link-layer identity such as a MAC address for Ethernet/Wi-Fi interfaces

### Example

```text id="d1t1su"
Computer
   |
   |
  NIC
   |
   |
Network
```

---

# 12. Wireless Router

A typical **wireless router** combines multiple functions into one consumer device.

It may include:

* Router
* Ethernet switch
* Wireless access point
* DHCP server
* NAT functionality
* Firewall

### Example

```text id="q7qmxk"
             Internet
                 |
              Router
          _____/ | \_____
         /      |       \
       Wi-Fi  Switch   Firewall
        / \
     Laptop Phone
```

This is why a home "Wi-Fi router" can perform several networking roles at the same time.

---

# 13. Layer-wise Classification

| Device         | Common OSI Layer                                    |
| -------------- | --------------------------------------------------- |
| Repeater       | Layer 1 — Physical                                  |
| Hub            | Layer 1 — Physical                                  |
| Bridge         | Layer 2 — Data Link                                 |
| Switch         | Layer 2 — Data Link                                 |
| Router         | Layer 3 — Network                                   |
| Layer 3 Switch | Layer 3 + Layer 2                                   |
| Access Point   | Mainly Layer 2 + Layer 1 functions                  |
| Firewall       | Depends on type; can operate across multiple layers |
| Gateway        | Depends on function                                 |
| NIC            | Mainly Layer 1 + Layer 2 functions                  |
| Modem          | Mainly Physical/access-layer functions              |

> **Important:** OSI-layer classifications are simplified. Modern devices can perform functions across multiple layers.

---

# 14. Hub vs Switch

| Hub                          | Switch                                                   |
| ---------------------------- | -------------------------------------------------------- |
| Layer 1                      | Primarily Layer 2                                        |
| Repeats signals              | Forwards frames                                          |
| Does not learn MAC addresses | Learns MAC addresses                                     |
| Shared collision domain      | Each switch port can provide a separate collision domain |
| Generally half-duplex        | Full-duplex is common                                    |
| Less efficient               | More efficient                                           |
| Rarely used today            | Commonly used                                            |

---

# 15. Switch vs Router

| Switch                        | Router                                |
| ----------------------------- | ------------------------------------- |
| Primarily Layer 2             | Primarily Layer 3                     |
| Uses MAC addresses            | Uses IP addresses/routing information |
| Connects devices within a LAN | Connects different IP networks        |
| Forwards Ethernet frames      | Forwards IP packets                   |
| VLANs are commonly supported  | Routes between networks/VLANs         |

### Simple Diagram

```text id="i2hlpe"
PC1 ──┐
PC2 ──┼── Switch ── Router ── Internet
PC3 ──┘
```

---

# 16. Hub vs Switch vs Router

| Feature      | Hub               | Switch         | Router             |
| ------------ | ----------------- | -------------- | ------------------ |
| Main Layer   | L1                | L2             | L3                 |
| Address used | None              | MAC            | IP                 |
| Main Unit    | Bits/signals      | Frames         | Packets            |
| Main Purpose | Repeat signals    | Forward frames | Route packets      |
| Connects     | Physical segments | LAN devices    | Different networks |
| Intelligence | Very low          | Medium         | Higher             |

### Easy Trick

```text id="as0dca"
Hub    → Repeat
Switch → MAC
Router → IP
```

---

# 17. Bridge vs Switch

A switch can be thought of as a **multiport bridge** in traditional networking terminology.

| Bridge                | Switch                         |
| --------------------- | ------------------------------ |
| Usually fewer ports   | Usually many ports             |
| Layer 2               | Primarily Layer 2              |
| MAC-based forwarding  | MAC-based forwarding           |
| Historical technology | Modern standard LAN technology |

---

# 18. Router vs Gateway

### Router

Primarily forwards IP packets between networks.

### Gateway

A broader term for a system that acts as an entry/exit point or intermediary between networks or protocols.

### Example

```text id="s0j0z7"
Local Network
     |
Default Gateway
     |
   Router
     |
 Internet
```

A default gateway in a typical IP LAN is often a router.

---

# 19. Access Point vs Router

| Access Point                         | Router                             |
| ------------------------------------ | ---------------------------------- |
| Provides wireless LAN connectivity   | Routes traffic between IP networks |
| Bridges wireless clients to a LAN    | Connects different networks        |
| Mainly Layer 2 + Layer 1 functions   | Mainly Layer 3                     |
| Does not necessarily perform routing | Performs routing                   |

A home wireless router often combines **AP + switch + router + firewall + DHCP/NAT** functions.

---

# 20. What Happens When You Open a Website?

Suppose you open:

```text id="m5fg0q"
https://example.com
```

A simplified path may look like:

```text id="3h7c3g"
Laptop
   |
Wi-Fi Access Point
   |
Switch
   |
Router
   |
ISP
   |
Internet
   |
Web Server
```

### Step-by-step

1. Your device determines the destination using DNS.
2. It prepares transport and IP communication.
3. The local link uses a MAC address for the next-hop frame.
4. The switch/AP forwards local traffic.
5. The router forwards IP packets toward the destination.
6. Multiple routers may forward the packets across the Internet.
7. The destination server receives the traffic.
8. The response follows an appropriate return path.

---

# 21. Important Exam Question

## Explain different network devices.

### Answer

Network devices are hardware components used to connect systems, forward data and provide network services.

Important network devices include:

**1. Repeater:** Regenerates signals and operates mainly at the Physical Layer.

**2. Hub:** A multiport repeater that sends incoming signals to multiple ports.

**3. Bridge:** Connects LAN segments and forwards frames using MAC addresses.

**4. Switch:** Connects devices in a LAN and forwards Ethernet frames using MAC addresses.

**5. Router:** Connects different IP networks and forwards packets using routing information.

**6. Gateway:** Acts as an intermediary between networks or systems and may perform protocol translation or other boundary functions.

**7. Modem:** Provides network access by converting/signaling data according to the access technology.

**8. Access Point:** Provides wireless network connectivity and bridges wireless clients to a LAN.

**9. Firewall:** Controls traffic according to security policies.

**10. NIC:** Provides the network interface required for a device to communicate over a network.

---

# 22. 10-Mark Answer

## Question:

**Explain Hub, Switch, Router, Bridge, Repeater and Gateway with their functions.**

### Answer:

Network devices are used to connect computers and networks and to control or forward network traffic.

### Repeater

A repeater regenerates signals to extend the physical transmission distance. It operates mainly at Layer 1.

### Hub

A hub is a multiport repeater. It repeats incoming signals to multiple ports and does not make forwarding decisions based on MAC addresses.

### Bridge

A bridge is a Layer 2 device that connects network segments and forwards frames based on MAC addresses.

### Switch

A switch is a multiport Layer 2 forwarding device. It learns MAC addresses and forwards Ethernet frames toward the appropriate port.

### Router

A router is a Layer 3 device that forwards IP packets between different networks using routing information.

### Gateway

A gateway is a broader term for an intermediary between networks or systems. A default gateway in an IP network is typically the router used to reach destinations outside the local subnet.

### Comparison

```text id="zidw8f"
Repeater → Signal
Hub      → Repeat
Bridge   → MAC
Switch   → MAC
Router   → IP
Gateway  → Network/System Boundary
```

---

# 23. Viva Questions

### Q1. Which layer does a repeater operate at?

**Answer:** Mainly Layer 1 — Physical Layer.

### Q2. Which layer does a switch primarily operate at?

**Answer:** Layer 2 — Data Link Layer.

### Q3. Which layer does a router primarily operate at?

**Answer:** Layer 3 — Network Layer.

### Q4. Which address does a switch use for Ethernet forwarding?

**Answer:** MAC address.

### Q5. Which information does a router use for IP forwarding?

**Answer:** Destination IP address and routing information.

### Q6. What is a hub?

**Answer:** A multiport repeater that repeats incoming signals to multiple ports.

### Q7. What is a bridge?

**Answer:** A Layer 2 device that connects network segments and forwards frames using MAC addresses.

### Q8. What is a gateway?

**Answer:** An intermediary between networks or systems; in IP networks, a default gateway is commonly the router used to reach external networks.

### Q9. What is a NIC?

**Answer:** Network Interface Card.

### Q10. What is an Access Point?

**Answer:** A device that provides wireless connectivity to network clients.

### Q11. What is a firewall?

**Answer:** A security system that controls network traffic according to defined rules/policies.

### Q12. What is a modem?

**Answer:** Modulator-Demodulator; it provides communication over a particular network access technology.

---

# ⭐ Quick Revision

```text id="q1u9at"
Repeater → Regenerates signal
Hub      → Repeats to ports
Bridge   → Layer 2 frame forwarding
Switch   → MAC-based frame forwarding
Router   → IP-based packet forwarding
Gateway  → Network/system intermediary
Modem    → Network access/modulation-demodulation
AP       → Wireless connectivity
Firewall → Traffic security
NIC      → Network interface
```

## Most Important Differences

```text id="1k6x3q"
Hub vs Switch
→ Hub repeats
→ Switch forwards using MAC

Switch vs Router
→ Switch → MAC / LAN
→ Router → IP / Different Networks

Router vs Gateway
→ Router → IP forwarding
→ Gateway → Broader intermediary/boundary concept

AP vs Router
→ AP → Wireless connectivity
→ Router → Inter-network routing
```
