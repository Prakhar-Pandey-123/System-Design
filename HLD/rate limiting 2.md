# **Rate Limiting Algorithms: Fixed Window Counter, Sliding Window Log, Sliding Window Counter**

First, let's understand the problem these algorithms are trying to solve.

## **1. Why do we need these algorithms?**

Imagine you build an API for your application. Thousands of users are sending requests to your server.

Suppose one user continuously sends 10,000 requests per second. This can overload your server and affect other users.

To prevent this, we introduce rate limiting.

Rate limiting means restricting how many requests a user can make within a particular time period.

For example:

- A user can make a maximum of 5 requests per minute.
- If the user sends a 6th request within that minute, the server rejects it.
- Once the time limit resets, the user can make requests again.

There are different ways to implement this restriction. Let's understand three popular algorithms.

## **2. Fixed Window Counter Algorithm**

The problem with a simple rate limiter is that we need to track how many requests a user has made and when their limit should reset.

Fixed Window Counter solves this by dividing time into fixed intervals (windows).

Imagine our API allows 5 requests per minute.

We divide time into one-minute windows:

**Fixed time windows**

**Window 1**

# **5**

12:00–12:01

**Window 2**

# **5**

12:01–12:02

Each window has an independent counter.

How does it work?

1. When a user sends their first request, the counter starts at 1.
2. Every new request increases the counter by 1.
3. If the counter reaches 5, the user cannot send any more requests in that window.
4. When the next minute starts, the counter resets to 0.
5. The user can now make another 5 requests.

Example:

Suppose the user makes 5 requests between 12:00 and 12:01.

All 5 requests are accepted.

If they send another request at 12:00:45, it gets rejected.

But at 12:01, the counter resets, and they can make 5 new requests.

**The problem with Fixed Window Counter:**

There is a weakness near the boundary of two windows.

Imagine:

- At 12:00:59, the user sends 5 requests.
- At 12:01:01, the user sends another 5 requests.

All 10 requests get accepted within approximately 2 seconds!

Why? Because the first 5 requests belong to the first window, while the next 5 belong to the second window.

Even though our limit is 5 requests per minute, the user managed to send 10 requests in just 2 seconds.

This is called the boundary problem.

## **3. Sliding Window Log Algorithm**

We just saw that Fixed Window Counter has a boundary problem.

Sliding Window Log solves this problem by tracking the exact timestamp of every request.

Instead of dividing time into fixed windows, we consider the last 60 seconds from the current moment.

Let's understand with the same example.

Our limit is 5 requests per 60 seconds.

Suppose a user sends requests at these times:

**Request history**

Request

Timestamp

Request 1
12:00:10

Request 2
12:00:20

Request 3
12:00:30

Request 4
12:00:40

Request 5
12:00:50

Request 6 rejected

At 12:00:55, all five previous requests are still within the last 60 seconds.

How does it work?

1. Whenever a request arrives, we store its timestamp.
2. When another request arrives, we check the timestamps of previous requests.
3. We remove timestamps that are older than the last 60 seconds.
4. We count the remaining timestamps.
5. If fewer than 5 requests exist, we accept the new request and store its timestamp.
6. Otherwise, we reject it.

Let's say the user sends another request at 12:01:15.

Now the last 60 seconds are from 12:00:15 to 12:01:15.

The request at 12:00:10 is older than 60 seconds, so we remove it.

We now have only 4 requests in the window.

Therefore, the new request is accepted.

**Why is it better than Fixed Window Counter?**

Because it doesn't care about fixed minute boundaries. It always checks the last 60 seconds from the current time.

So even if a user sends requests around a minute boundary, they cannot bypass the limit like they could with Fixed Window Counter.

**The problem with Sliding Window Log:**

It requires storing the timestamp of every request.

Imagine 1 million users, each sending thousands of requests.

We would need to store and continuously process a huge number of timestamps.

This consumes more memory and requires more processing.

So it is accurate but relatively expensive.

## **4. Sliding Window Counter Algorithm**

Now we have two algorithms:

- Fixed Window Counter: Uses very little memory but has a boundary problem.
- Sliding Window Log: Accurate but requires storing many timestamps.

Sliding Window Counter tries to combine the advantages of both.

It uses counters instead of storing every request timestamp, but it also considers the previous window.

Let's understand.

Suppose our rate limit is 10 requests per minute.

We divide time into one-minute windows.

Imagine:

- Previous window: 10 requests.
- Current window: 4 requests.

Now, suppose we are 30 seconds into the current window.

That means 50% of the current window has passed.

Therefore, the previous window's contribution is approximately 50%.

We calculate:

\\[ \text{Estimated Requests} = \text{Current Count} + (\text{Previous Count} \times \text{Remaining Percentage}) \\]

In our example:

\\[ =4+(10\times 0.5) \\]

\\[ =4+5=9 \\]

Our estimated request count is 9.

Since our limit is 10, we can accept one more request.

**Visual example**

**Previous window**

10 requests

50% contribution = 5 requests

**Current window**

4 requests

Current count = 4 requests

**Estimated total**

# **9 / 10**

How does it work?

1. We maintain two counters: previous window count and current window count.
2. Whenever a request arrives, we identify the current window and increase its counter.
3. We calculate how much time has passed in the current window.
4. Based on that, we estimate how many requests from the previous window should still count.
5. We add that estimate to the current window's count.
6. If the estimated count is below the limit, we accept the request. Otherwise, we reject it.

**Why do we multiply the previous count by the remaining percentage?**

Because older requests should gradually stop contributing to the current 60-second period.

For example:

- If we are just starting the current window, almost all requests from the previous window may still fall within the last 60 seconds.
- If we are halfway through the current window, approximately half of the previous window's requests contribute.
- If we are near the end of the current window, very few previous-window requests contribute.

This is an estimation, not an exact calculation. We don't know the exact timestamp of each previous request.

**The limitation:** It is more memory-efficient than Sliding Window Log, but its count is approximate. It can occasionally accept or reject requests differently from an exact sliding-window calculation.
