# Week 4 — API Gateway, DynamoDB, and Serverless

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 01:57:08 | **Videos:** 10

This file covers the fourth week of the course in detail: Amazon API Gateway and how it connects with Lambda, Amazon DynamoDB (fundamentals, table design and keys, operations and indexing), messaging with SQS and SNS, EventBridge and Step Functions, serverless architecture design, and finally building a complete serverless REST API in two parts. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. Comparison tables are included where they help, and the file ends with a Week 4 at a Glance table and a glossary of the week's terms.

## Table of Contents

75. [API Gateway Fundamentals](https://www.youtube.com/watch?v=3NoFZ46Otiw) — 00:14:10
76. [API Gateway Integration with Lambda](https://www.youtube.com/watch?v=MFjOAJQTi6U) — 00:12:31
77. [DynamoDB Fundamentals](https://www.youtube.com/watch?v=zggTIAuvPbU) — 00:15:00
78. [DynamoDB Table Design and Keys](https://www.youtube.com/watch?v=g-ve4jFy6CM) — 00:15:21
79. [DynamoDB Operations and Indexing](https://www.youtube.com/watch?v=hteb5lURfnI) — 00:12:33
80. [Amazon SQS and SNS Messaging](https://www.youtube.com/watch?v=nhzd_ImmbwE) — 00:13:44
81. [Amazon EventBridge and Step Functions](https://www.youtube.com/watch?v=ZnOtu_IfFys) — 00:10:18
82. [Serverless Architecture Design](https://www.youtube.com/watch?v=jKIaKTVhXTE) — 00:07:46
83. [Building Serverless REST API Part I](https://www.youtube.com/watch?v=Y4ni9oJef_M) — 00:08:34
84. [Building Serverless REST API Part II](https://www.youtube.com/watch?v=fXkozvJ1uYM) — 00:07:11

---

## 75. API Gateway Fundamentals
**Duration:** 00:14:10 | **Video:** https://www.youtube.com/watch?v=3NoFZ46Otiw

### Definition

Amazon API Gateway is a fully managed AWS service for creating, publishing, securing, and monitoring APIs. An API is the door through which one application talks to another. API Gateway sits in front of your backend — a Lambda function, an EC2 application, or another HTTP service — and receives every request first. It checks who is calling, controls how many requests are allowed, passes the request to the backend, and returns the response. You do not manage any server for this; AWS runs the gateway and it scales automatically with traffic.

### In Detail

**Why an API needs a gateway**

Imagine your mobile app talks directly to a Lambda function or a database. There is no single place to check the user's identity, stop abuse, or count requests. API Gateway becomes that single front door. The client only knows one clean URL, for example `https://api.example.com/users`. Behind that URL you can change the backend later and the client does not need to change anything.

**Resources and methods**

An API in API Gateway is built from **resources** and **methods**. A resource is a path, such as `/users` or `/users/{id}`. The part in curly brackets is a path parameter, so `/users/123` means the user whose id is 123. A method is the HTTP verb used on that resource: GET to read, POST to create, PUT or PATCH to update, and DELETE to remove. So `GET /users` can list all users, `POST /users` can create a user, and `GET /users/{id}` can return one user. This style is called a REST API, because the URL names the thing (the resource) and the method says what to do with it.

**Three types of APIs**

API Gateway offers three API types. A **REST API** is the full-featured option: API keys, usage plans, request validation, caching, and fine control over requests and responses. An **HTTP API** is simpler and cheaper, made mainly for Lambda and HTTP backends, with built-in CORS and JWT authorization, but fewer advanced features. A **WebSocket API** keeps a two-way connection open between client and server, which suits chat apps, live dashboards, and games. For most student projects and interviews, REST API and HTTP API are the two to compare.

**Stages and deployment**

Creating resources and methods is not enough; you must **deploy** the API to a **stage**, such as `dev`, `test`, or `prod`. Each stage gets its own URL, so you can test changes in `dev` while real users keep using `prod`. A deployment is a snapshot of the API at that moment. If you change a method and do not deploy again, the live stage still serves the old version. This is a very common beginner mistake: the console shows the new setting, but the URL still behaves the old way because nobody deployed.

**Security, throttling, and API keys**

API Gateway can protect your API in several ways. IAM authorization checks AWS credentials. A Lambda authorizer runs your own code to validate a token. Amazon Cognito can check user-pool tokens. You can also require an **API key** and attach it to a **usage plan**, which sets a rate limit (requests per second) and a quota (requests per day or month). **Throttling** protects the backend from sudden floods: if a client sends too many requests, the gateway returns HTTP 429 (Too Many Requests) instead of letting the backend fall over. **Caching** can store responses for a short time so repeated identical requests do not hit the backend again. API Gateway also writes logs and metrics to CloudWatch, so you can see request counts, errors, and latency.

**Endpoint types**

A REST API can be **edge-optimized** (requests go through CloudFront edge locations, good for users spread across the world), **regional** (the API lives in one region, good when clients are in the same region), or **private** (reachable only from inside a VPC through a VPC endpoint). For learning, regional is the usual choice.

### Real-Life Example

A food-delivery startup in Faisalabad has a mobile app, a restaurant dashboard, and a rider app. All three need the same data: menus, orders, and order status. Instead of giving each app direct access to the backend, the team publishes one API Gateway API: `GET /restaurants`, `POST /orders`, `GET /orders/{id}`. During a Friday evening rush, throttling stops one buggy app version from flooding the system, and the usage plan shows how many requests each partner is making.

### Key Terms

- **API (Application Programming Interface)** — A defined way for one application to request data or actions from another.
- **Resource** — A path in the API, such as `/users` or `/users/{id}`.
- **Method** — The HTTP verb on a resource: GET, POST, PUT, PATCH, or DELETE.
- **Stage** — A deployed version of the API, such as `dev` or `prod`, with its own URL.
- **Deployment** — Publishing a snapshot of the API to a stage so clients can call it.
- **Throttling** — Limiting how many requests per second a client may send; extra requests get HTTP 429.
- **API key and usage plan** — A key identifies a client; a usage plan sets its rate limit and quota.
- **Authorizer** — A check that decides whether a request is allowed, for example IAM, Cognito, or a Lambda authorizer.

### Remember / Exam Point

- API Gateway is a managed front door for APIs: it receives, secures, throttles, and routes requests to a backend.
- Resource = path, method = HTTP verb. `GET /users/{id}` reads one user.
- REST API = full features; HTTP API = simpler and cheaper; WebSocket API = two-way live connection.
- You must deploy to a stage (dev/prod) after changes, otherwise the live URL does not change.
- Throttling returns HTTP 429 and protects the backend; API keys with usage plans control per-client limits.
- Endpoint types: edge-optimized, regional, and private (VPC only).

---

## 76. API Gateway Integration with Lambda
**Duration:** 00:12:31 | **Video:** https://www.youtube.com/watch?v=MFjOAJQTi6U

### Definition

This video connects the two services from Week 3 and Week 4: API Gateway receives an HTTP request and invokes a Lambda function to handle it. This pair is the heart of most serverless APIs on AWS. The browser or mobile app calls a URL, API Gateway passes the request details to Lambda as an event, the function runs your code, and its return value becomes the HTTP response. No server stays running in between; you pay only when a request actually arrives.

### In Detail

**How the request reaches Lambda**

When a client sends `GET /users/123?name=Ali`, API Gateway does not forward raw HTTP to Lambda. It converts the request into a JSON **event** object. The event contains the HTTP method, the path, path parameters (`id = 123`), query string parameters (`name = Ali`), headers, and the request body for POST or PUT. Your Lambda code reads these fields from the event, does its work — for example reading from DynamoDB — and returns a response object with `statusCode`, `headers`, and `body`. API Gateway turns that object back into a real HTTP response for the client.

**Lambda proxy integration**

The recommended setup is **Lambda proxy integration** (also called AWS_PROXY). In proxy mode, API Gateway passes the whole request to Lambda as the event described above, and Lambda controls the full response, including the status code and headers. The body must be a string, so in Python you normally return `json.dumps(data)` as the body, not the raw dictionary. If the returned format is wrong — for example the body is not a string — API Gateway returns HTTP 502 Bad Gateway, even though the Lambda function itself ran. Remembering this saves hours of debugging.

The older alternative is non-proxy (custom) integration, where you write mapping templates to transform the request and response between API Gateway and Lambda. It gives control, but it is more work, so new projects almost always use proxy integration.

**Permissions: who may invoke the function**

API Gateway needs permission to invoke your Lambda function. When you attach a function in the console, AWS adds a resource-based policy to the function that allows the `apigateway.amazonaws.com` service to invoke it, limited to your API. Separately, the Lambda function has its own **execution role**, which decides what the function itself may do, such as reading a DynamoDB table or writing logs. Keep these two apart: one permission lets API Gateway call Lambda; the other lets Lambda call other AWS services. Many "Access Denied" problems come from mixing them up.

**Practical steps in the console**

1. Create a Lambda function, for example `getUser`, with a simple handler that reads `event["pathParameters"]["id"]` and returns a JSON body with status code 200.
2. In API Gateway, create a REST API, add the resource `/users`, then a child resource `/{id}`.
3. Add a GET method on `/{id}`, choose Lambda integration, enable Lambda proxy integration, and select the function.
4. Deploy the API to a stage, for example `dev`.
5. Copy the invoke URL and test it in a browser or Postman: `https://<api-id>.execute-api.<region>.amazonaws.com/dev/users/123`.
6. Check CloudWatch Logs for the function if the response is not what you expected.

**CORS**

If a web page from one domain calls an API on another domain, the browser checks **CORS** (Cross-Origin Resource Sharing). You must enable CORS on the resource so API Gateway answers the browser's preflight OPTIONS request and returns headers such as `Access-Control-Allow-Origin`. In proxy integration, your Lambda response should also include that header. A request that works in Postman but fails in the browser is very often a CORS problem, because Postman does not enforce CORS.

**Errors and status codes**

Your code should return honest status codes: 200 for success, 201 when something is created, 400 when the client sent bad input, 404 when the item does not exist, and 500 for server errors. Wrap the handler in error handling so an exception becomes a clean 500 response with a message, instead of a confusing 502 from the gateway.

### Real-Life Example

A student builds a small notes app. The web page calls `POST /notes` with the note text. API Gateway converts the request into an event, the Lambda function saves the note in DynamoDB and returns status 201 with the new note id. When the page later calls `GET /notes`, another Lambda function reads the table and returns the list. The whole backend runs only when someone actually uses the app, so the monthly cost stays near zero.

### Key Terms

- **Lambda proxy integration** — API Gateway passes the full request to Lambda as a JSON event and Lambda returns the full HTTP response.
- **Event** — The JSON object Lambda receives, containing method, path, parameters, headers, and body.
- **statusCode / headers / body** — The three parts a Lambda function returns in proxy mode; body must be a string.
- **Execution role** — The IAM role that decides what the Lambda function itself is allowed to do.
- **Resource-based policy** — The permission on the function that allows API Gateway to invoke it.
- **CORS** — Browser rules for calling an API from a different domain; must be enabled for web frontends.
- **Invoke URL** — The public URL of a deployed stage, used by clients to call the API.

### Remember / Exam Point

- API Gateway + Lambda is the standard serverless API pattern; no server runs between requests.
- In proxy integration, Lambda receives the whole request as an event and must return statusCode, headers, and a string body.
- A wrong response format gives HTTP 502 even if the function ran fine.
- Two different permissions: API Gateway may invoke Lambda (resource policy); Lambda may use AWS services (execution role).
- Always deploy to a stage after adding methods, and enable CORS for browser-based clients.

---

## 77. DynamoDB Fundamentals
**Duration:** 00:15:00 | **Video:** https://www.youtube.com/watch?v=zggTIAuvPbU

### Definition

Amazon DynamoDB is a fully managed NoSQL database from AWS. Instead of tables with fixed rows and columns like a traditional SQL database, DynamoDB stores **items** (like records) made of **attributes** (like fields), and different items in the same table can have different attributes. AWS handles the servers, replication, backups, and scaling. DynamoDB is built for applications that need very fast responses — single-digit milliseconds — at almost any scale, such as shopping carts, game data, session stores, and mobile app backends.

### In Detail

**Tables, items, and attributes**

A DynamoDB **table** is a collection of items. An **item** is one record, for example one user or one order. Each item is made of **attributes**, which are name-and-value pairs such as `name: "Ali"`, `age: 21`, or `city: "Faisalabad"`. Unlike a SQL table, there is no fixed schema for attributes: one user item can have a `phone` attribute and another user item may not have it at all. The only required part is the primary key, which is explained in the next video. Attribute values can be strings, numbers, booleans, lists, maps (nested objects), sets, and binary data. A single item can be up to 400 KB in size.

**Fully managed and highly available**

With DynamoDB you never patch a database server, choose an instance size, or set up replication by hand. Data is automatically copied across multiple Availability Zones in the region, so if one data center has a problem, the table keeps working. This is a big difference from running MySQL on an EC2 instance, where availability and backups are your own job. Amazon RDS sits in between: it is managed, but you still choose instance sizes and it is a relational (SQL) database.

**Capacity: on-demand and provisioned**

DynamoDB charges mainly for the reads and writes you perform and the storage you use. In **on-demand mode**, you pay per request and DynamoDB scales up and down by itself; this is the easiest choice for new projects and unpredictable traffic. In **provisioned mode**, you reserve read and write capacity units (RCU and WCU) in advance, which can be cheaper for steady, predictable workloads, and you can add auto scaling. One write capacity unit is one write per second for an item up to 1 KB; one read capacity unit is one strongly consistent read per second for an item up to 4 KB. For learning and small projects, on-demand avoids capacity errors completely.

**Consistency**

When you write an item and immediately read it back, DynamoDB offers two choices. An **eventually consistent** read is the default and cheaper; it usually returns the latest data, but there is a small chance it returns slightly older data for a moment. A **strongly consistent** read always returns the latest data, but costs twice as much read capacity. Most applications are fine with eventual consistency; use strong consistency only where the newest value truly matters, such as checking a balance right after a payment.

**Useful built-in features**

DynamoDB includes several features that you switch on rather than build yourself. **Point-in-time recovery (PITR)** keeps continuous backups so you can restore the table to any second in the last 35 days. **TTL (Time to Live)** automatically deletes items after a timestamp you set, which is perfect for sessions and temporary data. **DynamoDB Streams** records every change to the table in order, so a Lambda function can react when an item is created or updated. **Global tables** replicate a table across regions for worldwide low latency. **DAX** is an in-memory cache in front of DynamoDB for microsecond reads. Encryption at rest is on by default.

**When DynamoDB fits, and when it does not**

Choose DynamoDB when your access patterns are simple and known — get an item by its key, list items for one user — and you need speed and scale without managing servers. Choose a relational database such as RDS when your data has complex relationships and you need joins and flexible SQL queries across many tables. DynamoDB does not support joins; if you design for DynamoDB, you shape the data around the questions your application will ask.

### Real-Life Example

An online store keeps each customer's shopping cart in DynamoDB. The cart is read and updated many times while the customer shops, traffic jumps during a sale, and each cart looks a little different. On-demand capacity absorbs the sale-day spike, reads return in milliseconds, and TTL deletes carts that were abandoned weeks ago. Nobody on the team manages a database server.

### Key Terms

- **Table** — A collection of items in DynamoDB.
- **Item** — One record in a table, made of attributes; maximum size 400 KB.
- **Attribute** — A name-and-value pair inside an item, such as `city: "Lahore"`.
- **NoSQL** — A database style without fixed rows, columns, and joins; DynamoDB is key-value and document based.
- **On-demand mode** — Pay per read and write; DynamoDB scales automatically.
- **Provisioned mode** — Reserve read/write capacity units (RCU/WCU) in advance.
- **Eventual consistency** — A read that usually returns the latest data but may briefly return older data; the default.
- **Strong consistency** — A read that always returns the latest data, at double the read cost.
- **TTL** — Automatic deletion of items after a set time.
- **DynamoDB Streams** — An ordered record of item changes that Lambda can react to.

### Remember / Exam Point

- DynamoDB is a managed NoSQL database: tables, items, attributes; no fixed schema except the key, and no joins.
- Data is replicated across Availability Zones automatically; you manage no servers.
- On-demand = pay per request and auto-scale; provisioned = reserve RCU/WCU for steady traffic.
- Eventual consistency is the default and cheaper; strong consistency costs double.
- PITR for backups, TTL for auto-expiry, Streams for change events, Global Tables for multi-region.

---

## 78. DynamoDB Table Design and Keys
**Duration:** 00:15:21 | **Video:** https://www.youtube.com/watch?v=g-ve4jFy6CM

### Definition

Every DynamoDB table needs a **primary key** that uniquely identifies each item. The primary key is either a single **partition key** or a combination of a partition key and a **sort key**. This video explains how those keys decide where data is stored, how fast queries run, and why good key design is the most important decision you make in DynamoDB. In a SQL database you design tables first and write queries later; in DynamoDB you think about your access patterns first and design the keys to answer them.

### In Detail

**Partition key: where the item lives**

The partition key (also called the hash key) is hashed by DynamoDB to decide which physical partition stores the item. All items with the same partition key value live together. A good partition key has many different values and spreads requests evenly — for example `userId` in a users table, because requests come for many different users. A bad partition key sends most traffic to one value, such as using `status = "active"` for almost every item. That creates a **hot partition**: one partition gets overloaded while others sit idle, and requests start getting throttled even though the table as a whole has capacity. High cardinality — many unique values — is the goal.

**Sort key: order inside a partition**

When a table also has a sort key (range key), items sharing a partition key are stored sorted by the sort key value. The pair (partition key + sort key) must be unique, but the same partition key can appear many times with different sort keys. This is how one table holds related items together: in an orders table, the partition key can be `customerId` and the sort key can be `orderDate#orderId`. Then "give me all orders for customer 123, newest first" is one fast Query, because those items sit together in sorted order. Sort keys also support conditions such as begins-with and between, so you can ask for orders in a date range.

**Simple key vs composite key**

A table with only a partition key has a **simple primary key**; each partition key value appears once, like a users table keyed by `userId`. A table with partition key plus sort key has a **composite primary key**; it models one-to-many relationships inside a single table. Choosing between them depends on your questions: if you only ever fetch one item by its id, a simple key is enough. If you need lists of related items, you want a sort key.

**Access patterns first**

The DynamoDB design rule is: write down the questions first. For a small shop app the questions might be: get a user by id; list a user's orders; get one order by its id; list products in a category. Then choose keys so each question becomes a direct Query instead of scanning the whole table. This is the opposite habit from SQL, where you normalize data into many tables and join at query time. DynamoDB has no joins, so related data is often stored together in one table — this is called **single-table design**. In single-table design, generic key names like `PK` and `SK` hold values such as `USER#123` and `ORDER#2026-12-31#456`, so users, orders, and products can live in one table and be fetched together when needed. You do not need full single-table design for a student project, but you should understand the idea, because it appears in interviews and AWS exams.

**Key design mistakes to avoid**

Do not use a low-cardinality partition key such as `country` if most users are from one country. Do not use a value that grows in one direction for every write, such as only today's date, because all new writes hit the same partition. Do not design keys before listing access patterns. And remember that the primary key cannot be changed after the table is created — if the key design is wrong, you create a new table and copy the data. That is why this video spends time on design before operations.

**Practical example of choosing keys**

For a notes app: partition key `userId`, sort key `noteId` (or a timestamp-based id). "List my notes" is a Query on one partition key. "Get one note" uses both keys. Notes are naturally sorted if the sort key starts with the creation date. One table, one fast query per screen — exactly what DynamoDB is good at.

### Real-Life Example

A university portal stores students and their course registrations. If the partition key were `department`, the Computer Science partition would receive almost all traffic during enrollment week and get throttled. Using `studentId` as the partition key and `courseCode` as the sort key spreads the load across all students, and "show this student's courses" becomes one quick query.

### Key Terms

- **Primary key** — The attribute(s) that uniquely identify an item: partition key alone, or partition key + sort key.
- **Partition key (hash key)** — Decides which partition stores the item; should have many unique values.
- **Sort key (range key)** — Orders items within one partition key value; enables range and begins-with queries.
- **Composite primary key** — Partition key plus sort key together.
- **Hot partition** — One partition key value receiving far more traffic than others, causing throttling.
- **Cardinality** — How many unique values an attribute has; high cardinality is good for partition keys.
- **Access pattern** — A specific question your application asks the database, such as "list orders for a customer".
- **Single-table design** — Storing different entity types in one table with generic PK/SK values like `USER#123`.

### Remember / Exam Point

- Primary key = partition key, or partition key + sort key. It cannot be changed after table creation.
- Partition key decides storage location; choose high-cardinality values to avoid hot partitions.
- Sort key keeps related items together in order and enables range queries.
- Design from access patterns first; DynamoDB has no joins, so related data is stored together.
- Single-table design uses generic PK/SK with prefixed values like `USER#123`, `ORDER#456`.

---

## 79. DynamoDB Operations and Indexing
**Duration:** 00:12:33 | **Video:** https://www.youtube.com/watch?v=hteb5lURfnI

### Definition

This video covers the everyday operations on a DynamoDB table — putting, getting, updating, deleting, querying, and scanning items — and then **secondary indexes**, which let you query the table by attributes other than the primary key. A Global Secondary Index (GSI) has its own partition key and optional sort key; a Local Secondary Index (LSI) shares the table's partition key but uses a different sort key. Indexes are how you answer new questions without scanning the whole table.

### In Detail

**Basic item operations**

The four basic operations work on one item at a time using its primary key. **PutItem** creates an item or replaces it completely if the key already exists. **GetItem** reads one item by its full key. **UpdateItem** changes specific attributes of an existing item without replacing the rest — for example increasing a counter or setting a new status. **DeleteItem** removes one item by key. For many items at once, **BatchWriteItem** and **BatchGetItem** handle groups of requests together, and **TransactWriteItems** makes several writes succeed or fail together, which matters when two changes must never happen separately, such as debiting one account and crediting another.

**Condition expressions**

Writes can carry a condition, so the change happens only if the condition is true. For example, "update the stock only if stock is greater than zero" or "create this user only if the userId does not already exist". If the condition fails, DynamoDB returns an error and changes nothing. Conditions are the safe way to avoid overwriting data or selling an item that is out of stock when two requests arrive at the same time.

**Query vs Scan**

A **Query** reads items that share one partition key value, optionally filtered by the sort key. It is fast and cheap because DynamoDB goes straight to the right partition. A **Scan** reads every item in the table and then applies any filter, so it gets slower and more expensive as the table grows. The rule is simple: design keys and indexes so your application uses Query, and treat Scan as a last resort for small tables or one-time jobs. A filter expression on a Scan does not save read cost, because DynamoDB reads the items first and filters afterwards. Results also come back in pages (up to 1 MB per page); if there is more data, the response includes a `LastEvaluatedKey`, and you send it back to get the next page.

**Global Secondary Index (GSI)**

A GSI is like a second view of the table with a different key. Suppose the table's key is `userId`, but you also need "find the user by email". A GSI with partition key `email` answers that with a Query instead of a Scan. A GSI can have its own sort key too, it can be added or removed at any time, and you choose which attributes are copied into it (the projection). GSIs are eventually consistent — a new item may take a moment to appear in the index — and they have their own capacity cost in provisioned mode. A table can have many GSIs, but each one adds write cost, so create only the indexes your access patterns need.

**Local Secondary Index (LSI)**

An LSI keeps the same partition key as the table but uses a different sort key. For example, orders keyed by `customerId` + `orderDate` could have an LSI with sort key `totalAmount`, to list a customer's orders sorted by amount. LSIs must be created when the table is created; you cannot add one later. They support strongly consistent reads, unlike GSIs. In practice, GSIs are used far more often because they are flexible.

**Practical steps in the console**

1. Open the table and use Explore items to insert a few sample items.
2. Run a Query with a partition key value and see only matching items return.
3. Run a Scan and compare how it reads everything.
4. Add a GSI on another attribute, wait for it to become active, and query through the index.
5. Update an item with a condition expression and observe the error when the condition is false.

### Real-Life Example

A library app stores borrow records with partition key `studentId` and sort key `borrowDate`. "Show my borrowed books" is a Query. Later the librarian asks, "which students currently have this book?" That question needs the book as the key, so the team adds a GSI with partition key `bookId`. The same data now answers both questions quickly, with no Scan over every record.

### Key Terms

- **PutItem / GetItem / UpdateItem / DeleteItem** — Create-or-replace, read, modify, and delete one item by its key.
- **Query** — Read items sharing one partition key value; fast and efficient.
- **Scan** — Read every item in the table; slow and costly on large tables.
- **Condition expression** — A rule that must be true for a write to happen.
- **GSI (Global Secondary Index)** — An index with its own partition key (and optional sort key); can be added anytime; eventually consistent.
- **LSI (Local Secondary Index)** — Same partition key as the table, different sort key; must be created with the table.
- **Projection** — Which attributes are copied into an index.
- **LastEvaluatedKey** — Marker returned when results are paged; send it back to fetch the next page.

### Remember / Exam Point

- Query uses the key and is efficient; Scan reads the whole table — avoid Scan in application code.
- PutItem replaces the whole item; UpdateItem changes only named attributes.
- Condition expressions make writes safe, such as "only if stock > 0".
- GSI = different partition key, add anytime, eventually consistent. LSI = same partition key, different sort key, create only with the table.
- Filter expressions do not reduce Scan read cost; results are paged with LastEvaluatedKey.

---

## 80. Amazon SQS and SNS Messaging
**Duration:** 00:13:44 | **Video:** https://www.youtube.com/watch?v=nhzd_ImmbwE

### Definition

Amazon SQS (Simple Queue Service) and Amazon SNS (Simple Notification Service) are messaging services that let parts of an application communicate without being directly connected. SQS is a **queue**: one part sends a message, the message waits safely, and another part picks it up and processes it. SNS is **publish/subscribe**: one part publishes a message to a topic, and every subscriber receives a copy. Together they make systems loosely coupled, so a slow or failed component does not bring down the whole application.

### In Detail

**Why decouple with a queue**

Suppose a website accepts an order and must then send an email, update stock, and generate an invoice. If all of that happens inside the web request, the user waits, and if the email service is down, the order fails. With SQS, the website puts an "order placed" message in a queue and answers the user immediately. Worker processes — often Lambda functions — take messages from the queue and do the slower work in the background. If a worker crashes, the message becomes visible again and another worker retries it. If traffic spikes, messages simply wait in the queue instead of overwhelming the workers; this is called buffering or load leveling.

**How SQS works**

A producer sends a message to the queue. A consumer receives the message, which makes it temporarily invisible to other consumers for the **visibility timeout** period. The consumer processes it and then deletes it. If the consumer fails before deleting, the timeout expires and the message reappears for another try — so messages are delivered at least once, and your processing code should be **idempotent**, meaning processing the same message twice causes no harm. Messages can stay in the queue for up to 14 days. Consumers can use **long polling**, waiting a few seconds for a message to arrive, which reduces empty responses and cost. A **dead-letter queue (DLQ)** collects messages that fail repeatedly, so you can inspect them instead of retrying forever.

**Standard queue vs FIFO queue**

A **standard queue** offers very high throughput and at-least-once delivery, but messages may occasionally arrive out of order or more than once. A **FIFO queue** (First In, First Out) guarantees order and exactly-once processing, but with lower throughput. Choose standard for most background jobs; choose FIFO when order truly matters, such as processing bank transactions or steps of one order in sequence. FIFO queues use message group IDs to keep order within a group while different groups process in parallel.

**How SNS works**

SNS works the other way around: it pushes. A publisher sends one message to a **topic**, and SNS delivers a copy to every subscription — an email address, an SMS number, a Lambda function, an SQS queue, or an HTTP endpoint. Subscribers can use **filter policies** so they receive only messages that match certain attributes, for example only orders from one city. SNS is the right tool for alerts and announcements: "a new order arrived", "the server CPU is too high", "a file was uploaded".

**Fanout: SNS plus SQS together**

A very common pattern combines both: publish once to an SNS topic, and subscribe several SQS queues to it. Each queue gets its own copy and its own workers process at their own speed — one queue for emails, one for invoices, one for analytics. If the analytics workers fall behind, their messages wait safely in their queue and the email flow is unaffected. This is called the **fanout pattern**, and it appears often in AWS exams and real architectures.

### Real-Life Example

An online store in Lahore publishes an "order confirmed" event to an SNS topic. The customer's email and SMS subscriptions send confirmations, an SQS queue feeds the warehouse system that packs the order, and another queue feeds the reporting system. On a big sale day the warehouse queue grows, but customers still get instant confirmations and no order is lost.

### Key Terms

- **Queue** — A holding area where messages wait until a consumer processes them.
- **Producer / consumer** — The sender of messages and the worker that receives and processes them.
- **Visibility timeout** — Time a received message stays hidden from other consumers while being processed.
- **Dead-letter queue (DLQ)** — A queue that collects messages which keep failing, for later inspection.
- **Standard vs FIFO queue** — Standard: high throughput, at-least-once, best-effort order. FIFO: strict order and exactly-once, lower throughput.
- **Topic** — The SNS channel publishers send to and subscribers receive from.
- **Publish/subscribe (pub/sub)** — One message delivered to many subscribers at once.
- **Fanout pattern** — SNS topic feeding multiple SQS queues, each processing its own copy.
- **Idempotent** — Safe to process more than once with the same result.

### Remember / Exam Point

- SQS = pull-based queue for decoupling and buffering; SNS = push-based pub/sub for notifications and fanout.
- A message is deleted only after successful processing; otherwise it reappears after the visibility timeout.
- Standard queues are at-least-once and may reorder; FIFO guarantees order and exactly-once.
- Use a DLQ for poison messages, long polling to reduce empty receives, and make consumers idempotent.
- SNS + multiple SQS queues = fanout pattern.

---

## 81. Amazon EventBridge and Step Functions
**Duration:** 00:10:18 | **Video:** https://www.youtube.com/watch?v=ZnOtu_IfFys

### Definition

Amazon EventBridge and AWS Step Functions both coordinate work between services, but in different ways. **EventBridge** is an event bus: services publish events such as "order placed" or "file uploaded", and rules route each event to the right targets. **Step Functions** is a workflow service: you draw a state machine of steps — do this, then check that, then run these in parallel — and AWS runs the steps in order, handling retries and errors. EventBridge reacts to things that happen; Step Functions controls a process from start to finish.

### In Detail

**EventBridge: events and rules**

An **event** is a small JSON message describing something that happened, with fields such as source, detail-type, and detail. AWS services publish events automatically — for example EC2 instance state changes or S3 object creation through EventBridge integration — and your own applications can publish custom events too. An **event bus** receives events, and **rules** match events by pattern: for example, source equals `myapp.orders` and detail-type equals `OrderPlaced`. When a rule matches, it sends the event to one or more **targets**, such as a Lambda function, an SQS queue, an SNS topic, or a Step Functions state machine. One event can trigger several targets, and each target works independently.

**Schedules**

EventBridge also runs things on a schedule using cron or rate expressions — for example, invoke a Lambda function every day at 9 AM to send a summary email, or every five minutes to check a website. This replaces keeping a server running just to run a cron job. (Scheduled rules were originally part of CloudWatch Events; EventBridge is its successor.)

**Step Functions: state machines**

A Step Functions **state machine** is a workflow written in Amazon States Language (a JSON format) or drawn in the visual Workflow Studio. Each **state** is a step: a **Task** state does work, usually invoking a Lambda function or calling an AWS service directly; a **Choice** state branches based on data; a **Parallel** state runs branches at the same time; a **Map** state repeats steps for each item in a list; a **Wait** state pauses; and **Pass**, **Succeed**, and **Fail** states move data or end the workflow. The output of one state becomes the input of the next, and the console shows a visual graph of every execution, so you can see exactly where a run succeeded or failed.

**Retries, errors, and long processes**

Step Functions shines where a process has many steps and must not lose track: order processing (charge payment, reserve stock, arrange delivery, send confirmation), data pipelines, or approval flows that wait hours for a human to click approve. Each task can have retry rules with backoff, and catch rules that send failures to a cleanup or notification step. Because the workflow state is stored by AWS, a process can wait for days without any server running. There are two types: **Standard** workflows run up to one year and suit long, important processes; **Express** workflows run up to five minutes at high volume and suit fast, frequent jobs.

**Orchestration vs choreography**

These two services show two design styles. With **choreography**, services react to events on their own — EventBridge style; it is loose and flexible, but the overall flow is spread across many rules. With **orchestration**, one coordinator controls the steps — Step Functions style; the flow is visible in one place, but the coordinator knows about every step. Real systems often use both: an event starts a state machine, and the state machine runs the process.

### Real-Life Example

A job portal receives a new application. EventBridge routes the `ApplicationSubmitted` event to a Lambda function that stores it and to a Step Functions workflow that runs the hiring process: screen the resume, wait for the manager's approval, schedule an interview, then send the result email. If the screening step fails, Step Functions retries it automatically; if the manager takes two days to approve, the workflow simply waits, costing nothing.

### Key Terms

- **Event** — A JSON message describing something that happened, with source and detail fields.
- **Event bus** — The channel that receives events and delivers them to matching rules.
- **Rule** — A pattern that matches events and routes them to targets.
- **Target** — The service a matched event is sent to, such as Lambda, SQS, or SNS.
- **State machine** — A Step Functions workflow made of states (steps) connected in order.
- **Task / Choice / Parallel / Map / Wait** — Main state types: do work, branch, run together, repeat per item, pause.
- **Orchestration** — One coordinator controls the steps (Step Functions).
- **Choreography** — Services react to events independently (EventBridge).
- **Standard vs Express workflows** — Standard: up to one year. Express: up to five minutes, high volume.

### Remember / Exam Point

- EventBridge = event bus with rules and targets; also does cron/rate schedules.
- Step Functions = visual state machine for multi-step workflows with retries, branching, and long waits.
- Standard workflows last up to one year; Express up to five minutes.
- EventBridge is choreography (react to events); Step Functions is orchestration (control the process).
- A common pattern: an EventBridge event starts a Step Functions workflow.

---

## 82. Serverless Architecture Design
**Duration:** 00:07:46 | **Video:** https://www.youtube.com/watch?v=jKIaKTVhXTE

### Definition

Serverless architecture means building applications from managed services — Lambda, API Gateway, DynamoDB, S3, SQS, SNS, EventBridge — instead of running and maintaining your own servers. "Serverless" does not mean there are no servers; it means AWS runs them and you never patch, size, or babysit them. You write small pieces of code, connect managed services with events, and pay only for actual use. This video pulls the week's services together into design principles you can apply to any project.

### In Detail

**The core building blocks**

A typical serverless application from this course looks like this: a static frontend hosted on S3, API Gateway as the front door, Lambda functions for logic, DynamoDB for data, S3 for files, SQS for background work, SNS or EventBridge for notifications and events, and Step Functions when a process has many steps. Each block scales on its own and is billed by use, so a small project can cost almost nothing and the same design can grow to heavy traffic without re-architecture.

**Design principles**

First, **prefer managed services** over running your own: a managed database or queue removes patching, backups, and capacity planning. Second, **design around events**: instead of one big program doing everything in one request, let uploads, messages, schedules, and API calls trigger small functions. Third, **keep functions small and stateless**: each Lambda function does one job and stores nothing on its own disk between calls, because the next call may run in a fresh environment; state belongs in DynamoDB or S3. Fourth, **give least-privilege IAM roles**: each function gets permission only for the exact table, bucket, or queue it needs. Fifth, **make operations idempotent**, because events and messages can be delivered more than once. Sixth, **build in observability from day one**: structured logs in CloudWatch, metrics, alarms, and tracing, because with many small pieces you cannot debug by logging into a server.

**Scaling and cost behaviour**

Serverless scales automatically: ten requests run ten function instances, ten thousand requests run many more, and zero requests cost zero compute. The cost model flips from paying for idle servers to paying per request and per millisecond of execution. This is excellent for spiky or unpredictable traffic and for student projects. For a constant, heavy, predictable load, a well-sized EC2 or container setup can sometimes be cheaper, so cost should be estimated, not assumed.

**Limits to design around**

Lambda functions run for at most 15 minutes, so long jobs must be split, queued, or moved to another service. The first call after idle time can be slower — a **cold start** — which matters for latency-sensitive APIs; keeping functions small and using provisioned concurrency for critical paths helps. There are also account-level concurrency limits, payload size limits on API Gateway and Lambda, and no persistent local storage. Good design works with these limits instead of fighting them: large files go to S3 with pre-signed URLs, long processes go to Step Functions, and bursts are buffered in SQS.

**When serverless is not the answer**

Serverless is a poor fit for workloads that need a long-running process, special hardware such as GPUs for hours, very low-level network control, or a legacy application that cannot be split into events. In those cases EC2, ECS, or EKS may be better. The skill is choosing per workload, not forcing everything into Lambda.

**Security in serverless design**

Security is shared: AWS secures the platform, you secure your code, data, and permissions. Validate input at API Gateway, authenticate users with Cognito or an authorizer, encrypt data in transit and at rest, keep secrets in Secrets Manager or Parameter Store instead of code, and review each function's role. Because functions are small, each role can be very narrow — that is a security advantage of the style.

### Real-Life Example

A coaching academy in Faisalabad builds a test-results app. Students open a static page from S3, log in, and call API Gateway. Lambda functions fetch results from DynamoDB. When a teacher uploads a result file to S3, an event triggers a function that processes it and publishes an SNS notification to students. During result week traffic jumps a hundred times and the system scales by itself; during holidays it costs almost nothing.

### Key Terms

- **Serverless** — Building with managed services and functions instead of maintaining servers; pay per use.
- **Stateless** — A function keeps no data between calls; state lives in DynamoDB or S3.
- **Event-driven** — Work is triggered by events such as API calls, uploads, messages, and schedules.
- **Cold start** — Extra delay when Lambda starts a fresh execution environment for a function.
- **Least privilege** — Giving each function only the permissions it truly needs.
- **Idempotent** — Processing the same event twice gives the same result as once.
- **Observability** — Logs, metrics, alarms, and traces that show what the system is doing.

### Remember / Exam Point

- Serverless = managed services + small event-driven functions; no servers to patch or size, pay per use.
- Keep functions small, stateless, least-privilege, and idempotent; store state in DynamoDB/S3.
- Design around limits: 15-minute Lambda timeout, cold starts, payload and concurrency limits.
- Buffer bursts with SQS, coordinate long processes with Step Functions, put large files in S3.
- Serverless suits spiky and event-based workloads; constant heavy or long-running jobs may fit EC2/containers better.

---

## 83. Building Serverless REST API Part I
**Duration:** 00:08:34 | **Video:** https://www.youtube.com/watch?v=Y4ni9oJef_M

### Definition

This video starts the week's practical project: building a working serverless REST API from the pieces learned so far. The design is the classic trio — API Gateway receives HTTP requests, Lambda functions contain the logic, and DynamoDB stores the data. Part I sets up the foundation: the DynamoDB table, the Lambda functions with the right IAM permissions, and the first API resources and methods, deployed to a stage and tested end to end.

### In Detail

**Plan the API before touching the console**

First decide the resources and methods. For an items API (the same shape works for notes, products, or tasks): `POST /items` creates an item, `GET /items` lists items, `GET /items/{id}` reads one item, `PUT /items/{id}` updates it, and `DELETE /items/{id}` removes it. Writing this list first keeps the console work simple, because every later click maps to one line of the plan. Also decide the item shape, for example `id`, `name`, `price`, and `createdAt`, and which fields the client must send when creating an item.

**Create the DynamoDB table**

Create a table, for example `Items`, with partition key `id` (string) and on-demand capacity so there are no capacity settings to manage. On-demand is the right choice while learning: no throttling surprises and you pay only for the few requests you make. Note the table name and region; the Lambda functions must use exactly the same region.

**Write the Lambda functions**

You can write one function per operation or one function that checks the HTTP method and path and routes internally. Separate small functions are clearer for learning; a single router function is common in small projects. Either way, the handler follows the same pattern: read the input from the event (body for POST, path parameter `id` for GET one), call DynamoDB using the AWS SDK (boto3 in Python), and return `statusCode`, headers, and a JSON string body. For creating an item, generate a unique id in code, for example with `uuid`, and store the fields from the request body. Wrap the logic in error handling so bad input returns 400 and unexpected failures return 500 with a clear message.

**Give the functions permission**

Each function needs an execution role that allows the exact DynamoDB actions it uses on the exact table — for example `dynamodb:PutItem` and `dynamodb:GetItem` on the `Items` table — plus permission to write CloudWatch logs. Avoid attaching full-access policies such as AmazonDynamoDBFullAccess in real projects; narrow permissions are both safer and better interview answers. If a function returns an AccessDenied error in its logs, the role is the first place to check.

**Build the API in API Gateway**

Create a REST API, add the resource `/items`, and add POST and GET methods on it. Add the child resource `/{id}` under `/items` for the single-item methods. For each method, choose Lambda integration with proxy integration enabled and select the matching function; the console asks permission to let API Gateway invoke the function — accept it. Then deploy the API to a stage such as `dev` and copy the invoke URL.

**Test what you built**

Test in order: first `POST /items` with a JSON body using Postman or curl, and confirm you get status 201 and an id back. Then `GET /items` and check the new item appears. Open the DynamoDB console and confirm the item is really in the table. If something fails, check in this order: was the API deployed after the last change, do the Lambda logs show an error, does the execution role allow the DynamoDB action, and is the response body a JSON string. This order finds most beginner problems quickly.

### Real-Life Example

A small mobile-shop owner wants an inventory API for his shop app. Following this part, he creates an `Items` table, a create-item and list-items function, and the `/items` resource with POST and GET. By the end of Part I the app can add a phone model with its price and list everything in stock — a real backend, with no server to maintain and a bill of a few rupees.

### Key Terms

- **REST API design** — Resources as nouns (`/items`), HTTP methods as actions (GET, POST, PUT, DELETE).
- **Invoke URL** — The deployed stage URL clients call, ending with the stage name such as `/dev`.
- **Execution role** — IAM role giving a Lambda function its permissions, here DynamoDB access and logging.
- **boto3** — The AWS SDK for Python, used inside Lambda to call DynamoDB.
- **uuid** — A universally unique id generated in code for each new item.
- **Stage** — A deployed snapshot of the API, such as `dev`, with its own URL.

### Remember / Exam Point

- Plan resources and methods first: POST/GET on `/items`, GET/PUT/DELETE on `/items/{id}`.
- The serverless API trio is API Gateway + Lambda + DynamoDB.
- Use on-demand DynamoDB capacity while learning; keep Lambda roles narrow, not full access.
- Proxy integration: read input from the event, return statusCode, headers, and a JSON string body.
- Deploy to a stage after changes, then test POST first and verify the item in the table.

---

## 84. Building Serverless REST API Part II
**Duration:** 00:07:11 | **Video:** https://www.youtube.com/watch?v=fXkozvJ1uYM

### Definition

Part II completes the serverless REST API started in Part I. It adds the remaining operations — reading one item, updating, and deleting — then makes the API safe and usable for a real frontend: input validation, proper error responses, CORS, logging, and throttling. It ends with full end-to-end testing of every method and a look at what to improve next, such as user authentication and a custom domain.

### In Detail

**Complete the CRUD operations**

CRUD means Create, Read, Update, and Delete — the four basic operations on data. Part I covered create and list. Now add `GET /items/{id}` to read one item: the function takes the `id` path parameter, calls GetItem, returns the item with 200, or returns 404 with a message if no such item exists. `PUT /items/{id}` updates the item from the request body; check first whether the item exists if your rules require it, so you do not silently create items through the update path. `DELETE /items/{id}` removes the item and can return 200 with a confirmation message or 204 with no body. Each method is attached to its Lambda function with proxy integration, and the API is deployed again to the stage after these additions.

**Validation and honest error responses**

A real API does not trust the client. If the POST body is missing a required field such as `name`, return 400 and say which field is missing, instead of storing a broken item or crashing with a 500. If the JSON body cannot be parsed, that is also a 400. Keep error responses in a consistent shape, for example `{"message": "name is required"}`, so frontend developers can rely on it. Status codes are part of your API's contract: 200 OK, 201 Created, 400 Bad Request, 404 Not Found, 500 Internal Server Error. Returning 200 for everything makes clients guess whether the call really worked.

**Enable CORS for the frontend**

When a browser page calls the API from a different domain, CORS must be enabled on each resource, and Lambda responses should include the `Access-Control-Allow-Origin` header. Test from an actual web page or browser console, not only Postman, because Postman ignores CORS and can hide the problem until real users arrive.

**Logging, throttling, and stages**

Turn on CloudWatch logging for the stage so you can see requests and errors, and set throttling limits to protect the API from abuse or a buggy client looping requests. Keep using stages properly: test changes in `dev`, and deploy to `prod` only when the methods behave. If the API will be shared with partners, add API keys with a usage plan to control each client's rate and quota.

**End-to-end testing**

Test the full life of one item in order: create it with POST and note the id; list items and see it; get it by id; update its price with PUT and get it again to confirm the change; delete it; get it once more and confirm a clean 404. Also test the unhappy paths: POST with a missing field returns 400, and GET with a random id returns 404. When all of that passes, the API is genuinely working, not just deployed.

**What to add next**

Natural next steps are authentication with Amazon Cognito or a Lambda authorizer so only signed-in users can call the API, a custom domain name with a TLS certificate instead of the default execute-api URL, request validation models in API Gateway, and infrastructure as code (CloudFormation or SAM) so the whole API can be recreated from a template. Also remember cleanup: delete test APIs, functions, and tables you no longer need, even though serverless costs are small.

### Real-Life Example

The mobile-shop inventory API from Part I is finished in this part. The shop app can now open one item, correct its price, and remove sold-out models. When the owner's son builds a simple web page for the shop, CORS is already enabled, error messages tell him exactly which field he forgot, and throttling stops a stuck refresh loop from running up requests. The whole backend still runs only when called.

### Key Terms

- **CRUD** — Create, Read, Update, Delete: the four basic data operations.
- **Validation** — Checking client input and returning 400 with a clear message when it is wrong.
- **404 handling** — Returning Not Found when the requested id does not exist.
- **CORS** — Browser permission for a page on one domain to call an API on another; must be enabled and returned in headers.
- **Throttling** — Rate limits on the API or stage that protect the backend; excess requests get HTTP 429.
- **Custom domain** — Your own API address, such as `api.example.com`, instead of the default execute-api URL.
- **Cognito authorizer** — API Gateway checking user sign-in tokens before allowing a request.

### Remember / Exam Point

- Complete CRUD: POST create, GET list, GET one, PUT update, DELETE remove — each with honest status codes.
- Validate input and return 400 with a clear message; return 404 for missing items, never 200 for errors.
- Enable CORS and test from a browser, not only Postman.
- Redeploy the stage after adding methods; use dev for testing and prod for real users.
- Next steps: Cognito/authorizer security, custom domain, logging and throttling, infrastructure as code.

---

## Comparison Tables

### REST API vs HTTP API in API Gateway

| Point | REST API | HTTP API |
| --- | --- | --- |
| Features | Full: API keys, usage plans, caching, request validation, mapping templates | Simpler: core routing to Lambda/HTTP backends |
| Price | Higher per million requests | Lower per million requests |
| Authorization | IAM, Cognito, Lambda authorizers | JWT authorizer, Lambda authorizer, IAM |
| CORS | Configured per resource | Built-in CORS settings |
| Best for | Public APIs needing keys, quotas, caching, fine control | Simple Lambda/HTTP APIs where cost and speed of setup matter |

### DynamoDB vs RDS

| Point | DynamoDB | Amazon RDS |
| --- | --- | --- |
| Type | NoSQL, key-value and document | Relational (SQL): MySQL, PostgreSQL, etc. |
| Schema | Flexible; only the key is fixed | Fixed tables, rows, and columns |
| Joins | Not supported; design around access patterns | Supported with SQL |
| Scaling | Automatic, very large scale, single-digit ms | Choose instance size; read replicas for read scaling |
| Management | Fully managed, no servers to size | Managed, but you choose instance class and storage |
| Best for | Key-based access at scale: carts, sessions, app data | Complex relationships and flexible SQL queries |

### SQS vs SNS

| Point | Amazon SQS | Amazon SNS |
| --- | --- | --- |
| Model | Queue: consumers pull messages | Pub/sub: SNS pushes to subscribers |
| Receivers | One consumer processes each message | Every subscriber gets a copy |
| Purpose | Decouple and buffer background work | Notifications and fanout to many receivers |
| Message stays | Until processed and deleted, up to 14 days | Delivered immediately; not stored for polling |
| Ordering | Standard: best effort. FIFO: strict order | FIFO topics available for ordered delivery to queues |
| Example | Order-processing jobs waiting for workers | "Order confirmed" sent to email, SMS, and queues |

### EventBridge vs Step Functions

| Point | Amazon EventBridge | AWS Step Functions |
| --- | --- | --- |
| Job | Route events to targets using rules | Run a multi-step workflow in order |
| Style | Choreography: services react to events | Orchestration: one coordinator controls steps |
| Also does | Cron/rate schedules | Branching, parallel steps, retries, human approval waits |
| Duration | Instant routing per event | Standard up to 1 year; Express up to 5 minutes |
| Example | "File uploaded" event triggers a Lambda function | Order flow: pay, reserve stock, deliver, notify |

---

## Week 4 at a Glance

| Video | Main idea | Remember this |
| --- | --- | --- |
| 75. API Gateway Fundamentals | Managed front door for APIs: resources, methods, stages | Deploy to a stage after changes; throttling returns HTTP 429. |
| 76. API Gateway Integration with Lambda | HTTP request becomes a Lambda event; response becomes HTTP | Proxy integration: return statusCode, headers, and a string body, or get 502. |
| 77. DynamoDB Fundamentals | Managed NoSQL: tables, items, attributes | On-demand scales and bills per request; eventual consistency is the default. |
| 78. DynamoDB Table Design and Keys | Partition key, sort key, access-pattern-first design | High-cardinality partition key avoids hot partitions; no joins in DynamoDB. |
| 79. DynamoDB Operations and Indexing | Put/Get/Update/Delete, Query vs Scan, GSI and LSI | Query is efficient, Scan reads everything; GSI can be added anytime. |
| 80. Amazon SQS and SNS Messaging | Queues for decoupling, pub/sub for notifications | SQS pulls, SNS pushes; together they make the fanout pattern. |
| 81. Amazon EventBridge and Step Functions | Event routing vs workflow orchestration | EventBridge reacts to events and schedules; Step Functions runs ordered steps with retries. |
| 82. Serverless Architecture Design | Principles for building with managed services | Small stateless functions, least privilege, idempotency, design around limits. |
| 83. Building Serverless REST API Part I | Table, functions, first methods, deploy and test | Plan resources first; narrow IAM roles; test POST and verify in DynamoDB. |
| 84. Building Serverless REST API Part II | Finish CRUD, validation, CORS, end-to-end testing | Honest status codes: 201, 400, 404; test from a browser for CORS. |

## Glossary

- **Access pattern** — A specific question an application asks its database, such as "list orders for one customer"; DynamoDB keys are designed around these.
- **API Gateway** — The AWS managed service for creating, securing, throttling, and monitoring APIs in front of a backend.
- **Authorizer** — A check in API Gateway that decides whether a request is allowed, using IAM, Cognito, JWT, or a Lambda function.
- **Choreography** — A design style where services react to events independently, as with EventBridge.
- **Cold start** — Extra delay when Lambda prepares a fresh execution environment for a function.
- **Condition expression** — A DynamoDB rule that must be true for a write to happen, such as "only if stock > 0".
- **CORS (Cross-Origin Resource Sharing)** — Browser rules that must be satisfied before a web page on one domain can call an API on another.
- **CRUD** — Create, Read, Update, Delete: the four basic operations on data.
- **Dead-letter queue (DLQ)** — An SQS queue that collects messages which repeatedly fail processing.
- **DynamoDB** — AWS fully managed NoSQL database storing items and attributes, built for single-digit-millisecond responses at scale.
- **Event bus** — The EventBridge channel that receives events and delivers them to matching rules.
- **Eventual consistency** — A DynamoDB read that usually returns the latest data but may briefly return older data; the default and cheaper option.
- **Fanout pattern** — One SNS topic delivering copies of a message to several SQS queues, each processed independently.
- **FIFO queue** — An SQS queue guaranteeing strict message order and exactly-once processing, with lower throughput than a standard queue.
- **GSI (Global Secondary Index)** — A DynamoDB index with its own partition key and optional sort key; can be added anytime and is eventually consistent.
- **Hot partition** — A single partition key value receiving far more traffic than others, causing throttling.
- **Idempotent** — Safe to run more than once with the same result; important because messages and events can repeat.
- **Lambda proxy integration** — API Gateway passing the full HTTP request to Lambda as a JSON event and Lambda returning the full response.
- **LSI (Local Secondary Index)** — A DynamoDB index with the table's partition key but a different sort key; must be created with the table.
- **On-demand capacity** — DynamoDB mode where you pay per read and write and capacity scales automatically.
- **Orchestration** — A design style where one coordinator controls workflow steps, as with Step Functions.
- **Partition key** — The DynamoDB key attribute that decides which partition stores an item; choose high-cardinality values.
- **Provisioned capacity** — DynamoDB mode where you reserve read and write capacity units (RCU/WCU) in advance.
- **Publish/subscribe (pub/sub)** — Messaging model where one published message is delivered to all subscribers; used by SNS.
- **Query (DynamoDB)** — Reading items that share one partition key value, optionally filtered by sort key; fast and efficient.
- **Scan (DynamoDB)** — Reading every item in a table; slow and costly on large tables.
- **Serverless** — Building applications from managed services and functions instead of maintaining servers, paying only for use.
- **Single-table design** — Storing different entity types in one DynamoDB table with generic PK/SK values such as `USER#123`.
- **SNS (Simple Notification Service)** — AWS pub/sub messaging: publish to a topic, deliver to email, SMS, Lambda, SQS, and HTTP subscribers.
- **Sort key** — The DynamoDB key attribute that orders items within one partition key value and enables range queries.
- **SQS (Simple Queue Service)** — AWS managed message queue for decoupling producers from consumers and buffering work.
- **Stage** — A deployed snapshot of an API Gateway API, such as `dev` or `prod`, with its own URL.
- **State machine** — A Step Functions workflow made of states (Task, Choice, Parallel, Map, Wait) connected in order.
- **Step Functions** — AWS workflow service that coordinates multi-step processes with branching, retries, and long waits.
- **Strong consistency** — A DynamoDB read that always returns the latest data, at double the read cost.
- **Throttling** — Limiting request rate to protect a backend; API Gateway returns HTTP 429 for excess requests.
- **TTL (Time to Live)** — DynamoDB feature that automatically deletes items after a set timestamp.
- **Usage plan** — API Gateway settings attached to API keys that set per-client rate limits and quotas.
- **Visibility timeout** — The period a received SQS message stays hidden from other consumers while it is processed.
