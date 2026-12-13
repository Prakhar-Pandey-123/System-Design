# **1. Load Balancing Overview**

### **First, what problem are we trying to solve?**

Imagine you build an application like YouTube. Initially, you have only 100 users, and one server can easily handle all their requests.

But as your application grows, you start getting 1 lakh or 10 lakh users.

Now imagine all these users send requests to the same server.

This creates problems:

- The server becomes overloaded.
- Response time increases.
- Users experience slow loading.
- The server might crash if it cannot handle the traffic.

So, how do we solve this?

### **What is Load Balancing?**

Load balancing is the process of distributing incoming client requests across multiple servers so that no single server gets overloaded.

A device or software responsible for distributing these requests is called a Load Balancer.

[Understanding props and children in React (For Absolute Beginners) | by Priyanka Chowdhury | Medium](https://images.openai.com/static-rsc-4/81xavVXlOdrsUTGTezvBOBeEzyvZMN4OH8hai_ohDjFJHS2rRAMXcw5LMITduNqQKbdFmq91_d89oeiCFIWrRBa9h_eCEIE65sG4QJlcH0xj1r8tj7AX-sGE5rzeSxhbZ7bCKp11d-GD2BP-i7wzigX6jTpQSJ8FrtEcaN9O37s?purpose=inline)

[medium.com](https://medium.com/%40priyankachowdhury532002/understanding-props-and-children-in-react-for-absolute-beginners-a818e5ca5690?utm_source=chatgpt.com)

For example, suppose you have 3 servers:

- Server 1
- Server 2
- Server 3

And 300 users send requests.

Instead of sending all 300 requests to Server 1, the load balancer distributes them across all three servers.

For example:

- Server 1 → 100 requests
- Server 2 → 100 requests
- Server 3 → 100 requests

Benefits:

1. Prevents individual servers from getting overloaded.
2. Improves application performance and response time.
3. Increases availability because if one server fails, requests can be sent to other healthy servers.
4. Makes horizontal scaling easier because you can add more servers when traffic increases.

# **2. Load Balancer Types**

There are two important types of load balancers based on which network layer they operate on:

1. L4 Load Balancer
2. L7 Load Balancer

Before understanding them, remember that network communication has different layers.

For now, we only need to understand:

- Layer 4 → Transport Layer (TCP/UDP)
- Layer 7 → Application Layer (HTTP/HTTPS)

## **2.1 L4 Load Balancer (Layer 4)**

An L4 Load Balancer distributes traffic based on network-level information, such as:

- Source IP address
- Destination IP address
- Source port
- Destination port
- TCP/UDP protocol

It does not understand the actual HTTP request content, such as the URL or API endpoint.

### **Example**

Imagine you have three servers:

- Server 1 → 192.168.1.1
- Server 2 → 192.168.1.2
- Server 3 → 192.168.1.3

A user sends an HTTP request to your application.

The L4 load balancer examines network information and decides which server should receive the connection.

It doesn't care whether the user is requesting:

- `/login`
- `/products`
- `/payment`

For it, these are simply network connections to distribute.

[Understanding Load Balancers: Traffic Management at Scale](https://images.openai.com/static-rsc-4/2Kq_ts25bq7CbevEqXQ6nkHZolkzwbbcnaUCPJYbrMYRFmypUsGhtz9_vQQciIldvB8QMijtpm6qV3NICfzSkAHTGNKwkzqbOIDzNfdI7NXyfTeQcq0mxKkQA5nrkO12lQt6B2giC3P2Mc1AGubZtPPB4HK703MTsq-y4QX0GmI?purpose=inline)

[blog.bytebytego.com](https://blog.bytebytego.com/p/understanding-load-balancers-traffic?utm_source=chatgpt.com)

### **Advantages**

- Generally faster because it doesn't need to inspect application-level data.
- Less processing overhead.
- Useful for handling large amounts of network traffic.

### **Disadvantage**

It cannot make routing decisions based on HTTP URLs, headers, cookies, or application-specific information.

## **2.2 L7 Load Balancer (Layer 7)**

An L7 Load Balancer operates at the application layer.

Unlike L4, it can understand HTTP/HTTPS requests and inspect application-level information, such as:

- URL/path
- HTTP headers
- Cookies
- HTTP methods (GET, POST, PUT, DELETE)

This allows it to make smarter routing decisions.

### **Example**

Imagine you have an e-commerce application with different services:

- User Service
- Product Service
- Payment Service

You can configure an L7 load balancer like this:

| Incoming request | Forward to      |
| ---------------- | --------------- |
| `/users/login`   | User Service    |
| `/products`      | Product Service |
| `/payment`       | Payment Service |

The L7 load balancer understands the URL and routes the request accordingly.

[Introducing Application Load Balancer – Unlocking and Optimizing Architectures | AWS DevOps & Developer Productivity Blog](https://images.openai.com/static-rsc-4/ejiZcZgff17hlfW9QCijJ6_quHj_4Ynflg_090497i-CCCIXBdGxlYLtFlNqRFXiGaejHLhY6jtPsKtuP6SMQZ-pd7jLOz99qWNSjLPdqq-4NHEmKIdwfuuijaeLDcX7Oi947c4-OPQrAMJA1tkfOAl7OT4nMnG5FhT0gaX2la4?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/devops/introducing-application-load-balancer-unlocking-and-optimizing-architectures/?utm_source=chatgpt.com)

### **Advantages**

- Supports URL-based routing.
- Can inspect HTTP headers and cookies.
- Can route traffic based on application-level rules.
- Useful for microservices architecture.

### **Disadvantage**

It generally requires more processing than L4 because it needs to understand and inspect application-level requests.

### **L4 vs L7**

| Feature                   | L4                        | L7                            |
| ------------------------- | ------------------------- | ----------------------------- |
| Network layer             | Transport                 | Application                   |
| Works with                | TCP/UDP                   | HTTP/HTTPS, etc.              |
| Understands URL?          | No                        | Yes                           |
| Understands HTTP headers? | No                        | Yes                           |
| Processing overhead       | Generally lower           | Generally higher              |
| Routing                   | Network-level information | Application-level information |

Remember this simple distinction:

L4 asks: "Where should I send this network connection?"

L7 asks: "What is the user requesting, and where should I send this HTTP request?"

===============================================================================

## **1. L4 → API Gateway → L7 → Microservice instances**

Valid

**Client**

**L4 Load Balancer**

Selects one of 3 API Gateway instances

**API Gateway**

Identifies the required microservice

**L7 Load Balancer**

Selects an instance of that microservice

**Microservice Instance**

Here:

- L4 distributes connections among API Gateways.
- API Gateway identifies the required service.
- L7 distributes requests among that service's instances.

## **2. L4 → API Gateway (internal load balancing) → Microservice instances**

Valid

**Client**

**L4 Load Balancer**

**API Gateway**

Routes to service and selects its instance internally

**Microservice Instance**

Here, you don't need a separate L7 Load Balancer.

The API Gateway handles both service-level routing and upstream instance selection.

## **3. L7 → API Gateway → Microservice instances**

Valid

**Client**

**L7 Load Balancer**

Distributes HTTP traffic among API Gateway instances

**API Gateway**

Identifies service and selects its instance

**Microservice Instance**

Here, L7 is used instead of L4 at the entry point. The API Gateway still handles API routing.

## **Final comparison**

| Architecture          | What happens?                               |
| --------------------- | ------------------------------------------- |
| L4 → API Gateway → L7 | Separate load balancing at both levels      |
| L4 → API Gateway      | Gateway handles internal instance selection |
| L7 → API Gateway      | L7 distributes HTTP traffic to gateways     |

My recommendation for your HLD understanding:

Remember architecture 2 particularly well:

L4 Load Balancer → API Gateway → Microservices

It's a perfectly reasonable design, and you can add dedicated L7 load balancing when your requirements justify it.




# **3. Load Balancing Algorithms**

Now we understand that a load balancer distributes incoming requests across multiple servers.

But an important question remains:

How does the load balancer decide which server should receive the next request?

For this, we use Load Balancing Algorithms.

There are two major categories:

1. Static Algorithms
2. Dynamic Algorithms

## **3.1 Static Algorithms**

Static algorithms distribute requests based on predefined rules.

They do not consider the current workload or real-time condition of servers when making decisions.

Let's understand their types.

### **A. Round Robin**

This is one of the simplest load balancing algorithms.

The load balancer distributes requests sequentially across available servers.

Imagine you have three servers:

- Server A
- Server B
- Server C

Suppose 6 requests arrive.

The distribution will be:

| Request   | Server   |
| --------- | -------- |
| Request 1 | Server A |
| Request 2 | Server B |
| Request 3 | Server C |
| Request 4 | Server A |
| Request 5 | Server B |
| Request 6 | Server C |

After reaching the last server, it starts again from the first server.

That's why it is called Round Robin.

[Mastering Load Balancers for High Availability](https://images.openai.com/static-rsc-4/0xJ34L8DAhjcILYFty43R6fTvAq-_SX9yr73lrTxs7MNg_hTuAR817DiA6gDlg0NkATX0KXweoXkmQZ_-9J2lJnIH5Uxm78mi46aHWPhIxYjpAA1e8BxH_pN8Z2BsMu-enaCkNjo3wyok01eVaZEyLWFm5huXr0B-3pvd8oio3E?purpose=inline)

[dzone.com](https://dzone.com/articles/mastering-load-balancers-optimizing-traffic-for-hi?utm_source=chatgpt.com)

Important: It doesn't check whether Server A is busy or Server B is free. It simply follows the predefined sequence.

Best suited when servers have approximately equal capacity and requests have similar processing requirements.

### **B. Weighted Round Robin**

Now let's consider a problem with normal Round Robin.

Suppose you have three servers:

- Server A → 8 GB RAM, 8 CPU cores
- Server B → 4 GB RAM, 4 CPU cores
- Server C → 2 GB RAM, 2 CPU cores

All servers have different processing capacities.

But normal Round Robin distributes requests equally.

This isn't ideal because Server A can handle more requests than Server C.

Weighted Round Robin solves this problem.

Here, we assign a weight to each server based on its capacity.

For example:

| Server   | Weight |
| -------- | ------ |
| Server A | 5      |
| Server B | 3      |
| Server C | 2      |

This means that for every 10 requests:

- Server A receives 5 requests.
- Server B receives 3 requests.
- Server C receives 2 requests.

[The System Design Cheat Sheet: Load Balancer, Reverse Proxy, Forward Proxy, API Gateway | HackerNoon](https://images.openai.com/static-rsc-4/tAJ82B1k7f5c13ot-kfQ-pCa-ViYeNTuAq3P-ldI8JIHxslGMaT_PzFAG3rMMq16H2yLQtEX5ruR7NOcBccVKnvTBgEYjnysR-RcDA5PI7KYbxjFOkLg-TJ8n8RSdF3y8PI4yxTZeEQpVXf9WFxkDgI-hj7SwkLZR9s8l9e2ioY?purpose=inline)

[hackernoon.com](https://hackernoon.com/the-network-system-design-cheat-sheet-load-balancer-reverse-proxy-forward-proxy-api-gateway?utm_source=chatgpt.com)

The higher the weight, the more requests a server receives.

Important: The weights are configured beforehand. The algorithm doesn't automatically check the current workload of servers.

Best suited when servers have different hardware capacities.

### **C. IP Hash**

Now imagine a user visits your application.

They log in and add products to their shopping cart.

The next request from that user might go to a different server if normal Round Robin is used.

If your application stores session information only in local server memory, this can create problems because the next server might not have that user's session data.

IP Hash helps solve this problem.

It uses the client's IP address and applies a hashing function to determine which server should receive the request.

For example:

- User A (IP: 192.168.1.10) → Server A
- User B (IP: 192.168.1.20) → Server B
- User C (IP: 192.168.1.30) → Server C

As long as the client IP and server configuration remain unchanged, the same client will generally be directed to the same server.

[How Load Balancers Distribute Traffic? | Medium](https://images.openai.com/static-rsc-4/0D-Kw9fChNs0fWCp8Crd0ecnocrdIXwDAl8PZ388G6tLTE3ZZRi5MMsPOjhKdx-iXlV1GFjRiF89HoC2TYy5aWsZZboz1QfRn_a6v9cAA9T8IhdIEHvlaiVEirnsTAe0W4I8lrBLnlVgW5G1zkn7zJIItQRZCihTqPFjxLf8Rnk?purpose=inline)

[medium.com](https://medium.com/%40_sidharth_m_/how-load-balancers-distribute-traffic-d904cd11d321?utm_source=chatgpt.com)

Benefits:

- Helps maintain session consistency.
- Can reduce repeated session lookups.
- Useful when applications maintain user sessions on individual servers.

Important limitation: IP Hash does not guarantee that every request will always reach the same server. Changes in server availability or server configuration can change the mapping.

Also, multiple users behind the same NAT or proxy may share an IP address.

## **3.2 Dynamic Algorithms**

Now let's understand the limitation of static algorithms.

Suppose you have three servers:

- Server A → 90% CPU utilization
- Server B → 20% CPU utilization
- Server C → 30% CPU utilization

Normal Round Robin doesn't know that Server A is already overloaded.

It will continue sending requests to Server A according to its sequence.

Dynamic algorithms solve this problem by considering the current condition of servers when distributing requests.

Let's understand their types.

### **A. Least Connection**

The Least Connection algorithm sends a new request to the server that currently has the fewest active connections.

Suppose you have three servers:

| Server   | Active connections |
| -------- | ------------------ |
| Server A | 100                |
| Server B | 20                 |
| Server C | 50                 |

A new request arrives.

Which server should receive it?

Server B, because it has the fewest active connections.

The load balancer continuously checks the number of active connections and chooses the server with the lowest count.

[Mastering Load Balancers for High Availability](https://images.openai.com/static-rsc-4/XpQFJcMtoL8MZlWXzBxnHBFSwh2ZbB2uXn19dtrtmcLJ5dbMpW5sTMA1q8FQml0wxHt3sIqyXSmYpIchOnb_-IsSowRmPD2Hnu4dwiRoJ8K0nU6xz3jUTjsJ9Wt80Sa1KdWmi8-mYf2TS7iqbSzR-M8gZXSNxJICjUcJK5GXW28?purpose=inline)

[dzone.com](https://dzone.com/articles/mastering-load-balancers-optimizing-traffic-for-hi?utm_source=chatgpt.com)

Why is this useful?

Imagine a server handling 100 long-running connections while another server handles only 20.

Sending more requests to the second server may help distribute the workload more effectively.

Best suited when requests have different connection durations.

### **B. Weighted Least Connection**

This is an improvement over the Least Connection algorithm.

Let's say you have two servers:

| Server   | Weight | Active connections |
| -------- | ------ | ------------------ |
| Server A | 10     | 50                 |
| Server B | 5      | 30                 |

Here, Server A has twice the capacity of Server B.

If we only use Least Connection, Server B would receive the next request because it has fewer active connections.

But this ignores the difference in server capacity.

Weighted Least Connection considers both:

1. Number of active connections.
2. Server weight (capacity).

It generally favors the server with the lowest ratio of active connections to weight.

For our example:

- Server A → 50 / 10 = 5
- Server B → 30 / 5 = 6

Therefore, Server A gets the next request.

[Load Balancer Algorithms. In today’s cloud and DevOps world… | by Ramanijadala | Medium](https://images.openai.com/static-rsc-4/Xn0gSOZlXl0RpCRxalcgCoof5CDb0jAvC9TCFnJzCPkX6b6QnAapx-eHSudR1V0haihgPnUWfeaClFVi3gqApC__ygWlegOXdgXdLu6yurhkPI8xkO7xm4EEwInVRBvcsy9mcvaV-myFA1W-6_wAfAjZ2LHeo24dZuMKf07_nOI?purpose=inline)

[medium.com](https://medium.com/%40ramanijadala3118/load-balancer-algorithms-d3ae20761245?utm_source=chatgpt.com)

Best suited when servers have different capacities and requests have different connection durations.

### **C. Least Response Time**

Now consider another situation.

You have three servers:

| Server   | Average response time |
| -------- | --------------------- |
| Server A | 500 ms                |
| Server B | 100 ms                |
| Server C | 300 ms                |

All three servers are handling requests, but Server B is responding much faster.

Least Response Time sends new requests to the server with the lowest measured response time.

In this example, Server B will receive the next request.

[SDC#20 - Load Balancers - by Saurabh Dashora](https://images.openai.com/static-rsc-4/HtUtBT4MRNfDyDsoTuV4bNo55a-XqCj5RbSvqOO5zBLekiMpsEfKp5w1MnOfYHpXUkI2rJSKCntbw-BQUc7YT6khht6wdxxlMk_70qAOk0wFZ7MVNNqwlGol456mQLFUTer0AV0W5uc2TuZeVHqXi8teikqIQ_s0kDlBrgnt7mg?purpose=inline)

[newsletter.systemdesigncodex.com](https://newsletter.systemdesigncodex.com/p/load-balancers?utm_source=chatgpt.com)

The idea is simple:

- Faster server → More suitable for new requests.
- Slower server → Less suitable for new requests.

Depending on the implementation, the algorithm may also consider active connections along with response time.

Best suited when application response times vary significantly between servers.

# **4. Quick Revision: All Algorithms**

This table is important for interviews.

| Algorithm                 | How does it decide?                                    |
| ------------------------- | ------------------------------------------------------ |
| Round Robin               | Sends requests sequentially to each server.            |
| Weighted Round Robin      | Sends requests according to predefined server weights. |
| IP Hash                   | Uses client IP to determine the server.                |
| Least Connection          | Selects the server with the fewest active connections. |
| Weighted Least Connection | Considers active connections and server weights.       |
| Least Response Time       | Selects the server with the lowest response time.      |

## **Static vs Dynamic Algorithms**

| Static                               | Dynamic                                                          |
| ------------------------------------ | ---------------------------------------------------------------- |
| Uses predefined rules.               | Uses current server conditions.                                  |
| Doesn't consider real-time workload. | Considers real-time metrics.                                     |
| Simpler to implement.                | Requires monitoring server conditions.                           |
| RR, Weighted RR, IP Hash             | Least Connection, Weighted Least Connection, Least Response Time |

# **5. One important thing to understand**

Don't confuse these three concepts:

- API Gateway: Decides which service should handle a request based on routing rules.
- Load Balancer: Distributes traffic across multiple server instances.
- Load Balancing Algorithm: Decides which particular server should receive the request.

For example, imagine your e-commerce application:

1. A user requests `/products`.
2. API Gateway routes the request to the Product Service.
3. The Product Service has 3 running instances.
4. Its load balancer uses Least Connection to select the instance with the fewest active connections.
