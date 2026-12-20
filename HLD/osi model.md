# **OSI Model, TCP/IP and Network Communication**

## **1. OSI Model**

The OSI (Open Systems Interconnection) model divides network communication into 7 layers. Each layer has a specific responsibility.

Let's understand it using a WhatsApp message: You send "Hey Rahul, how are you?"

### **Layer 7: Application Layer**

Prepares the request that needs to be sent to the server.

For example, WhatsApp needs to know:

- Who is sending the message?
- Who is receiving it?
- What is the message?

HTTP is an example of an application layer protocol. WhatsApp uses its own messaging protocols.

### **Layer 6: Presentation Layer**

Makes data understandable to computers.

It handles:

- Encoding: Converting text into bytes using formats like UTF-8.
- Serialization: Converting data into formats like JSON.
- Compression: Reducing data size.
- Encryption: Protecting data from unauthorized reading.

### **Layer 5: Session Layer**

Manages communication sessions between applications.

It establishes, maintains and terminates sessions. For example, when two applications continuously exchange messages.

In real applications, these responsibilities are handled by different protocols and application logic.

### **Layer 4: Transport Layer**

Responsible for delivering data between applications.

It uses protocols like TCP and UDP. TCP provides reliable(do not loose any packet of data) and ordered delivery, while UDP provides delivery without these guarantees.

It also uses port numbers to identify the destination application.

### **Layer 3: Network Layer**

Responsible for moving packets between different networks using IP addresses.
has IPv4 and IPv6 protocols
For example:

Laptop → Home Router → ISP Router → Other Routers → Server

Each router checks the destination IP address and decides where to forward the packet next.

### **Layer 2: Data Link Layer**

Responsible for transferring data between devices on the same network link using MAC addresses.

For example, your laptop sends data to your Wi-Fi router using its MAC address.

Data is transferred in the form of frames. A new frame is created when data moves to the next network link.

### **Layer 1: Physical Layer**

Actually transmits bits (0s and 1s) through physical signals.

Examples:

- Wi-Fi: Radio waves.
- Ethernet: Electrical signals.
- Fiber optic: Light signals.

### **Quick revision**

| Layer           | Responsibility            |
| --------------- | ------------------------- |
| 7. Application  | Creates requests          |
| 6. Presentation | Formats and protects data |
| 5. Session      | Manages sessions          |
| 4. Transport    | Handles data delivery     |
| 3. Network      | IP addressing and routing |
| 2. Data Link    | Local delivery using MAC  |
| 1. Physical     | Transmits actual bits     |

## **2. IPv4 and IPv6**

IP addresses help identify network interfaces and route packets.

IPv4:

- Uses 32-bit addresses.
- Example: `192.168.1.5`
- Has limited address space.

IPv6:

- Uses 128-bit addresses.
- Example: `2001:db8::1`
- Provides a much larger address space.

### **What is NAT?**

Suppose three devices are connected to your home router:

- Laptop: `192.168.1.5`
- Mobile: `192.168.1.6`
- TV: `192.168.1.7`

All three devices can access the internet through a shared public IPv4 address.

NAT (Network Address Translation) translates private IP addresses and ports into public IP address and port information.

### **Who decides the path?**

Routers use routing tables to decide the next destination (next hop) for a packet.

Routing protocols like BGP help networks exchange routing information.

## **3. TCP and UDP**

The network layer helps data reach its destination, but how should the data be delivered?

TCP and UDP solve this problem differently.

### **TCP (Transmission Control Protocol)**

TCP provides reliable and ordered data delivery.

Its responsibilities include:

- Establishing a connection.
- Breaking data into smaller segments.
- Maintaining the correct order.
- Acknowledging received data.
- Retransmitting lost data.
- Flow control: Preventing the sender from overwhelming the receiver.
- Congestion control: Reducing traffic when the network becomes congested.

Example: When downloading a PDF, you need every part of the file correctly.

TCP does not provide encryption. TLS handles encryption.

## **4. TCP Three-Way Handshake**

Before exchanging application data, TCP establishes a connection.

Connection established

- SYN: Client wants to establish a connection.
- SYN-ACK: Server accepts and responds.
- ACK: Client acknowledges the response.

This happens at Layer 4.

## **5. TCP Sequencing and Acknowledgement**

Problem: Data may get lost or arrive in the wrong order.

TCP solves this using:

- Sequence numbers: Track the position of bytes in the data stream.
- Acknowledgements (ACK): Confirm received data.
- Retransmission: Resends missing data.

For example, if the receiver sends ACK 501, it means bytes up to 500 have been received and byte 501 is expected next.

## **6. UDP (User Datagram Protocol)**

UDP is a connectionless transport protocol.

Unlike TCP:

- No three-way handshake.
- No guaranteed delivery.
- No guaranteed ordering.
- No automatic retransmission.
- Lower protocol overhead.

For example, during a video call, receiving the latest video frame is often more important than waiting for an old lost frame.

### **TCP vs UDP**

| Feature           | TCP      | UDP            |
| ----------------- | -------- | -------------- |
| Connection        | Required | Not required   |
| Reliable delivery | Yes      | Not guaranteed |
| Ordering          | Yes      | Not guaranteed |
| Handshake         | Yes      | No             |
| Retransmission    | Yes      | Not built in   |
| Overhead          | Higher   | Lower          |

### **UDP use cases**

- Video calls: Low latency matters.
- Online gaming: Latest player positions matter.
- Live audio and video: Avoid waiting for outdated data.

Traditional HTTP streaming often uses TCP, while HTTP/3 uses QUIC over UDP.

## **7. Client-Server Architecture**

Problem: Managing millions of users and their data independently on their devices would be difficult.

Solution: Centralized servers.

- Client: Application used by the user.
- Server: Processes requests and provides services.

Example: Instagram.

1. You open Instagram.
2. Your phone requests the feed.
3. Server fetches the data.
4. Server returns the feed.
5. Your phone displays it.

Advantages:

- Centralized data management.
- Easier authentication.
- Easier management and scaling.

Disadvantage: Server failure can affect many users without redundancy.

## **8. Request-Response Communication**

HTTP generally follows a request-response model.

Client → Request → Server
Client ← Response ← Server

Common protocols:

- HTTP: Browser-server communication.
- HTTPS: HTTP protected by TLS.
- FTP: File transfer.
- SMTP: Sending and relaying emails.

These protocols exchange data in both directions, but communication is generally initiated by the client.

## **9. WebSockets (Bidirectional Communication)**

Problem: In traditional HTTP, the client generally needs to request new data.

For example, a chat application repeatedly asks the server, "Any new messages?"

This is called polling.

Solution: WebSockets.

WebSocket creates a persistent connection between the client and server. Both can send messages independently without waiting for a new request.

Uses:

- Chat applications.
- Live notifications.
- Multiplayer games.
- Real-time dashboards.

WebSockets typically use TCP underneath.

## **10. HTTP vs HTTPS (SSL/TLS)**

HTTP:

- Communication without TLS encryption.
- Default port 80.

HTTPS:

- HTTP protected by TLS.
- Default port 443.

TLS provides three things:

- Encryption: Prevents unauthorized reading.
- Authentication: Helps verify the server's identity.
- Integrity: Detects unauthorized changes to data.

SSL is older, and modern HTTPS uses TLS.

TCP provides reliable delivery, while TLS provides encryption and other security protections.

## **11. TCP-Based Application Protocols**

| Protocol | Purpose                  |
| -------- | ------------------------ |
| HTTP/1.1 | Web communication        |
| HTTP/2   | Web communication        |
| HTTPS    | Secure web communication |
| FTP      | File transfer            |
| SMTP     | Sending emails           |
| IMAP     | Retrieving emails        |
| SSH      | Secure remote access     |

These generally use TCP. However, HTTP/3 uses QUIC over UDP.

## **12. Peer-to-Peer (P2P) Architecture**

Problem: A central server can become a bottleneck when handling too many requests.

Solution: P2P architecture.

Devices directly share resources with each other. Each device can act as both a client and a server.

Example: BitTorrent.

Peers directly exchange file pieces.

1. A large file is divided into smaller pieces.
2. Different users have different pieces.
3. Your computer downloads pieces from multiple users.
4. Your computer also shares downloaded pieces.
5. Eventually, you receive the complete file.

### **Client-Server vs P2P**

| Client-Server                  | P2P                     |
| ------------------------------ | ----------------------- |
| Central server                 | Distributed peers       |
| Server provides resources      | Peers share resources   |
| Server can become a bottleneck | Workload is distributed |
| Easier management              | Complex coordination    |
| Instagram                      | BitTorrent              |

P2P can still use central servers for coordination and discovering peers.

## **13. WhatsApp Messaging Architecture**

Let's combine everything using the message "Hey Rahul."

1. Application: WhatsApp prepares the message.
2. Encryption: Personal messages use end-to-end encryption.
3. Transport: Data is transmitted using underlying transport mechanisms.
4. Network: IP addresses and routers move packets towards WhatsApp's servers.
5. Data Link: Frames transfer data across local network links.
6. Physical: Bits travel through Wi-Fi, cables and other signals.
7. Server: WhatsApp handles message delivery.
8. Receiver: Rahul's device receives and decrypts the message.

HTTPS protects communication between your device and the server.

End-to-end encryption protects message content between the communicating devices.

WhatsApp's exact internal networking implementation is proprietary.

## **14. Reliable Paths vs Secured Connections**

These are two different concepts.

### **Reliable paths**

- Routing tables help routers forward packets.
- BGP helps networks learn routes.
- If a route fails, routing systems may find another route.
- TCP provides reliable delivery using acknowledgements and retransmission.

IP itself does not guarantee delivery or a fixed path.

### **Secured connections**

TLS protects communication through:

- Encryption.
- Authentication.
- Integrity.

For example, HTTPS protects communication between your browser and a website.
