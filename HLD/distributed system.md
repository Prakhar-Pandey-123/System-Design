Let's understand these concepts by imagining that we are building an application like Amazon.

## **1. Distributed Systems**

Imagine Amazon is running on just one computer. Every time someone searches for a product, logs in, places an order or makes a payment, that computer has to process the request.

Now imagine millions of people using Amazon simultaneously. One computer cannot handle unlimited work.

So what if we take multiple computers and make them work together? One computer handles some requests, another handles other requests, and other computers handle databases, caching, payments, etc.

This is called a distributed system.

The main idea is simple: instead of depending on one computer to do everything, we distribute the work across multiple computers.

## **2. Multiple Independent Computers Appearing as a Single System**

You might wonder: if multiple computers are working together, does the user have to interact with each computer separately?

No.

Imagine you open Amazon. You just see one website. You don't know whether your request is being handled by server 1, server 2 or server 10.

All these computers communicate behind the scenes, but to you, they appear as one application.

That's what this concept means.

## **3. Multiple Server Instances**

Suppose you have built a backend using Node.js and Express.

Normally, you might run it on one server:

`User → Node.js Backend`

Now, instead of running just one copy of your backend, you run three copies on three different servers.

`User → Server 1`

`User → Server 2`

`User → Server 3`

Each server runs the same backend code. These running copies are called server instances.

Why do we need them? Because if one server gets overloaded, other servers can handle requests too.

## **4. Multiple Nodes**

Let's say your application has:

- 3 backend servers.
- 2 database servers.
- 1 Redis server.

All these computers participate in your distributed system.

Each participating computer is called a node.

So, a node is simply a computer/server participating in a distributed system.

Remember: a server instance is a running copy of an application, whereas a node is a participating computer in the system.

## **5. Load Balancer**

Now we have three backend servers. But there's a problem.

When a user sends a request, how does the request know which server to go to?

We need something to distribute requests among these servers.

That's where a load balancer comes in.

[Load Balancing Strategies: Optimizing Performance and Reliability](https://images.openai.com/static-rsc-4/D69J0sx0UkOtDDoGtB7y01spxD4lj2md79POzhcw9v7jrzLQdeXRwI3_GeljQJJBqugRe4rQ2QNXz6BVMbd_53Zyy0LWUk90e1SUoEDLrjsF4NymAlJlNJzUtLsw1e2KB_7eDcwTI3x7xwLOB2bv5_DerPHByQvC2U2cI2yLFzA?purpose=inline)

[c-sharpcorner.com](https://www.c-sharpcorner.com/article/load-balancing-strategies-optimizing-performance-and-reliability2/?utm_source=chatgpt.com)

Think of a load balancer as a receptionist in an office.

Imagine 100 people arrive at an office. Instead of sending everyone to one employee, the receptionist distributes them among available employees.

Similarly, a load balancer receives incoming requests and forwards them to different backend servers.

This prevents one server from doing all the work.

## **6. Load Balancing Algorithms**

Okay, but how does the load balancer decide which server gets a request?

It follows certain rules called load balancing algorithms.

Let's understand three common ones:

- Round Robin: Suppose we have three servers: A, B and C. The first request goes to A, second to B, third to C, fourth to A again. It keeps rotating.
- Least Connections: Suppose A has 10 active connections, B has 5 and C has 2. The next request goes to C because it has the fewest active connections.
- IP Hash: The load balancer uses the user's IP address to determine which server receives the request. The same IP will generally be directed to the same server as long as the server configuration remains unchanged.

The purpose of all these algorithms is to distribute traffic efficiently.

## **7. Horizontal Scaling**

Suppose your application is handling 10,000 users, but now 1 lakh users are using it.

You have two choices:

Horizontal scaling: Add more servers to handle the increased workload.

Vertical scaling: Increase the resources of your existing server, such as RAM, CPU and processing power.

Think of it like a restaurant.

If one chef cannot prepare food for 100 customers, you can hire four more chefs (horizontal scaling), or give the existing chef better equipment (vertical scaling).

In distributed systems, horizontal scaling is particularly important because we can keep adding servers as demand increases.

## **8. Regions and Availability Zones**

Imagine Amazon has customers in India, the USA and Europe.

If all its servers are located in India, customers in the USA might experience higher latency because their requests have to travel a long geographical distance.

Cloud providers solve this by maintaining infrastructure in different geographical locations called regions.

For example, AWS has a Mumbai region and a Singapore region.

Now, each region can contain multiple availability zones.

Think of an availability zone as a separate data center location within a region.

Why multiple availability zones?

Suppose one data center experiences a power failure. If another availability zone has the required servers and data, the application can continue operating.

[Plan de Recuperación de Desastre (DRP)](https://images.openai.com/static-rsc-4/gBbvZOtzBGx78kwrdgOjf6Z0B6HnREqWY6TeSlcS0YiiGAfnRHyTIAEOgnbHvvFwWWmoDTReLqvuz3GiBENaVNgRzMBT5vQukMPd2XUH0m_RSLbfiUokY9bfu-drm9Wb0O5Onc6U4RKfAF6hITeeecfaJkDekRKjWPp4Eci1ZsU?purpose=inline)

[deyel.com](https://www.deyel.com/doc/Deyel/planderecuperaciondedesastre.html?utm_source=chatgpt.com)

## **9. Backup Servers**

Imagine your main application server suddenly crashes.

What happens to users?

If you have no alternative server, your application might become unavailable.

So we maintain additional servers that can take over when the primary server fails.

These are backup or standby servers.

For example, Server A is currently handling requests. If it crashes, Server B takes over.

This reduces downtime.

## **10. Single Point of Failure (SPOF)**

Let's say you have five backend servers, one load balancer and one database server.

Your five backend servers are working perfectly.

But suddenly, your database crashes.

Now all five backend servers might be unable to retrieve or save data.

Your entire application may stop working correctly.

That database is a single point of failure because one component's failure can affect the entire system.

The solution is to introduce redundancy, such as database replicas and failover mechanisms.

## **11. Networking Protocols**

We have multiple computers. But how do they communicate?

They need some common rules so that they can understand each other.

These rules are called networking protocols.

For example:

- HTTP/HTTPS: Used for communication between clients and web servers.
- TCP: Provides reliable data transmission between computers.
- UDP: Provides faster communication without guaranteeing delivery of every packet.

Think of protocols as languages and rules that computers follow to communicate.

## **12. Scalability**

Suppose your application supports 1,000 users today.

After six months, it needs to support 10 lakh users.

Can your architecture handle that growth?

That's what scalability is about.

A scalable system can handle increasing workloads by adding resources or improving its architecture.

Horizontal and vertical scaling are two ways of achieving scalability.

## **13. Fault Tolerance**

Imagine your application has three backend servers.

Suddenly, one server crashes.

Should the entire application stop working?

No. The other two servers should continue handling requests.

The ability of a system to continue working even when some components fail is called fault tolerance.

Notice the difference:

Scalability is about handling more workload.

Fault tolerance is about surviving failures.

## **14. Low Latency**

Imagine you search for a phone on Amazon.

In the first case, results appear in 100 milliseconds.

In the second case, results appear after 5 seconds.

Which experience is better?

Obviously, the first one.

Latency is the time taken for a request to get a response. Low latency means less waiting time.

We achieve low latency using techniques such as caching, CDNs, geographically distributed servers and efficient database queries.

## **15. Agreement (Consensus)**

Imagine you have three database nodes storing copies of the same information.

Now someone updates their account balance.

All three nodes need to agree on what the correct updated value is.

But what if one node receives the update and another doesn't?

How do they decide which value is correct?

Distributed systems use consensus algorithms to help multiple nodes agree on a decision or value.

In simple words, consensus means multiple computers agreeing on something even when communication can be unreliable.

## **16. CAP Theorem**

This is an important concept.

Imagine you have two database servers, A and B, located in different regions. Both contain copies of your data.

Normally, they communicate and keep their data synchronized.

Suddenly, their network connection breaks. A cannot communicate with B.

This situation is called a network partition.

Now you face a problem:

Should both servers continue accepting requests, even though their data might become different?

Or should one server reject some requests to ensure users don't receive inconsistent data?

This is the problem explained by the CAP theorem.

## **17. Consistency, Availability and Partition Tolerance**

Let's understand these three properties using our previous example.

- Consistency (C): Every successful read gets the latest committed data. Suppose your account balance changes from ₹1,000 to ₹500. You should not receive the old ₹1,000 balance after the update has been committed.
- Availability (A): Every request to a functioning node receives a response, even if that response might contain outdated data.
- Partition Tolerance (P): The system continues operating despite network failures that prevent some computers from communicating.

Here's the important part:

When a network partition occurs, you cannot guarantee both perfect consistency and availability at the same time.

You have to make a trade-off:

- CP: Prioritize consistency. Some requests may be rejected or delayed to prevent incorrect or outdated data.
- AP: Prioritize availability. Continue responding to requests, even if some responses contain outdated data.

One important clarification: CAP doesn't mean you permanently choose only two properties. The trade-off becomes relevant when a network partition actually occurs.

The big picture: all these concepts are connected. Distributed systems use multiple nodes and server instances. Load balancers distribute requests. Horizontal scaling increases capacity. Replication and backup servers help with failures. Networking protocols enable communication. And CAP theorem explains the trade-offs when communication between nodes breaks.