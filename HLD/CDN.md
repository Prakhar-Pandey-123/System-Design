# **Content Delivery Network (CDN)**

### **1. Introduction to CDN**
It's not one storage server. It's a network of geographically distributed servers that work together to deliver content efficiently.

Imagine you are watching a video on Netflix. The video is stored on some server, and your device needs to download it through the internet.

Now imagine millions of people watching videos simultaneously. If everyone downloads videos from one server, that server can become overloaded, and users far away may experience slow loading.

A CDN solves this problem by storing copies of content on servers located in different parts of the world.

### **2. Netflix example with global users**

Suppose Netflix has users in India, the USA, Germany and Japan.

Netflix stores its original videos in its main storage infrastructure. Users from different countries need to access these videos.

The question is: should every user download videos from one central server in the USA? Let's understand why that creates problems.

### **3. Domain name and DNS IP resolution**

When you open Netflix, you enter a domain name like `netflix.com`.

Computers don't communicate using domain names. They communicate using IP addresses.

DNS (Domain Name System) works like a phonebook. It converts a domain name into an IP address.

For example, when you enter netflix.com, DNS helps your device find the IP address of the server it needs to contact.

### **4. HTTP request to Netflix server and S3 storage**

After getting the IP address, your browser or application sends an HTTP request to the Netflix server.

The Netflix backend processes the request and identifies which video you want to watch.

The actual video files may be stored in cloud storage, such as Amazon S3. The backend can provide the required video information or a URL through which your device can access the video.

### **5. Centralized hosting in the USA**

Initially, imagine Netflix stores all its videos in one central location in the USA.

Users from every country access that location to watch videos.

This looks simple because Netflix only needs to manage one central storage location. However, it creates some serious problems.

### **6. Problem 1: Latency across regions**

Latency means the time taken by data to travel from one point to another.

Suppose a user in India requests a video stored in the USA. The request and video data must travel a long geographical distance.

This increases network latency and can cause buffering or slow loading.

The problem is not necessarily that the server is slow. The physical distance between the user and server also matters.

### **7. Attempting a single/centralized server placement**

One solution might be to place the main server somewhere geographically central so that users from different countries have reasonably good connectivity.

But this doesn't completely solve the problem.

A single location cannot be close to users across the entire world. Some users will always be geographically far away.

### **8. Problem 2: Access control and regional restrictions**

Another problem is regional content availability.

Suppose Netflix has purchased rights to show a particular movie only in India.

If the same content is freely accessible through a server in another country, Netflix needs to ensure that users cannot bypass regional restrictions.

Therefore, Netflix needs to manage which content is available in which geographical regions.

### **9. Local storage idea for regional content**

We might think of creating separate storage servers in different countries.

For example:

- India server stores content available in India.
- USA server stores content available in the USA.
- Germany server stores content available in Germany.

Now users can access content from nearby servers, and Netflix can manage regional content availability.

But maintaining completely separate copies of everything in every country would be expensive and difficult.

### **10. How CDN solves latency and access control**

This is where CDN comes in.

A CDN distributes copies of frequently accessed content across servers located in different geographical regions.

When an Indian user requests a video, the CDN can serve it from a nearby Indian server instead of making the user download it from the USA.

Netflix can also control which content gets distributed to which regions based on availability and licensing rules.

### **11. Static data stored in CDN**

CDNs are mainly used for delivering static content, meaning content that doesn't need to be generated separately for every user.

Examples include:

- Videos
- Images
- Audio files
- HTML pages
- CSS and JavaScript files

For example, a Netflix video file can be stored in a CDN so millions of users can access it from nearby servers.

Dynamic information, such as your personal recommendations or account details, generally needs to be handled by the backend rather than served as a shared static file.

### **12. Hosting CDNs in different geographical regions**

A CDN provider maintains servers in different geographical locations.

For example, it might have servers in India, the USA, Germany and Singapore.

When a user requests content, the CDN tries to serve it from a geographically suitable server.

This reduces the distance data needs to travel.

### **13. CDN definition and caching concept**

A CDN (Content Delivery Network) is a geographically distributed network of servers that delivers content to users from locations closer to them.

It works using caching.

Caching means temporarily storing a copy of data so that it can be accessed faster next time.

For example, if 1,000 users request the same video, the CDN doesn't need to download that video from the original storage 1,000 times. It can keep a cached copy and serve it repeatedly.

### **14. Fallback flow when a region lacks a CDN or cached content**

What happens if a user requests a video but the nearby CDN server doesn't have it?

This is called a cache miss.

The CDN server requests the content from another source, usually the origin server or another CDN server that has the content.

Once the content arrives, the CDN can store a copy locally and deliver it to the user.

The next user requesting the same content can get it directly from that local cache.

### **15. Main CDN vs. local CDNs and caching relevant content**

Think of Netflix having a central source of original content and multiple regional CDN servers.

The central source contains the original content, while regional CDN servers store copies of relevant content.

For example, an Indian CDN server may cache popular movies watched by Indian users.

It doesn't need to store every movie available worldwide. It can store content that is relevant and frequently requested in that region.

### **16. Points of Presence (PoPs) and Edge Servers**

A Point of Presence (PoP) is a physical location where a CDN provider has deployed its networking infrastructure and servers.

Inside these locations, CDN servers called edge servers can store cached content and deliver it to nearby users.

For example, a CDN might have a PoP in Mumbai. Users nearby can receive content from its edge servers.

### **17. Request routing techniques**

Now we understand that CDNs have servers in different locations.

But one important question remains: how does a user's request reach the correct CDN server?

CDNs use request routing techniques to direct users towards suitable servers.

Two important techniques are DNS-based routing and Anycast routing.

### **18. DNS-based routing**

In DNS-based routing, DNS helps direct a user towards an appropriate CDN server.

For example, when an Indian user requests a website, DNS can return the IP address of a nearby CDN server in India.

Similarly, a German user may receive the IP address of a German CDN server.

DNS can consider geographical location, server availability and network conditions while selecting an endpoint.

### **19. Anycast routing**

Anycast is a networking technique in which multiple servers in different locations advertise the same IP address.

When a user sends a request to that IP address, internet routing directs the traffic towards a suitable server, generally based on network routing distance.

For example, Netflix's CDN might have servers in Mumbai and Delhi advertising the same IP address.

An Indian user sending a request to that IP may reach whichever server the network routing considers the best destination.

The important difference is that DNS-based routing selects an IP address through DNS, whereas Anycast uses internet routing to direct traffic to a suitable server sharing that IP address.

The main idea to remember: CDN brings frequently accessed content closer to users, reducing latency, decreasing load on origin servers and improving content delivery worldwide.