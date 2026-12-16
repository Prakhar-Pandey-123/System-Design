# **Monolithic vs Microservices Architecture**

## **1. Introduction: Monolith vs Microservices**

Imagine you're building an e-commerce application with authentication, products, orders, payments and notifications. The question is: how should you organize its backend?

There are two approaches:

1. Monolithic Architecture
2. Microservices Architecture

The main difference is how we organize, manage and deploy different parts of our backend.

## **2. Monolithic Architecture**

A monolithic architecture means building the entire backend as one application.

For example, in a Node.js application, you might have separate modules for authentication, products, orders, payments and notifications. They can have different folders and files, but everything belongs to the same project.

This architecture has three important characteristics:

- Single Codebase: All modules exist inside one project.
- Single Entry Point: Generally, one main application starts the entire backend. Requests such as `/users`, `/products` and `/orders` are routed to their respective modules.
- Tightly Coupled Modules: Modules may depend on each other's internal functions and implementation. For example, if the Order module directly uses internal functions of the Payment module, changing those functions might break the Order module.

A monolith is not necessarily badly designed. You can organize modules properly and maintain clear boundaries inside one application.

## **3. Disadvantages of Monolithic Architecture**

As an application grows, some problems can appear.

1\. Single Point of Failure: If the entire application crashes because of a serious bug or resource exhaustion, all its features may become unavailable. However, running multiple instances behind a load balancer can improve availability.

2\. Deployment Bottleneck: Suppose you make a small change in the Notification module. You generally need to build and deploy the entire application again, even though other modules haven't changed.

3\. Individual Scaling Challenges: Suppose the Product module receives 50,000 requests per minute, while Authentication receives only 1,000. Ideally, you would want to allocate more resources to Products. But because everything is deployed together, you generally need to scale the entire application, which can waste resources.

## **4. Microservices Architecture**

Instead of building one large backend, we divide the application into smaller, independent applications called services.

For example:

- User Service → Authentication and user management.
- Product Service → Product information.
- Order Service → Order management.
- Payment Service → Payment processing.
- Notification Service → Sending notifications.

Each service has a specific responsibility and can be developed, tested, deployed and scaled independently.

The important characteristics are:

1\. Loose Coupling: Services communicate through defined interfaces such as REST APIs, gRPC or messaging systems. For example, the Order Service requests product information from the Product Service without knowing how it internally stores or retrieves that information.

2\. Independent Deployment: If you fix a bug in Payment Service, you only need to deploy that service. Other services don't need to be redeployed.

3\. Database per Service: Generally, each service owns its own database and data. For example, User Service manages User DB, Product Service manages Product DB and Order Service manages Order DB. Other services must request data through APIs instead of directly accessing another service's database.

The databases don't necessarily need separate physical servers; they can share infrastructure while maintaining separate ownership.

Important: Microservices don't necessarily run on tiny machines, and monoliths don't necessarily run on one machine. A monolith can run on multiple servers, and different microservices can have different resource requirements.

## **5. Converting a Monolith into Microservices**

Suppose your e-commerce application started as a monolith. Over time, it became large, deployments became difficult, multiple teams started working on it, and certain modules started receiving heavy traffic.

You decide to migrate to microservices. Should you rewrite everything from scratch? Generally, no. A safer approach is gradual migration.

First, understand your existing application:

- Identify all modules.
- Understand their dependencies.
- Identify shared database tables.
- Find modules that receive heavy traffic or require frequent changes.

Then identify which modules would actually benefit from independent deployment or scaling.

For example, you might extract Notification Service first, followed by Payment Service and Product Service.

After extracting a module, establish communication between the old monolith and the new service using APIs or messaging systems. Gradually redirect the relevant requests to the new service while the monolith continues handling the remaining functionality.

This migration approach is closely related to the Strangler Pattern.

## **6. Important Concepts in Microservices Migration**

### **A. API Contracts**

When two services communicate, they need agreed-upon rules.

For example, Order Service needs product information from Product Service.

An API contract defines:

- Which endpoint is available?
- What data should be sent?
- What response will be returned?
- What happens if something fails?

Common communication methods include REST (HTTP requests), gRPC (efficient service-to-service communication) and message queues (asynchronous communication).

### **B. Canary Deployment**

Problem: Suppose you develop a new version of Payment Service. Deploying it to everyone immediately is risky because it might contain bugs.

Solution: Canary Deployment.

You initially send a small percentage of traffic to the new version.

For example:

- Old version (V1): 95% traffic.
- New version (V2): 5% traffic.

You monitor errors and performance. If everything works correctly, gradually increase traffic to V2. If something goes wrong, redirect traffic back to V1.

This reduces the risk of releasing a faulty version.

### **C. Strangler Pattern**

Problem: Completely replacing a large monolith at once is risky.

Solution: Gradually replace its functionality with independent services.

For example, initially all product requests go to the monolith. You create a new Product Service and redirect product-related requests to it. Other requests continue going to the monolith.

You repeat this process until the required functionality has been migrated and the old monolith can eventually be retired.

Think of it as replacing an old building room by room instead of demolishing the entire building at once.

## **7. Saga Pattern: Managing Transactions Across Services**

This is an important concept because microservices generally have separate databases.

Imagine a customer purchases a product. The process involves:

1. Order Service creates an order.
2. Payment Service charges the customer.
3. Inventory Service reduces the stock.
4. Notification Service sends confirmation.

Now suppose payment succeeds, but Inventory Service fails to update the stock.

The customer has been charged, but the order cannot be fulfilled.

In a traditional single-database transaction, we can use rollback to undo changes. But across multiple independent databases, there is no simple transaction that automatically rolls everything back.

Solution: Saga Pattern.

Saga divides a large business transaction into smaller local transactions. If a later step fails, previously completed steps can be reversed through compensating actions.

Example:

- Order Service → Create order.
- Payment Service → Charge customer.
- Inventory Service → Stock update fails.
- Payment Service → Refund customer.
- Order Service → Cancel order.

The compensating actions reverse the business effects rather than literally deleting transaction history.

Two ways to implement Saga:

- Choreography: Services communicate through events. Each service reacts to events and performs its own work.
- Orchestration: A central coordinator tells different services which step to perform.

## **8. Outbox Pattern: Reliable Event Publishing**

Problem: Suppose Order Service creates an order and needs to publish an `OrderCreated` event so Notification Service can send a confirmation.

But imagine the order is saved successfully in the database and the application crashes before publishing the event.

Now the order exists, but Notification Service never receives the event.

Solution: Outbox Pattern.

Instead of saving the order and publishing the event as two unrelated operations, we save both the order and an event record in an Outbox table within the same database transaction.

The process:

1. Create an order.
2. Save an `OrderCreated` event in the Outbox table.
3. Both database operations succeed or fail together.
4. A background publisher reads pending events from the Outbox table.
5. It publishes them to a message broker.
6. Notification Service receives the event.

Even if the application crashes after saving the order, the event remains stored and can be published later.

Important: Events can sometimes be published more than once. Therefore, consumers should be idempotent, meaning processing the same event multiple times should not create duplicate effects.

## **9. Observability: Monitoring Microservices**

In a monolith, investigating a problem generally involves looking at one application.

But in microservices, a single request might travel through multiple services:

User → API Gateway → Order Service → Payment Service → Notification Service.

Suppose payment fails. How do you identify where the problem occurred?

This is where observability helps us understand what's happening inside the system.

It has three major components:

- Logs: Records of what happened inside a service.
- Metrics: Numerical measurements such as CPU usage, request count and error rate.
- Traces: Track a request as it travels across multiple services, helping identify where delays or failures occurred.

Tools such as Prometheus, Grafana and Jaeger help with monitoring and observability.

## **10. Quick Revision**

| Concept              | Meaning                                                                        |
| -------------------- | ------------------------------------------------------------------------------ |
| Monolith             | Entire backend deployed as one application.                                    |
| Microservices        | Backend divided into independent services.                                     |
| Tight Coupling       | Modules depend heavily on each other's implementation.                         |
| Loose Coupling       | Services communicate through defined interfaces.                               |
| Database per Service | Each service owns its data.                                                    |
| API Contract         | Rules defining communication between services.                                 |
| Canary Deployment    | Release a new version to a small percentage of traffic first.                  |
| Strangler Pattern    | Gradually replace a monolith with microservices.                               |
| Saga Pattern         | Manage transactions across services using local and compensating transactions. |
| Outbox Pattern       | Reliably publish events associated with database transactions.                 |
| Observability        | Understand system behaviour using logs, metrics and traces.                    |

The overall idea is simple:

- Monolith vs Microservices → How should we structure our backend?
- Migration → How do we gradually move from one architecture to another?
- API Contracts → How do services communicate?
- Canary Deployment → How do we safely release new versions?
- Strangler Pattern → How do we replace an existing monolith?
- Saga Pattern → How do we manage transactions across multiple databases?
- Outbox Pattern → How do we ensure important events are not lost?
- Observability → How do we identify problems across multiple services?

One final thing to remember: Microservices are not automatically better than monoliths. They introduce network failures, deployment complexity, monitoring requirements and distributed transaction problems. For smaller applications, a well-structured monolith is often the better starting point.