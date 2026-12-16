# **CAP Theorem in Distributed Systems**

## **1. Introduction to CAP Theorem**

Imagine you're building an e-commerce application. Your backend is running on multiple servers because one server cannot handle all the traffic.

Your database is also distributed across multiple machines to handle more requests and improve reliability.

Now imagine two database servers suddenly lose communication with each other because of a network problem.

Both servers are still running, but they cannot exchange information.

This creates an important question: What should happen when a distributed database faces a network failure?

Should it continue accepting requests even if the data might be different across servers? Or should it stop accepting some requests to ensure everyone gets the latest data?

This is the problem that the CAP theorem explains.

## **2. Understanding Distributed Systems (Quick Recap)**

A distributed system means running an application across multiple machines that communicate over a network.

For example, suppose your e-commerce application receives 100,000 requests per minute. Instead of running everything on one server, you use multiple application servers behind a load balancer.

Similarly, you can distribute your database across multiple machines.

One common approach is Master-Slave (Primary-Replica) Architecture:

- Master/Primary: Handles write operations such as inserting or updating data.
- Slaves/Replicas: Receive copies of data from the master and can handle read operations.

For example, when a user updates their profile, the change goes to the master. The master replicates that change to its replicas.

This improves read scalability and can help with availability. However, replication may not happen immediately, meaning replicas can temporarily contain older data.

## **3. What is CAP Theorem?**

CAP stands for:

- C → Consistency
- A → Availability
- P → Partition Tolerance

The CAP theorem states that when a network partition occurs in a distributed system, you cannot guarantee both perfect Consistency and Availability simultaneously.

To understand this, let's understand all three properties.

## **4. Consistency (C)**

Consistency means every successful read should return the latest successfully written value, according to a single consistent order of operations.

Imagine your bank account has ₹10,000.

You withdraw ₹2,000, and the database updates your balance to ₹8,000.

Now, if you read your balance from any database replica, you should get ₹8,000, not the old ₹10,000.

This is strong consistency.

In simple words, users should not receive outdated data when the system promises the latest value.

## **5. Availability (A)**
If all 3 database replicas are able to respond to requests, 
Availability means every request received by a functioning system gets a successful response, even if some machines or network connections have failed.

For example, suppose your e-commerce application has three database replicas.

One replica becomes unreachable, but the remaining replicas continue responding to users.

The system is still available.

Important: Availability doesn't mean the response must always contain the latest data. A system might return an older value and still be available.

## **6. Partition Tolerance (P)**

A network partition happens when two or more groups of servers cannot communicate with each other because of a network failure.

For example, imagine two database servers:

- Server A is in India.
- Server B is in the USA.

Both servers are working, but a network problem prevents them from communicating.

This is a network partition.

Partition tolerance means the system continues operating despite such communication failures.

The important thing is that servers themselves don't necessarily crash. They simply cannot communicate with each other.

## **7. Why Can't All Three Coexist?**

Let's understand with a simple example.

Imagine two database replicas, A and B, containing a bank account balance of ₹10,000.

Due to a network partition, they cannot communicate.

Now a user updates the balance through Server A. The new balance becomes ₹8,000.

But Server B hasn't received this update and still has ₹10,000.

Another user sends a read request to Server B.

Now the system has two choices:

- Return ₹10,000: The system remains available, but returns outdated data. Consistency is sacrificed.
- Refuse or delay the request: The system avoids returning potentially outdated data, but availability is sacrificed.

This is the central idea of CAP theorem.

During a network partition, you must choose between consistency and availability if you want to guarantee partition tolerance.

## **8. Understanding CP, AP and CA**

### **A. Before a Network Partition**

When all servers can communicate properly, a distributed system can provide both consistency and availability.

For example, Server A updates the balance to ₹8,000 and successfully replicates the change to Server B.

Both servers return ₹8,000.

There is no partition, so the CAP trade-off is not forced.

### **B. AP: Availability + Partition Tolerance**

AP systems prioritize availability and partition tolerance.

Let's return to our bank example.

Server A and Server B cannot communicate.

A user updates the balance through Server A to ₹8,000.

Another user reads from Server B.

Server B still has ₹10,000.

Instead of refusing the request, it returns ₹10,000.

The system continues responding, but the data may be outdated.

This is an AP-style trade-off.

In other words, the system prefers responding to users rather than rejecting requests because some servers cannot communicate.

### **C. CP: Consistency + Partition Tolerance**

CP systems prioritize consistency and partition tolerance.

Again, Server A and Server B cannot communicate.

Server A updates the balance to ₹8,000.

But Server B doesn't know about this update.

If Server B receives a request to read the balance, it may reject or delay that request because it cannot guarantee that its data is up to date.

The system sacrifices some availability to protect consistency.

In simple words, it is better to temporarily reject a request than return incorrect financial information.

### **D. CA: Consistency + Availability**

CA means providing consistency and availability without tolerating network partitions.

For example, imagine a database running on a single machine.

There is no communication between multiple database nodes that could become partitioned.

It can provide consistent data and respond to requests as long as the machine is functioning.

However, if we introduce multiple distributed nodes and a network partition occurs, we cannot guarantee both consistency and availability.

That's why CA is generally not a realistic choice for distributed systems that must tolerate network partitions.

## **9. Why Don't Real-World Distributed Systems Sacrifice Partition Tolerance?**

In real-world distributed systems, network failures are unavoidable.

Servers can be located in different data centres or geographical regions. Network cables can fail, routers can malfunction, and communication can be interrupted.

We cannot simply assume that every server will always be able to communicate with every other server.

Therefore, partition tolerance is essential.

Real-world distributed systems generally choose between CP and AP behaviour when a partition occurs, depending on their requirements.

Remember: They aren't necessarily sacrificing consistency or availability all the time. The trade-off becomes important during a network partition.

## **10. When Should We Use CP or AP?**

The choice depends on what happens if the system returns outdated information versus temporarily refusing a request.

### **A. Booking Service → CP**

Imagine a movie ticket booking application.

Only one seat is available.

Two users try to book that same seat simultaneously, but the booking servers cannot communicate because of a network partition.

If both servers accept the booking independently, two users might get the same seat.

That's a serious problem.

Therefore, the system should prioritize consistency.

It may reject or delay some booking requests until it can safely confirm that the seat is available.

This is a CP-style approach.

Other examples include bank transactions, inventory reservation and financial operations where incorrect data can cause serious problems.

### **B. Search and Recommendation Services → AP**

Imagine you're using an e-commerce application to search for mobile phones.

Your search system has multiple replicas, and a network partition occurs.

One replica might not have the latest product information.

Should the entire search feature stop working?

Usually, no.

It's better to show slightly outdated search results than to make the entire search feature unavailable.

Similarly, recommendation systems can often tolerate slightly outdated information.

For example, you might see a product recommendation based on yesterday's activity instead of your latest activity.

This is an AP-style approach.
