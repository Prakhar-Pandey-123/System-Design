# **SQL vs NoSQL, Elasticsearch, Data Warehouses and Cassandra**

Let's understand these concepts through practical examples and focus on when to use each technology.

## **1. SQL vs NoSQL: How to choose?**

Imagine you're building an e-commerce application like Amazon.

You have different products:

- Shirt: color, size, material.
- Mobile: RAM, storage, processor.
- Laptop: RAM, storage, GPU.
- Shoes: size, color, sole type.

The problem is that every product has different attributes.

In SQL databases like PostgreSQL, we generally define a table structure beforehand.

For example:

| Name   | Price | Color | Size | RAM  | Storage |
| ------ | ----- | ----- | ---- | ---- | ------- |
| Shirt  | 999   | Black | L    | NULL | NULL    |
| iPhone | 80000 | NULL  | NULL | 8GB  | 256GB   |

We have unnecessary NULL values because different products have different attributes.

We can solve this using separate tables or JSON columns in SQL, but managing frequently changing attributes can become complicated.
This is where NoSQL databases like MongoDB become useful.
MongoDB stores data in documents, and different documents can have different structures.
Shirt:
{
  "name": "Nike Shirt",
  "price": 999,
  "attributes": {
    "color": "Black",
    "size": "L",
    "material": "Cotton"
  }
}
Mobile:
{
  "name": "iPhone",
  "price": 80000,
  "attributes": {
    "RAM": "8GB",
    "storage": "256GB",
    "processor": "A19"
  }
}
Notice that both documents have different attributes. We don't need to maintain exactly the same structure.

This is called a flexible schema.

### **Structured vs semi-structured data**

- Structured data: Data follows a predefined structure. Example: banking transactions, employee records, orders. SQL is generally a natural choice.
- Semi-structured data: Data has some organization, but different records can have different fields. Example: product catalogs, flexible user profiles. NoSQL can be useful.
- Unstructured data: Images, videos, audio and PDFs. These are generally stored in object storage like Amazon S3, while their URLs and metadata are stored in a database.

Important: SQL can also store JSON and unstructured binary data. Don't assume that all unstructured data must go into NoSQL.

## **2. ACID properties**

Imagine Rahul transfers ₹500 to Aman.

Two operations must happen:

1. Rahul's balance decreases by ₹500.
2. Aman's balance increases by ₹500.

What if Rahul's money is deducted but the application crashes before Aman's balance increases?

This is where ACID properties help.

- Atomicity: Either both operations succeed or neither succeeds. If one fails, the transaction rolls back.
- Consistency: The database must follow its defined rules before and after a transaction. For example, an account balance must not violate its constraints.
- Isolation: Multiple transactions happening simultaneously should not interfere with each other incorrectly.
- Durability: Once a transaction is committed, its changes should survive server crashes and restarts.

SQL databases like PostgreSQL and MySQL provide strong ACID transaction support.

However, NoSQL doesn't automatically mean no ACID. MongoDB also supports ACID transactions.

### **When to choose SQL vs NoSQL?**

| SQL                   | NoSQL                                   |
| --------------------- | --------------------------------------- |
| Banking applications  | Flexible product catalogs               |
| Employee management   | User activity feeds                     |
| Orders and payments   | Chat messages                           |
| Inventory management  | Frequently changing document structures |
| Complex relationships | Document-oriented data                  |

Don't choose NoSQL just because you have millions of records. SQL databases can handle millions and billions of records too.

Choose based on data structure, relationships, access patterns, consistency requirements and scaling needs.

## **3. Elasticsearch and Search Functionality**

Imagine you're building Amazon.

A user searches for `iphon`, but your database contains `iPhone`.

A normal exact-match search might return no results.

We want search functionality that handles spelling mistakes, partial matches and different ways of writing words.

This is where Elasticsearch comes in.

Elasticsearch is a distributed search and analytics engine used for fast full-text searching.

It works using an inverted index.

For example, suppose you have these products:

1. iPhone 17 Pro
2. Samsung Galaxy S25
3. iPhone 16

Elasticsearch creates an index that maps words to documents.

| Word    | Product IDs |
| ------- | ----------- |
| iPhone  | 1, 3        |
| Samsung | 2           |
| Galaxy  | 2           |
| Pro     | 1           |

When someone searches for `iPhone`, Elasticsearch can quickly find matching products without scanning every product individually.

### **Fuzzy search vs semantic search**

Fuzzy search handles spelling mistakes.

Example:

- User searches: `iphon`
- Actual product: `iPhone`

It can match them using techniques like Levenshtein distance, which calculates the number of character changes required to convert one word into another.

Semantic search focuses on meaning rather than exact words.

Example:

- User searches: `best phone for photography`.
- Product: `iPhone 17 Pro`.

Even if the exact phrase isn't present in the product name, semantic search can identify that the product is relevant.

Semantic search commonly uses embeddings and vector databases.

The process:

1. Convert text into numerical embeddings.
2. Store embeddings in a vector database.
3. Convert the user's search query into an embedding.
4. Find similar vectors based on meaning.

Examples of vector databases include Pinecone, Qdrant and Weaviate.

In short:

- Fuzzy search = Similar spelling.
- Semantic search = Similar meaning.

Elasticsearch can also support vector search, so a separate vector database isn't always necessary.

## **4. Data Warehouses for Analytics**

Imagine you run an e-commerce application.

Your database stores thousands of daily transactions.

Now your company wants answers to questions like:

- What was our total revenue last year?
- Which product generated the most sales?
- Which month had the highest revenue?
- Which city has the most customers?

You could run complex SQL queries on your production database, but these analytical queries might slow down normal application operations.

This is where a data warehouse comes in.

A data warehouse is a centralized system designed to store historical data from multiple sources for analytics and reporting.

For example, it collects data from:

- PostgreSQL: Customer information.
- MongoDB: Product information.
- Payment service: Payment records.
- Application logs: User activities.

The data is cleaned, transformed and stored in the warehouse.

This process is commonly called ETL:

- Extract: Collect data from different sources.
- Transform: Clean and organize the data.
- Load: Store the processed data in the warehouse.

### **OLTP vs OLAP**

| OLTP                       | OLAP                       |
| -------------------------- | -------------------------- |
| Handles daily transactions | Handles analytical queries |
| Places orders              | Analyzes sales             |
| Updates user information   | Analyzes customer trends   |
| Current operational data   | Historical data            |

Popular data warehouses include Google BigQuery, Amazon Redshift and Snowflake.

## **5. Cassandra DB**

Imagine you're building WhatsApp.

Millions of users are sending messages simultaneously. Your system needs to:

- Handle massive numbers of writes.
- Store billions of messages.
- Distribute data across multiple servers.
- Continue working even if some servers fail.

This is where Apache Cassandra becomes useful.

Cassandra is a distributed wide-column NoSQL database designed for highly available, scalable workloads.

### **How does Cassandra work?**

Imagine you have three database servers:

- Node A
- Node B
- Node C

Cassandra distributes data across these nodes. It can also maintain replicas of data on multiple nodes.

If one node fails, other replicas can continue serving requests, depending on the configured consistency level.

Unlike traditional master-slave architectures, Cassandra uses a peer-to-peer architecture. Every node can accept requests.

This makes horizontal scaling easier.

### **What data do we store in Cassandra?**

Cassandra is commonly used for:

- Chat messages.
- IoT sensor readings.
- Application logs.
- User activity events.
- Time-series data.

It uses a wide-column data model.

For example, a chat application might store messages using:

- conversation_id
- message_time
- sender_id
- message_text

Cassandra uses CQL (Cassandra Query Language), which looks similar to SQL.

However, it doesn't support traditional relational joins like PostgreSQL.

You design tables according to the queries you need to execute. This is called query-driven data modeling.

Its major strength is handling large, distributed, write-heavy workloads.

## **6. Final comparison: When to use what?**

| Technology           | When to use                                  |
| -------------------- | -------------------------------------------- |
| PostgreSQL / MySQL   | Structured data, relationships, transactions |
| MongoDB              | Flexible, semi-structured documents          |
| Cassandra            | Massive distributed, write-heavy workloads   |
| Elasticsearch        | Full-text and fuzzy search                   |
| Vector DB            | Semantic search using embeddings             |
| BigQuery / Snowflake | Historical analytics and reporting           |

### **One practical example**

Imagine you're building Amazon:

- Users, orders and payments → PostgreSQL.
- Flexible product catalog → MongoDB.
- Product search → Elasticsearch.
- Semantic product search → Vector search.
- Massive user activity events → Cassandra.
- Sales analytics and reports → BigQuery.

Remember: You don't need all these databases in one application. Each adds complexity. Choose only what your application's requirements justify.