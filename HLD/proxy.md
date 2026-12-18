# **Proxy Servers, Reverse Proxy, Load Balancing and VPN**

## **1. Introduction to Proxy Servers (Forward Proxy)**
Suppose you are using your laptop to access YouTube. Normally, your laptop directly sends a request to YouTube's server.

But imagine a company with 500 employees that wants to control which websites employees can access. It can introduce a forward proxy between employees and the internet.

A forward proxy acts as a middleman between clients and the internet. Instead of communicating directly with websites, clients send their requests through the proxy.

## **2. Definition and Working of a Proxy Server**

A proxy server is an intermediary server that receives requests from clients, processes them according to predefined rules, and forwards them to the destination server.

Let's understand its working:

1. Your browser sends a request to the forward proxy.
2. The proxy checks whether the requested website is allowed.
3. If allowed, it forwards the request to the website's server.
4. The website processes the request and sends the response to the proxy.
5. The proxy forwards the response to your browser.

Therefore, communication happens through the proxy instead of directly between your browser and the destination server.

## **3. IP Anonymity for Clients**

An IP address is a network address used to identify and communicate with a device over a network.

When you directly visit a website, it can generally see your public IP address.

A forward proxy hides your original IP address from the destination website. When your request passes through the proxy, the website generally sees the proxy's IP address instead of your IP address.

Benefits:

- Privacy: Websites don't directly see your original IP.
- Access restrictions: A proxy in another region can help access certain region-restricted resources.
- Security: Your original network address is not directly exposed to destination websites.

Remember, hiding your IP doesn't mean complete anonymity. Websites can still identify you through cookies, accounts and browser fingerprints.

## **4. Access Control**

Suppose a company doesn't want its employees to access social media or gambling websites during working hours.

It can configure a forward proxy to control internet access.

Whenever an employee requests a website, the proxy checks its predefined rules.

For example:

- Google: Allowed.
- YouTube: Allowed.
- Facebook: Blocked.
- Gambling websites: Blocked.
- Company portal: Allowed.

Access control can be based on user identity, IP address, website category, time of access and company policies.

Therefore, a forward proxy acts as a centralized gatekeeper that controls which websites employees can access.

## **5. Request Grouping**

Suppose an organization has 1,000 employees accessing different websites and generating thousands of requests.

Without a centralized proxy, every employee's device communicates independently with external servers.

With a forward proxy, all these requests pass through a common intermediary.

This provides several benefits:

- The company can apply the same access-control rules to everyone.
- It can maintain centralized logs.
- It can manage and process requests from multiple users.
- It can reuse connections and cache content where supported.

Remember, request grouping means routing requests through a common intermediary. It doesn't mean combining multiple HTTP requests into one request.

## **6. Caching in Proxy Servers**

Caching means temporarily storing frequently requested content so that it can be reused instead of downloading it repeatedly.

Suppose 100 employees visit the same website and request the same image.

Without caching, the original server has to send that image 100 times.

With proxy caching:

1. The first employee requests an image.
2. The proxy doesn't have it, so it fetches it from the original server.
3. The proxy stores a copy of the image if caching is permitted.
4. The second employee requests the same image.
5. The proxy finds it in its cache and directly returns it.

Benefits:

- Reduces bandwidth consumption.
- Reduces repeated requests to original servers.
- Improves response time.
- Reduces server load.

However, private information and frequently changing content need special handling and should not be cached carelessly.

## **7. Definition and Working of Reverse Proxy**

Now imagine you are building an application like Amazon.

Your application has multiple backend services:

- Product Service
- User Service
- Order Service
- Payment Service

If millions of users access your application, exposing every backend server directly to the internet creates security and management problems.

The solution is a reverse proxy.

A reverse proxy sits in front of backend servers and receives incoming requests on their behalf.

Working:

1. A user sends a request to your application.
2. The request reaches the reverse proxy.
3. The reverse proxy examines the request.
4. It decides which backend service should handle it.
5. It forwards the request to that service.
6. The backend processes the request and sends the response through the reverse proxy.

Therefore, users communicate with the reverse proxy instead of directly communicating with individual backend servers.

## **8. Forward Proxy vs Reverse Proxy**

This is the most important difference between them.

| Forward Proxy                    | Reverse Proxy                              |
| -------------------------------- | ------------------------------------------ |
| Sits in front of clients.        | Sits in front of servers.                  |
| Represents clients.              | Represents backend servers.                |
| Controls outgoing requests.      | Manages incoming requests.                 |
| Hides client IP from websites.   | Hides backend server details from clients. |
| Example: Company internet proxy. | Example: Application entry point.          |

Remember:

- Forward Proxy: Client → Proxy → Internet.
- Reverse Proxy: Internet → Proxy → Backend Servers.

## **9. IP Anonymity for Servers**

Just like a forward proxy hides the client's IP address, a reverse proxy helps hide backend servers' IP addresses.

Suppose your application has three backend servers. You don't want external users to know their individual IP addresses.

You put a reverse proxy in front of them.

Now users communicate with the reverse proxy's public IP address, while the reverse proxy communicates with backend servers using their internal IP addresses.

Benefits:

- Backend infrastructure is less exposed.
- Attackers have fewer direct entry points.
- Backend servers can remain on private networks.
- Internal architecture is not directly revealed to users.

However, proper network configuration is also necessary. A reverse proxy alone cannot guarantee complete IP secrecy.

## **10. Load Balancing with Reverse Proxy**

Suppose your application receives one lakh requests per minute, but you have only one backend server.

That server may become overloaded because it has to handle every request.

The solution is to run multiple instances of your backend application.

For example, Server A, Server B and Server C.

A reverse proxy can distribute incoming requests among these servers. This process is called load balancing.

Common load-balancing algorithms:

- Round Robin: Sends requests to servers one by one in a cycle.
- Least Connections: Sends requests to the server currently handling the fewest active connections.
- Weighted Round Robin: Sends more requests to powerful servers and fewer to weaker servers.

Benefits:

- Prevents one server from becoming overloaded.
- Improves application performance.
- Supports horizontal scaling.
- Improves availability by avoiding unhealthy servers.

## **11. Protection Against DoS and DDoS Attacks**

Suppose your application normally receives 10,000 requests per minute. Suddenly, an attacker sends millions of requests, overloading your servers and preventing genuine users from accessing the application.

This is called a DoS (Denial of Service) attack.

When such an attack comes from multiple distributed devices or systems, it is called a DDoS (Distributed Denial of Service) attack.

A reverse proxy acts as the first layer of defense because incoming requests pass through it.

It can:

- Identify suspicious traffic patterns.
- Apply rate limiting to restrict excessive requests.
- Block known malicious IP addresses.
- Reject malformed or unwanted requests.
- Filter certain types of malicious traffic.

For example, if an IP sends 10,000 requests in one minute while the configured limit is 100, the reverse proxy can start rejecting its requests.

However, a reverse proxy alone cannot stop every DDoS attack. Large applications also use specialized DDoS protection services, CDNs and network-level filtering.

## **12. Proxy vs VPN**

Both proxy servers and VPNs can hide your original IP address from destination websites, but they work differently.

A proxy generally routes traffic from a particular application through an intermediary server. It can hide your IP, but it doesn't inherently encrypt all communication.

A VPN (Virtual Private Network) creates an encrypted tunnel between your device and the VPN server. It typically routes traffic from multiple applications through this tunnel.

| Feature           | Proxy                             | VPN                                   |
| ----------------- | --------------------------------- | ------------------------------------- |
| Hides original IP | Yes, generally                    | Yes                                   |
| Encrypts traffic  | Not inherently                    | Yes, between device and VPN server    |
| Scope             | Often application-specific        | Usually device/network-wide           |
| Main purpose      | Routing, filtering and IP masking | Privacy and secure network connection |

Remember, proxies can also support encryption, such as HTTPS or encrypted tunnels. However, encryption is a core feature of VPNs.

## **13. Reverse Proxy vs Load Balancer**

These two components have different primary responsibilities, but they can also work together.

A reverse proxy receives incoming requests on behalf of backend servers.

A load balancer distributes incoming requests across multiple instances of a backend service.

Suppose you are building an e-commerce application with:

- Product Service: 3 instances.
- User Service: 2 instances.
- Order Service: 4 instances.

Your application needs to perform two tasks:

1. Decide which service should receive the request.
2. Decide which instance of that service should handle it.

The reverse proxy routes the request to the correct service, while load-balancing functionality selects an appropriate instance.

For example, when a user requests `/products`, the reverse proxy identifies the Product Service and the load balancer selects one of its three instances.

In small applications, a single reverse proxy such as Nginx can perform both responsibilities. In large applications, these responsibilities may be separated for better scalability and management.

## **14. Necessity of Proxy and Reverse Proxy in Small vs Global Applications**

Do we always need a proxy or reverse proxy? No. It depends on the application's size and requirements.

Small application:

Suppose you build a college management application with one frontend, one backend, one database and around 500 users.

You can directly deploy your application using platforms like Render or Vercel. You might not need to configure a separate reverse proxy because your hosting provider may already handle routing, TLS termination and proxying internally.

Large-scale global application:

Now imagine building Amazon, which has millions of users, multiple backend services, thousands of server instances and high availability requirements.

Such applications need additional infrastructure components to manage traffic efficiently.

Important components:

| Component        | Purpose                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------- |
| CDN              | Delivers static content from geographically closer locations.                            |
| DNS              | Converts domain names into IP addresses and can direct users to suitable infrastructure. |
| Load Balancer    | Distributes traffic across available server instances.                                   |
| Reverse Proxy    | Acts as an intermediary for backend servers.                                             |
| API Gateway      | Routes API requests and can handle authentication and rate limiting.                     |
| Backend Services | Execute application business logic.                                                      |
| Database         | Stores application data.                                                                 |

Why are these components useful?

- Scalability: Handle increasing numbers of users.
- Availability: Continue serving users even when some servers fail.
- Security: Protect backend infrastructure.
- Performance: Reduce latency and distribute traffic.
- Flexibility: Allow different services to be deployed and scaled independently.

The exact architecture depends on the application's requirements. Not every application needs all these components.