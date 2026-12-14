First, imagine you're building an application like Amazon.

Initially, your application has 1,000 users. Your single server can easily handle all their requests.

But gradually, your application becomes popular. Now 1 lakh users are accessing it simultaneously.

Your server starts struggling:

- CPU usage becomes very high.
- RAM gets exhausted.
- Requests become slow.
- Sometimes the server crashes.

How do we solve this problem?

There are two approaches: vertical scaling and horizontal scaling.

# **1. Vertical Scaling (Scaling Up)**

Vertical scaling means increasing the power of your existing server.

Suppose your server initially has:

**Before scaling**

**Server 1**

4 CPU cores · 8 GB RAM

**After vertical scaling**

**Server 1 (More powerful)**

16 CPU cores · 64 GB RAM

We haven't added another server. We have simply upgraded the existing server.

For example:

- Increase RAM from 8 GB to 64 GB.
- Increase CPU cores from 4 to 16.
- Upgrade storage.

Think of it like replacing your small car engine with a bigger, more powerful engine.

# **2. Horizontal Scaling (Scaling Out)**

Horizontal scaling means adding more servers instead of making one server more powerful.

Suppose your application initially has one server.

When traffic increases, you add more servers.

**Before horizontal scaling**

**Server 1**

Handles all requests

**After horizontal scaling**

**Load Balancer**

Distributes incoming requests

**Server 1**

**Server 2**

**Server 3**

Now instead of one server handling 1 lakh requests, three servers share the workload.

For example:

- Server 1 handles 33,000 requests.
- Server 2 handles 33,000 requests.
- Server 3 handles 34,000 requests.

These are just illustrative numbers.

Think of it like opening three billing counters in a supermarket instead of making one cashier work faster.

# **3. Horizontal vs Vertical Scaling**

Now let's compare them on the important system design parameters.

| Parameter        | Vertical Scaling                                     | Horizontal Scaling                                     |
| ---------------- | ---------------------------------------------------- | ------------------------------------------------------ |
| Meaning          | Increase power of one server                         | Add more servers                                       |
| Speed            | Can be faster due to powerful hardware               | Depends on distribution and communication overhead     |
| Communication    | Usually simpler; modules can communicate locally     | Servers may communicate over a network                 |
| Latency          | Often lower for local communication                  | Network communication can add latency                  |
| Load balancer    | Usually not required                                 | Generally required                                     |
| Availability     | Single server failure can bring down the application | Can continue if one server fails and redundancy exists |
| Data consistency | Comparatively simpler                                | More difficult with replicated data                    |
| Cost             | Powerful hardware can become expensive               | Can use multiple smaller machines                      |
| Scalability      | Limited by maximum machine capacity                  | Can add more machines                                  |
| Complexity       | Relatively simple                                    | More complex to manage                                 |
| Maintenance      | Easier to manage one machine                         | More servers to monitor and maintain                   |

Let's understand the most important differences in detail.

## **A. Speed: Which one is faster?**

Vertical scaling can be faster in certain situations.

Why?

Because everything runs on the same machine.

For example, suppose your application has two modules:

- User Module
- Payment Module

In a vertically scaled application, both modules might run on the same server.

Communication can happen locally, without requiring network communication between separate machines.

In horizontal scaling, these modules might run on different servers.

**Vertical scaling**

User Module

Payment Module

Local communication possible

**Horizontal scaling**

Server 1

User Module

Network

Server 2

Payment Module

Network communication adds overhead

Important: Horizontal scaling isn't necessarily slower overall.

It can actually handle much more traffic because multiple servers work simultaneously.

## **B. Communication between modules**

This is an important difference.

Vertical scaling:

Suppose your application has authentication, products and orders modules.

All three run on the same server.

They can communicate through function calls or internal application communication.

Example:

```
// Order module
const user = getUser(userId);

const product = getProduct(productId);

createOrder(user, product);
```

These function calls can happen within the same application process.

Horizontal scaling:

Suppose:

- Authentication runs on Server 1.
- Products run on Server 2.
- Orders run on Server 3.

Now they may need to communicate using HTTP APIs, gRPC or message queues.

For example:

```
// Order service
const user = await fetch(
  "http://auth-service/user/123"
);
```

This introduces network latency and additional failure possibilities.

Note: Horizontal scaling does not always mean different modules run on different servers. You can also run multiple copies of the same application on different servers.

## **C. Load Balancer**

A load balancer distributes incoming requests among multiple servers.

Why do we need it?

Imagine three servers:

- Server 1
- Server 2
- Server 3

Without a load balancer, how will incoming requests know which server to contact?

A load balancer acts as the entry point.

[System Design For Beginners: Everything You Need in One Article | by Shivam Bhadani | Medium](https://images.openai.com/static-rsc-4/hVMTTe1Y0uIoiKfK7UfIaiL-F543lFbPNYzR0duyH0KvBvWoo5Wu6pU9gnzdcnZLbPM9Xv31Q5vkzBcdTC5DS0oohTV2nNsnKEOxkIl2E0gloObkkYozSRl4CCGFSZxxXlIeFWJBxzfFap-2P1z5Hj81c2LevIaAVRdAfwL2jhU?purpose=inline)

[medium.com](https://medium.com/%40shivambhadani_/system-design-for-beginners-everything-you-need-in-one-article-c74eb702540b?utm_source=chatgpt.com)

Example:

A user sends a request to Amazon.

The load balancer might distribute requests like this:

- Request 1 → Server 1
- Request 2 → Server 2
- Request 3 → Server 3
- Request 4 → Server 1

Common load-balancing algorithms:

1. Round Robin: Send requests one by one to each server.
2. Least Connections: Send the request to the server with fewer active connections.
3. IP Hash: Select a server based on the client's IP address.

In horizontal scaling, load balancers are commonly used, although not every architecture requires one.

## **D. Data Consistency**

This is one of the biggest challenges in horizontal scaling.

Let's understand with an example.

Suppose Amazon has two application servers, and both have access to separate copies of the user database.

Initially:

| Database 1       | Database 2       |
| ---------------- | ---------------- |
| Balance: ₹10,000 | Balance: ₹10,000 |

Now the user purchases a product worth ₹2,000.

The first database gets updated:

| Database 1 | Database 2 |
| ---------- | ---------- |
| ₹8,000     | ₹10,000    |

Now what happens if another request goes to Database 2?

It might show ₹10,000 instead of ₹8,000!

This is called a data consistency problem.

Why does it happen?

Because changes made to one database have not yet reached the other database.

This is why distributed systems need techniques such as:

- Database replication.
- Synchronization.
- Distributed transactions.
- Eventual consistency.
- Conflict resolution.

In vertical scaling, if there is one database, maintaining consistency is comparatively simpler because there aren't multiple independent database copies to synchronize.

Important: Horizontal scaling does not automatically mean inconsistent data. You can use a shared database, a primary database with replicas, or other consistency mechanisms.

## **E. Availability and Fault Tolerance**

Imagine your application runs on one server.

If that server crashes, your entire application may become unavailable.

This is a problem with a single-server architecture.

With horizontal scaling:

Suppose you have three servers.

If Server 2 crashes, the load balancer can stop sending requests to it and continue using Server 1 and Server 3.

**Server failure example**

**Server 1**

Working

**Server 2**

Failed

**Server 3**

Working

Traffic can continue through the healthy servers, although capacity is reduced.

This is called fault tolerance.
