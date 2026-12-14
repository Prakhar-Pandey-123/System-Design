## **Layer 7: Application Layer — Creates the request**

You open WhatsApp and type:

"Hey Rahul, how are you?"

You press Send.

Your application needs to communicate with WhatsApp's server.

It prepares the request containing information such as:

- Who is sending the message?
- Who is receiving it?
- What is the message?

For a simplified HTTP example:

```
POST /messages

{
  "receiver": "Rahul",
  "message": "Hey Rahul, how are you?"
}
```

In simple words: This layer prepares the message and tells the server what action you want to perform.

Note: Actual WhatsApp uses its own messaging protocols and end-to-end encryption, not simply this HTTP example.

## **Layer 6: Presentation Layer — Makes data understandable**

Problem: Computers need data in a standard format to understand and process it.

This layer deals with:

- Encoding: representing text as bytes, such as UTF-8.
- Serialization: converting data into a format such as JSON.
- Compression: reducing data size.
- Encryption: protecting data.

For example, your text is represented as bytes so computers can process and transmit it.

In simple words: This layer deals with how your message is represented and potentially protected.

## **Layer 5: Session Layer — Manages communication**

Imagine you are continuously chatting with Rahul.

Your application needs to manage the ongoing communication.

This layer is responsible for session-related tasks, such as:

- Establishing a session.
- Maintaining communication context.
- Managing and terminating sessions.

In simple words: It deals with managing an ongoing communication session between applications.

In real applications, these responsibilities are generally handled by multiple protocols and application logic rather than a separate Session Layer.

## **Layer 4: Transport Layer — Makes delivery reliable**

Now your message is ready to be transmitted.

But what if data gets lost during transmission?

What if different pieces of data arrive out of order?

TCP helps solve these problems.

It:

- Breaks data into smaller segments.
- Keeps track of their order.
- Detects missing data.
- Retransmits lost segments.
- Uses port numbers to identify the destination application.

For example, TCP helps ensure that the HTTP request reaches the server reliably.

Important: TCP does not encrypt your message. TLS handles encryption in HTTPS connections.

In simple words: This layer helps deliver data reliably and in the correct order.

## **Layer 3: Network Layer — Finds the way to the server**

Now your data needs to travel from your laptop to WhatsApp's server, which could be in another country.

How will it reach there?

This layer uses IP addresses.

For example:

```
Your laptop IP:  192.168.1.5
Server IP:       203.0.113.10
```

Your IP packet contains the source and destination IP addresses.

Now comes the interesting part.

Routers examine the destination IP and check their routing tables to decide where to forward the packet next.

```
Laptop
   |
   v
Home Router
   |
   v
ISP Router
   |
   v
Another Router
   |
   v
WhatsApp Server
```

Each router makes its own forwarding decision.

In simple words: This layer helps packets travel across different networks towards the destination.

## **Layer 2: Data Link Layer — Delivers data to the next device**

Your laptop is connected to your home Wi-Fi router.

But how does your laptop send data to that router?

This layer uses MAC addresses.

For example:

```
Source MAC:      Laptop's MAC
Destination MAC: Router's MAC
```

Your laptop creates a frame and sends it to the router over Wi-Fi.

When the packet reaches another router, a new frame is created for the next network link.

In simple words: This layer handles delivery between devices on the same local network/link.

## **Layer 1: Physical Layer — Actually sends the bits**

Finally, how does the data physically travel?

Computers work with 0s and 1s.

The Physical Layer transmits these bits using physical signals.

For example:

- Wi-Fi → Radio waves.
- Ethernet → Electrical signals.
- Fiber optic → Light signals.

Your laptop sends signals through Wi-Fi to your router.

The data then travels through various network links until it reaches the destination network.

In simple words: This layer physically transmits the bits.

## **2. OSI Model Layers**

OSI divides networking into 7 layers, each having a different responsibility.

| Layer           | Responsibility                      | Example                     |
| --------------- | ----------------------------------- | --------------------------- |
| 7. Application  | Creates application requests        | HTTP                        |
| 6. Presentation | Data format, encoding, encryption   | UTF-8, TLS-related security |
| 5. Session      | Manages communication sessions      | Session management          |
| 4. Transport    | Reliable or connectionless delivery | TCP, UDP                    |
| 3. Network      | IP addressing and routing           | IPv4, IPv6                  |
| 2. Data Link    | Local network delivery              | MAC, Wi-Fi                  |
| 1. Physical     | Transmits actual bits               | Radio waves, cables         |

Remember:

- Layer 7: What do I want to send?
- Layer 4: How should data be delivered?
- Layer 3: Where should data go?
- Layer 2: How do I reach the next device?
- Layer 1: How do bits physically travel?

## **3. Network Layer Protocols (IPv4 and IPv6)**

IP addresses identify network interfaces and help route packets.

IPv4:

- Uses 32-bit addresses.
- Example: `192.168.1.5`
- Limited address space.

IPv6:

- Uses 128-bit addresses.
- Example: `2001:db8::1`
- Provides a huge address space.

### **What is NAT?**

Suppose your home has three devices:

- Laptop: 192.168.1.5
- Mobile: 192.168.1.6
- TV: 192.168.1.7

All access the internet through one router.

NAT translates private IP addresses and ports into public IP address and port information so multiple devices can share a public IPv4 address.

### **Who decides the path?**

Routers!

- Routers maintain routing tables.
- They check the destination IP.
- They decide the next hop.
- Routing protocols like BGP help networks exchange routing information.

## **4. Transport Layer Protocols (TCP and UDP)**

IP helps packets travel towards the destination, but how should data be delivered?

TCP and UDP solve this problem differently.

## **5. TCP Fundamentals**

TCP provides reliable and ordered delivery of data.

Its responsibilities:

- Connection establishment.
- Data segmentation.
- Sequencing.
- Acknowledgements.
- Retransmission of lost data.
- Flow control.
- Congestion control.

Example: When downloading a document, you generally want all its data to arrive correctly and in order.

Important: TCP does not provide encryption. TLS does that.

## **6. TCP Three-Way Handshake**

Before exchanging application data, TCP establishes a connection.

**Client**\
**Server**

SYN

I want to connect.

SYN-ACK

I am ready too.

ACK

Great, connected!

Connection established

- SYN: Client requests a connection.
- SYN-ACK: Server acknowledges and responds.
- ACK: Client acknowledges the response.

This happens at Layer 4.

## **7. TCP Packet Sequencing and Acknowledgement**

Problem: Data can arrive out of order or get lost.

Solution:

- Sequence numbers: Track the position of bytes in the data stream.
- ACK: Receiver acknowledges received bytes.
- Retransmission: TCP resends missing data.

Example: If the receiver expects byte 501, it acknowledges that it has received bytes up to 500.

## **8. UDP Fundamentals**

UDP is a connectionless transport protocol.

Unlike TCP:

- No three-way handshake.
- No guaranteed delivery.
- No guaranteed ordering.
- No automatic retransmission.
- Lower protocol overhead.

Example: During a video call, receiving the latest video frame is often more important than waiting for an old lost frame.

## **9. TCP vs UDP**

| Feature        | TCP                 | UDP            |
| -------------- | ------------------- | -------------- |
| Connection     | Connection-oriented | Connectionless |
| Reliability    | Yes                 | Not guaranteed |
| Ordering       | Yes                 | No guarantee   |
| Handshake      | Yes                 | No             |
| Retransmission | Yes                 | Not built in   |
| Overhead       | Higher              | Lower          |

## **10. UDP Use Cases**

- Video calls: Low latency is important.
- Online gaming: Latest player position matters more than old updates.
- Live audio/video: Avoid waiting for outdated data.

Note: Not all video streaming uses UDP. Traditional HTTP streaming often uses TCP, while HTTP/3 uses QUIC over UDP.

## **11. Client-Server Architecture**

Problem: Managing millions of users and their data separately on individual devices would be difficult.

Solution: Centralized servers.

- Client: Application used by the user.
- Server: Provides services and processes requests.

Example: Instagram.

1. You open Instagram.
2. Your phone requests your feed.
3. Server fetches the data.
4. Server sends the feed back.
5. Your phone displays it.

Advantages:

- Centralized data management.
- Easier authentication.
- Easier management and scaling.

Disadvantage: Server failures can affect many users if redundancy isn't implemented.

## **12. Unidirectional Communication (HTTP, HTTPS, FTP, SMTP)**

HTTP generally follows a request-response model.

```
Client → Request → Server
Client ← Response ← Server
```

Protocols:

- HTTP: Browser-server communication.
- HTTPS: HTTP protected by TLS.
- FTP: File transfer.
- SMTP: Sending and relaying emails.

Important: These protocols involve exchanges in both directions. The term unidirectional here refers to the client-initiated request-response model, not literally one-way data transfer.

## **13. WebSockets (Bidirectional Communication)**

Problem: In HTTP, the client generally needs to make requests to check for new data.

For example, a chat application repeatedly asks:

"Any new messages?"

This is called polling.

Solution: WebSockets.

WebSocket establishes a persistent connection over which both client and server can send messages independently.

**Client**\
**Server**

Message

New message

Both sides can initiate communication.

Uses:

- Chat applications.
- Live notifications.
- Multiplayer games.
- Real-time dashboards.

WebSockets typically use TCP underneath.

## **14. HTTP vs HTTPS (SSL/TLS)**

HTTP:

- Communication without TLS encryption.
- Typically uses port 80.

HTTPS:

- HTTP protected by TLS.
- Typically uses port 443.

TLS provides:

1. Encryption: Protects data from being read.
2. Authentication: Helps verify server identity.
3. Integrity: Detects unauthorized modification.

SSL is an older security protocol. Modern HTTPS uses TLS.

Remember: TCP provides reliable delivery; TLS provides encryption.

## **15. TCP-Based Application Layer Protocols**

Application protocols use transport protocols to exchange data.

| Protocol | Transport                          | Purpose                  |
| -------- | ---------------------------------- | ------------------------ |
| HTTP/1.1 | TCP                                | Web communication        |
| HTTP/2   | TCP                                | Web communication        |
| HTTPS    | TCP with TLS (HTTP/1.1 and HTTP/2) | Secure web communication |
| FTP      | TCP                                | File transfer            |
| SMTP     | TCP                                | Sending emails           |
| IMAP     | TCP                                | Retrieving emails        |
| SSH      | TCP                                | Secure remote access     |

Important: HTTP/3 uses QUIC over UDP, not TCP.

## **16. Peer-to-Peer (P2P) Architecture**

Problem: In client-server architecture, one central server handles all requests and can become a bottleneck.

Solution: P2P.

Devices communicate and share resources directly.

Each device can act as both:

- Client: Requests data.
- Server: Provides data.

Example: BitTorrent.

1. A large file is divided into pieces.
2. Different users have different pieces.
3. Your computer downloads pieces from multiple users.
4. Your computer also shares downloaded pieces.
5. Eventually, you collect the complete file.

### **Client-Server vs P2P**

| Client-Server                 | P2P                       |
| ----------------------------- | ------------------------- |
| Central server                | Distributed peers         |
| Server provides resources     | Peers share resources     |
| Server can become bottleneck  | Workload distributed      |
| Easier centralized management | More complex coordination |
| Instagram                     | BitTorrent                |

P2P can still use central servers for coordination and peer discovery.

## **17. WhatsApp Messaging Architecture**

Let's combine the concepts.

You send "Hey Rahul" to Rahul.

1. Application: WhatsApp prepares the message.
2. Encryption: WhatsApp uses end-to-end encryption for personal messages.
3. Transport: Data is transmitted using the underlying transport mechanisms.
4. Network: IP addresses and routers move data towards WhatsApp's servers.
5. Data Link: Frames carry data across local network links.
6. Physical: Bits travel through Wi-Fi, cables and other network links.
7. Server: WhatsApp handles message delivery.
8. Rahul's device: Receives and decrypts the message.

Important distinction:

- HTTPS encryption protects communication between your device and server.
- End-to-end encryption protects message content between communicating devices.

WhatsApp's exact internal networking implementation is proprietary.

## **18. Reliable Paths and Secured Connections**

These are two different concepts.

### **Reliable paths**

- Routing tables help routers decide where to forward packets.
- Routing protocols such as BGP help networks learn routes.
- If a route fails, routing systems may find another route.
- TCP provides reliable delivery through acknowledgements and retransmission.

Remember: IP itself does not guarantee delivery or a fixed path.

### **Secured connections**

TLS protects communication through:

- Encryption.
- Authentication.
- Integrity.

Example: HTTPS protects communication between your browser and a website.

# **Quick Revision**

| Concept         | One-line meaning                                  |
| --------------- | ------------------------------------------------- |
| Protocol        | Rules for communication                           |
| IPv4            | 32-bit addressing                                 |
| IPv6            | 128-bit addressing                                |
| NAT             | Translates private/public IP and port information |
| Router          | Forwards packets to next hop                      |
| TCP             | Reliable, ordered delivery                        |
| UDP             | Connectionless transport                          |
| 3-way handshake | Establishes TCP connection                        |
| Sequence number | Tracks byte positions                             |
| ACK             | Acknowledges received bytes                       |
| HTTP            | Request-response protocol                         |
| HTTPS           | HTTP secured using TLS                            |
| TLS             | Encryption and authentication                     |
| WebSocket       | Bidirectional communication                       |
| Client-Server   | Centralized architecture                          |
| P2P             | Peers share resources                             |

My recommendation: Understand TCP vs UDP, HTTP vs WebSocket, and Client-Server vs P2P particularly well. These concepts will be useful when you study real-time systems, chat applications, video streaming and system design.