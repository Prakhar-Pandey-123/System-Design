# **System Design – Scaling Architecture**

## **1. Need for Scaling**

Suppose you build an online shopping website using MERN stack.

Initially, 100 users visit your website, and your server handles their requests easily. But as your website becomes popular, thousands of users start searching for products, viewing profiles and placing orders simultaneously.

Now your server may become slow or even crash.

This happens because every server has limited resources:

- CPU: Processes requests and performs calculations.
- RAM: Stores temporary data.
- Network: Handles incoming and outgoing traffic.
- Storage: Stores application data.

When requests exceed the server's capacity, performance decreases.

Scaling means increasing the capacity of your application to handle more users and requests.

There are two main types of scaling.

### **Vertical Scaling (Scale Up)**

Increase the resources of an existing server.

For example, upgrade a server from 8 GB RAM to 32 GB RAM or increase its CPU capacity.

- Easy to implement.
- Does not require major architectural changes.
- Has hardware limitations.
- Can become expensive as resources increase.

### **Horizontal Scaling (Scale Out)**

Instead of making one server more powerful, add more servers.

For example, instead of using one application server, use four application servers.

- Handles larger amounts of traffic.
- Improves availability.
- Allows servers to be added whenever required.

Vertical scaling increases the power of one server, whereas horizontal scaling increases the number of servers.

## **2. Single Server Architecture**

Initially, when building a small MERN application, you can host everything on a single server.

It contains:

- React: Frontend.
- Node.js and Express: Backend.
- MongoDB: Database.

Users

Single Server

React Frontend

Node.js + Express

MongoDB

### **How does it work?**

1. User opens the website.
2. Frontend sends an API request to the backend.
3. Backend processes the request.
4. Backend communicates with MongoDB.
5. MongoDB returns the required data.
6. Backend sends the response to the frontend.

### **Problem**

Suppose 50,000 users start using your application.

Both Node.js and MongoDB need CPU and RAM. Since they are running on the same server, they compete for the same resources.

- Backend becomes overloaded.
- Database queries become slower.
- Application performance decreases.
- If the server crashes, the entire application goes down.

This architecture is suitable for small applications but becomes difficult to scale.

## **3. Separating Application and Database Servers**

To solve the previous problem, we can run the application and database on separate servers.

Users

Application Server

Node.js + Express

Database Server

MongoDB

Now the application server processes requests, while the database server stores data and executes queries.

### **How does it work?**

1. User sends a request.
2. Application server processes it.
3. Application server sends a query to the database server.
4. Database returns the required information.
5. Application server sends the response to the user.

### **Advantages**

- Application and database have separate resources.
- Both servers can be upgraded independently.
- Database can have more RAM and storage.
- Application server can focus on processing requests.

For example, if your backend needs more CPU power, you can upgrade the application server without upgrading MongoDB.

However, separating servers does not automatically make the application faster. It mainly improves resource management and independent scaling.

## **4. Multiple Application Servers and Load Balancer**

Even after separating the database, we still have only one application server.

What if 100,000 users send requests simultaneously?

The application server may become overloaded.

The solution is to create multiple application servers. But now another problem arises: which server should handle each request?

This is where a Load Balancer comes in.

A Load Balancer distributes incoming requests among multiple application servers.

Users

Load Balancer

App 1

App 2

App 3

Database

Suppose 900 requests arrive. The load balancer can distribute them as:

- App 1: 300 requests.
- App 2: 300 requests.
- App 3: 300 requests.

Actual distribution depends on the load-balancing algorithm.

### **Load Balancing Algorithms**

1\. Round Robin

Requests are distributed one by one to each server.

App 1 → App 2 → App 3 → App 1.

2\. Least Connections

The request goes to the server having the fewest active connections.

3\. IP Hash

The client's IP address is used to select a server. This can help route requests from the same client to the same server.

### **Health Checks**

The load balancer regularly checks whether application servers are working properly.

If App 2 crashes, the load balancer stops sending requests to it and sends them to the remaining healthy servers.

### **Advantages**

- Handles more traffic.
- Reduces the chance of server overload.
- Improves availability.
- Allows additional application servers to be added when required.

## **5. Database Replication (Primary-Replica)**

Now suppose we have three application servers but only one database.

Imagine 100,000 users browsing products. Most operations are read operations, such as:

- Viewing products.
- Viewing profiles.
- Checking order history.
- Searching products.

All these requests go to the same database, which may become overloaded.

The solution is database replication.

Replication means creating copies of a database and keeping their data synchronized.

It was traditionally called Master-Slave architecture, but now Primary-Replica terminology is commonly used.

Application

Write requests

Primary DB

Read requests

Replica DBs

Primary database replicates changes to replica databases.

### **How does it work?**

Primary database:

- Handles write operations.
- INSERT, UPDATE and DELETE.

Replica databases:

- Mainly handle read operations.
- SELECT.

Suppose a user updates their profile.

1. Update request goes to the primary database.
2. Primary database updates the information.
3. Changes are copied to replica databases.
4. Future read requests can be handled by replicas.

### **Replication Lag**

Replication may not happen instantly.

Suppose a user changes their name from Aman to Rahul. The primary database immediately stores Rahul, but a replica may still contain Aman for a short time.

This delay is called replication lag.

### **Advantages**

- Distributes read traffic.
- Reduces pressure on the primary database.
- Improves read scalability.
- Helps with availability and recovery.

## **6. Caching (Distributed Cache)**

Suppose 10,000 users request the same product information.

Without caching, every request goes to MongoDB.

But why query the database 10,000 times for information that rarely changes?

The solution is caching.

Caching means temporarily storing frequently accessed data in faster storage so that it can be retrieved quickly.

Redis is a popular caching technology.

### **How does caching work?**

Suppose a user requests product ID 101.

Application

Redis Cache

Cache Hit

Return cached data

Cache Miss

MongoDB

Fetch and cache data

1. Application checks Redis.
2. If the product exists, return it directly. This is called a cache hit.
3. If the product does not exist, fetch it from MongoDB. This is called a cache miss.
4. Store the fetched product in Redis.
5. Return the product to the user.

The next time someone requests the same product, Redis can provide it without querying MongoDB.

### **Why is Redis fast?**

Redis primarily stores data in RAM, making data retrieval very fast compared to many traditional database operations.

### **Distributed Caching**

Suppose you have multiple application servers.

If every server maintains its own cache, each server may contain different or outdated data.

Instead, all application servers can access a shared Redis cache.

Load Balancer

App 1

App 2

Shared Redis Cache

MongoDB

Now all application servers can access the same cached data.

### **Cache Invalidation**

Suppose a product's price changes from ₹500 to ₹700 in MongoDB.

But Redis still contains ₹500.

Users may receive outdated information.

Cache invalidation means removing or updating cached data when the original data changes.

This keeps cached information more consistent with the database.

## **7. Content Delivery Network (CDN)**

Suppose your website is hosted in India, and a user from the USA visits it.

Your website contains images, videos, CSS and JavaScript files.

The user's browser needs to download these files from India. Because of geographical distance and network conditions, loading may be slow.

The solution is a CDN.

A Content Delivery Network is a collection of geographically distributed servers that store copies of website content.

Examples include Cloudflare and Amazon CloudFront.

Original Server

CDN Network

IndiaCDN server

Users

USACDN server

Users

EuropeCDN server

Users

### **How does it work?**

Suppose your website has an image called product.jpg.

- An Indian user requests the image from a nearby CDN server.
- An American user requests the same image from a nearby US CDN server.

Users do not need to download the image directly from your original server every time.

### **What does a CDN serve?**

- Images.
- Videos.
- CSS files.
- JavaScript files.
- Fonts.

CDNs mainly serve static content. Personalized database queries generally require communication with the backend.

### **Advantages**

- Faster content delivery.
- Reduces traffic on the original server.
- Improves user experience.
- Handles large amounts of static-content traffic.

## **8. Multiple Data Centers**

Suppose your entire application runs inside one data center in India.

A data center is a physical facility containing servers, networking equipment and storage infrastructure.

What happens if there is:

- A major power failure?
- A network outage?
- A complete data center failure?

Your application may become unavailable worldwide.

The solution is to deploy your application in multiple geographical locations.

Users Worldwide

Global Routing

India Data Center

Application + Database

USA Data Center

Application + Database

Indian users can access the Indian data center, while American users can access the US data center.

If the Indian data center fails, traffic can be redirected to the US data center, provided the necessary failover systems are in place.

### **Advantages**

- Better availability.
- Disaster recovery.
- Lower geographical latency.
- Protection against regional failures.

### **Challenges**

- How will databases synchronize?
- Which data center will handle writes?
- How will conflicting updates be prevented?
- How will traffic be redirected during failures?

Simply deploying two data centers does not automatically guarantee consistency or failover.

## **9. Database Sharding**

Suppose your application has 100 million users, and all user records are stored in one MongoDB database.

As data increases:

- Storage requirements increase.
- Queries may become expensive.
- Database resources become a bottleneck.

Replication distributes read traffic, but replicas still contain copies of the same data.

The solution is sharding.

Sharding means dividing a large database into smaller databases called shards. Each shard stores a different portion of the data.

Application

Shard Router

Shard 1

Users 1–100

Shard 2

Users 101–200

Shard 3

Users 201–300

### **How does it work?**

Suppose we have 300 users.

- Shard 1: Users 1–100.
- Shard 2: Users 101–200.
- Shard 3: Users 201–300.

If user 150 requests their profile, the shard router identifies Shard 2 and retrieves the information from there.

### **Shard Key**

A shard key is the field used to determine where a particular record should be stored.

Examples:

- userId.
- Region.
- customerId.

Choosing a good shard key is important.

If most requests go to one shard, that shard becomes overloaded. This is called a hotspot.

### **Advantages**

- Distributes data across multiple databases.
- Handles larger datasets.
- Improves storage scalability.
- Distributes database workload.

### **Replication vs Sharding**

| Replication                      | Sharding                                  |
| -------------------------------- | ----------------------------------------- |
| Creates copies of data           | Divides data                              |
| Mainly improves read scalability | Improves storage and workload scalability |
| Replicas contain the same data   | Shards contain different data             |

## **10. Messaging Queues**

Suppose a user signs up on your website.

After signup, your backend needs to:

1. Save user information.
2. Send a welcome email.
3. Generate a PDF.
4. Send a notification.

Sending an email takes 3 seconds, and generating a PDF takes another 4 seconds.

If everything happens synchronously, the user must wait several seconds before receiving a response.

The solution is a messaging queue.

A messaging queue allows the backend to submit tasks that background workers process separately.

Popular technologies include RabbitMQ, Apache Kafka and AWS SQS.

User Signup

Application Server

Message Queue

Background Worker

Send Email

Generate PDF

Notification

### **How does it work?**

1. User signs up.
2. Backend saves user information in the database.
3. Backend adds an email-sending task to the queue.
4. Backend immediately responds that signup was successful.
5. A background worker picks up the task.
6. The worker sends the welcome email.

The user does not need to wait for the email to be sent.

### **Important Concepts**

1\. Producer: Creates and sends messages to the queue. For example, your Node.js backend.

2\. Queue: Temporarily stores messages until they are processed.

3\. Consumer or Worker: Receives and processes messages. For example, a background email worker.

4\. Asynchronous Processing: Tasks execute independently of the user's request-response cycle.

### **Advantages**

- Faster API responses.
- Background task processing.
- Better handling of sudden traffic spikes.
- Application components become less tightly coupled.

All these techniques solve different scalability problems. Load balancers distribute requests, replication distributes reads, sharding divides data, caching reduces database queries, CDNs deliver content faster, and messaging queues handle background tasks.