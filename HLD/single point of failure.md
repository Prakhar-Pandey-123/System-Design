# **Single Point of Failure (SPOF)**

Imagine you are building an e-commerce website like Amazon.

Initially, your architecture looks like this:

Users
|
Application Server
(SPOF)
|
Database

You have only one application server. If that server crashes, users cannot access your website, even if the database is working perfectly.

This is called a Single Point of Failure (SPOF).

A SPOF is a component whose failure can make the entire system or an important part of the system unavailable.

The main goal of high availability (HA) is to eliminate single points of failure by introducing redundancy.

Redundancy simply means keeping multiple copies of important components so that if one fails, another can take over.

## **1. Components that can become SPOFs**

Almost every component in your system can become a SPOF if there is no backup.

- Load balancer: If the only load balancer crashes, users cannot reach the application servers.
- Application servers: If there is only one server and it crashes, the application becomes unavailable.
- Database: If the only database instance crashes, the application cannot read or write data.
- Cache/Redis: If Redis crashes, cached data becomes unavailable. The application may slow down or fail, depending on how it is designed.
- Data center: If the entire physical facility fails, all servers inside it may become unavailable.
- Availability zone: If an entire availability zone fails, the resources deployed inside it may become unavailable.
- Region: If an entire cloud region fails, all resources hosted exclusively in that region may become unavailable.

## **2. Single Application Server Failure & Horizontal Scaling**

Suppose Amazon has only one application server.

Users

Server 1
Crashed

Database

If this server crashes, the entire application becomes unavailable.

### **Solution: Horizontal scaling**

Horizontal scaling means adding more servers instead of increasing the power of a single server.

Now we can use multiple application servers with a load balancer.

                Users

            Load Balancer

Server 1      Server 2       Server 3


Failed       Working        Working 


If Server 1 crashes, the load balancer stops sending requests to it after detecting the failure through health checks.

Server 2 and Server 3 continue handling user requests.

Benefits:

- Reduces the chances of complete application failure.
- Handles more traffic.
- Allows servers to be added or removed.
- Makes maintenance easier.

However, the load balancer itself is still a SPOF.

## **3. Single Load Balancer Failure & Multiple Instances**

A load balancer distributes incoming traffic across multiple application servers.

But what if the load balancer itself crashes?

Even if all application servers are working, users cannot access them through that load balancer.

### **Solution: Multiple load balancer instances**

We can deploy multiple load balancers using an active-passive or active-active setup.


                Users

    Load Balancer    Load Balancer

Server 1      Server 2       Server 3


Failed       Working        Working 

There are two approaches:

- Active-passive: One load balancer handles traffic, while another waits as a backup. If the first fails, the backup takes over.
- Active-active: Both load balancers handle traffic simultaneously. If one fails, the remaining one handles traffic, provided it has enough capacity.

A mechanism such as DNS-based routing or a shared virtual IP can help redirect traffic during failure.

This process of automatically switching to a healthy component is called failover.

## **4. Single Database Instance Failure & Master-Slave Replication**

Suppose your Amazon application stores user details, orders and products in a single database.

If the database crashes, users may not be able to place orders, log in or view products.

### **Solution: Database replication**

Replication means maintaining copies of the database on multiple database instances.

In master-slave replication, there are two types of databases:

- Master (Primary): Handles write operations such as inserting, updating and deleting data. It can also handle reads.
- Slave (Replica): Receives copies of data from the primary database and generally handles read operations.

Nowadays, the terms primary and replica are commonly used.

        Application Server

        Primary Database
           writes

        Data replication

Replica 1               Replica 2
Reads                   Reads

For example:

- A user places an order → Primary database.
- A user updates their address → Primary database.
- A user views products → Can be handled by replicas.
- A user checks order history → Can be handled by replicas, depending on consistency requirements.

If the primary database crashes, one of the replicas can be promoted to become the new primary.

This is called database failover.

Benefits:

- Reduces database failure risk.
- Distributes read traffic.
- Improves availability.

One limitation is replication lag. Sometimes replicas receive updated data slightly later than the primary. Therefore, users might temporarily see old data, and asynchronous replication can also lose recent writes during failover.

## **5. Data Center Failure & Multiple Data Centers**

A data center is a physical facility containing:

- Servers
- Database machines
- Networking equipment
- Power supplies
- Cooling systems
- Storage devices

Imagine all your application servers and databases are located inside one data center.

Even if you have 100 servers, the entire system can fail if that data center experiences a major power failure, fire or network outage.

### **Solution: Multiple data centers**

Deploy your application across multiple physical data centers.

Users

Traffic Routing

Data Center 1
Failed

Data Center 2
Working

If Data Center 1 fails, traffic can be redirected to Data Center 2.

Both data centers should have the necessary application resources and replicated data to continue serving users.

This protects the application against physical infrastructure failures.

## **6. Availability Zone Failure & Multiple Availability Zones**

An availability zone (AZ) is in a small region of a state.

An availability zone can contain one or more physical data centers in nearby location

Different availability zones are designed to have independent power, networking and other infrastructure to reduce the chances of a single failure affecting all of them.

For example, imagine a cloud region in Mumbai.

Mumbai Region

AZ A
Data center
Data center

AZ B
Data center
Data center

AZ C
Data center
Data center

Illustrative architecture; the number of data centers per AZ varies.

Suppose all your servers are deployed in AZ A.

If AZ A fails, your entire application becomes unavailable.

### **Solution: Multi-AZ deployment**

Deploy application servers and databases across multiple availability zones.
Users

Load Balancer

AZ A
Failed

AZ B
Working

If AZ A fails, AZ B continues serving users, assuming failover is configured and sufficient capacity is available.

This is known as Multi-AZ architecture.

It protects against failures affecting an entire availability zone.

## **7. Region Failure & Multiple Regions**

A region is a separate geographical area where a cloud provider operates its infrastructure.

For example, AWS has regions in:

- Mumbai
- Hyderabad

Each region contains multiple availability zones.
Suppose your entire application is hosted in the Mumbai region.

Even if you have multiple availability zones, a major regional outage could make your entire application unavailable.

### **Solution: Multi-region architecture**

Deploy your application in multiple geographical regions.

Users

Global Traffic Routing

Mumbai Region
Region failedMultiple AZs

Hyderabad Region
WorkingMultiple AZs

If Mumbai goes down, traffic can be redirected to Hyderabad.

There are two common approaches:

- Active-active: Both regions serve users simultaneously.
- Active-passive: One region serves users, while the other acts as a disaster recovery backup.

Multi-region architecture provides better disaster recovery but increases cost, complexity and the difficulty of keeping databases synchronized.

## **8. Understanding the complete hierarchy**

Region (Mumbai)

Availability Zone A
Data Center 1
Data Center 2

Availability Zone B
Data Center 3
Data Center 4

Region (Hyderabad)
Contains its own availability zones and data centers.

- Region: A geographical cloud infrastructure area.
- Availability zone: An isolated infrastructure location within a region.
- Data center: A physical facility containing hardware.
- Server: A machine that runs applications or other services.
- Database: Software that stores and manages data on underlying machines.
