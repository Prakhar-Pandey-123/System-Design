# **Load Balancing – Complete Explanation**

## **1. What is Load Balancing?**

Imagine you build an application like YouTube. Initially, you have only 100 users, so one server can easily handle all their requests.

But as your application grows, you start getting 1 lakh or 10 lakh users. Now, sending every request to a single server creates problems:

- Server becomes overloaded.
- Response time increases.
- Application becomes slow.
- Server might crash due to excessive traffic.

To solve this problem, we use Load Balancing.

Load balancing is the process of distributing incoming client requests across multiple servers so that no single server gets overloaded.

The device or software responsible for distributing requests is called a Load Balancer.

Example: Suppose you have 3 servers and 300 incoming requests. Instead of sending everything to one server, the load balancer distributes them:

- Server 1 → 100 requests
- Server 2 → 100 requests
- Server 3 → 100 requests

Benefits:

1. Prevents individual servers from getting overloaded.
2. Improves application performance and response time.
3. Increases availability because if one server fails, requests can go to other healthy servers.
4. Makes horizontal scaling easier because you can add more servers when traffic increases.

## **2. Types of Load Balancers (L4 and L7)**

Load balancers can operate at different network layers. Two important types are L4 and L7.

### **L4 Load Balancer (Transport Layer)**

An L4 load balancer works at Layer 4 (Transport Layer). It distributes traffic using network-level information such as:

- Source and destination IP addresses.
- Source and destination ports.
- TCP/UDP protocol.

It does not understand the actual HTTP request, such as its URL or API endpoint.

For example, suppose a user sends requests to `/login`, `/products`, and `/payment`. An L4 load balancer does not understand these URLs. It simply examines network information and decides which server should receive the connection.

Advantages:

- Generally faster because it performs less processing.
- Handles large amounts of network traffic efficiently.

Limitation: It cannot make routing decisions based on URLs, HTTP headers, cookies, or HTTP methods.

### **L7 Load Balancer (Application Layer)**

An L7 load balancer works at Layer 7 (Application Layer). Unlike L4, it understands HTTP/HTTPS requests and can inspect:

- URL/path.
- HTTP headers.
- Cookies.
- HTTP methods like GET, POST, PUT and DELETE.

This allows it to make smarter routing decisions.

Example: Imagine an e-commerce application with three services:

- `/users/login` → User Service.
- `/products` → Product Service.
- `/payment` → Payment Service.

The L7 load balancer understands the URL and forwards the request to the appropriate service.

Advantages:

- Supports URL-based routing.
- Can inspect HTTP headers and cookies.
- Useful in microservices architecture.

Limitation: Generally requires more processing than L4 because it needs to inspect application-level information.

### **L4 vs L7**

| L4                        | L7                         |
| ------------------------- | -------------------------- |
| Transport Layer           | Application Layer          |
| Works with TCP/UDP        | Works with HTTP/HTTPS      |
| Cannot understand URLs    | Understands URLs           |
| Lower processing overhead | Higher processing overhead |
| Network-level routing     | Application-level routing  |

Remember:

L4 asks: Where should I send this network connection?

L7 asks: What is the user requesting, and where should I send this HTTP request?

### **Load Balancer and API Gateway Architecture**

There are different ways to combine load balancers and API Gateways.

1\. L4 → API Gateway → L7 → Microservices

L4 distributes connections among multiple API Gateway instances. The API Gateway identifies the required microservice, and L7 distributes requests among that microservice's instances.

2\. L4 → API Gateway → Microservices

Here, the API Gateway handles both service-level routing and selecting the appropriate microservice instance. A separate L7 load balancer is not necessary.

3\. L7 → API Gateway → Microservices

L7 distributes HTTP traffic among API Gateway instances. The API Gateway then routes requests to the appropriate microservice and its instance.

All three architectures are valid. The choice depends on application requirements.

## **3. Load Balancing Algorithms**

We know that a load balancer distributes requests across multiple servers. But how does it decide which server should receive the next request?

For this, we use load balancing algorithms.

There are two main categories:

- Static Algorithms.
- Dynamic Algorithms.

### **3.1 Static Algorithms**

Static algorithms distribute requests using predefined rules. They do not consider the current workload or real-time condition of servers.

A. Round Robin

This is the simplest algorithm. It distributes requests sequentially across available servers.

Suppose you have three servers: A, B and C.

For six requests, distribution will be:

- Request 1 → A
- Request 2 → B
- Request 3 → C
- Request 4 → A
- Request 5 → B
- Request 6 → C

After reaching the last server, it starts again from the first.

Limitation: It does not check whether a server is busy or free. It simply follows the sequence.
Best suited when servers have approximately equal capacity and requests require similar processing.

B. Weighted Round Robin

Consider three servers with different capacities:

- Server A → 8 CPU cores.
- Server B → 4 CPU cores.
- Server C → 2 CPU cores.

Normal Round Robin distributes requests equally, which is not ideal because Server A can handle more requests than Server C.

Weighted Round Robin solves this by assigning weights according to server capacity.

Example:

- Server A → Weight 5.
- Server B → Weight 3.
- Server C → Weight 2.

For every 10 requests, A receives 5, B receives 3 and C receives 2.

Higher weight means more requests.

Remember: Weights are configured beforehand. The algorithm does not automatically check the current workload.

C. IP Hash

Imagine a user logs in and adds products to their shopping cart. If the next request goes to another server, that server might not have the user's session information if sessions are stored in local server memory.

IP Hash helps solve this problem.

It uses the client's IP address and a hashing function to determine which server should receive the request.

Example:

- User A → Server A.
- User B → Server B.
- User C → Server C.

As long as the client's IP and server configuration remain unchanged, the same client will generally reach the same server.

Limitation: It does not guarantee permanent server selection. Also, multiple users behind the same NAT or proxy may share an IP address.

### **3.2 Dynamic Algorithms**

Static algorithms have one major limitation: they don't consider the current workload of servers.

Suppose:

- Server A → 90% CPU utilization.
- Server B → 20% CPU utilization.
- Server C → 30% CPU utilization.

Round Robin will still send requests to Server A according to its sequence, even though it is overloaded.

Dynamic algorithms solve this by considering the current condition of servers.

A. Least Connection

This algorithm sends a new request to the server having the fewest active connections.

Example:

- Server A → 100 active connections.
- Server B → 20 active connections.
- Server C → 50 active connections.

A new request goes to Server B because it has the fewest active connections.

Useful when connections have different durations, such as some requests taking much longer than others.

B. Weighted Least Connection

Normal Least Connection only considers active connections. But what if servers have different capacities?

Example:

| Server | Weight | Connections |
| ------ | ------ | ----------- |
| A      | 10     | 50          |
| B      | 5      | 30          |

Server A has twice the capacity of Server B.

Weighted Least Connection considers both server capacity and active connections.

It generally compares connections divided by weight:

- A → 50/10 = 5.
- B → 30/5 = 6.

Server A receives the next request because its connection-to-weight ratio is lower.

C. Least Response Time

This algorithm sends new requests to the server with the lowest measured response time.

Example:

- Server A → 500 ms.
- Server B → 100 ms.
- Server C → 300 ms.

Server B receives the next request because it responds the fastest.

Depending on implementation, the algorithm may also consider active connections.

Useful when response times vary significantly between servers.

## **4. Quick Revision: All Algorithms**

| Algorithm                 | How it works                                           |
| ------------------------- | ------------------------------------------------------ |
| Round Robin               | Distributes requests sequentially.                     |
| Weighted Round Robin      | Distributes requests according to predefined weights.  |
| IP Hash                   | Uses client IP to select a server.                     |
| Least Connection          | Selects the server with the fewest active connections. |
| Weighted Least Connection | Considers connections and server capacity.             |
| Least Response Time       | Selects the server with the lowest response time.      |

Static vs Dynamic:

| Static                      | Dynamic                                                          |
| --------------------------- | ---------------------------------------------------------------- |
| Uses predefined rules.      | Uses current server conditions.                                  |
| Ignores real-time workload. | Considers real-time metrics.                                     |
| Simpler to implement.       | Requires monitoring server conditions.                           |
| RR, Weighted RR, IP Hash    | Least Connection, Weighted Least Connection, Least Response Time |

## **5. Don't Confuse These Three Concepts**

These three concepts have different responsibilities:

1. API Gateway: Decides which microservice should handle a request.
2. Load Balancer: Distributes traffic across multiple server instances.
3. Load Balancing Algorithm: Decides which particular server instance should receive the request.

Example:

Suppose your e-commerce application receives a `/products` request.

1. API Gateway identifies that the request belongs to Product Service.
2. Product Service has three running instances.
3. Its load balancer uses Least Connection to select the instance with the fewest active connections.

This is how API Gateways and Load Balancers work together in a microservices architecture.