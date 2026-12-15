# **Caching in System Design**

## **1. Caching**

Imagine you are building an e-commerce website like Amazon. Whenever a user opens a product page, your application needs to fetch product details such as name, price, description, rating, and images from the database.

Now imagine thousands of users are opening the same popular product page. Every request goes to the database, even though the product information might not have changed.

This creates two problems. First, the database has to handle too many repeated requests, which increases its workload. Second, fetching data from the database takes time, which can make your application slower.

To solve this problem, we use caching.

Caching means storing frequently accessed data in a faster storage temporarily so that we don't have to fetch the same data from the database again and again.

For example, suppose a user opens an iPhone product page. Your backend fetches its details from MongoDB and stores those details in a cache. Now, when another user requests the same product, your backend can directly get the details from the cache instead of querying MongoDB again.

This makes the response much faster and reduces the workload on the database.

The most commonly used caching technology in backend development is Redis.

Think of caching like keeping frequently used books on your study table instead of going to the library every time you need them. Your study table represents the cache, and the library represents the database.

One important thing to understand is that cache is generally temporary storage. We don't consider it the permanent source of data. The database usually remains the primary source of truth.

## **2. Cache Hit and Cache Miss**

Now that we understand caching, let's understand what happens when our application tries to retrieve data from the cache.

There are two possible situations: Cache Hit and Cache Miss.

A Cache Hit happens when the requested data is already available in the cache.

For example, suppose a user requests the details of an iPhone. Your backend checks Redis and finds that the iPhone details are already stored there. Instead of going to MongoDB, it directly returns the data from Redis.

This is called a Cache Hit.

A Cache Hit is good because Redis can return data much faster than a typical database query. It also saves database resources.

Now let's understand Cache Miss.

A Cache Miss happens when the requested data is not available in the cache.

For example, suppose a user requests the details of a newly launched Samsung phone. Your backend checks Redis, but the product details are not available there.

Now the backend has to fetch the details from MongoDB. After fetching the data, it can store the result in Redis so that future requests can get it directly from the cache.

This is called a Cache Miss.

So, the general flow looks like this:

When a user requests some data, the backend first checks the cache. If the data exists, it returns the data directly. This is a Cache Hit. If the data doesn't exist, the backend fetches it from the database, stores it in the cache, and returns it. This is a Cache Miss.

Our goal is to achieve a high cache hit rate because more cache hits mean fewer database queries and faster responses.

For example, if your application receives 100 requests and 80 of them are served from the cache, your cache hit rate is 80%.

## **3. Caching Limitations (Why We Cannot Store Everything in Cache)**

You might be thinking that if caching makes our application faster, why don't we store the entire database in Redis?

The problem is that caching also has limitations.

The first limitation is memory. Cache is generally stored in RAM, and RAM is much more expensive than disk storage. A database can store millions or billions of records on disk, but storing all of them in RAM can become extremely expensive.

For example, imagine Amazon has millions of products. Most users might only access a small percentage of those products regularly. Storing every single product in Redis would waste a lot of expensive memory because many products might never be requested.

The second limitation is that cache data can become outdated.

Imagine a product costs ₹50,000, and its details are stored in Redis. Now the seller changes its price to ₹45,000 in MongoDB. If Redis still contains the old price, users might see ₹50,000 even though the actual price is ₹45,000.

This problem is called stale data.

We need mechanisms to update or remove outdated data from the cache.

The third limitation is that not all data is accessed frequently.

For example, on an e-commerce website, some popular products might receive thousands of requests every hour, while some other products might receive only one request in an entire month.

Caching frequently accessed products makes sense, but caching rarely accessed products may waste memory.

The fourth limitation is that cache introduces additional complexity.

Earlier, we only had to manage our database. Now we also have to manage Redis, cache expiration, cache invalidation, cache consistency, and situations where Redis becomes unavailable.

Therefore, we should cache data intelligently instead of storing everything.

The basic idea is simple: Store frequently accessed data that is expensive to fetch, and avoid wasting cache memory on data that is rarely needed.

## **4. Local Cache**

Let's understand different types of caches.

Imagine you have built a Node.js backend application. Whenever a user requests product details, your application fetches the data from MongoDB.

Now you decide to introduce caching.

One simple approach is to store the cached data directly inside your application's memory.

This is called Local Cache.

Local Cache means storing frequently accessed data inside the RAM of the same server where your application is running.

For example, suppose your Node.js server receives a request for product details. It fetches the product from MongoDB and stores the result in its own memory.

When another request comes for the same product, the application checks its local memory first. If the data exists, it returns it without querying MongoDB.

This makes the application faster because accessing its own memory is extremely quick.

However, local caching creates a problem when we have multiple application servers.

Imagine your application becomes popular, and you decide to scale it horizontally. Instead of running one Node.js server, you now run three servers behind a load balancer.

Server 1, Server 2, and Server 3.

Now suppose a user requests an iPhone product from Server 1. Server 1 fetches the data from MongoDB and stores it in its own local cache.

After some time, another request for the same iPhone reaches Server 2.

Server 2 checks its local cache, but the data is not available because Server 1 and Server 2 have separate memories.

Therefore, Server 2 has to fetch the same product from MongoDB again.

Similarly, Server 3 also has its own separate cache.

This means every server maintains its own copy of cached data.

Another problem occurs when data is updated. Suppose the product price changes, and Server 1 updates its local cache. Servers 2 and 3 might still contain the old price.

So, local caching is simple and fast, but it becomes difficult to manage when we have multiple application servers.

## **5. Distributed Cache**

We just discussed a problem with local caching.

When we have multiple application servers, every server maintains its own separate cache. This can lead to duplicate data, inconsistent values, and unnecessary database requests.

To solve this problem, we use Distributed Cache.

Distributed Cache means maintaining a shared cache that can be accessed by multiple application servers.

For example, imagine we have three Node.js servers running behind a load balancer.

Instead of storing cached data separately inside each server, we introduce a common Redis server.

Now all three Node.js servers connect to the same Redis instance.

Suppose a user requests an iPhone product from Server 1. Server 1 checks Redis. If the data is unavailable, it fetches the product from MongoDB and stores it in Redis.

Now another user sends a request to Server 2 for the same product.

Server 2 checks the same Redis instance and finds the product details already stored there. It returns the data directly without querying MongoDB.

The same thing happens with Server 3.

This solves the problem of maintaining separate caches on different application servers.

All application servers share the same cached data.

Redis is one of the most commonly used technologies for distributed caching.

The main advantage is that we can scale our application horizontally while maintaining a shared cache.

However, distributed caching also introduces network communication because application servers need to communicate with Redis over the network.

Therefore, accessing a distributed cache can be slightly slower than accessing local memory, but it provides shared data across multiple servers.

## **6. Cache Policies**

Now let's understand an important question.

Suppose we have a Redis cache with limited memory. Over time, we keep adding more and more data to it.

Eventually, the cache memory becomes full.

Now a new request arrives, and our application wants to store another product in Redis.

But there is no free memory available.

What should happen now?

Should we delete an existing cached product? If yes, which product should we delete?

This is where Cache Policies come into the picture.

A Cache Policy is a set of rules that determines how our application manages cached data.

It helps us decide what data should be stored, when data should be removed, how long data should remain in the cache, and what should happen when the cache becomes full.

For example, suppose an e-commerce website has 1 GB of cache memory. It receives requests for millions of products, but it cannot store all those products in the cache.

The application needs a strategy to decide which products deserve to remain in the cache.

This is where different cache policies are useful.

There are two important areas we need to understand:

Cache Eviction Policies and Cache Write Policies.

Cache eviction policies decide which existing data should be removed when we need to make space.

Cache write policies decide how changes to data are handled between the cache and the database.

Let's understand both.

## **7. Cache Eviction Policies**

Imagine your Redis cache has limited memory and is completely full.

Now your application wants to store a new product.

Since there is no free memory, the cache needs to remove some existing data to make space.

But which data should be removed?

This decision is made by a Cache Eviction Policy.

A Cache Eviction Policy determines which existing cached item should be removed when the cache needs additional memory.

The main goal is to remove data that is less likely to be requested again while keeping frequently useful data in the cache.

There are different eviction policies, but three commonly discussed policies are FIFO, LRU, and LFU.

Let's understand them with a simple example.

## **8. FIFO (First In, First Out)**

FIFO stands for First In, First Out.

The idea is very simple: The data that entered the cache first will be removed first.

Imagine your cache can store only three products.

Initially, you store:

Product A, Product B, and Product C.

Now the cache is full.

A new request arrives, and you want to store Product D.

According to FIFO, the first product that entered the cache should be removed.

Since Product A was added first, it will be removed.

Now the cache contains Product B, Product C, and Product D.

Notice something important: FIFO does not care how frequently a product is accessed.

Suppose Product A was accessed 1,000 times, but Product B was accessed only once.

Even then, if Product A entered the cache first, FIFO might remove Product A.

It only considers the order in which data was inserted into the cache.

This makes FIFO simple to implement and understand, but it does not always make intelligent decisions because it ignores how frequently or recently data is accessed.

## **9. LRU (Least Recently Used)**

LRU stands for Least Recently Used.

The idea is that the data that has not been accessed for the longest time should be removed first.

Let's understand this with an example.

Imagine your cache can store only three products.

Initially, you store Product A, Product B, and Product C.

Now suppose users access these products in the following order:

First, Product A is accessed.

Then Product B is accessed.

Then Product C is accessed.

At this point, all three products are in the cache.

Now a user accesses Product A again.

This means Product A has recently been used, so it becomes the most recently used product.

Now another request arrives for Product D, and the cache needs to remove one product.

Which product should be removed?

Product A was accessed recently, and Product C was also accessed more recently than Product B.

Product B has gone the longest without being accessed.

Therefore, LRU removes Product B.

The cache now contains Product A, Product C, and Product D.

The important thing about LRU is that it considers the most recent access, not the original insertion time.

Even if a product was added to the cache a long time ago, it will not be removed if users are still accessing it frequently.

LRU is useful in applications where recently accessed data is likely to be accessed again.

For example, if users frequently visit the same pages, keeping recently accessed pages in the cache can improve performance.

## **10. LFU (Least Frequently Used)**

LFU stands for Least Frequently Used.

The idea is that the data that has been accessed the fewest number of times should be removed first.

Let's understand this with an example.

Imagine your cache can store only three products.

You have stored Product A, Product B, and Product C.

Now suppose users access them with the following frequencies:

Product A has been accessed 10 times.

Product B has been accessed 2 times.

Product C has been accessed 7 times.

Now the cache becomes full, and a new product, Product D, needs to be stored.

Which product should be removed?

According to LFU, we should remove the product with the lowest access frequency.

Product B has been accessed only 2 times, so it will be removed.

Now the cache contains Product A, Product C, and Product D.

Notice the difference between LRU and LFU.

LRU considers when the data was last accessed.

LFU considers how many times the data has been accessed.

For example, suppose Product A was accessed 100 times last month but hasn't been accessed recently. Product B was accessed 5 times, but very recently.

LRU might remove Product A because it hasn't been used recently.

LFU might keep Product A because its total access frequency is very high.

LFU is useful when some data is consistently popular over a long period.

However, it also has a limitation. Sometimes data that was popular in the past might no longer be popular, but its old access count can keep it in the cache.

Therefore, real-world LFU implementations may use techniques such as frequency aging to reduce the influence of old accesses.

### **FIFO vs LRU vs LFU**

| Policy | What does it consider? | What gets removed?           |
| ------ | ---------------------- | ---------------------------- |
| FIFO   | Insertion time         | Data added first             |
| LRU    | Last access time       | Data accessed least recently |
| LFU    | Access frequency       | Data accessed fewest times   |

Remember these three differences clearly because they are commonly asked in system design interviews.

## **11. Cache Write Policies**

So far, we have mainly discussed reading data from the cache.

Now let's understand what happens when a user updates some data.

Imagine you have an e-commerce application.

A product is stored in MongoDB, and its details are also available in Redis.

Now the seller changes the product price from ₹50,000 to ₹45,000.

The application needs to update the data.

But here is the important question:

Should we update the database first or the cache first? Should we update both together? What happens if one update succeeds and the other fails?

These decisions are handled by Cache Write Policies.

A Cache Write Policy defines how data is written or updated in the cache and the database.

There are different approaches, but two important ones are Write-Through and Write-Back.

Let's understand them.

## **12. Write-Through Policy**

In Write-Through, whenever we update data, we update both the cache and the database as part of the same write operation.

Let's understand this with our product example.

Initially, the product price is ₹50,000 in both MongoDB and Redis.

Now the seller changes the price to ₹45,000.

The application receives the update request.

Under Write-Through, the application updates the database and the cache before considering the write operation complete.

After the update, MongoDB contains ₹45,000, and Redis also contains ₹45,000.

Now when another user requests the product details, the cache returns the updated price.

The biggest advantage of Write-Through is that the cache is kept up to date with the database during normal successful writes.

It reduces the chances of users receiving old data from the cache.

However, there is a disadvantage.

Every write operation involves updating both the cache and the database.

This can increase write latency because the application has to perform additional work before completing the request.

For example, if a seller updates 1,000 products, the application needs to update the database and cache for those products.

So, Write-Through is useful when we want the cache to remain updated during writes and can accept the additional write overhead.

One important point: Write-Through does not automatically guarantee perfect consistency in every failure scenario. If one update succeeds and the other fails, we still need a strategy to handle that problem.

## **13. Write-Back Policy**

Write-Back is also known as Write-Behind.

In this approach, whenever data is updated, we first update the cache. The database update happens later, usually asynchronously.

Let's understand this with the same product example.

Initially, the product price is ₹50,000 in MongoDB and Redis.

Now the seller changes the price to ₹45,000.

Under Write-Back, the application first updates Redis with the new price.

The application does not wait for MongoDB to be updated before completing the write operation.

The database update is scheduled to happen later.

For example, after updating Redis, the application might put the database update into a background queue.

A background worker processes that update and eventually changes the price in MongoDB from ₹50,000 to ₹45,000.

This makes write operations faster because the application doesn't have to wait for the database update to complete.

It can be particularly useful in systems that receive a very large number of write operations.

However, Write-Back has an important risk.

Imagine Redis is updated with the new price of ₹45,000, but before the background worker updates MongoDB, Redis crashes.

Now the latest update might be lost because the database still contains the old price of ₹50,000.

Therefore, Write-Back requires careful handling of pending updates, durability, retries, and failures.

It is useful when write performance is very important and the system can tolerate some delay before data reaches the database.
