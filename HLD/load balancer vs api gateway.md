# **1. API Gateway Introduction**

### **First, what problem are we solving?**

Imagine you're building an e-commerce application like Amazon using microservices.

You have different services:

- User Service – handles user profiles.
- Auth Service – handles login and registration.
- Product Service – handles products.
- Order Service – handles orders.
- Payment Service – handles payments.

Now imagine your frontend directly communicates with every service.

[Customizable Frontends | Axinom](https://images.openai.com/static-rsc-4/2LpsVQVAaOjZi2G6QDEApzOR8OE1mwuq4g7jWTYSrAWP9mtA2ac3IUFDw-mZ3t4Zj-oHgZ6iS-xpUnPEqaCnI5_6J4NAk-Rlk4kjv_kw1GWQWpy2LwtjZjudjCn66KmlzNE7Me_cPGlEIp2GYyWU0SbHFlPMfoQA_uIlT4L59ng?purpose=inline)

[axinom.com](https://www.axinom.com/media/mosaic/customizable-frontends?utm_source=chatgpt.com)

This creates problems:

1. The frontend needs to know the addresses of all services.
2. Every service needs to handle authentication separately.
3. If service addresses change, the frontend may need updates.
4. Managing communication becomes complicated.

### **Solution: API Gateway**

An API Gateway is a single entry point between the client and your backend microservices.

[Top Microservices Interview Questions and Answers for Experienced Professionals | by Ramesh Fadatare | JavaGuides | Medium](https://images.openai.com/static-rsc-4/IjP_VkDbFk3vXDrjTxu1pdNXDGQ7JyKJDyOWtSi5n1YKE-7CboVUzBILeHGezcNGgOg8fctwy25Do1PgXxq1me6jOC5wbyBkU56gRbp2SvdfM07OwzBsilCAAIxWOi-A3J5BpBfQhFGM2nI10kIhRQP1lhLKJnIQagDxK6iDctg?purpose=inline)

[medium.com](https://medium.com/javaguides/top-microservices-interview-questions-and-answers-for-experienced-professionals-5bd957c143ea?utm_source=chatgpt.com)

The client sends requests to the API Gateway, and the gateway decides which microservice should handle the request.

For example:

| Request     | API Gateway routes to |
| ----------- | --------------------- |
| `/login`    | Auth Service          |
| `/products` | Product Service       |
| `/orders`   | Order Service         |
| `/payment`  | Payment Service       |

Think of the API Gateway as a receptionist in an office.

You tell the receptionist what you need, and they direct you to the appropriate department.

That's exactly what an API Gateway does.

# **2. API Composition**

### **What problem are we solving?**

Imagine a user opens their Amazon profile dashboard.

The frontend needs three things:

1. User details from User Service.
2. Recent orders from Order Service.
3. Payment information from Payment Service.

Without API Composition, the frontend might have to make three separate requests.

### **Solution: API Composition**

The API Gateway can collect information from multiple microservices and combine their responses into one response.

[Microservices Aggregator Pattern in Java: Building Efficient Composite Services in Java | Java Design Patterns](https://images.openai.com/static-rsc-4/vPjJuLz96cYnS8Q4BGjZpYXquQGAjRixjSMgllHki8jBXiyf1Y5l9dc_kQHu3aqY_ZjquGElSh-ThW2fYy-r2QV9b5Rod2qDeXNBqdL9HvZer3naj_PTrQ_MgAn5rzfiRJD4kgD5X9_PXwqLrAoE-4ONlnUuC-WUtsZekdG9pPc?purpose=inline)

[java-design-patterns.com](https://java-design-patterns.com/patterns/microservices-aggregrator/?utm_source=chatgpt.com)

For example:

The frontend makes just one request:

`GET /dashboard`

The API Gateway:

1. Requests user details from User Service.
2. Requests recent orders from Order Service.
3. Requests payment information from Payment Service.
4. Combines all three responses.
5. Sends one combined response to the frontend.

This is called API Composition.

Important: API Composition is not mandatory functionality of every API Gateway. Some architectures implement it through a separate aggregation service or backend-for-frontend (BFF).

# **3. Role of API Gateway in Authentication and Authorization**

First, understand the difference.

- Authentication: Who are you?
- Authorization: What are you allowed to do?

### **What problem are we solving?**

Imagine your application has 10 microservices.

If every service independently implements authentication, you end up duplicating a lot of logic.

### **Solution: API Gateway**

The API Gateway can handle common authentication checks before forwarding requests.

Example:

A user sends a request to:

`GET /orders`

Along with the request, they send a JWT token.

The API Gateway:

1. Checks whether the token exists.
2. Verifies the token's signature and validity.
3. Extracts information such as user ID and role.
4. Forwards the request to Order Service.

Now, consider authorization.

Suppose you have two roles:

- Admin
- Normal User

An admin can access `/admin/dashboard`, but a normal user cannot.

The API Gateway can check the user's role and reject unauthorized requests.

However, individual microservices should also enforce their own important authorization rules.

For example, Order Service must ensure that a user cannot access another user's order simply by changing the order ID.

So remember:

- API Gateway can handle common authentication and authorization checks.
- Microservices should enforce business-specific permissions and security rules.

# **4. Service Discovery**

### **First, what problem are we solving?**

Imagine your Payment Service is running on three instances:

- Payment Instance 1: `192.168.1.10`
- Payment Instance 2: `192.168.1.11`
- Payment Instance 3: `192.168.1.12`

Now imagine Instance 1 crashes.

How will the API Gateway know that Instance 1 is no longer available?

Also, what happens when you add a fourth instance?

You don't want to manually update the addresses everywhere.

### **Solution: Service Discovery**

Service Discovery is a mechanism that helps services find the available instances of other services.

A Service Registry maintains information about service instances.

[Microservices Patterns: Service Discovery Patterns | Cloud Native Daily](https://images.openai.com/static-rsc-4/JtoHQNbzkL2H9VF8cVA1i8bhNaADvkX0eKljEvQf9i4J6Mxzowoq0a4GdtbkS0uI-Gh4DptKRx-4UP4GZdK_8X0HKIm_0VOPBKzOIblmpFHVM_omfdCPhsfZfC2ERrddcz6SLvtiPtaSZg7ZH-A8Ev_fsqi16Fw443keqHCSkDA?purpose=inline)

[medium.com](https://medium.com/cloud-native-daily/microservices-patterns-part-03-service-discovery-patterns-97d603b9a510?utm_source=chatgpt.com)

For example:

The Payment Service registers its instances with the Service Registry.

The registry maintains something like:

| Service | Instance   | Status  |
| ------- | ---------- | ------- |
| Payment | Instance 1 | Healthy |
| Payment | Instance 2 | Healthy |
| Payment | Instance 3 | Down    |

When the API Gateway needs to communicate with Payment Service, it can discover the healthy instances through the registry.

If a new instance is added, it can register itself automatically.

If an instance crashes, health checks can detect the failure and remove it from the available instances.

Examples of service discovery solutions include Consul, Eureka and Kubernetes service discovery.

# **5. Load Balancer Introduction**

### **First, what problem are we solving?**

Imagine your e-commerce application suddenly becomes popular.

Your Payment Service receives 10,000 requests per second.

But you have only one Payment Service instance.

That single instance may become overloaded.

### **Solution: Load Balancer**

Instead of running one instance, run multiple instances of the same service.

For example:

- Payment Instance 1
- Payment Instance 2
- Payment Instance 3

A Load Balancer distributes incoming requests among these instances.

[That One Diagram You Must Always Make in a System Design Interview](https://images.openai.com/static-rsc-4/2q0BWOGwLlRLzlcoMiKdmrbdWy64_0YZx-IbTzFlOZvedve94nB0OQ7SDtmCuvpN4APj2v43jzvm572DFo1JxmfawBKR-7dcp8Ap6k_8oBlMt6-hrFsHjx32lM3DvgCyXwdaH9MWgMXfR-tWd3BbdrD8H6GXEqmcUCa4GHsbELw?purpose=inline)

[designgurus.substack.com](https://designgurus.substack.com/p/that-one-diagram-you-must-always?utm_source=chatgpt.com)

For example:

Suppose 300 requests arrive.

A simple round-robin load balancer might distribute them like this:

| Instance   | Requests |
| ---------- | -------- |
| Instance 1 | 100      |
| Instance 2 | 100      |
| Instance 3 | 100      |

This is just an example. Actual distribution depends on the algorithm and server capacity.

Common load-balancing algorithms:

- Round Robin: Sends requests one by one to each instance.
- Least Connections: Sends requests to the instance with the fewest active connections.
- Weighted Round Robin: Gives more requests to more powerful instances.

A load balancer can also perform health checks and avoid sending traffic to unhealthy instances.

# **6. API Gateway vs Load Balancer**

This is one of the most important distinctions.

Both handle incoming traffic, but they solve different problems.

Imagine you have these microservices:

- Auth Service
- Product Service
- Order Service
- Payment Service

And each service has three instances.

[Introduction to API Gateway - What It Is and How It Differs from Load Balancing | HatfLabs - Where Ideas Meet Innovation](https://images.openai.com/static-rsc-4/eWD0jNnoP6gjWCfaFfUFUvvytUqcQlBUagFJFV0GOOUFmtjEum-ToYVTO5R5xV1rqBYHfoqgBJuERGqtdwYQWzgU9CRhZhqlV9_ZqGczBDXZNH4qsZOgdQatrEcm9xuqn5DuCqqGr0G2JpgDczP26tkuoGJCaYTwvDyXOrvGvoQ?purpose=inline)

[yasir.com.pk](https://www.yasir.com.pk/blog/system-design/api-gateway/introduction-to-api-gateway-what-it-is-and-how-it-differs-from-load-balancing?utm_source=chatgpt.com)

| API Gateway                             | Load Balancer                                              |
| --------------------------------------- | ---------------------------------------------------------- |
| Routes requests to the correct service. | Distributes requests among instances of a service.         |
| Works at the API/service level.         | Works at the traffic distribution level.                   |
| Can handle authentication.              | Usually focuses on distributing traffic and health checks. |
| Can perform API composition.            | Does not generally perform API composition.                |
| Can apply rate limiting.                | Can distribute traffic based on algorithms.                |

Let's understand with a simple example.

A user sends:

`GET /products`

Step 1: API Gateway decides that the request should go to Product Service.

Step 2: Load Balancer decides which Product Service instance should handle the request.

For example:

- Product Instance 1
- Product Instance 2
- Product Instance 3

The API Gateway answers:

"Which service should handle this request?"

The Load Balancer answers:

"Which instance of that service should handle this request?"

That's the fundamental difference.

# **7. Scalability of API Gateway**

### **What problem are we solving?**

Till now, we have discussed scaling microservices.

But what if your API Gateway itself becomes overloaded?

Suppose millions of users send requests through one API Gateway instance.

That single gateway can become a bottleneck or single point of failure.

### **Solution: Multiple API Gateway Instances**

Instead of running one API Gateway, run multiple instances.

[Configure API Gateway high availability](https://images.openai.com/static-rsc-4/qU6cMik-RZ_sIded5iGnXeW0k7cQp8umDzM6dSDoq3Nxa3uRWgNikVzueMbHdMMTzSB3FWrIGLZlxykFdia_797Wn8Ejy5MLt1lIrJ61t8jn8Lstm4qdnD8WYHW_oZkC1xXUb_34bu2-JOM3KyXzZkHXpJasFtaGpx7XAtGGOxM?purpose=inline)

[docs.oracle.com](https://docs.oracle.com/cd/E55956_01/doc.11123/administrator_guide/content/high_availability.html?utm_source=chatgpt.com)

For example:

- API Gateway Instance 1
- API Gateway Instance 2
- API Gateway Instance 3

An external Load Balancer distributes incoming requests among these gateway instances.

If Gateway 1 crashes, traffic can be sent to Gateway 2 and Gateway 3.

This is called horizontal scaling.

Important point:

API Gateway itself is not necessarily a single server. It can be deployed as multiple instances.

# **8. Availability Zones and Regions**

This is important when building large-scale applications.

First, understand the problem.

Imagine your application runs on servers in one data center.

What if that entire data center experiences a power failure or network outage?

Your application might become unavailable.

To solve this, cloud providers organize their infrastructure into Regions and Availability Zones.

### **Region**

A Region is a geographical area where a cloud provider operates its infrastructure.

For example:

- Mumbai Region
- Hyderabad Region
- Singapore Region

### **Availability Zone (AZ)**

An Availability Zone is an isolated infrastructure location within a Region.

A Region generally contains multiple Availability Zones.

[Plan de Recuperación de Desastre (DRP)](https://images.openai.com/static-rsc-4/gBbvZOtzBGx78kwrdgOjf6Z0B6HnREqWY6TeSlcS0YiiGAfnRHyTIAEOgnbHvvFwWWmoDTReLqvuz3GiBENaVNgRzMBT5vQukMPd2XUH0m_RSLbfiUokY9bfu-drm9Wb0O5Onc6U4RKfAF6hITeeecfaJkDekRKjWPp4Eci1ZsU?purpose=inline)

[deyel.com](https://www.deyel.com/doc/Deyel/planderecuperaciondedesastre.html?utm_source=chatgpt.com)

For example:

**Mumbai Region**

**AZ 1**

Running

- API Gateway
- Payment Service
- Order Service

**AZ 2**

Running

- API Gateway
- Payment Service
- Order Service

Both availability zones belong to the same geographical region.

If AZ 1 goes down, AZ 2 can continue handling traffic.

What if the entire Mumbai Region goes down?

You can have another deployment in Hyderabad Region.

This provides protection against larger regional failures.

Remember:

- Availability Zones protect against data-center-level failures.
- Regions protect against regional-level failures.

# **9. DNS Load Balancer**

Now let's understand how traffic can be distributed between geographical locations.

### **What problem are we solving?**

Imagine your application has users from two Indian states:

- Uttar Pradesh
- Maharashtra

Your application runs in two regions:

- Mumbai Region
- Hyderabad Region

You want users to reach an appropriate region instead of sending everyone to the same location.

### **Solution: DNS Load Balancing**

First, understand DNS.

When you enter:

`www.amazon.com`

Your browser needs to find the IP address associated with that domain.

DNS (Domain Name System) helps resolve domain names into IP addresses.

DNS Load Balancing takes this further.

It can return different IP addresses based on factors such as:

- User's geographical location.
- Server health.
- Traffic distribution policies.
- Latency.

[DNS-based traffic routing for global application deployment | Google Cloud Blog](https://images.openai.com/static-rsc-4/mMU4hViSQmflXmmTI-ZC5dTJI1sqY5jFDLwS6x5CwQszmClMYCrdYEY0SdpGgl1_VJisfEb1N_x04seQ1XWucMyTBnutcXm0bWnNX4sdfmx9Ypzb_ZaWy2WwcseyQ1HlNCWbYeen7IGLvc-3E-TDLJrTpoAyAsaJPnpE-Vb3Hew?purpose=inline)

[cloud.google.com](https://cloud.google.com/blog/products/networking/dns-based-traffic-routing-for-global-application-deployment?utm_source=chatgpt.com)

Let's take our example:

| User location | DNS directs traffic to |
| ------------- | ---------------------- |
| Uttar Pradesh | Hyderabad Region       |
| Maharashtra   | Mumbai Region          |

This is an illustrative routing policy, not a guarantee that these are always the closest regions.

DNS-based geographical routing can help users connect to an appropriate region.

Important: DNS does not distribute every individual API request. It generally resolves a domain to an endpoint, and the client can reuse that resolution.

# **10. Interaction Between API Gateway, Service Discovery and Load Balancer**

Now let's combine what we have learned.

Imagine you have an e-commerce application with two regions:

- Mumbai Region
- Hyderabad Region

Each region has its own API Gateway and microservices.

Inside each region, Payment Service has three instances.

[High-Level Design (HLD) for a Food Delivery App | by Code Cheseddam | Medium](https://images.openai.com/static-rsc-4/KsCMVR0z12aAX1q-c27FfihMP22tQ5xRdURt_7etvSgVL0np3J4aAecOq1T5y-OsSFPeePWcKWlKUDTbmT4tmM9crThP1o0xJ5YEvU06n7T1t3jFUg28Dln70g0xkDWY0qbEqdueNklTNNeeNIrzs_NWYgwnkxSnJ23mtMdW-OI?purpose=inline)

[medium.com](https://medium.com/%40code.cheseddam/high-level-design-hld-for-a-food-delivery-app-3bdd9dd9a72d?utm_source=chatgpt.com)

Let's understand the complete request flow.

Suppose a user from Maharashtra wants to make a payment.

Step 1: DNS Load Balancer

The user enters your application URL.

DNS resolves the domain and directs the user towards the Mumbai Region.

Step 2: Regional Load Balancer

The Mumbai Region has multiple API Gateway instances.

The regional Load Balancer chooses a healthy API Gateway instance.

Step 3: API Gateway

The API Gateway receives the request.

It verifies authentication and determines that the request should go to Payment Service.

Step 4: Service Discovery

The API Gateway needs to find available Payment Service instances.

It gets their healthy addresses from Service Discovery.

Step 5: Internal Load Balancer

Traffic is distributed among available Payment Service instances.

For example:

- Payment Instance 1
- Payment Instance 2
- Payment Instance 3

Step 6: Response

The selected Payment Service instance processes the request and sends the response back through the API Gateway to the user.

This is the complete interaction.

# **11. Traffic Routing During Component Failure**

Now let's understand what happens when something crashes.

Using the same two-region architecture:

- Mumbai Region
- Hyderabad Region

### **Case 1: One Payment Service instance crashes**

Suppose Mumbai has three Payment Service instances.

Instance 1 crashes.

**Mumbai – Payment Service**

Instance 1

Down

Instance 2

Healthy

Instance 3

Healthy

Service Discovery or the load balancer's health checks detect the failure.

New requests are routed to Instance 2 or Instance 3.

### **Case 2: API Gateway instance crashes**

Suppose Mumbai has three API Gateway instances.

Gateway 1 crashes.

The external Load Balancer detects that Gateway 1 is unhealthy and stops sending traffic to it.

Requests go to Gateway 2 and Gateway 3.

### **Case 3: Entire Availability Zone crashes**

Suppose Mumbai has two AZs.

- AZ 1
- AZ 2

If AZ 1 crashes, traffic is routed to healthy infrastructure in AZ 2.

### **Case 4: Entire Mumbai Region crashes**

Now things become more serious.

Suppose the entire Mumbai Region becomes unavailable.

The global DNS/load-balancing system detects the regional failure and directs new connections towards the Hyderabad Region.

[DNS Failover Routing — Network Diagram | Diagrams.so](https://images.openai.com/static-rsc-4/XEeDzfWTYzRO3q_OESpTXslqhDG-XGjsgBuVK8Hz2VDgCftjWkGW5dZijV3nKI8J_sbANMEUAdXUcGu0BrgcHong4RaeGwFsXK9vDH2y0KyQgoyA_noYqjOfw8KgxTG50KYGIdpLU4vC5UtzTMe-kp3dk-__b-TiJXFYbE2jPhE?purpose=inline)

[diagrams.so](https://diagrams.so/d/dns-failover-routing?utm_source=chatgpt.com)

This is called Regional Failover.

Important: This requires the Hyderabad Region to have the necessary services, capacity and data availability. Merely having another region does not automatically guarantee failover.

Also, existing connections may break during a failure, and some requests may need to be retried safely.

# **12. Handling Millions of Requests**

Let's imagine your application becomes extremely popular.

You receive millions of requests per minute.

How do you handle them?

You don't solve this problem by buying one extremely powerful server.

You distribute the workload across multiple layers.

[Building a Backend Server with Golang and the Gin Framework | by Mrunmayee Dhapre | Medium](https://images.openai.com/static-rsc-4/W7OSn6jfZJqYexw6txjOCSsGjYgewrHst6wZqsSY-PKDRa2gWOoAoQjh-Mtxw7tyOQfCbbJhjJFqIo-vS2cSeq0SyfMID57DmmzIC33NNWpWEeZA66iaubsX7vh-xRn3eyBnEylnHpt1HiQO299Uh9CDsiO3LLmGuE3xzHPqpqA?purpose=inline)

[medium.com](https://medium.com/%40mrunmayee.dhapre/building-a-backend-server-with-golang-and-the-gin-framework-ca2cc3eb3721?utm_source=chatgpt.com)

Here's how:

1\. DNS Load Balancing: Directs users towards appropriate geographical regions.

2\. Regional Load Balancer: Distributes traffic among multiple API Gateway instances.

3\. API Gateway Scaling: Runs multiple gateway instances to handle incoming requests.

4\. Service Discovery: Maintains information about available service instances.

5\. Internal Load Balancing: Distributes requests among instances of individual microservices.

6\. Horizontal Scaling: Automatically adds more instances when traffic increases.

7\. Caching: Stores frequently requested data so that every request doesn't need to reach the database.

8\. Database Scaling: Uses techniques like read replicas, partitioning and sharding when needed.

9\. Message Queues: Handles background or asynchronous work without making every request wait for all processing to finish.

The main idea is:

Instead of making one server handle millions of requests, distribute the workload across many servers and regions.

# **13. Which Comes First: API Gateway or Load Balancer?**

This is a common interview question.

The answer is: It depends on the architecture, but a common production architecture puts a Load Balancer before the API Gateway.

Why?

Because the API Gateway itself can have multiple instances.

Imagine:

[Introduction to Microservices Architecture Patterns](https://images.openai.com/static-rsc-4/dYKogZd3_YVprbNFmWS_dVMfdQwu2TVpUALk0lqp0q8L0Q69jlG26wqgk6OiDsNTTPDcS1xkpx3hbleXkmRfTuYhCFA-ZkwmxekcZzn-JB0s3BAXLpZHo7iebNtNXFK1C6kFhTXHKhn4PCGlbHu-X5TjO5wkwUV0bSBkepSs50I?purpose=inline)

[vaibhavsahu.in](https://vaibhavsahu.in/introduction-to-microservices-architecture-patterns?utm_source=chatgpt.com)

The flow is:

1. Client sends a request.
2. DNS resolves the application domain.
3. External Load Balancer receives traffic.
4. External Load Balancer chooses an API Gateway instance.
5. API Gateway identifies the target microservice.
6. Service Discovery helps locate healthy instances.
7. Internal Load Balancer selects the microservice instance.
8. Microservice processes the request.

So:

**Client**

**DNS**

**External Load Balancer**

**API Gateway Instances**

Gateway 1

Gateway 2

Gateway 3

**API Gateway routes to the required service**

**Service Discovery + Internal Load Balancing**

**Microservice Instances**

However, this is not a universal rule.

Some API Gateway products already provide load-balancing functionality, and some architectures use cloud load balancers, reverse proxies or gateway-managed routing differently.

# **Final revision: Understand the responsibility of each component**

| Component              | Main responsibility                                                       |
| ---------------------- | ------------------------------------------------------------------------- |
| DNS                    | Converts domain names into IP addresses/endpoints.                        |
| DNS Load Balancer      | Directs users towards appropriate regions/endpoints.                      |
| External Load Balancer | Distributes traffic among API Gateway instances.                          |
| API Gateway            | Routes requests to appropriate microservices.                             |
| Authentication         | Verifies who the user is.                                                 |
| Authorization          | Checks what the user can access.                                          |
| API Composition        | Combines responses from multiple services.                                |
| Service Discovery      | Finds available instances of services.                                    |
| Internal Load Balancer | Distributes requests among instances of a microservice.                   |
| Availability Zone      | Provides infrastructure isolation and failure protection within a region. |
| Region                 | Provides geographical infrastructure separation and regional failover.    |

The most important thing to remember:

- DNS decides where geographically the user should connect.
- External Load Balancer decides which API Gateway instance receives the request.
- API Gateway decides which microservice should handle the request.
- Service Discovery helps locate available instances of that microservice.
- Internal Load Balancer decides which instance handles the request.
