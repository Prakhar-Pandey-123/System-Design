# **1. Introduction to Monolith vs Microservices**

Imagine you're building an e-commerce application. It has several features:

- User authentication
- Product management
- Orders
- Payments
- Notifications
- Reviews

The question is: how should we organize the backend?

There are two popular architectural approaches:

1. Monolithic Architecture
2. Microservices Architecture

The main difference is how we organize and deploy different parts of our application.

# **2. Monolithic Architecture**

A monolithic architecture means building the entire backend application as one unified application.

For example, you build authentication, products, orders, payments and notifications inside one Node.js backend.

[What to use? Monolithic or Microservices? | by Helani Seekkubadu | Medium](https://images.openai.com/static-rsc-4/ezp_647jrRf5-Uu6JB0MSZe45-nYDU5XxFEIOm4FbA-uF_heqYTlGYkdsDNwI1svP5VELQ4JMDQqQbKdEv813gPV4jOhMcM6vgKsckvZrK6Bx7KykpyhyWUdV-zNfgmzhCxlrqqVQPKTzkAmpsCWW_XdRMyOq8Mfmw7l_Wi7c3E?purpose=inline)

[medium.com](https://medium.com/%40udarahseekku/what-to-use-monolithic-or-microservices-11ec2690d262?utm_source=chatgpt.com)

### **A. Single Codebase Definition**

All the modules of your application exist inside one codebase (one project).

For example:

- Auth module handles authentication.
- Product module handles products.
- Order module handles orders.
- Payment module handles payments.

They might have separate folders and files, but they're part of the same application.

If you want to make changes to the payment module, you work inside the same project.

### **B. Single Entry Point**

Your application generally has one main application entry point.

For example, when you start your Express backend, it starts the entire application.

All requests enter through the same backend application, which then routes them to the appropriate module.

For example:

- `/api/users` → User module
- `/api/products` → Product module
- `/api/orders` → Order module

### **C. Tightly Coupled Modules**

This means different modules are closely connected and may depend on each other's internal implementation.

For example:

Suppose the Order module directly depends on the internal functions of the Payment module.

If you make significant changes to the Payment module, you might accidentally break the Order module.

This makes independent development and modification more difficult.

Note: Not every monolith is poorly designed. You can have a well-structured monolith with properly separated modules.

# **3. Disadvantages of Monolith**

Why do companies sometimes move from monolithic architecture to microservices?

Let's understand the problems.

### **A. Single Point of Failure**

Imagine your entire e-commerce backend is running as one application.

Now suppose a serious bug or resource exhaustion causes the application to crash.

Your authentication, products, orders and payments may all become unavailable together.

This is a potential single point of failure.

However, it's not guaranteed that every monolith has only one running instance. You can run multiple instances behind a load balancer to improve availability.

### **B. Deployment Bottleneck**

Suppose you have 10 modules in your application.

You make a small change in the notification module.

Even though you only changed notifications, you generally need to build and deploy the entire application again.

As the application grows, deployments become more complicated.

Also, changes made by different teams can interfere with each other.

### **C. Individual Scaling Challenges**

Suppose your application has:

- Authentication: 1,000 requests/minute.
- Products: 50,000 requests/minute.
- Orders: 5,000 requests/minute.

Your product module receives significantly more traffic.

Ideally, you would want to allocate more resources only to the product module.

But in a traditional monolith, the modules are deployed together.

You generally scale the entire application, even though only one module needs additional resources.

This can waste resources.

# **4. Microservices Architecture**

Now imagine splitting that same e-commerce application into independent applications.

Instead of one backend, you create multiple smaller backend services.

[Microservices Best Practices. The Microservices Architecture is an… | by Semaphore | Medium](https://images.openai.com/static-rsc-4/VZihaQ0RHrlkFuO2u-5hKkU21RDp5UNQJSrPjw7BxbZhzkmyma7w_c24EVkeBitXYBuJcbGQl8L8BSEY8lXDt8DmAGzu_TjRcTAbtEggV2-LVtqh3-B7yIfyAIXJXAKfIOvFj7BdnmDuvokq4IQPE5W5zKTSlrfJJ1KS7Qw8D6k?purpose=inline)

[semaphoreci.medium.com](https://semaphoreci.medium.com/microservices-best-practices-eacd67b40680?utm_source=chatgpt.com)

For example:

- User Service
- Product Service
- Order Service
- Payment Service
- Notification Service

Each service handles a specific business responsibility.

### **A. Definition and Concept**

Microservices architecture means dividing a large application into smaller, independent services.

Each service:

- Has its own responsibility.
- Can be developed independently.
- Can be deployed independently.
- Can communicate with other services.

For example, if you want to change payment functionality, you only need to work on the Payment Service.

You don't necessarily need to modify or redeploy the Product Service or User Service.

### **B. Loosely Coupled Services**

In microservices, services communicate through well-defined interfaces, generally APIs or messaging systems.

They don't need to know each other's internal implementation.

For example:

Suppose the Order Service needs product information.

It sends a request to the Product Service through an API.

The Product Service returns the required information.

The Order Service doesn't need to know how the Product Service internally stores or retrieves that information.

This is loose coupling.

### **C. Independent Build, Run, Test and Deployment**

This is one of the biggest advantages of microservices.

Each service can have its own development and deployment lifecycle.

For example:

- Payment Service can be developed independently.
- Product Service can be tested independently.
- Notification Service can be deployed independently.

Suppose you fix a bug in the Payment Service.

You only need to build, test and deploy that service.

Other services don't need to be redeployed.

### **D. Dedicated Database per Service**

In microservices, each service generally owns its own database and data.

For example:

| Service         | Database   |
| --------------- | ---------- |
| User Service    | User DB    |
| Product Service | Product DB |
| Order Service   | Order DB   |
| Payment Service | Payment DB |

Why?

Because if all services directly access the same database tables, they become dependent on each other's database structure.

For example, changing the Users table might break multiple services.

With database-per-service, each service controls its own data.

If the Order Service needs user information, it communicates with the User Service rather than directly accessing its database.

Important: Dedicated database doesn't necessarily mean a separate physical database server. Different services can use separate databases or logical database instances on shared infrastructure.

# **5. Common Misconceptions**

### **A. Monoliths Run on a Single Machine**

This is incorrect.

A monolithic application can run on multiple machines or multiple instances.

For example, you can deploy the same monolithic backend on five servers behind a load balancer.

It's still a monolith because the application is developed and deployed as one unit.

### **B. Microservices Always Run on Tiny Machines**

Also incorrect.

Microservices don't mean every service must run on a small machine.

A Payment Service might require more resources than the Notification Service.

You can allocate resources according to each service's requirements.

The main difference is independent services, not machine size.

# **6. Monolith to Microservice Conversion Strategy**

Suppose your e-commerce application started as a monolith.

Over time:

- The application became very large.
- Multiple development teams started working on it.
- Deployments became difficult.
- Some modules started receiving significantly more traffic.

You decide to move towards microservices.

But should you rewrite the entire application from scratch?

Generally, no.

A safer approach is gradual migration.

### **A. Migration Process Overview**

Instead of converting everything at once, you gradually extract individual modules from the monolith and turn them into independent services.

For example:

Initially:

[Monolithic vs. Microservices Architectures](https://images.openai.com/static-rsc-4/oxt940Uy2PRomOqPnz9pD4W-ytujEGhd-ZbX4sc6-FH2m64LhxgCeVEvZBCd5hyZ6U5GKId_gfqITKGvCh6StXjiMRRWDYiFEdjGZxrqkiIfh4AuLWXnhP4iZVo6qbQbBFVeCnRnBpLBaxIaeZOHZlB2PKspMUarzBXlSsxtKSI?purpose=inline)

After migration:

[How to Innovate With Microservices (Part 3) | Insurance Thought Leadership](https://images.openai.com/static-rsc-4/SOYnY3NMvFssKl9oj1WGNAF1IUagtqteHulCtClLLa_3hd3nFjmkVYZlQiypLJ38H6g26jvywADVgCqJhjnD7dhMK-MFF_cFeKG4OU9aPzdXUk_jMlLhn1TCGzCJsvZtvNXSr84I9P5MFmWkQdvC7e4paEE_8lxVex2IMcMpvIM?purpose=inline)

You might first extract the Notification module, then Payment, then Product, and so on.

The old monolith continues handling the remaining functionality.

### **B. Key Migration Principles**

Some important principles:

1. Don't migrate everything at once. Gradually extract services.
2. Identify modules that genuinely benefit from independent deployment or scaling.
3. Maintain communication between old and new systems.
4. Avoid breaking existing functionality.
5. Monitor the new services carefully.
6. Have a rollback strategy if something goes wrong.

Remember: Microservices aren't automatically better than monoliths. They introduce additional complexity, including network communication, monitoring and distributed data management.

# **7. Step-by-Step Conversion Framework**

Let's understand how an actual migration might happen.

### **Step 1. Understand Your Monolith**

Before breaking your application into services, understand its existing structure.

Identify:

- What modules exist?
- Which modules depend on each other?
- Which modules share database tables?
- Which modules receive the most traffic?

For example, understand how your Order module interacts with Payment and Product modules.

You cannot safely separate modules without understanding their dependencies.

### **Step 2. Identify High-Impact Areas**

Don't randomly select modules for migration.

Identify modules that would benefit the most from becoming independent services.

For example:

Suppose your Product module receives very high traffic compared to other modules.

Extracting it might allow you to scale it independently.

Similarly, if your Notification module needs frequent updates, extracting it might allow independent deployment.

### **Step 3. Build API Contracts and Set Up Communication**

Now you've extracted a service.

But how will the old monolith and new service communicate?

Through APIs or messaging systems.

An API contract defines how two services communicate.

For example:

The Order Service needs product information.

You define:

- What endpoint is available?
- What data should be sent?
- What response will be returned?
- What happens when an error occurs?

You can use:

- REST APIs: Direct HTTP communication.
- gRPC: High-performance service-to-service communication.
- Message Queues: Asynchronous communication through messages.

The important thing is that services follow agreed communication rules.

### **Step 4. Module-by-Module Migration**

Now gradually move functionality from the monolith into independent services.

For example:

1. Extract Notification Service.
2. Extract Payment Service.
3. Extract Product Service.
4. Extract Order Service.

After extracting a module, redirect the relevant requests to the new service.

Continue until the desired parts of the monolith have been migrated.

### **Step 5. Monitoring and Observability**

Here's a problem.

In a monolith, if something goes wrong, you generally investigate one application.

But in microservices, a single user request might travel through five different services.

For example:

User → API Gateway → Order Service → Payment Service → Notification Service.

Suppose the payment process fails.

How will you identify which service caused the problem?

This is where observability becomes important.

It involves three major concepts:

- Logs: Records of what happened inside a service.
- Metrics: Numerical measurements such as CPU usage, request count and error rate.
- Traces: Help track a request as it travels across multiple services.

Tools such as Prometheus, Grafana and Jaeger help with monitoring and observability.

### **Step 6. Scaling and Optimization**

Once services are independent, you can optimize them separately.

For example:

- Product Service receives heavy traffic → Add more instances.
- Notification Service receives less traffic → Keep fewer instances.
- Payment Service needs better reliability → Improve its redundancy and monitoring.

You can also introduce caching, load balancing and other optimizations where necessary.

# **8. Traffic and Transaction Management**

These are important concepts in real-world microservices architecture.

They solve problems related to deployment, gradual migration and communication between distributed services.

### **A. Canary Deployment**

Problem:

Suppose you've developed a new version of the Payment Service.

You don't know whether it will work correctly in production.

Deploying it to all users immediately is risky.

Solution: Canary Deployment.

You release the new version to a small percentage of users first.

For example:

**Canary deployment example**

Old version (V1)

# **95%**

New version (V2)

# **5%**

Illustrative traffic distribution

You monitor the new version.

If everything works correctly, gradually increase traffic to V2.

If something goes wrong, redirect traffic back to V1.

This reduces the risk of deploying new versions.

### **B. Strangler Design Pattern**

Problem:

You have a huge monolithic application, and you want to migrate it to microservices.

Completely replacing it at once is risky.

Solution: Strangler Pattern.

You gradually replace individual functionalities of the monolith with new services.

For example:

Initially, all product requests go to the monolith.

You create a new Product Service.

Now, you redirect product-related requests to the new Product Service while other requests continue going to the monolith.

Gradually, you migrate more modules until the old monolith is no longer needed.

[How to Modernize Legacy Systems Without Breaking Them- Using the Strangler Fig Pattern | by Kalyani Dagde | Javarevisited | Medium](https://images.openai.com/static-rsc-4/04p1iH72RPuOXMb1nmBp9fXka_OGA1ctlH9d_bKtFYDnY7_GaDOhKPZDhG2VvVMB4-HfI5YOHsLUAyex9mpltr1QL6NG79AAienNzEH8wvzCWEFjP2mPzk-D1PEbtzW_2DGHvx2i8KO6bO_pdDpymCsffbn39qnSuc3mPsepqNg?purpose=inline)

[medium.com](https://medium.com/javarevisited/how-to-modernize-legacy-systems-without-breaking-them-using-the-strangler-fig-pattern-68c68a790628?utm_source=chatgpt.com)

Think of it as replacing an old building room by room instead of demolishing the entire building at once.

### **C. Saga Design Pattern for Transactions**

This is a particularly important concept.

First, understand the problem.

Suppose a user purchases a product.

The process involves multiple services:

1. Order Service creates an order.
2. Payment Service processes the payment.
3. Inventory Service reduces the stock.
4. Notification Service sends a confirmation.

Now imagine payment succeeds, but the inventory update fails.

What happens?

The user has been charged, but the order cannot be fulfilled.

In a traditional database transaction, you might use rollback to undo changes.

But in microservices, each service has its own database. There is no simple single database transaction that can roll back all services together.

Solution: Saga Pattern.

Saga breaks a large transaction into smaller local transactions.

Each service completes its own transaction.

If a later step fails, previously completed steps can be compensated through corresponding actions.

Example:

**Successful flow**

1. Order Service → Create order.
2. Payment Service → Charge payment.
3. Inventory Service → Reduce stock.
4. Order Service → Confirm order.

**If inventory update fails**

1. Payment was already successful.
2. Compensating action → Refund payment.
3. Compensating action → Cancel order.

System returns to a consistent business state

These compensating actions don't literally erase history. They perform new transactions that reverse the business effect.

Two common ways to implement Saga are:

- Choreography: Services coordinate by publishing and reacting to events.
- Orchestration: A central coordinator tells services which step to perform.

### **D. Outbox Pattern for Data Consistency**

Problem:

Suppose the Order Service creates an order in its database.

After creating the order, it needs to publish an event saying:

"Order Created".

Another service, such as Notification Service, listens for this event.

But imagine:

1. The order is successfully saved in the database.
2. The application crashes before publishing the event.

Now the order exists, but other services never receive the notification.

This creates inconsistency.

Solution: Outbox Pattern.

Instead of saving the order and publishing the event as two unrelated operations, you save both the order and an event record in an Outbox table in the same database transaction.

[A Guide To Event-Driven Architectural Patterns](https://images.openai.com/static-rsc-4/SSw3SvjX59qd8gSrqKtC61C8GNZoYatybiGyTArbi2HBt1fWCNQbdWpD5UCHltXzJXzLxG8h5Pg2J1mK9X6QTMt-MKz0TangUmuV6oMT4fbrw5wAZyf3ZBt_9Vp14xyn4Irr91dxds6a5qxOgjrroEFT7VJJ_hdSHQt8jX9Ga7Q?purpose=inline)

[blog.bytebytego.com](https://blog.bytebytego.com/p/a-guide-to-event-driven-architectural?utm_source=chatgpt.com)

A separate process (Outbox Publisher/Relay) reads pending events from the Outbox table and publishes them to a message broker.

For example:

1. Save order in the database.
2. Save `OrderCreated` event in the Outbox table.
3. Both operations succeed or fail together.
4. Background publisher reads the Outbox event.
5. Publishes it to a message broker.
6. Notification Service receives the event.

Even if the application crashes after saving the order, the event remains in the Outbox table and can be published later.

Important: Events might be published more than once, so consumers should ideally be idempotent (processing the same event multiple times shouldn't create duplicate effects).

# **9. Quick Revision**

Here is what you should remember from this entire topic.

| Concept                 | What it means                                                              |
| ----------------------- | -------------------------------------------------------------------------- |
| Monolith                | Entire backend developed and deployed as one application.                  |
| Single Codebase         | All modules exist in one project.                                          |
| Single Entry Point      | One main application entry point.                                          |
| Tightly Coupled         | Modules depend heavily on each other's implementation.                     |
| Single Point of Failure | One failure can affect the entire application.                             |
| Deployment Bottleneck   | Small changes may require deploying the entire application.                |
| Individual Scaling      | Difficult to scale only one module independently.                          |
| Microservices           | Application divided into independent services.                             |
| Loose Coupling          | Services communicate through defined interfaces.                           |
| Independent Deployment  | Each service can be deployed separately.                                   |
| Database per Service    | Each service owns and manages its data.                                    |
| Canary Deployment       | Release a new version to a small percentage of traffic first.              |
| Strangler Pattern       | Gradually replace a monolith with microservices.                           |
| Saga Pattern            | Manage distributed transactions using local and compensating transactions. |
| Outbox Pattern          | Reliably publish events associated with database transactions.             |
| Observability           | Understand system behaviour through logs, metrics and traces.              |

## **What I want you to understand overall**

These concepts are connected:

- Monolith vs Microservices → How do we structure our backend?
- Migration Strategy → How do we move from one architecture to another?
- API Contracts → How do different services communicate?
- Canary Deployment → How do we safely release new versions?
- Strangler Pattern → How do we gradually replace an existing monolith?
- Saga Pattern → How do we manage transactions across services?
- Outbox Pattern → How do we reliably publish events?

