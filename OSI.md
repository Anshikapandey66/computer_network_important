# OSI Model — Computer Networks

## 1. What is OSI Model?

**OSI** stands for **Open Systems Interconnection**.

The OSI Model is a **7-layer reference model** developed by the **International Organization for Standardization (ISO)** to explain how data communication takes place between different devices over a network.

### 7 Layers of OSI Model

1. Application Layer
2. Presentation Layer
3. Session Layer
4. Transport Layer
5. Network Layer
6. Data Link Layer
7. Physical Layer

### Mnemonic

**Please Do Not Throw Sausage Pizza Away**

* P → Physical
* D → Data Link
* N → Network
* T → Transport
* S → Session
* P → Presentation
* A → Application

---

# 2. Physical Layer

The **Physical Layer** is the lowest layer of the OSI Model.

Its main function is to transmit **raw bits (0s and 1s)** over a physical communication medium.

### Functions

* Transmission of bits
* Electrical, optical or radio signaling
* Defines physical interfaces and connectors
* Defines aspects of data transmission rate
* Handles physical transmission media

### Examples

* Copper cables
* Fiber-optic cables
* Radio signals
* Connectors

### Data Unit

**Bits**

```text
101101001011
```

---

# 3. Data Link Layer

The **Data Link Layer** provides communication between directly connected nodes over a link.

### Functions

* Framing
* MAC addressing
* Error detection
* Media access control
* Link-level communication

### Data Unit

**Frame**

```text
+----------+------------+----------+
|  Header  |    Data    | Trailer  |
+----------+------------+----------+
              Frame
```

### Examples

* Ethernet
* Wi-Fi link-layer mechanisms

### Device

A network **switch** primarily operates at the Data Link Layer, although multilayer switches can also perform Layer 3 functions.

---

# 4. Network Layer

The **Network Layer** is responsible for logical addressing and routing packets between different networks.

### Functions

* Logical addressing
* Routing
* Packet forwarding
* Inter-network communication

### Example Protocols

* IPv4
* IPv6

### Device

**Router**

### Data Unit

**Packet**

```text
Network A
    |
    v
 Router
    |
    v
Network B
```

The router determines where packets should be forwarded based on routing information.

---

# 5. Transport Layer

The **Transport Layer** provides communication between applications/processes running on different hosts.

### Functions

* Segmentation and reassembly
* Reliability, when provided by the protocol
* Flow control
* Multiplexing
* Congestion control in protocols such as TCP

### Important Protocols

* TCP
* UDP

### TCP

TCP provides a reliable and ordered byte-stream service.

### UDP

UDP provides a connectionless datagram service with low overhead and without TCP-style delivery guarantees.

### Data Units

* TCP → Segment
* UDP → Datagram

---

# 6. Session Layer

The **Session Layer** is responsible for managing logical communication sessions between applications.

### Functions

* Establishing sessions
* Managing sessions
* Terminating sessions
* Synchronization/checkpointing concepts

The Session Layer is mainly a conceptual part of the OSI model. In modern Internet systems, its functions are often implemented by application-layer protocols and libraries.

---

# 7. Presentation Layer

The **Presentation Layer** deals with how data is represented between communicating systems.

### Functions

* Data format conversion
* Encoding and decoding
* Compression
* Encryption-related representation

### Example

```text
Application Data
       |
       v
Data Transformation
       |
       v
Network Representation
```

In modern Internet applications, many Presentation Layer functions are handled within application protocols and libraries.

---

# 8. Application Layer

The **Application Layer** is the top layer of the OSI Model.

It provides network-related services that applications use.

### Examples

* HTTP
* DNS
* SMTP
* FTP

### Example

When a user opens a website:

```text
Web Browser
     |
    HTTP
     |
Transport Layer
     |
     IP
     |
Ethernet / Wi-Fi
     |
Physical Medium
```

---

# 9. OSI Model Diagram

```text
+---------------------------+
| 7. Application            |
+---------------------------+
| 6. Presentation           |
+---------------------------+
| 5. Session                |
+---------------------------+
| 4. Transport              |
+---------------------------+
| 3. Network                |
+---------------------------+
| 2. Data Link              |
+---------------------------+
| 1. Physical               |
+---------------------------+
```

---

# 10. Data Flow in OSI Model

When data is sent from one computer to another, it moves down through the layers on the sender side.

```text
Application
     |
     v
Presentation
     |
     v
Session
     |
     v
Transport
     |
     v
Network
     |
     v
Data Link
     |
     v
Physical
     |
     v
Network Medium
```

At the receiving side, the data moves upward through the layers.

```text
Physical
    |
    v
Data Link
    |
    v
Network
    |
    v
Transport
    |
    v
Session
    |
    v
Presentation
    |
    v
Application
```

---

# 11. Encapsulation

**Encapsulation** is the process in which each lower layer adds its own control information as data moves down the protocol stack.

```text
Application Data
       |
       v
Transport Header + Data
       |
       v
Network Header + Segment
       |
       v
Data Link Header + Packet + Trailer
       |
       v
Bits
```

### PDU Sequence

```text
Application   → Data
Transport     → Segment / Datagram
Network       → Packet
Data Link     → Frame
Physical      → Bits
```

---

# 12. Decapsulation

**Decapsulation** occurs at the receiving side.

The received information is processed layer by layer as it moves upward toward the application.

```text
Bits
  |
  v
Frame
  |
  v
Packet
  |
  v
Segment / Datagram
  |
  v
Application Data
```

---

# 13. OSI Model Layer Summary

| Layer | Name         | Main Function                     | Data Unit        | Examples              |
| ----- | ------------ | --------------------------------- | ---------------- | --------------------- |
| 7     | Application  | Network services for applications | Data             | HTTP, DNS             |
| 6     | Presentation | Data representation               | Data             | Encoding, compression |
| 5     | Session      | Session management                | Data             | Session functions     |
| 4     | Transport    | End-to-end transport              | Segment/Datagram | TCP, UDP              |
| 3     | Network      | Routing and logical addressing    | Packet           | IP                    |
| 2     | Data Link    | Framing and local delivery        | Frame            | Ethernet, Wi-Fi       |
| 1     | Physical     | Bit transmission                  | Bits             | Cable, radio          |

---

# 14. OSI Model Advantages

### 1. Easy Troubleshooting

Network problems can be isolated to specific layers.

### 2. Standardization

It provides a common framework for understanding networking functions.

### 3. Modular Design

Each layer has a specific responsibility.

### 4. Interoperability

Layered standards can help different systems and technologies work together.

### 5. Easier Learning

Complex network communication can be understood layer by layer.

---

# 15. OSI Model Disadvantages

* It is primarily a reference model rather than a direct implementation blueprint.
* Some real-world protocols do not map cleanly to a single OSI layer.
* Session and Presentation functions are often integrated into application-layer protocols in modern Internet systems.
* The seven-layer model can sometimes be more detailed than necessary for practical troubleshooting.

---

# 16. OSI Model vs TCP/IP Model

| OSI Model                | TCP/IP Model                        |
| ------------------------ | ----------------------------------- |
| 7 layers                 | Commonly represented as 4 layers    |
| Reference model          | Internet protocol architecture      |
| Session is separate      | Usually part of Application layer   |
| Presentation is separate | Usually part of Application layer   |
| Developed by ISO         | Developed around Internet protocols |

### OSI

```text
Application
Presentation
Session
Transport
Network
Data Link
Physical
```

### TCP/IP

```text
Application
Transport
Internet
Link
```

---

# 17. Important Devices and Layers

| Device            | Commonly Associated Layer          |
| ----------------- | ---------------------------------- |
| Repeater          | Physical                           |
| Hub               | Physical                           |
| Switch            | Data Link                          |
| Router            | Network                            |
| Multilayer Switch | Data Link + Network                |
| Gateway           | Depends on implementation/function |

> Note: Modern networking devices can perform functions at multiple layers, so these are simplified associations.

---

# 18. Important Protocols and Layers

| Protocol / Technology | Common OSI Association |
| --------------------- | ---------------------- |
| HTTP                  | Application            |
| DNS                   | Application            |
| SMTP                  | Application            |
| FTP                   | Application            |
| TCP                   | Transport              |
| UDP                   | Transport              |
| IP                    | Network                |
| ICMP                  | Network                |
| Ethernet              | Data Link + Physical   |
| Wi-Fi                 | Data Link + Physical   |

---

# 19. Exam Answer — OSI Model

### Question:

**Explain the OSI Model in detail.**

### Answer:

The **OSI (Open Systems Interconnection) Model** is a seven-layer reference model developed by ISO to describe the functions involved in network communication.

The seven layers are:

1. **Physical Layer** — transmits raw bits over the physical medium.
2. **Data Link Layer** — provides framing, MAC addressing and link-level communication.
3. **Network Layer** — provides logical addressing and routing using IP.
4. **Transport Layer** — provides process-to-process communication using protocols such as TCP and UDP.
5. **Session Layer** — manages logical communication sessions.
6. **Presentation Layer** — deals with data representation, transformation and related functions.
7. **Application Layer** — provides network services to applications using protocols such as HTTP and DNS.

The OSI Model helps in understanding, designing and troubleshooting network communication by dividing networking functions into separate layers.

---

# 20. Viva Questions

### Q1. What is the full form of OSI?

**Answer:** Open Systems Interconnection.

### Q2. How many layers are present in the OSI Model?

**Answer:** Seven layers.

### Q3. Which layer is responsible for routing?

**Answer:** Network Layer.

### Q4. Which layer uses MAC addresses?

**Answer:** Data Link Layer.

### Q5. Which layer uses IP addresses?

**Answer:** Network Layer.

### Q6. TCP belongs to which layer?

**Answer:** Transport Layer.

### Q7. UDP belongs to which layer?

**Answer:** Transport Layer.

### Q8. What is the data unit of the Data Link Layer?

**Answer:** Frame.

### Q9. What is the data unit of the Network Layer?

**Answer:** Packet.

### Q10. What is the data unit of the Physical Layer?

**Answer:** Bits.

### Q11. Which device primarily operates at Layer 2?

**Answer:** Switch.

### Q12. Which device primarily operates at Layer 3?

**Answer:** Router.

### Q13. What is encapsulation?

**Answer:** The process of adding layer-specific control information as data moves down the protocol stack.

### Q14. What is decapsulation?

**Answer:** The process of processing/removing layer-specific information as data moves up the protocol stack at the receiver.

### Q15. What is the mnemonic for OSI layers?

**Answer:** Please Do Not Throw Sausage Pizza Away.

---

# ⭐ Quick Revision

```text
Layer 7 → Application → HTTP, DNS
Layer 6 → Presentation → Data Representation
Layer 5 → Session → Session Management
Layer 4 → Transport → TCP, UDP
Layer 3 → Network → IP, Routing
Layer 2 → Data Link → MAC, Frames
Layer 1 → Physical → Bits, Signals
```

## Remember

```text
Application → Data
Transport   → Segment
Network     → Packet
Data Link   → Frame
Physical    → Bits
```
