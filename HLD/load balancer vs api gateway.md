# **API Gateway, Load Balancing, Service Discovery & High Availability**

### **1. API Gateway**

Imagine you are building an e-commerce application like Amazon using microservices. You have separate services for authentication, users, products, orders and payments. Now imagine your frontend has to communicate directly with all these services.

This creates problems. The frontend needs to know the address of every service, handle communication with each one, and manage authentication separately. If a service's address changes, you might also need to update your frontend.

To solve this problem, we use an API Gateway. It acts as a single entry point between the frontend and all backend microservices. The frontend sends every request to the API Gateway, and the gateway forwards it to the appropriate service.

For example, `/login` goes to Auth Service, `/products` goes to Product Service, `/orders` goes to Order Service, and `/payment` goes to Payment Service.

Think of it like a receptionist in an office. You tell the receptionist what you need, and they direct you to the correct department. Similarly, an API Gateway receives requests and routes them to the correct microservice.

### **2. API Composition**

Suppose a user opens their Amazon dashboard. The frontend needs three things: user details from User Service, recent orders from Order Service and payment information from Payment Service.

Without API Composition, the frontend has to make three separate API requests and combine the results itself.

API Composition solves this problem. The API Gateway (or a separate aggregation service) communicates with multiple microservices, collects their responses and combines them into one response.

For example, the frontend makes just one request: `GET /dashboard`. The gateway fetches user details, orders and payment information, combines everything and returns a single response.

This reduces the number of requests the frontend needs to make and simplifies frontend code. However, API Composition is not compulsory in every API Gateway architecture.

### **3. Authentication and Authorization**

Before understanding how an API Gateway handles security, understand two terms.

Authentication means verifying who you are. For example, checking whether a user's login credentials or JWT token are valid.

Authorization means checking what you are allowed to access. For example, an admin can access the admin dashboard, but a normal user cannot.

Suppose you have 10 microservices. If every service independently implements all common authentication logic, you end up duplicating the same code.

An API Gateway can handle common authentication checks. For example, when a user requests `/orders`, the gateway checks their JWT token, verifies its signature and validity, extracts information such as user ID and role, and forwards the request.

It can also perform basic authorization checks, such as preventing normal users from accessing admin routes.

However, microservices must still enforce important business-specific permissions. For example, Order Service must ensure that a user cannot access another user's order simply by changing the order ID. So, the gateway handles common security checks, while individual services protect their own data and business rules.

### **4. Service Discovery**

Imagine your Payment Service has three running instances on different IP addresses. Now suppose one instance crashes. How will the API Gateway know which instances are still available? What happens when you add another instance?

Manually updating IP addresses everywhere would be difficult.

Service Discovery solves this problem. It helps services find available instances of other services.

A Service Registry maintains information about running service instances and their health status. For example, it might contain three Payment Service instances, where two are healthy and one is down.

When the API Gateway needs to communicate with Payment Service, it gets the available instances from the registry. If a new instance starts, it can register itself. If an instance crashes, health checks can detect the failure and stop treating it as available.

Examples include Consul, Eureka and Kubernetes Service Discovery.

### **5. Load Balancer**

Imagine your application becomes popular and Payment Service receives 10,000 requests per second. If you have only one Payment Service instance, it might become overloaded and slow down or crash.

Instead of running one instance, you can run multiple instances of the same service. A Load Balancer distributes incoming requests among these instances.

For example, if 300 requests arrive and you have three equally capable instances, a simple Round Robin algorithm might distribute 100 requests to each instance.

Common load-balancing algorithms include:

- Round Robin: Sends requests one by one to each instance.
- Least Connections: Sends requests to the instance having the fewest active connections.
- Weighted Round Robin: Sends more requests to powerful instances and fewer to weaker ones.

A load balancer can also perform health checks and avoid sending requests to unhealthy instances.

### **6. API Gateway vs Load Balancer**

Both handle incoming traffic, but their responsibilities are different.

An API Gateway decides which microservice should handle a request, whereas a Load Balancer decides which instance of that microservice should handle it.

For example, a user sends `GET /products`.

First, the API Gateway identifies that the request belongs to Product Service. Then, the Load Balancer selects one of the available Product Service instances.

Remember: API Gateway answers "Which service?" and Load Balancer answers "Which instance?"

An API Gateway can also handle authentication, rate limiting and API composition, while a Load Balancer mainly focuses on distributing traffic and checking server health.

### **7. Scalability of API Gateway**

Until now, we have discussed scaling microservices. But what if the API Gateway itself becomes overloaded?

Suppose millions of users send requests through a single API Gateway instance. That gateway can become a bottleneck and a single point of failure.

The solution is to run multiple API Gateway instances instead of just one. An external Load Balancer distributes incoming traffic among these gateway instances.

For example, if Gateway 1 crashes, the Load Balancer detects its failure and sends new requests to Gateway 2 and Gateway 3.

This is called horizontal scaling, where we increase capacity by adding more instances instead of making one server more powerful.

### **8. Availability Zones and Regions**

Imagine your entire application runs in one data center. What happens if that data center experiences a power failure or network outage? Your application might become unavailable.

Cloud providers solve this problem using Regions and Availability Zones.

A Region is a geographical area where a cloud provider operates its infrastructure. For example, Mumbai, Hyderabad and Singapore are different geographical regions.

An Availability Zone (AZ) is an isolated infrastructure location within a region. A region generally contains multiple availability zones.

For example, Mumbai Region might have AZ 1 and AZ 2, both running your API Gateway and microservices.

If AZ 1 goes down, AZ 2 can continue handling requests.

If the entire Mumbai Region goes down, you can have another deployment in Hyderabad Region.

Remember: Availability Zones protect against data-center-level failures, while Regions protect against larger geographical failures.

### **9. DNS Load Balancing**

Imagine your application has users across India and runs in two regions: Mumbai and Hyderabad. You want users to connect to an appropriate region instead of sending everyone to the same location.

First, understand DNS. When you enter `www.amazon.com`, your browser needs to find the IP address associated with that domain. DNS (Domain Name System) converts domain names into IP addresses.

DNS Load Balancing takes this further. It can return different IP addresses depending on the user's geographical location, server health, latency or traffic policies.

For example, DNS might direct users from Maharashtra to Mumbai Region and users from Uttar Pradesh to Hyderabad Region.

This helps users connect to an appropriate region and can improve response times.

One important thing: DNS does not distribute every individual API request. It resolves a domain to an endpoint, and the client can reuse that resolution.

### **10. Interaction Between API Gateway, Service Discovery and Load Balancer**

Now combine everything.

Suppose your application runs in Mumbai and Hyderabad Regions. Each region has its own API Gateway and microservices. Payment Service has three instances in Mumbai.

A user from Maharashtra wants to make a payment.

First, DNS directs the user towards Mumbai Region. Then, the regional Load Balancer selects a healthy API Gateway instance. The API Gateway receives the request, verifies authentication and identifies Payment Service as the target.

Next, Service Discovery provides the addresses of healthy Payment Service instances. The internal Load Balancer selects one of those instances.

Finally, that Payment Service instance processes the payment and sends the response back through the API Gateway to the user.

### **11. Traffic Routing During Component Failure**

Let's understand what happens when different components crash.

If one Payment Service instance crashes, health checks detect the failure and new requests are sent to the remaining healthy instances.

If one API Gateway crashes, the external Load Balancer detects it and sends traffic to other healthy gateway instances.

If an entire Availability Zone crashes, traffic is routed to healthy infrastructure in another AZ within the same region.

If the entire Mumbai Region crashes, the global DNS or load-balancing system can direct new connections towards Hyderabad Region. This is called Regional Failover.

However, Hyderabad must already have the required services, capacity and data availability. Simply having another region does not guarantee automatic failover.

### **12. Handling Millions of Requests**

When an application becomes extremely popular, we cannot depend on one powerful server to handle everything. Instead, we distribute the workload across multiple layers.

DNS Load Balancing directs users towards appropriate geographical regions. A Regional Load Balancer distributes traffic among API Gateway instances. Multiple API Gateway instances handle incoming requests, while Service Discovery maintains information about available microservices.

Internal Load Balancers distribute requests among service instances. Horizontal Scaling automatically adds more instances when traffic increases.

We also use caching to avoid repeatedly fetching frequently requested data from databases, database replication and sharding to handle large amounts of data, and Message Queues to process background tasks asynchronously without making users wait.

The main idea is to distribute work across multiple servers and regions rather than depending on one server.

### **13. Which Comes First: API Gateway or Load Balancer?**

A common production architecture places an external Load Balancer before the API Gateway.

Why? Because the API Gateway itself can have multiple instances and needs traffic distribution.

The request flow is:

1. Client sends a request.
2. DNS resolves the application domain.
3. External Load Balancer receives traffic.
4. It selects a healthy API Gateway instance.
5. API Gateway identifies the target microservice.
6. Service Discovery finds healthy instances.
7. Internal Load Balancer selects a microservice instance.
8. The microservice processes the request.

This is a common architecture, not a universal rule. Some API Gateway products already provide load-balancing functionality.

### **Final Revision: Responsibility of Each Component**

| Component              | Responsibility                                   |
| ---------------------- | ------------------------------------------------ |
| DNS                    | Converts domain names into IP addresses.         |
| DNS Load Balancer      | Directs users towards appropriate regions.       |
| External Load Balancer | Distributes traffic among API Gateway instances. |
| API Gateway            | Routes requests to appropriate microservices.    |
| Authentication         | Verifies who the user is.                        |
| Authorization          | Checks what the user can access.                 |
| API Composition        | Combines responses from multiple services.       |
| Service Discovery      | Finds available service instances.               |
| Internal Load Balancer | Distributes requests among service instances.    |
| Availability Zone      | Protects against data-center-level failures.     |
| Region                 | Protects against regional failures.              |

The most important distinction to remember:

- DNS decides which geographical region the user connects to.
- External Load Balancer decides which API Gateway instance receives the request.
- API Gateway decides which microservice handles the request.
- Service Discovery finds available instances of that microservice.
- Internal Load Balancer decides which particular instance handles the request.