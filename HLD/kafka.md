# **Message Queues | Kafka | RabbitMQ**

## **1. Introduction to Message Queues**

Imagine we are building an e-commerce application like Amazon using microservices. We have multiple services such as Order Service, Payment Service, Inventory Service and Notification Service.

Whenever a user places an order, these services need to communicate with each other. There are two ways of communication: synchronous and asynchronous.

## **2. Synchronous vs Asynchronous Communication**

### **Synchronous Communication**

In synchronous communication, one service sends a request to another service and waits for its response before continuing. This generally happens through REST APIs, gRPC or other network calls.

For example, the Order Service calls the Payment Service, waits for payment confirmation, then calls the Inventory Service and finally the Notification Service.

```
Order Service
      |
      v
Payment Service
      |
      v
Inventory Service
      |
      v
Notification Service
```

There are three major problems with this approach:

- Availability: If one service is down, it can affect the entire order processing flow.
- Response delay: The user has to wait for multiple services to complete their tasks.
- Data loss: If communication fails, the request may be lost without proper recovery mechanisms.

### **Asynchronous Communication**

In asynchronous communication, one service sends a message without waiting for the receiving service to complete its task.

Instead of directly calling the Payment Service, the Order Service sends a message to a message queue.

```
Order Service
      |
      v
Message Queue
      |
      v
Payment Service
```

The Payment Service can process the message independently whenever it is available.

If the Payment Service is temporarily down, the message can remain inside the queue until the service becomes available again.

This reduces dependencies between services, improves availability and reduces user waiting time. However, the actual processing time does not necessarily decrease.

## **3. Core Components of a Message Queue**

### **Producer (Publisher)**

A producer is a service that creates and sends messages to the messaging system.

For example, whenever a user places an order, the Order Service produces a message containing order details.

### **Consumer (Subscriber)**

A consumer is a service that receives and processes messages from the messaging system.

For example, the Payment Service receives the order message and processes the payment.

### **Queue**

A queue temporarily stores messages until they are processed. Generally, it follows FIFO (First In, First Out), meaning the message that arrives first is delivered first.

Messages can be stored in memory or on disk, depending on the messaging system and configuration.

### **Broker**

A broker is software responsible for managing messages, storing them, delivering them to consumers and handling acknowledgments.

RabbitMQ and Kafka are examples of messaging systems.

### **Message**

A message contains the information that needs to be communicated between services.

```
{
    "orderId": 101,
    "userId": 25,
    "amount": 1500
}
```

The actual data is called the payload. Additional information such as message ID, timestamp, priority and headers is called metadata.

## **4. How Does a Message Queue Work?**

```
Producer
   |
   v
Broker stores message
   |
   v
Broker acknowledges producer
   |
   v
Consumer receives message
   |
   v
Consumer processes message
   |
   v
Consumer sends acknowledgment
   |
   v
Message removed from queue
```

First, the producer creates a message and sends it to the broker. The broker stores the message and sends an acknowledgment to the producer.

The consumer receives the message and processes it. Once processing is completed successfully, the consumer sends an acknowledgment to the broker.

The broker can now remove the message from the queue.

If the consumer crashes before acknowledging the message, the broker can deliver it again. This helps prevent data loss, although consumers must also handle duplicate messages safely.

## **5. Point-to-Point Queue (RabbitMQ)**

In the point-to-point model, each message is normally processed by only one consumer from a group of consumers.

Suppose we have 1,000 video processing tasks and three worker servers. Instead of making one server process all 1,000 tasks, RabbitMQ distributes the tasks among available workers.

```
                  Producer
                     |
                     v
                 RabbitMQ
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Worker 1   Worker 2   Worker 3
```

This is called the competing consumer pattern.

Multiple consumers compete for messages from the same queue, but each message is delivered to only one consumer at a time.

This helps in horizontal scaling. Whenever the workload increases, we can add more worker servers to process messages.

It also helps control the processing rate so that other services are not overloaded.

### **Example: YouTube Video Processing**

Whenever a user uploads a video, the video is first stored in object storage such as S3.

A message containing the video location is sent to RabbitMQ. A worker receives the message, converts the video into different resolutions and stores the processed videos back in S3.

A CDN then delivers these videos to viewers.

```
User uploads video
        |
        v
    S3 Storage
        |
        v
     RabbitMQ
        |
        v
 Processing Workers
        |
        v
 Processed Videos (S3)
        |
        v
       CDN
        |
        v
      Viewers
```

The queue stores the processing task rather than the entire video.

## **6. Publisher-Subscriber Model (Kafka)**

In the previous model, one consumer processes a message. But what if multiple services need the same information?

For example, whenever an order is placed, the Inventory Service, Notification Service and Analytics Service all need to know about it.

Kafka is commonly used for this type of event streaming.

             Order Service
                   |
                   v
              Kafka Topic
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
   Inventory   Notification  Analytics
    Service      Service      Service

The Order Service publishes an event called `OrderPlaced` to a Kafka topic.

Each independent consumer group can read the same event and perform its own task.

### **Important Kafka Concepts**

- Producer: Publishes events to Kafka.
- Topic: A named collection of events, such as orders, payments or notifications.
- Partition: A division of a topic that helps distribute data and processing across multiple servers.
- Broker: A Kafka server responsible for storing and serving events.
- Consumer: Reads events from Kafka.
- Consumer group: A group of consumers that share the workload.
- Offset: The position of an event inside a partition.

Unlike traditional queues, Kafka does not normally delete messages immediately after consumption. It stores events according to a configured retention policy.

This allows consumers to read old events again, which is called event replay.

## **7. RabbitMQ vs Kafka**

| Feature          | RabbitMQ               | Kafka                        |
| ---------------- | ---------------------- | ---------------------------- |
| Main purpose     | Task processing        | Event streaming              |
| Storage model    | Queues                 | Topics and partitions        |
| Consumption      | Usually push           | Pull                         |
| Message deletion | After acknowledgment   | Based on retention policy    |
| Message replay   | Not normally supported | Supported                    |
| Use cases        | Background jobs        | Large-scale event processing |

RabbitMQ is generally used for sending emails, processing images and executing background tasks.

Kafka is generally used for tracking user activity, analytics, event streaming and maintaining event history.

Both systems support multiple messaging patterns, but their main purpose and storage mechanisms are different.

## **8. Using Kafka and RabbitMQ Together**

In a large application, we can use both Kafka and RabbitMQ depending on our requirements.

For example, an e-commerce application can use RabbitMQ for invoice generation and email sending, while Kafka can distribute order events to analytics, inventory and recommendation services.

               Order Service
                     |
          +------Kafka----------+
          |                     |
          v                     v
       payment event           Event Streaming    
          |                     |
          v                     v
    +-----Rabbit MQ-------+
    |                     |
    v                     v


RabbitMQ mainly handles individual tasks, while Kafka handles continuous streams of events.

## **9. Priority Queue**

Normally, messages are processed in their arrival order. But sometimes certain messages are more important than others.

For example, an urgent payment notification may need to be processed before a regular promotional email.

A priority queue allows higher-priority messages to be processed before lower-priority messages waiting inside the queue.

```
High Priority   → Process first
Medium Priority → Process second
Low Priority    → Process last

## **10. Dead Letter Queue (DLQ)**

Suppose a consumer receives a message but fails to process it repeatedly.

Continuously retrying the same message can waste resources and delay other messages.

After a configured number of failures, the message can be moved to a separate queue called the Dead Letter Queue.

       Main Queue
            |
            v
         Consumer
            |
      +-----+-----+
      |           |
   Success      Failure
      |           |
      v           v
   Delete       Retry
                  |
                  v
           Retry limit reached
                  |
                  v
          Dead Letter Queue

Developers can investigate failed messages, fix the underlying problem and reprocess them later.