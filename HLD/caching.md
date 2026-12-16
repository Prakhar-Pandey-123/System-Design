# **Caching in System Design**

### **1. Caching**

Imagine you are building an e-commerce website like Amazon. Whenever someone opens a product page, your backend fetches its details from MongoDB. Now imagine thousands of users requesting the same popular product. The database has to process the same query repeatedly, increasing its workload and response time.

To solve this, we use caching. Caching means storing frequently accessed data in faster storage, usually RAM, so that we don't have to fetch the same data from the database repeatedly. For example, the first request fetches an iPhone's details from MongoDB and stores them in Redis. The next request gets the details directly from Redis. This makes responses faster and reduces database workload. Remember, the database is generally the primary source of truth, while the cache stores temporary copies of data.

### **2. Cache Hit and Cache Miss**

Whenever the backend needs data, it first checks the cache.

- Cache Hit: The requested data is already available in the cache. The backend returns it directly without querying the database.
- Cache Miss: The requested data is not available in the cache. The backend fetches it from the database, stores it in the cache and returns it.

Our goal is to achieve a high cache hit rate. For example, if 100 requests arrive and 80 are served from the cache, the cache hit rate is 80%.

### **3. Caching Limitations (Why We Cannot Store Everything)**

If caching is so useful, why don't we store the entire database in Redis?

First, RAM is expensive and limited compared to disk storage. Storing millions of products in RAM can become costly. Second, cached data can become outdated. For example, if a product's price changes from ₹50,000 to ₹45,000 in MongoDB but Redis still contains ₹50,000, users may see the wrong price. This is called stale data. Third, not every product is accessed frequently, so storing rarely requested products wastes memory. Finally, caching introduces additional complexity because we must manage expiration, invalidation and consistency.

Therefore, we should mainly cache frequently accessed data that is expensive to fetch.

### **4. Local Cache**

Local caching means storing frequently accessed data in the RAM of the same server where the application is running.

For example, your Node.js server fetches an iPhone's details from MongoDB and stores them in its own memory. When another request arrives for that product, the server returns the data from its local cache.

Accessing local memory is extremely fast. However, problems arise when we have multiple application servers.

Suppose we run three Node.js servers. If Server 1 caches an iPhone's details, Server 2 cannot access that data because each server has separate memory. Server 2 must fetch it from MongoDB again. Also, if Server 1 updates its cached price, the other servers might still contain the old price.

### **5. Distributed Cache**

Distributed caching solves the problem of separate local caches.

Instead of maintaining separate caches inside every application server, we use a shared cache such as Redis.

Imagine three Node.js servers connected to one Redis instance. Server 1 fetches an iPhone's details from MongoDB and stores them in Redis. When Server 2 receives a request for the same product, it can access the same Redis data without querying MongoDB again.

All application servers share the cached data. This makes caching easier when horizontally scaling an application. However, unlike local caching, distributed caching requires network communication with Redis, which introduces some additional latency.

### **6. Cache Policies**

Cache policies are rules that determine how cached data is managed. They help decide what data should be stored, how long it should remain, what happens when data becomes outdated and what to do when cache memory becomes full.

Two important categories are cache eviction policies and cache write policies.

### **7. Cache Eviction Policies**

Suppose Redis has limited memory and is completely full. Now your application wants to store another product. It must remove some existing data to make space.

A cache eviction policy decides which existing data should be removed.

Three commonly used policies are FIFO, LRU and LFU.

### **8. FIFO (First In, First Out)**

FIFO removes the data that entered the cache first.

Suppose the cache can store only three products: A, B and C. Now product D arrives, but the cache is full. Since A was added first, FIFO removes A and stores D.

The important thing is that FIFO doesn't care whether A is frequently accessed or not. It only considers insertion order.

### **9. LRU (Least Recently Used)**

LRU removes the data that hasn't been accessed for the longest time.

Suppose your cache contains A, B and C. Users access them in that order. Then someone accesses A again. Now A is the most recently used, and B is the least recently used.

When product D arrives and the cache is full, LRU removes B.

Unlike FIFO, LRU considers the last access time, not when the data was originally inserted.

### **10. LFU (Least Frequently Used)**

LFU removes the data that has been accessed the fewest number of times.

Suppose A has been accessed 10 times, B has been accessed 2 times and C has been accessed 7 times. When D arrives and the cache is full, LFU removes B because it has the lowest access frequency.

The difference is simple:

- FIFO considers when data was inserted.
- LRU considers when data was last accessed.
- LFU considers how many times data was accessed.

LFU is useful when certain data remains popular over a long period, but old access counts can sometimes cause outdated popularity information to remain influential.

### **11. Cache Write Policies**

So far, we have discussed reading data from the cache. But what happens when someone updates data?

Suppose a product's price is ₹50,000 in both MongoDB and Redis. Now the seller changes it to ₹45,000. Should we update the database first or the cache first? How do we keep both updated?

These decisions are handled by cache write policies. Two important approaches are Write-Through and Write-Back.

### **12. Write-Through Policy**

In Write-Through, whenever data is updated, both the database and cache are updated as part of the same write operation.

For example, when the seller changes the price to ₹45,000, the application updates MongoDB and Redis before considering the operation complete.

Now both contain the updated price, so future requests can get the latest value from Redis.

The advantage is that the cache stays updated during successful writes. The disadvantage is that every write involves updating two places, which can increase response time. Also, failures between the two updates still need to be handled.

### **13. Write-Back Policy**

Write-Back, also called Write-Behind, works differently. First, the application updates the cache. The database is updated later, usually through a background process.

For example, when the seller changes the price to ₹45,000, Redis is updated immediately. The application then puts the database update into a background queue. A worker processes it later and updates MongoDB.

The advantage is faster write operations because the application doesn't have to wait for the database update.

However, there is a risk. If Redis crashes before the pending update reaches MongoDB, the latest update might be lost. Therefore, Write-Back requires proper handling of pending updates, retries and failures.

The main difference: Write-Through updates the cache and database during the write operation, whereas Write-Back updates the cache first and the database asynchronously later.

This covers all 13 topics from your material, keeping the explanations and examples while removing repeated information.