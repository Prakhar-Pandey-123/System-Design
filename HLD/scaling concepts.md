# **1. Need for Scaling**

First, imagine you build a MERN application like an online shopping website.

Initially:

- 100 users visit your website.
- Your server handles all requests easily.
- Everything works smoothly.

But gradually:

- 10,000 users start visiting.
- 50,000 users start searching for products.
- Thousands of users place orders simultaneously.

Now your server starts becoming slow or may even crash.

Why does this happen?

Every server has limited resources:

- CPU: Processes requests.
- RAM: Stores temporary data.
- Network: Handles incoming and outgoing traffic.
- Storage: Stores application data.

When requests exceed the server's capacity, performance decreases.

Solution: Scaling.

Scaling means increasing your application's capacity so it can handle more users and requests.

There are two main types:

1. Vertical Scaling (Scale Up)
   - Increase the resources of an existing server.
   - Example: Upgrade from 8 GB RAM to 32 GB RAM.
   - Easy to implement but has hardware limits.
2. Horizontal Scaling (Scale Out)
   - Add more servers to handle requests.
   - Example: Instead of one application server, use four application servers.
   - Better for handling large traffic and improving availability.

```
Vertical Scaling

  Small Server
      |
      v
  Powerful Server


Horizontal Scaling

  Server 1
  Server 2
  Server 3
  Server 4
```

# **2. Single Server Architecture**

Let's start with the simplest architecture.

Suppose you build an application using MERN.

You have:

- React: Frontend.
- Node.js + Express: Backend.
- MongoDB: Database.

Initially, everything runs on one server.

Architecture:

```
        Users
          |
          v
   +----------------+
   |    Server      |
   |                |
   |  React         |
   |  Node + Express|
   |  MongoDB       |
   |                |
   +----------------+
```

How does it work?

1. User opens your website.
2. Frontend sends an API request.
3. Backend processes the request.
4. Backend communicates with MongoDB.
5. Database returns the data.
6. Backend sends the response to the frontend.

Problem with this architecture:

Imagine 50,000 users start using your application.

- Backend consumes more CPU and RAM.
- Database operations also consume resources.
- Both compete for the same server resources.
- If the server crashes, the entire application goes down.

This architecture is suitable for small applications but becomes difficult to scale.

# **3. Separating Application and Database Servers**

Problem with the previous architecture:

Your application and database share the same server.

Suppose:

- Node.js needs CPU and RAM to process requests.
- MongoDB also needs CPU and RAM to execute queries.

Both compete for resources.

This can reduce performance.

Solution: Separate the application server and database server.

Architecture:

```
           Users
             |
             v
     +---------------+
     | Application   |
     | Server        |
     |               |
     | Node + Express|
     +---------------+
             |
             | Database Queries
             |
             v
     +---------------+
     | Database      |
     | Server        |
     |               |
     | MongoDB       |
     +---------------+
```

How does it work?

1. User sends a request.
2. Application server processes it.
3. Application server communicates with the database server.
4. Database returns the required data.
5. Application server sends the response.

Advantages:

- Application and database have separate resources.
- We can upgrade them independently.
- Database can have more RAM and storage.
- Application server can focus on processing requests.

Example:

If your application needs more processing power, upgrade the application server without changing the database server.

Important: Separating servers does not automatically make the application faster. It gives us better resource management and independent scaling.

# **4. Multiple Application Servers and Load Balancers**

Problem:

Even after separating the database, we still have only one application server.

What if 100,000 users send requests simultaneously?

That single application server may become overloaded.

Solution: Create multiple application servers.

But now we have another problem.

If users send requests, which server should handle them?

We need a Load Balancer.

A Load Balancer distributes incoming requests among multiple application servers.

Architecture:

```
              Users
                |
                v
       +----------------+
       | Load Balancer  |
       +----------------+
          /     |     \
         /      |      \
        v       v       v
     +------+ +------+ +------+
     | App 1| | App 2| | App 3|
     +------+ +------+ +------+
         \       |       /
          \      |      /
           v     v     v
          +------------+
          |  Database  |
          +------------+
```

How does it work?

Suppose 900 requests arrive.

The load balancer distributes them:

- App 1 receives 300 requests.
- App 2 receives 300 requests.
- App 3 receives 300 requests.

This is just an example; actual distribution depends on the load-balancing algorithm.

Common algorithms:

1. Round Robin:
   - Sends requests one by one to each server.
   - App 1 → App 2 → App 3 → App 1.
2. Least Connections:
   - Sends requests to the server having the fewest active connections.
3. IP Hash:
   - Uses the client's IP address to select a server.

Another important concept: Health Checks.

Suppose App 2 crashes.

The load balancer detects that App 2 is unhealthy and stops sending requests to it.

This improves availability.

Advantages:

- Handles more traffic.
- Prevents one server from becoming overloaded.
- Improves availability.
- We can add more application servers whenever required.

# **5. Database Replication (Master-Slave Architecture)**

Problem:

Now imagine we have three application servers but only one database.

```
       Load Balancer
        /    |    \
      App1  App2  App3
        \    |    /
         Database
```

Suppose 100,000 users are browsing products.

Most operations are read operations:

- View products.
- View profiles.
- View order history.
- Search products.

All these read requests go to the same database.

The database may become overloaded.

Solution: Database Replication.

Replication means creating copies of a database and keeping their data synchronized.

Traditionally, this architecture is called Master-Slave. Modern terminology often uses Primary-Replica.

Architecture:

```
          Application
               |
         +-----+------+
         |            |
       WRITE         READ
         |            |
         v            v
      +------+     +------+
      |Primary|--->|Replica|
      | DB    |    | DB 1  |
      +------+    +------+
         |
         | Replication
         v
      +--------+
      |Replica |
      | DB 2   |
      +--------+
```

How does it work?

Primary database:

- Handles write operations.
- INSERT, UPDATE, DELETE.

Replica databases:

- Handle read operations.
- SELECT.

Example:

Suppose a user updates their profile.

1. Update request goes to the primary database.
2. Primary updates the user's information.
3. Changes are replicated to replica databases.
4. Future read requests can be served by replicas.

Important concept: Replication Lag.

Replication may not happen instantly.

Suppose a user changes their name to Rahul.

Immediately after the update, a replica might still contain the old name.

This is called replication lag.

Advantages:

- Distributes read traffic.
- Reduces pressure on the primary database.
- Improves read scalability.
- Replicas can help with availability and recovery.

# **6. Caching (Distributed Cache)**

Problem:

Imagine 10,000 users search for the same product.

Every request goes to MongoDB.

```
Users
  |
  v
Application
  |
  v
MongoDB
```

But why should we query the database 10,000 times for information that rarely changes?

This wastes database resources.

Solution: Caching.

Caching means temporarily storing frequently accessed data in faster storage so we can retrieve it quickly.

A popular caching technology is Redis.

Architecture:

```
           Application
                |
                v
           +---------+
           |  Redis  |
           |  Cache  |
           +---------+
                |
          Cache Miss
                |
                v
           +---------+
           | MongoDB |
           +---------+
```

How does it work?

Suppose a user requests product ID 101.

Step 1: Application checks Redis.

Step 2: If product exists in Redis, return it.

This is called Cache Hit.

Step 3: If product doesn't exist in Redis, fetch it from MongoDB.

This is called Cache Miss.

Step 4: Store the fetched product in Redis.

Step 5: Return the product to the user.

Now, when another user requests the same product, Redis can return it without querying MongoDB.

Why is Redis fast?

Redis primarily stores data in RAM, whereas databases often involve more complex storage and query operations.

What is Distributed Caching?

Suppose you have multiple application servers.

If every server maintains its own cache, each server may have different cached data.

Instead, we can use one shared Redis instance accessible by all application servers.

```
       Load Balancer
        /        \
       v          v
     App 1       App 2
       \          /
        \        /
         v      v
        +--------+
        | Redis  |
        +--------+
             |
             v
          MongoDB
```

Now all application servers can access the same cache.

Important: Cache Invalidation.

Suppose product price changes from ₹500 to ₹700.

But Redis still contains ₹500.

Users may receive outdated information.

Therefore, we must update or invalidate the cached data when the original data changes.

# **7. Content Delivery Network (CDN)**

Problem:

Suppose your website is hosted in India.

A user from the USA visits your website.

Your website contains:

- Images.
- Videos.
- CSS files.
- JavaScript files.

The user's browser needs to download these files from your server in India.

Because of geographical distance and network conditions, loading can be slower.

Solution: CDN.

A Content Delivery Network is a collection of geographically distributed servers that store copies of static website content.

Examples: Cloudflare, Amazon CloudFront.

Architecture:

```
              Website
                 |
                 v
                CDN
          /      |      \
         v       v       v
       India    USA    Europe
        CDN     CDN      CDN
         |       |        |
         v       v        v
       Users   Users    Users
```

How does it work?

Suppose your website has an image called product.jpg.

1. User from India requests the image.
2. CDN serves it from a nearby CDN server.
3. User from the USA requests the same image.
4. CDN serves it from a nearby US server.

The user doesn't need to download the image directly from your original server every time.

Important:

CDN mainly serves static content:

- Images.
- CSS.
- JavaScript.
- Videos.
- Fonts.

It is not generally used to serve personalized database queries.

Advantages:

- Faster content delivery.
- Reduces traffic on the original server.
- Improves user experience.
- Helps handle large amounts of static-content traffic.

# **8. Multiple Data Centers**

Problem:

Suppose your entire application runs in one data center in India.

Your application servers, databases and other infrastructure are located there.

What if:

- A major power failure occurs?
- A network outage happens?
- The entire data center becomes unavailable?

Your application may become unavailable worldwide.

Solution: Multiple Data Centers.

A data center is a physical facility containing servers, networking equipment and storage infrastructure.

We can deploy our application in multiple geographical locations.

Architecture:

```
                 Users
                   |
                   v
             Global Routing
                   |
              +----+----+
              |         |
              v         v
          India DC    USA DC
              |         |
           App + DB  App + DB
```

How does it work?

Suppose users from India access the Indian data center, while users from the USA access the US data center.

If the Indian data center fails, traffic can be redirected to the US data center.

Advantages:

- Better availability.
- Disaster recovery.
- Reduced geographical latency.
- Protection against regional infrastructure failures.

Important:

Running multiple data centers introduces challenges.

For example:

- How do databases synchronize?
- Which data center handles writes?
- How do we prevent conflicting updates?
- How do we redirect traffic during failures?

Simply deploying two data centers does not automatically guarantee consistency or failover.

# **9. Database Sharding**

Problem:

Suppose your application has 100 million users.

All user records are stored in one MongoDB database.

As data increases:

- Database storage requirements increase.
- Queries may become expensive.
- Database resources become a bottleneck.

Replication helps distribute read traffic, but replicas still contain copies of the same data.

We need another approach.

Solution: Database Sharding.

Sharding means dividing a large database into smaller databases called Shards.

Each shard stores a different portion of the data.

Architecture:

```
             Application
                  |
                  v
             Shard Router
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Shard 1 Shard 2 Shard 3
        Users   Users   Users
        1-100   101-200 201-300
```

How does it work?

Suppose we have 300 users.

We divide them into three shards:

- Shard 1: Users 1–100.
- Shard 2: Users 101–200.
- Shard 3: Users 201–300.

Now suppose user 150 requests their profile.

The application uses the shard key (for example, user ID) to determine the correct shard.

It fetches the information from Shard 2.

What is a Shard Key?

A shard key is the field used to decide where a particular record should be stored.

Example:

- userId.
- region.
- customerId.

Important:

Choosing a good shard key is critical.

If most requests go to one shard, that shard becomes overloaded. This is called a Hotspot.

Advantages:

- Distributes data across multiple databases.
- Handles larger datasets.
- Improves storage scalability.
- Can distribute database workload.

Replication vs Sharding:

| Replication                    | Sharding                            |
| ------------------------------ | ----------------------------------- |
| Creates copies of data         | Divides data                        |
| Mainly helps read scalability  | Helps data and workload scalability |
| Replicas contain the same data | Shards contain different data       |

# **10. Messaging Queues**

Problem:

Imagine a user signs up on your website.

After signup, your application needs to:

1. Save user information.
2. Send a welcome email.
3. Generate a PDF.
4. Send a notification.

Suppose sending an email takes 3 seconds.

Generating a PDF takes another 4 seconds.

If your backend performs everything synchronously, the user may have to wait several seconds before receiving a response.

This creates a poor user experience.

Solution: Messaging Queues.

A messaging queue allows the application to send tasks to a queue, where background workers process them separately.

Popular technologies:

- RabbitMQ.
- Apache Kafka.
- AWS SQS.

Architecture:

```
              User
                |
                v
          +-----------+
          | App Server|
          +-----------+
                |
                v
          +-----------+
          |  Message  |
          |   Queue   |
          +-----------+
                |
                v
          +-----------+
          |  Worker   |
          +-----------+
                |
          +-----+------+
          |            |
          v            v
       Send Email   Generate PDF
```

How does it work?

1. User signs up.
2. Backend saves user information in the database.
3. Backend adds an email-sending task to the queue.
4. Backend immediately responds that signup was successful.
5. A background worker picks up the task.
6. Worker sends the welcome email.

The user doesn't need to wait for the email to be sent.

Important concepts:

1. Producer:
   - Creates and sends messages.
   - Example: Node.js backend.
2. Queue:
   - Temporarily stores messages until they are processed.
3. Consumer/Worker:
   - Receives and processes messages.
   - Example: Background email worker.
4. Asynchronous Processing:
   - Tasks execute independently of the user's request-response cycle.

Advantages:

- Faster API responses.
- Background task processing.
- Better handling of sudden traffic spikes.
- Application components become less tightly coupled.
