# Week 10 — Capstone Project: Foundation and Database Tier

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 01:01:17 | **Videos:** 5

This week starts the capstone project. In the earlier weeks, each AWS service was learned on its own: IAM, S3, EBS, EFS, VPC, Lambda, databases, containers, automation, monitoring, and security. A capstone project joins these separate topics into one working system. These five videos introduce the project, design its architecture, build the foundation, and then create the database tier. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. The week ends with an architecture-tier table, a Week 10 at a Glance table, and a glossary.

## Table of Contents

110. [Capstone Project Introduction](https://www.youtube.com/watch?v=GbMpYWYRSVc) — 00:11:31
111. [Project Architecture Design](https://www.youtube.com/watch?v=VflPocxtWro) — 00:11:45
112. [Phase 1: Foundation Setup I](https://www.youtube.com/watch?v=pEj0xIKNsbQ) — 00:12:16
113. [Phase 1: Foundation Setup II](https://www.youtube.com/watch?v=rmVzmCCdSzg) — 00:12:34
114. [Phase 2: Database Tier](https://www.youtube.com/watch?v=DrOFkYBKHms) — 00:13:11

---

## 110. Capstone Project Introduction
**Duration:** 00:11:31 | **Video:** https://www.youtube.com/watch?v=GbMpYWYRSVc

### Definition

A capstone project is a final, complete project where you use many skills together. In this course, it means building one cloud application step by step on AWS instead of only creating single services for practice. The project has a foundation, a database tier, an application tier, and then monitoring and security. This video introduces that full journey and explains why the build is divided into phases.

### In Detail

**Why a capstone project is needed**

Learning one service at a time is useful, but real cloud work is not like that. A real application does not use only EC2 or only S3. It needs a network, security rules, a database, application servers or serverless functions, storage, monitoring, and cost control at the same time. If one part is wrong, the whole application may stop working. For example, an application server can be running correctly, but users still cannot open the website if the route table or security group is wrong. The capstone teaches you to think about the full system, not only one console page.

It also changes the way you practise. In a single-service lab, you can delete everything and start again. In a project, later steps depend on earlier steps. The database needs private subnets. The application needs the database endpoint. Monitoring needs the application to exist first. Because of this, you must plan names, IP ranges, permissions, and the order of work before you start clicking in the console.

**The phases of the project**

The build is divided into phases so that it stays manageable. Phase 1 is the foundation: the account preparation, the VPC, subnets, route tables, gateways, security groups, and IAM roles. This is like preparing the land and walls of a building before placing furniture inside. Phase 2 is the database tier, where the application's data is stored safely in private subnets. Phase 3 is the application tier, where the actual application or API runs and connects to the database. Phase 4 adds monitoring and security, such as CloudWatch dashboards, alarms, logs, and security checks. After that comes project review and optimization.

This order is not random. You cannot place a database in a private subnet before the subnet exists. You cannot test an application properly before it can connect to the database. You also should not wait until the end to think about security, because the foundation itself must be secure from the first day. So each phase gives the next phase a safe and ready place to stand.

**What "complete" means in this project**

A complete project is more than a screenshot of a running resource. It should work from end to end: a user sends a request, the request reaches the application through the correct network path, the application reads or writes data, and the result comes back. It should also be explainable. You should be able to say why the database is private, why one security group allows traffic from another security group, and why resources are spread across Availability Zones.

For a student, this project becomes proof of skill. It can be shown in a portfolio, explained in an interview, and used to revise many course topics at once. The value is not only the final application. The value is the habit of designing first, building in order, testing each layer, and cleaning up resources so that the bill does not grow.

**Rules to follow during the whole build**

A few simple rules make the project easier. Use one region for the whole project unless there is a clear reason to change it. Give every resource a clear name and tags, so you can find it later. Write down important values such as subnet IDs, security group IDs, and database endpoints. Check the billing dashboard and set a budget alert. Most importantly, delete or stop costly resources when the practice is finished, especially NAT gateways, load balancers, and database instances.

### Real-Life Example

Think of building a small clinic system for appointments. The receptionist needs a web page, the application needs to save patient appointments, and the data must not be open to the whole internet. A capstone-style build would first create the network, then place the database in a private area, then run the application, and finally add alarms so the clinic knows if the system goes down. That is the same thinking used in this project.

### Key Terms

- **Capstone project** — A final project that combines many learned skills into one complete system.
- **Tier** — One layer of an application, such as the application tier or the database tier.
- **Foundation** — The base resources of the project, mainly the network, security groups, and IAM setup.
- **Phase** — One planned stage of the build, completed before the next stage starts.
- **End to end** — The full path of a request, from the user to the application and database and back.

### Remember / Exam Point

- A capstone joins many AWS services into one working application.
- Build order matters: foundation first, then database, then application, then monitoring and security.
- Later phases depend on earlier phases, so planning and naming are important.
- A good project works end to end and can be explained clearly.
- Always watch cost and clean up resources after practice.

---

## 111. Project Architecture Design
**Duration:** 00:11:45 | **Video:** https://www.youtube.com/watch?v=VflPocxtWro

### Definition

Project architecture design means drawing the full system before building it. The design shows which AWS services will be used, where each resource will sit inside the VPC, how traffic will move, and which parts will be public or private. This video explains the standard three-tier design used for the capstone: presentation, application, and database.

### In Detail

**The three tiers**

The first tier is the presentation tier. This is the part users touch, such as a web page or the public entry point of the application. In AWS, this may involve an Application Load Balancer in public subnets, or static files hosted in S3 and delivered through CloudFront. The presentation tier should be easy for users to reach, but it should not hold sensitive data.

The second tier is the application tier. This is where the business logic runs: checking a login, saving a form, calculating a result, or answering an API request. It may run on EC2 instances, containers on ECS, or Lambda functions behind API Gateway, depending on the design. The application tier sits in private subnets in a server-based design, so users cannot connect to it directly. They reach it only through the load balancer or API entry point.

The third tier is the database tier. This stores the application's data, for example in Amazon RDS for relational data or DynamoDB for key-value data. The database must be the most protected part of the system. It belongs in private subnets, with no direct route from the internet, and only the application tier should be allowed to connect to it.

**Why separate the tiers**

Separation gives safety and control. If the web entry point is attacked, the attacker still does not get direct access to the database. If the application needs more power, you can scale the application tier without rebuilding the database. If the database needs a bigger size, you can change it without touching the presentation tier. Each tier has one clear job, so problems are easier to find.

Separation also makes security groups simple. The load balancer security group allows web traffic from users. The application security group allows traffic only from the load balancer security group. The database security group allows traffic only from the application security group, on the database port. This chain is a very common interview topic because it shows least-privilege thinking in a network design.

**Availability Zones and high availability**

A good design does not put everything in one Availability Zone. Public and private subnets are created in at least two Availability Zones. The load balancer uses public subnets in both zones. Application instances can be spread across private subnets in both zones. For RDS, a DB subnet group needs subnets in at least two Availability Zones, and Multi-AZ can keep a standby copy in another zone. If one zone has a problem, the system has a better chance to keep running.

High availability always has a cost side. Two NAT gateways cost more than one. A Multi-AZ database costs more than a single instance. For a student project, the design should explain the production idea, but the actual build can use smaller and cheaper choices while learning. Knowing the difference between a learning setup and a production setup is part of cloud engineering.

**Drawing the design before building**

Before creating resources, draw simple boxes and arrows. Draw the user, the internet gateway, public subnets, private subnets, the load balancer, the application, and the database. Write the CIDR ranges beside the subnets. Mark which arrows are allowed and which are blocked. This small drawing prevents big mistakes, such as placing the database in a public subnet or choosing overlapping IP ranges.

The design should also answer four questions. How will users reach the application? How will the application reach the database? How will private resources get updates from the internet, if they need them? And how will you know if something breaks? If the drawing answers these questions, the build becomes much easier.

### Real-Life Example

Imagine an online bookstore. Customers open the website through a load balancer. The application checks book stock and takes orders. The database stores customers, books, and orders. Customers should never connect directly to the database. Only the application should read and write order data. That is exactly the three-tier idea.

### Key Terms

- **Architecture design** — The plan or diagram of the full system before it is built.
- **Presentation tier** — The user-facing layer, such as a website or load balancer.
- **Application tier** — The layer where the application logic runs.
- **Database tier** — The layer where application data is stored.
- **High availability** — Designing a system so it keeps working if one part or zone fails.
- **Security group chaining** — Allowing traffic from another security group instead of from a wide IP range.

### Remember / Exam Point

- The standard capstone design is three-tier: presentation, application, and database.
- Only the presentation entry point is public; the application and database stay private.
- Security groups should follow the chain: users to load balancer, load balancer to application, application to database.
- Use at least two Availability Zones for a serious design.
- Draw the architecture before building it.

---

## 112. Phase 1: Foundation Setup I
**Duration:** 00:12:16 | **Video:** https://www.youtube.com/watch?v=pEj0xIKNsbQ

### Definition

Phase 1 foundation setup means creating the base of the project before any application or database exists. The first part focuses on account preparation and the network: choosing a region, preparing IAM access, creating the VPC, and dividing it into public and private subnets across Availability Zones.

### In Detail

**Prepare the account first**

Before creating project resources, check the account basics. Do not use the root user for daily building work. Use an IAM user or role with the permissions needed for the project, and keep MFA enabled. Set a billing budget or alarm so a forgotten resource does not create a surprise bill. Choose one AWS region and stay in it, because VPCs, subnets, and most project resources are regional. Many beginner problems happen simply because a resource was created in a different region and then cannot be found.

Naming and tags should also be decided at the start. A clear name tells you the project, the tier, and the purpose of a resource. Tags such as Project, Environment, and Owner help you search resources later and understand cost reports. In a capstone, clean naming is not decoration. It is how you prove that you built the system in an organised way.

**Create the VPC and choose the CIDR block**

The VPC is the private network for the whole project. When you create it, you choose an IPv4 CIDR block, for example a /16 range, which gives plenty of addresses to divide into subnets. The CIDR block should not overlap with other networks you may connect later, such as another VPC or an office network. Once the main CIDR is chosen, changing the plan becomes difficult, so this decision should come from the architecture drawing.

DNS settings in the VPC also matter. DNS resolution and DNS hostnames should be enabled for a normal application project, because resources need to resolve names such as database endpoints and service endpoints. If DNS is off, later connection tests can fail in confusing ways.

**Divide the VPC into subnets**

Next, the VPC is divided into subnets. Public subnets are for resources that need a direct path to the internet, mainly the load balancer and NAT gateway. Private subnets are for the application and database. A common design creates two public subnets and two private subnets, one of each in two Availability Zones. Some designs use separate private subnets for the application and the database, which gives even clearer separation.

Each subnet gets its own smaller CIDR block from the VPC range. The blocks must not overlap. It is good practice to leave free space for future subnets instead of using the whole range at once. Also remember that AWS reserves five IP addresses in every subnet, so a subnet is always slightly smaller than it looks on paper.

**Why the foundation comes before everything else**

The database tier needs private subnets and a DB subnet group. The application tier needs private subnets and security groups. The load balancer needs public subnets. If the foundation is weak, every later phase becomes messy. For example, if you create only one private subnet, an RDS DB subnet group cannot be completed properly because it needs subnets in at least two Availability Zones. Fixing that later means stopping and rebuilding parts of the project.

So this first foundation video is about patience. The visible result may look small — a VPC and some subnets — but it decides whether the rest of the project will be clean or painful. In real cloud jobs, this planning and network work is a large part of the job.

### Real-Life Example

Building the foundation is like preparing plots in a housing society before houses are built. Roads, water lines, and boundaries are marked first. If the plots are measured wrongly, every house built later will have a problem. In the same way, subnet sizes and zones must be correct before the database and application are placed inside them.

### Key Terms

- **VPC** — A private virtual network in AWS where project resources run.
- **CIDR block** — The IP address range of a VPC or subnet, written like 10.0.0.0/16.
- **Public subnet** — A subnet with a route to an internet gateway.
- **Private subnet** — A subnet with no direct route from the internet.
- **Availability Zone** — A separate data centre location inside an AWS region.
- **Tag** — A label on a resource, used for organisation, searching, and cost tracking.

### Remember / Exam Point

- Prepare IAM, MFA, budget alerts, and region before building.
- The VPC CIDR block must be planned and must not overlap with connected networks.
- Create public and private subnets in at least two Availability Zones.
- RDS needs a DB subnet group with subnets in at least two Availability Zones.
- Clear names and tags make the project easier to manage and explain.

---

## 113. Phase 1: Foundation Setup II
**Duration:** 00:12:34 | **Video:** https://www.youtube.com/watch?v=rmVzmCCdSzg

### Definition

The second foundation video completes the network and security base of the project. It covers internet access for public subnets, outbound access for private subnets, route tables, security groups for each tier, and the IAM roles and storage pieces that later phases will use.

### In Detail

**Internet gateway and route tables**

A public subnet is not public by name. It becomes public when its route table sends internet traffic to an internet gateway attached to the VPC. So the foundation needs an internet gateway, a public route table with a default route to that gateway, and associations between the route table and the public subnets. Private subnets use a different route table with no route to the internet gateway. This simple difference is the heart of public and private design.

Route tables should be checked carefully. A common beginner mistake is creating the right subnets but associating them with the wrong route table. Then a load balancer in a "public" subnet cannot be reached, or a private resource is exposed by mistake. After setup, always open each subnet and confirm which route table it uses.

**NAT gateway for private outbound access**

Private resources sometimes still need to reach the internet, for example to download updates or call an external API. A NAT gateway in a public subnet allows private subnets to start outbound connections while still blocking inbound connections from the internet. The private route table sends default traffic to the NAT gateway.

The important warning is cost. A NAT gateway is charged by the hour and for data processed, so it can become the most expensive part of a student project if it is left running. In production, one NAT gateway per Availability Zone is the highly available design. In a learning project, one NAT gateway may be enough, and it should be deleted when practice ends. If the application does not need outbound internet access at all, the cheapest and safest choice may be no NAT gateway.

**Security groups for each tier**

Security groups are created for the tiers before the tiers themselves exist. The load balancer security group allows HTTP and HTTPS from the internet. The application security group allows the application port only from the load balancer security group. The database security group allows the database port only from the application security group. SSH or RDP should not be open to the whole internet; if administration access is needed, restrict it to your own IP or use AWS Systems Manager Session Manager instead.

This chaining is better than opening ports to wide IP ranges. If application instances are replaced, the rule still works because it trusts the application security group, not one fixed IP address. It also shows an examiner that you understand least privilege inside a VPC, not only in IAM policies.

**IAM roles and supporting resources**

The foundation also prepares IAM roles. An EC2 instance or ECS task should use a role to access services such as S3, CloudWatch Logs, or Secrets Manager, instead of storing access keys inside the application. The role should have only the permissions the application needs. For example, reading one S3 bucket is safer than full S3 access.

An S3 bucket may also be prepared in this phase for application files, uploads, backups, or deployment artefacts. The bucket should block public access unless it is deliberately hosting public static content. Versioning and encryption are good defaults for project data. Finally, test the foundation: confirm subnet routes, check security group rules, and note all important IDs. Only then is Phase 1 really complete.

### Real-Life Example

Think of a bank building. The front gate and reception are public. Staff rooms are private, but staff can still go out to buy supplies. The vault room opens only for authorised staff from inside the building. The internet gateway is the front gate, the NAT gateway is the staff exit, and security groups are the locks on each door.

### Key Terms

- **Internet gateway** — The VPC component that allows public subnets to communicate with the internet.
- **Route table** — Rules that decide where network traffic from a subnet goes.
- **NAT gateway** — A managed gateway that lets private subnets reach the internet outbound only.
- **Security group** — A stateful virtual firewall attached to resources such as instances and load balancers.
- **IAM role** — An identity with permissions that AWS services or applications can assume temporarily.
- **Least privilege** — Giving only the permissions that are actually needed.

### Remember / Exam Point

- A subnet is public only when its route table points to an internet gateway.
- A NAT gateway gives private subnets outbound internet access, but it costs money every hour.
- Security groups should chain by tier: internet to load balancer, load balancer to application, application to database.
- Never open SSH or database ports to the whole internet.
- Applications should use IAM roles, not stored access keys.

---

## 114. Phase 2: Database Tier
**Duration:** 00:13:11 | **Video:** https://www.youtube.com/watch?v=DrOFkYBKHms

### Definition

Phase 2 creates the database tier of the capstone. This is where the application data will live. The main ideas are choosing the right database service, placing it in private subnets, controlling access with a security group, protecting credentials and backups, and giving the application a safe way to connect.

### In Detail

**Choose the database service**

The first decision is the type of data. If the data is relational — tables with rows, columns, and relationships, such as users, products, and orders — Amazon RDS is the natural choice, with engines such as MySQL or PostgreSQL. RDS manages backups, patching, and failover options for you. If the data is simple key-value or document style and needs very flexible scaling, DynamoDB may fit better. The choice should come from the application's data shape and queries, not from habit.

For a capstone, the important point is to explain the choice. Say what data is stored, how it will be searched, and why the selected service matches that need. Also choose a small instance size for learning. A database that is bigger than needed only increases cost, and it can be resized later if the project grows.

**Place the database in private subnets**

The database must not be publicly accessible. In RDS, this means creating a DB subnet group from private subnets in at least two Availability Zones and setting public access to off. Even if someone knows the database endpoint, they cannot reach it from the internet because there is no public route. This is one of the strongest security points of the whole architecture.

The database security group should allow the database port only from the application security group. For MySQL the port is 3306 and for PostgreSQL it is 5432. Do not open these ports to 0.0.0.0/0. A database open to the whole internet is one of the most common and most dangerous cloud mistakes, because attackers constantly scan for it.

**Credentials, encryption, and backups**

Database credentials must be handled carefully. The master username and password should be strong, and the application should not keep the password written plainly in code. AWS Secrets Manager can store the credential and rotate it, and the application role can be allowed to read only that one secret. This connects the database tier with the IAM and security lessons from earlier weeks.

Encryption at rest should be enabled so the stored data is protected. Automated backups should be turned on with a sensible retention period, so the database can be restored to an earlier point if data is deleted or damaged. For production, Multi-AZ gives a standby copy in another Availability Zone and automatic failover. For a student build, Multi-AZ may be skipped to save cost, but you should still know what it does and when it is needed.

**Connect and test the database tier**

After creation, the database gives an endpoint, which is the DNS name the application uses to connect. The application also needs the port, database name, username, and password. A good test is to connect from inside the VPC, ideally from the application tier or a temporary test instance in a private subnet, and run a simple query. If the connection fails, check in order: is the database available, is it in the correct VPC, does the security group allow the application security group, and are the credentials correct?

This testing step matters because Phase 3 will build on it. If the database connection is not proven now, application errors later will be hard to understand. A clean database tier means the application team receives four things: the endpoint, the port, the database name, and a safe way to get credentials. With those ready, the capstone can move to the application tier.

### Real-Life Example

In a school management system, student records, fees, and exam results must stay private. The website can be public, and teachers can use the application, but nobody from the internet should connect directly to the student database. Placing RDS in private subnets and allowing only the application to connect gives exactly that protection.

### Key Terms

- **Amazon RDS** — A managed relational database service for engines such as MySQL and PostgreSQL.
- **DynamoDB** — A managed NoSQL key-value and document database.
- **DB subnet group** — A set of subnets, in at least two Availability Zones, where RDS can place a database.
- **Endpoint** — The DNS name used to connect to a database.
- **Multi-AZ** — An RDS setup with a standby copy in another Availability Zone for automatic failover.
- **Secrets Manager** — An AWS service that stores and rotates secrets such as database passwords.

### Remember / Exam Point

- Choose RDS for relational data and DynamoDB for key-value or document data.
- The database belongs in private subnets with public access off.
- A DB subnet group needs subnets in at least two Availability Zones.
- The database security group should allow only the application security group.
- Protect credentials with Secrets Manager and enable encryption and automated backups.

---

## Architecture Tiers

| Tier | AWS services | Job |
| --- | --- | --- |
| Presentation | Application Load Balancer, S3 static hosting, CloudFront | Receives user requests and serves the user-facing part of the application. |
| Application | EC2, ECS, Lambda with API Gateway | Runs the application logic and talks to the database. |
| Database | Amazon RDS, DynamoDB | Stores application data safely in private subnets. |
| Foundation | VPC, subnets, route tables, internet gateway, NAT gateway, security groups, IAM roles | Provides the network and security base for every tier. |
| Supporting | S3, Secrets Manager, CloudWatch | Stores files, protects credentials, and monitors the system. |

## Week 10 at a Glance

| Video | Main idea | Remember this |
| --- | --- | --- |
| 110. Capstone Project Introduction | Joining all course services into one project | Build in phases: foundation, database, application, monitoring and security. |
| 111. Project Architecture Design | Designing the three-tier system first | Presentation is public; application and database stay private. |
| 112. Phase 1: Foundation Setup I | Account preparation, VPC, and subnets | Plan the CIDR block and use at least two Availability Zones. |
| 113. Phase 1: Foundation Setup II | Gateways, routes, security groups, and IAM roles | A subnet is public only through its route table; chain security groups by tier. |
| 114. Phase 2: Database Tier | Creating a safe database layer | Private subnets, no public access, only the application may connect. |

## Glossary

- **Application Load Balancer** — A load balancer that distributes HTTP and HTTPS traffic to application targets.
- **Application tier** — The layer where application logic runs, usually in private subnets.
- **Architecture** — The design of a system: its parts, connections, and traffic flow.
- **Availability Zone** — A separate location inside an AWS region, used for high availability.
- **Capstone project** — A final project that combines many skills into one complete system.
- **CIDR block** — An IP address range written with a prefix, such as 10.0.0.0/16.
- **Database tier** — The layer where application data is stored.
- **DB subnet group** — The set of subnets where Amazon RDS can place a database instance.
- **DynamoDB** — AWS managed NoSQL database for key-value and document data.
- **Endpoint** — A DNS name used to connect to a service such as a database.
- **Foundation** — The base network and security resources of the project.
- **High availability** — Keeping a system running when one part or zone fails.
- **IAM role** — Temporary permissions that an AWS service or application can assume.
- **Internet gateway** — The component that connects public subnets to the internet.
- **Least privilege** — Giving only the permissions that are needed, nothing more.
- **Multi-AZ** — A database setup with a standby copy in another Availability Zone.
- **NAT gateway** — A gateway that lets private subnets reach the internet outbound only.
- **Presentation tier** — The user-facing layer of an application.
- **Private subnet** — A subnet with no direct inbound route from the internet.
- **Public subnet** — A subnet whose route table sends traffic to an internet gateway.
- **RDS (Relational Database Service)** — AWS managed service for relational databases.
- **Route table** — Rules that control where subnet traffic is sent.
- **Secrets Manager** — AWS service for storing and rotating passwords and other secrets.
- **Security group** — A stateful virtual firewall for AWS resources.
- **Security group chaining** — Allowing traffic from another security group instead of a wide IP range.
- **Subnet** — A smaller IP range inside a VPC, placed in one Availability Zone.
- **Tier** — One layer of an application with a clear job.
- **VPC (Virtual Private Cloud)** — A private network inside AWS for your resources.
