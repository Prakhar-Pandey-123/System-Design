# **Rate Limiting**

## **1. Introduction to Rate Limiting**

Imagine you have built an application like Instagram. Thousands of users are using it simultaneously. Every user can send requests to your server, such as:

- Login to their account.
- Upload a photo.
- Like a post.
- View someone's profile.
- Send a message.

Now imagine one user creates a bot that sends 10,000 requests to your server every minute.

Your server has to process all these requests, even though they are coming from just one user.

This creates a problem. Your server has limited resources, such as CPU, RAM, database connections and network bandwidth.

If too many requests arrive, your server might:

- Become slow.
- Consume excessive CPU and RAM.
- Overload the database.
- Stop responding to genuine users.
- Eventually crash.

This is where Rate Limiting comes into the picture.

Rate Limiting is a technique that controls how many requests a client can send to a server within a particular period.

For example, you can set a rule:

"One user can send a maximum of 100 requests per minute."

If a user sends 100 requests within a minute, their requests are accepted. If they try sending the 101st request within that same period, the server rejects it.

The main purpose of rate limiting is to protect the server from excessive traffic and ensure that genuine users get a fair opportunity to use the application.

## **2. Client-Server Request-Response Cycle, Spam Traffic and Its Side Effects**

First, understand how a normal client-server interaction works.

Suppose you open YouTube and search for a video.

1. Your browser acts as a client.
2. It sends an HTTP request to YouTube's server.
3. The server receives the request.
4. The server processes it, possibly by querying a database.
5. The server sends an HTTP response containing the search results.
6. Your browser displays those results.

This is called the Request-Response Cycle.

Now, imagine someone creates a bot that continuously sends thousands of search requests to YouTube.

Instead of receiving requests from genuine users, the server starts receiving a huge number of unnecessary requests.

This is called spam traffic or excessive unwanted traffic.

Why is spam traffic harmful?

Consider these three problems:

**1. Server Resource Consumption**

Every request consumes some server resources.

For example, if a request requires a database query, the server has to spend CPU time, memory and database resources processing it.

Thousands of unnecessary requests consume resources that should have been available for genuine users.

**2. Increased Response Time**

Suppose your server can comfortably process 1,000 requests per second.

Now imagine it receives 10,000 requests per second.

Requests start accumulating in queues, and users might have to wait longer for their responses.

For example, instead of a YouTube search result appearing in one second, it might take 10 seconds.

**3. Service Unavailability**

If the incoming traffic becomes too high, the server might run out of resources and stop responding.

Genuine users might not be able to access the application.

This is one of the problems associated with Denial of Service (DoS) attacks, where an attacker attempts to make a service unavailable by overwhelming it with traffic.

Rate limiting helps reduce this problem by restricting excessive requests.

## **3. How a Rate Limiter Works and HTTP 429 Status**

A Rate Limiter is a component that sits between incoming requests and the actual application logic.

Its job is to decide whether an incoming request should be allowed or rejected.

Let's understand with an example.

Suppose you build an API for an application and configure this rule:

A user can send a maximum of 3 requests every minute.

Now imagine a user sends requests:

| Request     | Rate limiter decision |
| ----------- | --------------------- |
| 1st request | Accepted              |
| 2nd request | Accepted              |
| 3rd request | Accepted              |
| 4th request | Rejected              |

The rate limiter keeps track of how many requests the user has already made.

Once the user reaches the limit, additional requests are rejected until they are allowed again.

But how does the client know that its request was rejected because of rate limiting?

This is where HTTP status code 429 comes in.

HTTP 429 means "Too Many Requests".

Whenever a client exceeds the configured request limit, the server can respond with HTTP 429.

For example:

You are using an application that allows 5 login attempts per minute.

You enter incorrect credentials five times. When you attempt the sixth login, the server responds with HTTP 429.

The application might display:

"You have made too many requests. Please try again later."

The server can also send a `Retry-After` header to tell the client how long it should wait before retrying.

Now let's understand two popular algorithms used to implement rate limiting.

## **4. Token Bucket Algorithm**

Imagine you have a bucket that can hold a maximum of 5 tokens.

Initially, the bucket contains 5 tokens.

The rule is simple:

Every incoming request must consume one token.

If a token is available, the request is accepted and one token is removed.

If no token is available, the request is rejected.

But where do the tokens come from?

Tokens are automatically added to the bucket at a fixed rate.

For example:

- Bucket capacity: 5 tokens.
- Refill rate: 1 token every 10 seconds.
- Every request consumes 1 token.

Let's understand with an example.

Initially, the bucket has 5 tokens.

**Scenario 1: User sends 5 requests immediately.**

All 5 requests are accepted because 5 tokens are available.

Now the bucket is empty.

**Scenario 2: User sends another request immediately.**

The request is rejected because there are no tokens available.

**Scenario 3: User waits for 10 seconds.**

One new token gets added to the bucket.

Now the user can send one more request.

**Scenario 4: User waits for another 30 seconds.**

Three additional tokens are generated.

The bucket now contains 4 tokens, assuming no requests were made during this time.

The user can now send 4 requests.

One important thing: the bucket can never contain more than its maximum capacity of 5 tokens. Even if enough time passes to generate 10 tokens, the bucket will hold only 5.

**Why is Token Bucket useful?**

Its biggest advantage is that it allows temporary bursts of traffic.

For example, suppose a user has not used your application for a minute. Their bucket might be full.

When they suddenly open the application and perform 5 actions quickly, all 5 requests can be accepted.

This is useful because real users don't always send requests at perfectly regular intervals. Sometimes they perform several actions together.

## **6. Leaky Bucket Algorithm**

Imagine a bucket with a small hole at its bottom.

Water continuously leaks out of the bucket at a fixed rate.

Now imagine that incoming requests are water entering this bucket.

Instead of processing every request immediately, the server puts incoming requests into a queue (bucket).

The requests are then processed at a fixed rate.

Let's understand with an example.

Suppose:

- Bucket capacity: 5 requests.
- Processing rate: 1 request every 2 seconds.

Now imagine a user sends 5 requests almost simultaneously.

All 5 requests enter the bucket (queue).

However, the server doesn't process all 5 simultaneously.

Instead:

- After 2 seconds, the first request is processed.
- After another 2 seconds, the second request is processed.
- After another 2 seconds, the third request is processed.
- This continues until the queue becomes empty.

Now imagine the bucket is already full and another request arrives.

Since there is no space available, that request is rejected.

**Why is Leaky Bucket useful?**

Its biggest advantage is that it provides a consistent processing rate.

Even if 100 requests arrive together, the server processes them at a controlled speed rather than allowing all of them to hit the application simultaneously.

This helps prevent sudden traffic spikes and keeps the workload more predictable.

## **7. Leaky Bucket Drawbacks**
 they don't inherently distinguish between genuine users and spammers.

Let's understand this carefully.
1. Token Bucket: Your scenario
Suppose:
- Bucket capacity = 100 tokens.
- Refill rate = 10 tokens per second.
- Every request consumes 1 token.
Now a spammer sends 100 requests immediately.

What happens?
1. All 100 requests consume the available tokens.
2. The bucket becomes empty.
3. A genuine user sends a request.
4. The request gets rejected because no tokens are available.
5. The spammer waits for tokens to refill and consumes them again.
So yes, a spammer can repeatedly consume the available tokens and prevent genuine users from accessing the service.

This is possible because the rate limiter is enforcing a limit, not checking whether a user is genuine.
2. Leaky Bucket: Your scenario
Suppose:
- Queue capacity = 1,000 requests.
- Processing rate = 10 requests per second.
Now a spammer sends 1,000 requests.

What happens?
1. All 1,000 requests enter the queue.
2. The queue becomes full.
3. A genuine user's request arrives.
4. There is no space, so the genuine request gets rejected.
5. Even if it gets accepted later, it might have to wait behind hundreds of spam requests.
Again, you're right.