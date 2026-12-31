# Week 11 — Capstone Project: Application Tier, Monitoring and Security

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 01:03:15 | **Videos:** 5

This week continues the capstone project. The database tier is finished and checked, then the application tier is built on top of it, the API layer is added so the front end can talk to the application, and finally monitoring and security are set up so the project can be watched and protected like a real system. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. The file ends with a Week 11 at a Glance table and a glossary.

## Table of Contents

115. [Phase 2: Database Tier II](https://www.youtube.com/watch?v=Ies9yK1-JIQ) — 00:12:26
116. [Phase 3: Application Tier I](https://www.youtube.com/watch?v=DAC8fAC1OsE) — 00:13:44
117. [Phase 3: Application Tier II](https://www.youtube.com/watch?v=OpPv-B9IkH4) — 00:13:26
118. [Phase 3: Application Tier III (API)](https://www.youtube.com/watch?v=6ICcqTWK1YQ) — 00:12:19
119. [Phase 4: Monitoring and Security](https://www.youtube.com/watch?v=7GWpTppZHwM) — 00:11:20

---

## 115. Phase 2: Database Tier II
**Duration:** 00:12:26 | **Video:** https://www.youtube.com/watch?v=Ies9yK1-JIQ

### Definition

This is the second part of the database tier of the capstone project. In the first part, the database itself was created. In this part, the database tier is finished and made ready for the application: its network placement is checked, only the application tier is allowed to reach it, the connection details are noted safely, the tables or data structure are prepared, and a test connection proves everything works before the application tier is built on top.

### In Detail

**Where the database sits in a three-tier project**

A normal three-tier application has three layers. The presentation tier is what the user sees, the application tier holds the logic, and the database tier stores the data. The database is the most sensitive layer because it holds user records, orders, or whatever the project stores. That is why, in a build like this, the database is placed in private subnets. A private subnet has no direct route to the internet, so nobody from outside can even try to connect to the database. Only resources inside the VPC, mainly the application servers, can reach it.

For a managed relational database such as Amazon RDS, the private placement is done with a DB subnet group, which is a list of private subnets in at least two Availability Zones. Two zones matter because, if Multi-AZ is enabled, AWS keeps a standby copy in another zone and can fail over to it if the main database fails.

**Security group: only the application tier may connect**

Network placement alone is not enough. A security group is also attached to the database, and its inbound rule should allow the database port only from the application tier's security group. For example, MySQL uses port 3306 and PostgreSQL uses port 5432. The rule should not say "allow from anywhere" (0.0.0.0/0). Instead, it says "allow this port from the app servers' security group." This is a very common exam point: security groups can reference other security groups, so access follows the tier, not a fixed IP address. If a new application server is added later with the same security group, it can connect automatically.

**Connection details and credentials**

When the database is ready, it has an endpoint, which is the DNS name the application uses to connect, along with the port, the database name, and the master username and password. The endpoint is used instead of an IP address because AWS can move the database during failover or maintenance, and the endpoint stays the same.

The password must be handled carefully. It should not be written inside the code or pushed to GitHub. In a proper setup it is kept in a secrets store such as AWS Secrets Manager, or at least passed to the application through environment variables or a parameter store. The application reads the secret when it starts. This way, changing the password later does not mean changing the code.

**Testing before building the next tier**

The most important habit in this phase is testing the database on its own. A simple connection test from inside the VPC confirms three things: the endpoint resolves, the security group allows the traffic, and the username and password are correct. If this test is skipped and the application later fails to connect, you cannot tell whether the problem is in the application code, the network, or the database. Testing each tier as you finish it makes troubleshooting much easier later.

### Real-Life Example

Think of a small online shop built by a student. The products, customers, and orders live in the database. If the database were placed in a public subnet with its port open to the internet, anyone could try password after password against it all day. By keeping it in private subnets and allowing connections only from the application servers, the shop's data can only be reached through the application itself, which is exactly how a real company would protect it.

### Key Terms

- **Database tier** — The layer of the application that stores and manages the data.
- **Private subnet** — A subnet with no direct route to the internet, used for databases and internal servers.
- **DB subnet group** — The list of subnets, in at least two Availability Zones, where an RDS database can be placed.
- **Endpoint** — The DNS name used to connect to the database, stable even if AWS moves the database.
- **Multi-AZ** — Keeping a standby copy of the database in another Availability Zone for automatic failover.
- **Least privilege** — Giving an identity only the permissions it truly needs, nothing extra.
- **Secrets Manager** — The AWS service for storing and rotating secrets such as database passwords.

### Remember / Exam Point

- The database tier belongs in private subnets; it should never be directly reachable from the internet.
- The database security group should allow the database port only from the application tier's security group, not from 0.0.0.0/0.
- Applications connect using the database endpoint, not a fixed IP address.
- Never hard-code the database password in code or commit it to GitHub; use a secrets store or environment variables.
- The application should connect with a limited database user, not the master user.
- Test the database connection before building the application tier, so faults are easy to locate.

---

## 116. Phase 3: Application Tier I
**Duration:** 00:13:44 | **Video:** https://www.youtube.com/watch?v=DAC8fAC1OsE

### Definition

This video starts Phase 3 of the capstone: the application tier. The application tier is the middle layer of the project. It receives requests from users, runs the project logic, talks to the database tier finished in Phase 2, and sends the result back. This first part is about planning and preparing that tier: where the application servers will run, how traffic will reach them, and what permissions they need.

### In Detail

**What the application tier actually does**

In a three-tier design, each tier has one clear job. The presentation tier shows pages to the user. The database tier stores data. Everything in between is the application tier: checking login details, validating a form, calculating a total, saving a record, reading records back, and deciding what response to send. Keeping this logic in its own tier means the front end can change without touching the database, and the database can be protected because only this tier talks to it directly.

**Where the application servers run**

In a standard AWS build, the application tier runs on EC2 instances, or on containers through a service such as ECS. For a capstone at this level, EC2 instances inside the VPC are the common choice because they connect directly with the networking learned earlier in the course. The important design decision is subnet placement. Application servers are usually placed in private subnets as well, so they are not directly exposed to the internet. Users do not connect to the servers themselves; they connect to a load balancer in the public subnets, and the load balancer forwards the request to a healthy application server.

This gives a clean path for traffic: internet to load balancer, load balancer to application tier, application tier to database tier. Each step is controlled by security groups, and no layer can be reached by skipping the layer in front of it.

**The load balancer and target group**

An Application Load Balancer (ALB) sits in public subnets across at least two Availability Zones. Behind it, a target group is the list of application servers that can receive traffic, together with the port they listen on and the health check used to test them. The health check is a simple request, often to a page such as `/health` or the home page, repeated every few seconds. If a server stops answering correctly, the load balancer stops sending it traffic. This is how the application stays available even if one server fails.

**What the servers need before the code runs**

An application server is more than an empty instance. It needs the right operating system image (AMI), an instance type big enough for the project but not wasteful, a key pair if SSH access is needed for setup, and enough storage. It also needs the runtime for the project code, such as a web server or a language runtime, plus the application code itself. In a manual build this is installed step by step; in a more automated build, a user data script runs at first boot and installs everything, or a pre-built AMI already contains it. User data is worth remembering: it is a script you give an EC2 instance that runs automatically when the instance first starts.

### Real-Life Example

Imagine a university portal where students check their results. The page the student sees is the presentation tier. When the student logs in and asks for results, the application tier checks the password, asks the database for that student's marks, calculates the GPA, and sends the answer back. If one application server crashes during result week, the load balancer quietly sends students to the other server, and nobody notices.

### Key Terms

- **Application tier** — The middle layer that runs the project logic between the user interface and the database.
- **Application Load Balancer (ALB)** — The AWS load balancer for HTTP/HTTPS traffic, placed in public subnets.
- **Target group** — The group of servers behind a load balancer, with the port and health check settings.
- **Health check** — A repeated test request the load balancer uses to decide whether a server is fit to receive traffic.
- **User data** — A script that runs automatically when an EC2 instance first starts, often used to install software.
- **NAT gateway** — Lets resources in private subnets reach the internet outbound without being reachable inbound.
- **IAM role** — An identity with permissions, attached to an instance so it gets temporary credentials automatically.

### Remember / Exam Point

- Traffic path in a three-tier build: internet, then load balancer, then application tier, then database tier.
- Application servers normally sit in private subnets; only the load balancer is public.
- Security groups chain together: the app tier allows traffic only from the load balancer, and the database only from the app tier.
- A target group plus health checks is how the load balancer avoids sending traffic to a failed server.
- Attach an IAM role to instances instead of storing access keys on them.
- Database connection details are configuration: pass them through environment variables or a secrets store, never hard-code them.

---

## 117. Phase 3: Application Tier II
**Duration:** 00:13:26 | **Video:** https://www.youtube.com/watch?v=OpPv-B9IkH4

### Definition

This is the second part of building the application tier. The planning was done in Part I; now the application servers are actually set up and the project code is put on them and started. By the end of this phase, the application should be running, connected to the database, and answering requests through the load balancer, with health checks showing the servers as healthy.

### In Detail

**Launching the application servers**

The servers are launched with the settings decided earlier: the chosen AMI, instance type, the VPC and private subnets, the application tier security group, the IAM role, and a key pair if direct access is needed for setup. In a build that needs to grow or heal itself, the instances are launched by an Auto Scaling group using a launch template. A launch template is a saved recipe for an instance: image, type, security groups, role, and user data. The Auto Scaling group uses that recipe to keep the desired number of servers running. If one server fails its health checks, the group replaces it automatically. Even in a small capstone, knowing this pattern matters, because it is the standard answer to "how do you make the application tier highly available and self-healing?"

**Installing the runtime and the code**

Once a server is running, the software stack goes on it: system updates, the web server or language runtime the project needs, and then the application code itself. The code can be copied up manually for a first build, pulled from a Git repository, or downloaded from an S3 bucket. Pulling from a repository or S3 is better than manual copying because every server then runs exactly the same version, and a replacement server created by Auto Scaling can fetch the same code without human help.

**Starting the application as a service**

The application should run as a proper service that starts on boot and restarts if it crashes, not as a command someone typed in a terminal that dies when the session closes. On Linux this is normally done with a systemd service. The application listens on its port, for example port 80 behind a web server, or an application port such as 3000, 5000, or 8080 depending on the stack. Whatever the port is, three things must agree: the port the application listens on, the target group port on the load balancer, and the port allowed in the application tier security group. A mismatch between any two of these is one of the most common reasons a new build shows unhealthy targets.

**Registering with the load balancer and health checks**

The servers are registered in the load balancer's target group, or the Auto Scaling group registers them automatically. Then the health check result is watched. A healthy target means the load balancer's test request got the expected response, usually HTTP 200. An unhealthy target usually means one of a small set of problems: the application is not running, it is listening on a different port, the security group does not allow the load balancer, or the health check path returns an error such as 404. The health check path should be a light page that does not depend on the database, so a database problem does not make every server look dead at once. Some designs use a simple `/health` endpoint that just confirms the application process is up.

### Real-Life Example

A food delivery startup runs its ordering application on two servers in different Availability Zones behind a load balancer. During the dinner rush, one server crashes. The health check marks it unhealthy, the load balancer sends all orders to the surviving server, and the Auto Scaling group launches a replacement that installs itself from the launch template and joins the target group. Customers keep ordering and never see an error page.

### Key Terms

- **Launch template** — A saved recipe for launching EC2 instances with the same image, type, security groups, role, and user data.
- **Auto Scaling group** — Keeps a desired number of instances running and replaces unhealthy ones automatically.
- **AMI (Amazon Machine Image)** — The template image an EC2 instance is launched from.
- **systemd service** — The Linux way of running the application so it starts on boot and restarts on failure.
- **Environment variables** — Configuration values passed to the application from outside the code, such as the database endpoint.
- **Healthy / unhealthy target** — The load balancer's judgement, from health checks, of whether a server may receive traffic.
- **Availability Zone (AZ)** — One or more data centres in a region; spreading tiers across AZs protects against a zone failure.

### Remember / Exam Point

- A launch template plus Auto Scaling group is the standard way to make the application tier self-healing and scalable.
- Spread the load balancer, application servers, and database across at least two Availability Zones.
- User data lets a fresh instance install and start the application by itself.
- The application port, target group port, and security group rule must all match, or targets stay unhealthy.
- Run the application as a service that starts on boot, not as a manual terminal command.
- Test through the load balancer DNS name, the same path real users take.

---

## 118. Phase 3: Application Tier III (API)
**Duration:** 00:12:19 | **Video:** https://www.youtube.com/watch?v=6ICcqTWK1YQ

### Definition

This part of Phase 3 adds the API layer to the application tier. An API is the set of defined requests the front end, or any other client, can make to the application: for example, list the records, add a new record, update one, or delete one. Instead of the browser and the database talking directly, every request goes through these API endpoints, where the application logic, validation, and security checks live.

### In Detail

**Why the project needs an API at all**

Without an API, the front end would need to know how the data is stored, and in the worst design it might even connect to the database itself. That is dangerous and hard to change. With an API, the front end only knows simple requests and responses. The application tier decides how each request is handled, checks that the input is valid, talks to the database, and returns a clean answer, usually in JSON format. If the database structure changes later, the API can stay the same, so the front end does not break. The same API can also serve a mobile app later without writing the logic twice.

**REST basics: resources and methods**

Most capstone APIs follow the REST style. The data items are called resources, and each resource has a URL, such as `/items` for the collection and `/items/5` for one item. The HTTP method says what to do with it. GET reads data, POST creates a new record, PUT or PATCH updates an existing record, and DELETE removes one. These four operations match the database operations create, read, update, and delete, often shortened to CRUD. A well-designed API keeps this mapping clean, so anyone reading the endpoint list can guess what each call does.

**Validation and error handling**

An API must never trust the input it receives. Before anything reaches the database, the application checks that required fields are present, values are of the right type, and sizes are sensible. Bad input gets a clear 400 response with a message, not a crash. Database queries must use parameterised queries or an ORM, never build SQL by joining user input into a string, because that opens the door to SQL injection, where an attacker types database commands into a form field. This is a favourite interview point: the API layer is where input validation and injection protection belong.

Errors should also be handled politely. If the database is unreachable, the API returns a 500 with a simple message and logs the real error on the server side. Showing raw database errors to the user leaks internal details and helps an attacker.

**Testing the API**

Each endpoint is tested as it is built, using a browser for simple GET requests and a tool such as Postman or curl for POST, PUT, and DELETE. A good test pass covers the happy path and the failure paths: create a record and read it back, ask for a record that does not exist and confirm a 404, send incomplete data and confirm a 400, and try a protected endpoint without credentials and confirm it is refused. Testing through the load balancer address, not a single server, proves the API works on the real traffic path and on every healthy target.

### Real-Life Example

In a library management project, the front end never touches the books table. To show all books it calls `GET /books`. To add a book, a librarian's screen sends `POST /books` with the title and author, and the API checks the librarian is logged in, validates the fields, saves the record, and replies 201. A student account calling the same POST is refused, even though the student can see the book list. That is the API doing its job as the gatekeeper.

### Key Terms

- **API** — A defined set of requests and responses through which clients use the application.
- **REST** — An API style based on resources, URLs, and HTTP methods such as GET, POST, PUT, and DELETE.
- **Endpoint / route** — One specific URL and method combination, such as `POST /items`.
- **CRUD** — Create, read, update, and delete: the four basic data operations.
- **JSON** — The common text format APIs use to send and receive data.
- **Status code** — The number in an API response showing the result, such as 200, 201, 400, 404, or 500.
- **SQL injection** — An attack where user input is crafted to run unwanted database commands; prevented with parameterised queries.
- **CORS** — The browser rule controlling whether a web page may read responses from a different origin.

### Remember / Exam Point

- The front end talks to the API; only the application tier talks to the database.
- REST mapping: GET reads, POST creates, PUT/PATCH updates, DELETE removes.
- Return correct status codes: 200 success, 201 created, 400 bad input, 404 not found, 500 server error.
- Validate all input at the API and use parameterised queries to prevent SQL injection.
- Protect write endpoints with authentication and authorisation; hiding buttons in the UI is not security.
- Test every endpoint, including failure cases, through the load balancer address.

---

## 119. Phase 4: Monitoring and Security
**Duration:** 00:11:20 | **Video:** https://www.youtube.com/watch?v=7GWpTppZHwM

### Definition

Phase 4 finishes the capstone build by adding monitoring and security. Monitoring means watching the health and performance of every tier so problems are noticed early, mainly with Amazon CloudWatch metrics, logs, and alarms. Security means reviewing and tightening who and what can access the project: IAM permissions, security groups, encryption, and an audit trail of activity in the account.

### In Detail

**Why a finished build is not a finished project**

An application that works on the day it is built can still fail later: a server fills its disk, the database runs out of connections, traffic spikes, or an error in new code starts returning 500 responses. Without monitoring, the first person to notice is a user, and by then the problem has already hurt someone. Monitoring turns silent failures into alerts the owner sees first. Security has the same logic. The build steps focused on making things work, which sometimes means wider permissions than necessary. Phase 4 is where those are reviewed and tightened before the project is called complete.

**CloudWatch metrics: the numbers to watch**

Amazon CloudWatch collects metrics from AWS services automatically. For the application tier, the key numbers are CPU utilisation, network traffic, and the load balancer's view: healthy and unhealthy host count, request count, response time, and HTTP 5xx errors from the targets. For the database, watch CPU, free storage space, and the number of database connections. A dashboard that puts these side by side gives a one-page picture of the whole project, which is also a strong thing to show in a project demonstration or viva.

**Alarms: being told before users complain**

A CloudWatch alarm watches a metric and acts when it crosses a threshold for a set time. Useful alarms for this project include unhealthy host count above zero, target 5xx errors rising, application CPU staying very high, database free storage getting low, and database connections nearing the limit. Alarm actions usually send a notification through Amazon SNS to an email address, and can also trigger Auto Scaling. A good alarm is set on a symptom users feel, such as errors or unhealthy hosts, not only on causes like CPU, so real problems are caught even when the cause is unexpected.

**Security review: network and data**

Next, the security groups are re-read one by one. The load balancer allows web ports from the internet, the application tier allows its port only from the load balancer, and the database allows its port only from the application tier. Anything wider, especially a database or SSH port open to 0.0.0.0/0, is fixed. SSH access, if it is still needed, should be limited to the owner's IP address, or replaced by AWS Systems Manager Session Manager, which gives shell access through IAM without opening port 22 at all.

Data protection is checked as well: encryption at rest for the database and instance volumes, using AWS KMS keys, and encryption in transit with HTTPS on the load balancer using a certificate from AWS Certificate Manager. Secrets stay in Secrets Manager, not in code or on the servers in plain text files. Backups are confirmed one more time, because a secure project that cannot be restored is still one accident away from being lost.

### Real-Life Example

A student presents the capstone and, during the demo, one application server is stopped on purpose. The load balancer keeps serving from the other server, the unhealthy host alarm sends an email within minutes, and the CloudWatch dashboard shows exactly when it happened. The examiner sees not just a working project, but a project that behaves like a production system. That is the value of Phase 4.

### Key Terms

- **Amazon CloudWatch** — The AWS service for metrics, logs, dashboards, and alarms.
- **Metric** — A measured number over time, such as CPU utilisation or request count.
- **CloudWatch agent** — Software installed on an instance to send memory, disk, and log data to CloudWatch.
- **Log group** — A container in CloudWatch Logs holding log streams from a source.
- **Alarm** — A CloudWatch rule that acts, for example by notifying through SNS, when a metric crosses a threshold.
- **Amazon SNS** — The notification service commonly used to send alarm emails or messages.
- **AWS CloudTrail** — Records API activity in the account for auditing who did what and when.
- **Encryption at rest / in transit** — Protecting stored data with KMS, and data moving over the network with HTTPS/TLS.
- **Session Manager** — Systems Manager feature for shell access to instances through IAM, without opening SSH port 22.

### Remember / Exam Point

- Metrics show that something is wrong; logs show what happened; alarms make sure a human hears about it.
- Memory and disk metrics from inside an instance need the CloudWatch agent; they are not collected by default.
- Set alarms on user-facing symptoms such as unhealthy hosts and 5xx errors, and send them through SNS.
- Re-check the security group chain: internet to load balancer, load balancer to app tier, app tier to database, nothing wider.
- IAM roles for servers, MFA for humans, no root account for daily work, no access keys stored on instances.
- CloudTrail is the audit trail of account activity; CloudWatch is for performance and health. Do not mix them up.
- Test alarms, logs, and blocked access; untested monitoring is not monitoring.

---

## Week 11 at a Glance

| Video | Topic | Key point |
| --- | --- | --- |
| 115. Phase 2: Database Tier II | Finishing the database tier: private placement, security group, credentials, tables, testing | Database in private subnets, reachable only from the application tier; test the connection before building on it. |
| 116. Phase 3: Application Tier I | Planning the application tier: servers, load balancer, security group chain, IAM role, configuration | Traffic path is internet, load balancer, application tier, database tier; app servers stay private. |
| 117. Phase 3: Application Tier II | Building the application tier: launching servers, installing code, health checks, end-to-end test | Launch template plus Auto Scaling makes the tier self-healing; ports must match across app, target group, and security group. |
| 118. Phase 3: Application Tier III (API) | Adding the API layer: REST endpoints, CRUD, validation, authentication, testing | The front end talks to the API, only the application talks to the database; validate input and protect write endpoints. |
| 119. Phase 4: Monitoring and Security | CloudWatch metrics, logs and alarms; IAM, network, encryption and CloudTrail review | Metrics, logs, and alarms catch problems early; least privilege and the security group chain keep the project safe. |

## Glossary

- **API** — A defined set of requests and responses through which clients use the application.
- **Application Load Balancer (ALB)** — The AWS load balancer for HTTP/HTTPS traffic, placed in public subnets in front of the application tier.
- **Application tier** — The middle layer of a three-tier application that runs the project logic.
- **Auto Scaling group** — Keeps a desired number of instances running and replaces unhealthy ones automatically.
- **Availability Zone (AZ)** — One or more data centres within a region; spreading tiers across AZs protects against a zone failure.
- **CloudTrail** — The AWS service that records API activity in an account for auditing.
- **CloudWatch** — The AWS service for metrics, logs, dashboards, and alarms.
- **CloudWatch agent** — Software on an instance that sends memory, disk, and log data to CloudWatch.
- **CORS** — Cross-Origin Resource Sharing, the browser rule for reading API responses from a different origin.
- **CRUD** — Create, read, update, and delete, the four basic data operations.
- **Database tier** — The layer that stores and manages the application's data.
- **DB subnet group** — The list of subnets, in at least two Availability Zones, where an RDS database can be placed.
- **Endpoint (database)** — The DNS name used to connect to a database, stable across failover and maintenance.
- **Environment variables** — Configuration values passed to an application from outside the code.
- **Health check** — A repeated test the load balancer uses to decide whether a server may receive traffic.
- **IAM role** — An identity with permissions, attached to instances so they receive temporary credentials automatically.
- **JSON** — The common text format APIs use to exchange data.
- **Launch template** — A saved recipe for launching EC2 instances with consistent settings.
- **Least privilege** — Giving each identity only the permissions it truly needs.
- **Log group** — A container in CloudWatch Logs holding log streams from one source.
- **Metric** — A measured value over time, such as CPU utilisation or request count.
- **Multi-AZ** — Keeping a standby copy of a database in another Availability Zone for automatic failover.
- **NAT gateway** — Allows private-subnet resources outbound internet access without inbound exposure.
- **Private subnet** — A subnet with no direct route to the internet, used for application and database tiers.
- **REST** — An API style based on resources, URLs, and HTTP methods.
- **Secrets Manager** — The AWS service for storing and rotating secrets such as database passwords.
- **Security group** — A virtual firewall controlling traffic to and from a resource; rules can reference other security groups.
- **SNS (Simple Notification Service)** — The AWS notification service commonly used for alarm emails.
- **SQL injection** — An attack using crafted input to run unwanted database commands; prevented with parameterised queries.
- **Status code** — The number in an HTTP response showing the result, such as 200, 404, or 500.
- **Target group** — The group of servers behind a load balancer, with port and health check settings.
- **User data** — A script that runs automatically when an EC2 instance first starts.
