# Week 12 — Capstone Review, Production, and Prompt Engineering

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 01:19:17 | **Videos:** 7 topics (topic 126 has 13 short sub-videos)

This is the last week of the course. The capstone project that was started in Week 10 is finished here: the application tier is completed, monitoring and security are added in Phase 4, and then the whole project is reviewed and optimized. After that, the course looks at production best practices and certifications, closes with a course conclusion, and ends with a short Prompt Engineering topic made of 13 small sub-videos. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. The file ends with a Week 12 at a Glance table and a glossary of the week's terms.

## Table of Contents

120. [Phase 3: Application Tier III](https://www.youtube.com/watch?v=ybDLmZFoVto) — 00:11:32
121. [Phase 4: Monitoring and Security I](https://www.youtube.com/watch?v=Ma7fNybmhIY) — 00:13:15
122. [Phase 4: Monitoring and Security II](https://www.youtube.com/watch?v=rHndyIdyhMY) — 00:06:54
123. [Project Review and Optimization](https://www.youtube.com/watch?v=PsO38zMT_Qk) — 00:19:25
124. [Production: Best Practices and Certifications](https://www.youtube.com/watch?v=PWPrEUkOzY4) — 00:09:49
125. [Course Conclusion & Future Directions](https://www.youtube.com/watch?v=KBzjdipUiuU) — 00:04:44
126. Prompt Engineering — 00:13:38 (13 sub-videos)
    - 126.1 [Introduction to Prompt Engineering](https://www.youtube.com/watch?v=PcSFCcjjCI8)
    - 126.2 [Prompt Engineering Fundamentals](https://www.youtube.com/watch?v=ppl8ecyN6g4)
    - 126.3 [Types of Prompts](https://www.youtube.com/watch?v=Xsj8tUEABAs)
    - 126.4 [Prompt Design Techniques](https://www.youtube.com/watch?v=K8TxrmcCs8s)
    - 126.5 [Prompt Optimization Strategies](https://www.youtube.com/watch?v=ELZHRfI2Yx0)
    - 126.6 [Advanced Prompting Methods](https://www.youtube.com/watch?v=06rJPdgCTEA)
    - 126.7 [Prompt Engineering for Content Generation](https://www.youtube.com/watch?v=jn0NQzYzgco)
    - 126.8 [Prompt Engineering for Code Generation](https://www.youtube.com/watch?v=Pe_7a6XV9o0)
    - 126.9 [Prompt Engineering for Data Analysis](https://www.youtube.com/watch?v=NZI2LxOSRrY)
    - 126.10 [Ethical Considerations in Prompt Engineering](https://www.youtube.com/watch?v=oghnS0XgHgA)
    - 126.11 [Prompt Engineering Tools and Platforms](https://www.youtube.com/watch?v=U0UN59LfheI)
    - 126.12 [Future Trends in Prompt Engineering](https://www.youtube.com/watch?v=fr6aH9rAcrY)
    - 126.13 [Prompt Engineering Best Practices](https://www.youtube.com/watch?v=FXTrUNO21AA)

---

## 120. Phase 3: Application Tier III
**Duration:** 00:11:32 | **Video:** https://www.youtube.com/watch?v=ybDLmZFoVto

### Definition

This video completes Phase 3 of the capstone project, the application tier. The application tier is the middle layer of the project: it takes requests from the user side, runs the logic of the application, talks to the database tier that was built in Phase 2, and sends the answer back. In the earlier parts of Phase 3 the application servers and the API side were set up. This third part is about finishing the tier, connecting all the pieces properly, and testing that the full request flow works from start to end.

### In Detail

**Where the project stands**

Remember the shape of the capstone. Phase 1 built the foundation: the network, the subnets, and the basic security. Phase 2 built the database tier, kept in private subnets so nobody can reach it directly from the internet. Phase 3 builds the application tier on top of that foundation. The application tier sits between the user and the database. Users never talk to the database directly. They talk to the application, and only the application is allowed to talk to the database.

**What "completing" the application tier means**

A tier is not complete just because a server is running. Three things must be true. First, the application must actually be deployed and running on the compute resources, whether that is EC2 instances, containers, or Lambda functions behind an API. Second, the application must be connected to the database tier with the right endpoint, port, and credentials, and the security groups must allow exactly that traffic and nothing extra. Third, the application must be reachable in the correct way: through the load balancer or API entry point, not by opening every server directly to the internet.

This is also the stage where environment settings are checked. Database endpoints, passwords, and other secrets should not be written directly inside the code. They belong in environment variables or a secrets service, so the code can move from a test setup to a real setup without being rewritten, and so a leaked code file does not leak the database password with it.

**Testing the full flow**

The most important habit in this phase is testing layer by layer. First check the application is running on its own. Then check it can reach the database. Then send a real request through the public entry point and confirm the answer comes back with real data.

**Health checks and more than one instance**

A production-style application tier does not depend on a single server. With a load balancer in front, health checks keep testing each instance, and traffic is sent only to healthy ones. If one instance fails, users keep working on the others. This is the difference between a demo that works once on your screen and a system that keeps working when one part breaks.

### Real-Life Example

Think of a small online shop built by a student in Faisalabad. The shop pages and product logic run in the application tier, and the orders are saved in the database in a private subnet. A customer opens the shop, adds a shirt to the cart, and places an order. The request reaches the load balancer, goes to a healthy application server, the server saves the order in the database, and the customer sees "order placed". If one application server stops, the other one keeps taking orders. The customer never sees the database, and an attacker on the internet cannot even try to connect to it directly.

### Key Terms

- **Application tier** — The middle layer of a system that runs the application logic and connects the user side with the database.
- **Three-tier architecture** — A design with a presentation tier, an application tier, and a database tier, each with its own job.
- **Environment variable** — A setting stored outside the code, such as a database endpoint, so the same code can run in different setups.
- **Health check** — A regular test that checks whether a server is working, so traffic is sent only to healthy servers.
- **Endpoint** — The address (and port) used to connect to a service, such as a database.

### Remember / Exam Point

- The application tier is the middle layer: users talk to it, and only it talks to the database.
- Completing a tier means deployed, connected, and reachable in the correct way — not just a running server.
- Secrets and endpoints belong in environment variables or a secrets service, never hard-coded in the code.
- Test layer by layer: application alone, then database connection, then the full request through the entry point.
- A timeout usually points to security groups or routing; access denied usually points to credentials or permissions.
- Load balancer health checks send traffic only to healthy instances, so one failed server does not stop the application.

---

## 121. Phase 4: Monitoring and Security I
**Duration:** 00:13:15 | **Video:** https://www.youtube.com/watch?v=Ma7fNybmhIY

### Definition

Phase 4 of the capstone adds monitoring and security to the finished project. The application already works after Phase 3, but a working application is not enough. You also need to know when it becomes slow, when it starts giving errors, and when somebody tries to misuse it. This first part focuses on monitoring: watching the health of the system with metrics, logs, and alarms, mainly through Amazon CloudWatch.

### In Detail

**Why monitoring comes after building**

Many beginners build a project, see it working once, and stop. In real work, the harder part starts after launch. Users come at unexpected times, a server fills its disk, a database becomes slow, or an error appears only for some requests. Without monitoring, you find out about these problems from angry users. With monitoring, you find out from your own alarms, often before users notice anything.

**Metrics: the numbers of the system**

A metric is a number measured over time, such as CPU usage of an instance, number of requests to a load balancer, or database connections. CloudWatch collects metrics from AWS services automatically. Watching a single number is not very useful; watching the trend is. CPU at 40 percent all day is normal for many systems. CPU jumping from 40 to 95 percent and staying there is a warning that something changed: more traffic, a bad deployment, or a process stuck in a loop.

**Logs: the story of what happened**

Metrics tell you that something is wrong. Logs tell you what actually happened. Application logs record requests, errors, and important events with timestamps. Sending logs to CloudWatch Logs means they are stored in one central place instead of being trapped on one server that might be deleted. When an error happens, you search the logs for that time and read the exact error message instead of guessing.

**Alarms: monitoring that wakes you up**

A dashboard nobody looks at does not protect a system. A CloudWatch alarm watches a metric and reacts when it crosses a limit you set, for example CPU above 80 percent for five minutes, or errors above a small number in a minute. The alarm can send a notification through SNS, so the team gets an email or message. Good alarms are few and meaningful. If everything alarms, people start ignoring alarms, and then a real problem is missed.

**Dashboards**

A CloudWatch dashboard puts the important graphs on one screen: requests, errors, response time, CPU, and database health. For the capstone project, one simple dashboard is enough to show the whole system at a glance. In an interview or project presentation, a dashboard also proves the project was run like a real system, not just built and forgotten.

### Real-Life Example

Imagine the same student shop during a sale day. Traffic doubles in one hour. The CPU alarm fires at 80 percent, and the student gets an SNS email before the site becomes slow. Looking at the dashboard, requests are high but errors are still low, so the fix is to add capacity. Later, a few payment errors appear; the logs show the exact error and the time it started, which matches a small change made that morning. Without monitoring, both problems would have been discovered through customer complaints.

### Key Terms

- **Monitoring** — Continuously watching the health and performance of a system.
- **Metric** — A number measured over time, such as CPU usage or request count.
- **Amazon CloudWatch** — The AWS service for metrics, logs, alarms, and dashboards.
- **Log** — A timestamped record of events and errors produced by an application or service.
- **Alarm** — A rule that reacts when a metric crosses a set limit, often by sending a notification.
- **Amazon SNS** — The AWS notification service used to send alarm messages, for example by email.
- **Dashboard** — One screen showing the important graphs of a system together.

### Remember / Exam Point

- Phase 4 adds monitoring and security after the application works; building is only half the job.
- Metrics show that something is wrong; logs show what actually happened.
- CloudWatch is the main AWS monitoring service: metrics, logs, alarms, and dashboards.
- An alarm watches a metric against a limit and can notify through SNS.
- Too many alarms are harmful because people start ignoring them; keep alarms few and meaningful.
- Central logs in CloudWatch Logs survive even if a server is deleted.
- Watch trends, not single numbers: a sudden change from the normal pattern is the real warning.

---

## 122. Phase 4: Monitoring and Security II
**Duration:** 00:06:54 | **Video:** https://www.youtube.com/watch?v=rHndyIdyhMY

### Definition

This short second part of Phase 4 completes the monitoring and security work on the capstone project, with the focus on the security side. Monitoring tells you when something goes wrong; security reduces the chance of it going wrong because of an attacker or a mistake. The main ideas are least-privilege permissions, protecting data in transit and at rest, keeping private resources private, and knowing who did what in the account.

### In Detail

**Least privilege in the project**

Every part of the project should have only the permissions it needs. The application server may need to read from one S3 bucket and write logs to CloudWatch. It does not need permission to delete databases or change network settings. Giving narrow IAM roles to each part means that even if one part is compromised, the damage stays small. This is the same least-privilege rule from Week 2, now applied to a full project.

**Protect data in transit and at rest**

Data in transit is data moving over the network, for example between the user and the load balancer. It should travel over HTTPS so nobody in between can read or change it. Data at rest is data stored on disk, in a database, or in S3. It should be encrypted with services like AWS KMS, so a stolen disk or snapshot does not give away readable data. A complete project checks both, not only one.

**Keep the private parts private**

The database tier was placed in private subnets for a reason. In this phase you re-check the whole network: security groups allow only the needed ports from the needed sources, the database accepts connections only from the application tier, and nothing private has a public address. Security mistakes in student projects are usually not clever attacks; they are open ports and public resources that were opened for testing and never closed.

**Know who did what**

AWS CloudTrail records API activity in the account: who created, changed, or deleted a resource, and when. If a setting is changed by mistake, CloudTrail shows which identity did it. Turning it on is a small step, but it is one of the first things checked in any security review. Together with CloudWatch alarms, it means both performance problems and account activity are visible.

**Secrets stay secret**

Passwords and keys used by the project belong in AWS Secrets Manager or Systems Manager Parameter Store, not in code files, screenshots, or a public GitHub repository. This matters for students especially, because capstone projects are often uploaded to GitHub for a portfolio. One committed password can give a stranger access to the whole project account resources.

### Real-Life Example

A student uploads the capstone code to GitHub to show in job applications. The database password was written directly in a config file, and within a day automated scanners find it. Because the database is in a private subnet and only accepts connections from the application tier, the password alone is not enough to connect from the internet, and the damage is avoided. Still, the correct fix is to rotate the password, move it to Secrets Manager, and remove it from the code history. The layers of security protected the project when one layer failed.

### Key Terms

- **Least privilege** — Giving each user, role, or service only the permissions needed for its job.
- **Encryption in transit** — Protecting data while it moves over the network, usually with HTTPS/TLS.
- **Encryption at rest** — Protecting stored data by encrypting disks, databases, and objects.
- **AWS KMS** — The AWS service for creating and managing encryption keys.
- **AWS CloudTrail** — The AWS service that records API activity in an account: who did what, and when.
- **AWS Secrets Manager** — The AWS service for storing and rotating passwords and other secrets safely.
- **Security group** — A virtual firewall controlling traffic to and from a resource.

### Remember / Exam Point

- Monitoring finds problems; security prevents many of them. A complete project needs both.
- Apply least privilege to every part of the project, not only to human users.
- Encrypt data in transit with HTTPS and data at rest with KMS-backed encryption.
- Re-check the network at the end: private resources stay private, and only needed ports are open.
- CloudTrail records who did what in the account and is basic for any security review.
- Never commit passwords or keys to GitHub; use Secrets Manager or Parameter Store.
- Layers matter: if one protection fails, the others should still limit the damage.

---

## 123. Project Review and Optimization
**Duration:** 00:19:25 | **Video:** https://www.youtube.com/watch?v=PsO38zMT_Qk

### Definition

This is the longest video of the week and it reviews the complete capstone project from end to end, then optimizes it. Review means checking the finished system against the original goals: does it work, is it secure, is it reliable, and is the cost under control? Optimization means improving what the review finds — performance, cost, and simplicity — without breaking what already works. This is the step that turns a finished student project into a project you can explain confidently in an interview.

### In Detail

**Review the architecture as a whole**

The review starts by walking through the full request path one more time: user, entry point, application tier, database tier, and back. At each step you ask simple questions. What happens if this part fails? Who is allowed to reach this part? How do we know if this part becomes slow? If you cannot answer for a part, that part is not really finished. Drawing the final architecture diagram during the review is also useful, because the diagram becomes part of the project documentation and portfolio.

**Check the five areas**

A simple way to review a cloud project is to check five areas, the same areas the AWS Well-Architected Framework uses. Operational excellence: can you deploy, monitor, and fix the system calmly? Security: least privilege, encryption, private resources, CloudTrail. Reliability: health checks, more than one instance or Availability Zone, and backups that you have actually tested. Performance efficiency: the right instance sizes and database settings for the real load, not guesses. Cost optimization: no idle resources, no oversized servers, and a budget alarm so a surprise bill cannot grow quietly.

**Optimize performance**

Performance problems are usually found in a few common places. An undersized instance makes everything slow; an oversized one wastes money. A database without the right indexes makes some queries crawl while others are fast. Static files served from the application server waste its capacity; they belong in S3, ideally behind CloudFront. Caching repeated answers, for example with ElastiCache or CloudFront, reduces load on both the application and the database. The rule is to measure first with CloudWatch, change one thing, and measure again. Changing five things at once teaches you nothing about which change helped.

**Optimize cost**

Cost optimization in a student project is mostly about not paying for forgotten resources: stopped-but-not-deleted volumes, old snapshots, idle load balancers, and instances left running after practice. Right-sizing is the second part: if an instance uses 10 percent CPU all day, a smaller size will do the same job for less money. Budgets and billing alarms, covered earlier in the course, are the safety net.

**Clean up and document**

The final part of optimization is cleanliness. Remove test resources, name and tag what remains, and write down how the project is built and run: the architecture diagram, the main services used, how to deploy, and how to delete everything safely.

### Real-Life Example

During review, a student finds three things in the capstone: the application instance is much bigger than needed and sits at 8 percent CPU, old snapshots from practice are still stored, and product images are served from the application server. The fixes are simple: move to a smaller instance size, delete the unneeded snapshots, and move images to S3 with CloudFront. The project becomes faster for users and cheaper to run at the same time. In the interview, the student can explain each change with numbers from CloudWatch instead of saying "it just works".

### Key Terms

- **Optimization** — Improving a working system for performance, cost, or simplicity without breaking it.
- **AWS Well-Architected Framework** — AWS guidance for reviewing systems across areas like security, reliability, performance, and cost.
- **Right-sizing** — Choosing a resource size that matches the real load, neither too big nor too small.
- **Caching** — Storing copies of frequently used data closer to users so answers are faster and load is lower.
- **Idle resource** — A resource that is running or stored but not being used, while still costing money.
- **Tagging** — Adding labels to resources so they are easy to identify, organize, and track costs for.

### Remember / Exam Point

- Review checks the whole system against its goals; optimization improves what the review finds.
- Walk the full request path and ask for each part: what if it fails, who can reach it, how do we see it slowing down?
- The five review areas are operations, security, reliability, performance, and cost.
- Measure first, change one thing, measure again. Do not guess performance fixes.
- Common cost leaks are idle resources, old snapshots, and oversized instances.
- Backups only count if restoring them has been tested.
- Documentation and an architecture diagram are part of the finished project, not extra decoration.
- Know your project's monthly cost and be able to explain why each resource exists.

---

## 124. Production: Best Practices and Certifications
**Duration:** 00:09:49 | **Video:** https://www.youtube.com/watch?v=PWPrEUkOzY4

### Definition

This video connects the capstone project to the real world in two ways. First, it covers production best practices: the habits that separate a classroom project from a system real users depend on. Second, it looks at AWS certifications as the next step after the course, so the skills learned here can be shown to employers in a form they recognize.

### In Detail

**What "production" really means**

Production is the live system that real users use. The difference from a practice setup is not the services; it is the discipline around them. In production, changes are tested before they reach users, deployments can be rolled back, backups are automatic and tested, monitoring and alarms are always on, and costs are watched with budgets. A mistake in practice costs a few rupees and a lesson. A mistake in production can cost users, data, and trust.

**Best practices to carry forward**

A few habits cover most of production readiness. Use Infrastructure as Code, such as CloudFormation or Terraform, so the setup can be rebuilt the same way every time instead of depending on manual clicks. Automate deployments with a CI/CD pipeline so releases are small, tested, and repeatable. Keep environments separate, so testing never touches live data. Apply least privilege everywhere, encrypt data in transit and at rest, and keep secrets in a secrets service. Monitor with CloudWatch, alarm on what matters, and review costs regularly. Finally, plan for failure: health checks, multiple Availability Zones where it matters, and a written idea of how to recover.

**Why certifications help**

A certificate does not replace practical skill, but it does two useful things. It gives your learning a clear syllabus, so you fill gaps you did not know you had. And it gives employers a quick signal that your knowledge was tested against a standard. For a student finishing this course, the natural first target is AWS Certified Cloud Practitioner, which tests the overall concepts of AWS. After that, AWS Certified Solutions Architect – Associate is the common next step for designing systems, and it matches the architecture thinking practiced in the capstone.

**How to prepare after this course**

The best preparation is a mix: revise the concepts from these notes, do hands-on practice in a personal AWS account with a strict budget alarm, build small projects and write about them, and take practice exams to learn the question style. The capstone project itself is study material: for every service used in it, you should be able to explain what it does, why it was chosen, and what the alternatives were. That explanation skill is exactly what both the exam and interviews test.

### Real-Life Example

Two students apply for the same junior cloud role. Both finished a cloud course. The first only lists the course name on the CV. The second shows a GitHub repository with the capstone project, an architecture diagram, notes explaining each service choice, and a Cloud Practitioner certificate earned after the course. The second student is easier to trust and easier to interview, because the proof of work is visible. The certificate opened the door; the project and the explanation are what get the job.

### Key Terms

- **Production** — The live system used by real users, where mistakes have real cost.
- **Infrastructure as Code (IaC)** — Defining cloud resources in code or templates so setups are repeatable.
- **CI/CD pipeline** — Automation that builds, tests, and deploys changes in small, repeatable steps.
- **Rollback** — Returning a system to the previous working version after a bad change.
- **AWS Certified Cloud Practitioner** — The foundational AWS certification covering overall cloud and AWS concepts.
- **AWS Certified Solutions Architect – Associate** — The associate-level certification for designing systems on AWS.

### Remember / Exam Point

- Production means real users depend on the system; discipline, not different services, is the main difference.
- Core habits: IaC, CI/CD, separate environments, least privilege, encryption, monitoring, budgets, and failure planning.
- Certifications give a syllabus to fill gaps and a signal employers recognize; they do not replace hands-on skill.
- The usual path after this course is Cloud Practitioner first, then Solutions Architect – Associate.
- Your capstone is interview material: explain every service choice and its alternatives.
- Practice in your own account only with a budget alarm set first.

---

## 125. Course Conclusion & Future Directions
**Duration:** 00:04:44 | **Video:** https://www.youtube.com/watch?v=KBzjdipUiuU

### Definition

This short video closes the Cloud Computing course. It looks back at what was covered across the twelve weeks and points to the directions a student can take next: deeper AWS skills, certifications, projects, and career paths in cloud computing.

### In Detail

**What the course covered**

The journey started with cloud concepts and the AWS platform, then moved through the core building blocks: EC2 and networking with VPC, storage with S3, EBS, and EFS, identity and security with IAM, databases, serverless services like Lambda and API Gateway, containers with Docker, ECS, and EKS, Infrastructure as Code, CI/CD, monitoring, and cost management. The last weeks joined everything together in the capstone project, which is the most important part: real cloud work is not one service at a time, it is services working together as one system.

**Future directions**

From here, the path depends on your goal. For a cloud engineering career, go deeper into networking, Linux, and automation, and prepare for the Solutions Architect – Associate certification. For DevOps, focus on CI/CD, containers, Kubernetes, and Infrastructure as Code. For a development path, build more serverless and API-based applications. In every direction, the method is the same: keep building small projects, write notes and documentation for them, share your work publicly, and keep costs controlled while you practice.

**The habit that matters most**

Cloud services change every year, but the habit of learning by building does not expire. A student who finishes this course and keeps one small project going every month will be far ahead of a student who only collects certificates. The course ends here; the practice should not.

### Real-Life Example

A student finishes the course and makes a simple plan: one month revising and taking the Cloud Practitioner exam, then rebuilding the capstone with Terraform, then a small serverless project with Lambda and API Gateway, writing a short post about each step. Six months later, the CV shows a certificate, three projects, and clear writing about each one. That is a much stronger position than the course certificate alone.

### Key Terms

- **Capstone project** — The final project that joins the course topics into one complete system.
- **DevOps** — The practice of joining development and operations through automation, CI/CD, and monitoring.
- **Portfolio** — A public collection of your projects and writing that shows your skills to employers.

### Remember / Exam Point

- The course moved from cloud concepts to core AWS services and ended with a full capstone system.
- Real cloud work is services working together, not one service at a time.
- Next steps: certification, deeper practice in your chosen direction, and regular small projects.
- Keep building and documenting; that habit matters more than any single certificate.

---

## 126. Prompt Engineering
**Duration:** 00:13:38 | **Videos:** 13 sub-videos (126.1–126.13)

Prompt engineering is the skill of writing clear instructions for AI tools so they give useful, correct answers. Cloud engineers use AI tools for documentation, code help, troubleshooting, and learning, so this short topic is a practical bonus at the end of the course. It is made of 13 small sub-videos. Each one below has its own link and a short explanation with an example where it helps.

### 126.1 Introduction to Prompt Engineering
**Video:** https://www.youtube.com/watch?v=PcSFCcjjCI8

A prompt is the instruction or question you give to an AI model, and prompt engineering is the practice of writing that instruction well. The same AI tool can give a weak answer or a strong answer depending only on how the request is written. A vague prompt like "explain VPC" gives a general paragraph. A clear prompt gives the level, the purpose, and the format, and the answer becomes directly useful. Prompt engineering is not programming and needs no code; it is clear communication with a machine that follows instructions literally. For a cloud student, it is useful every day: understanding an error message, drafting documentation, comparing services, or preparing interview answers. The main idea of this introduction is simple: the quality of the answer usually follows the quality of the question.

Think of it like giving directions to a new team member. If you only say "go to the market", you may get anything. If you say what to buy, how much, and by when, you get exactly what you needed. AI tools work the same way, except they follow your words even more literally and never ask what you meant unless you invite questions.

Example prompt: "Explain Amazon VPC in simple English for a beginner student. Use one real-life example and end with 5 bullet points to remember for an exam."

### 126.2 Prompt Engineering Fundamentals
**Video:** https://www.youtube.com/watch?v=ppl8ecyN6g4

The fundamentals are the basic parts of a good prompt. First, be clear about the task: explain, summarize, compare, write, or fix. Second, give context: who you are, what level you are at, and what the answer will be used for. Third, set limits and format: length, bullet points, table, or steps. Fourth, give the input material when there is any, such as an error message or a paragraph to improve. A prompt with these parts leaves little room for the model to guess wrongly. Most weak answers come from missing context, not from a weak model. Before blaming the tool, check whether your prompt actually said what you wanted.

A useful test is to read your prompt as a stranger would. If a classmate read only the prompt, would they know exactly what to produce? If some part is only in your head, the model cannot see it either. Adding that missing part is usually faster than correcting a wrong answer afterwards.

Example prompt: "I am a BSCS student learning AWS. Compare S3 and EBS in a table with 4 rows: type of storage, best use, pricing idea, and one example each. Keep the language simple."

### 126.3 Types of Prompts
**Video:** https://www.youtube.com/watch?v=Xsj8tUEABAs

Prompts can be grouped by what they ask the model to do. Instruction prompts tell the model to perform a task, such as "write a summary". Question prompts ask for information, such as "what is a NAT gateway?" Role prompts ask the model to act as someone, such as "act as an AWS interviewer". Example-based prompts show one or two examples of the wanted style and ask for more in the same style; this is often called few-shot prompting. Chain prompts break a big task into steps and ask the model to work through them in order. Knowing the types helps you choose the right shape instead of writing every request the same way. A comparison needs a table instruction, an interview practice needs a role, and a writing style needs examples.

In practice, strong prompts often mix types. You might give a role, show one example, and then give the instruction, all in a single prompt. The types are building blocks, not separate boxes. Choosing them deliberately is what separates a planned prompt from a hopeful one.

Example prompt: "Act as an AWS interviewer. Ask me one question about IAM, wait for my answer, then tell me what was correct and what was missing."

### 126.4 Prompt Design Techniques
**Video:** https://www.youtube.com/watch?v=K8TxrmcCs8s

Prompt design techniques are the practical methods for shaping a prompt. Give the model a role so it answers from the right angle. State the audience and level so the language matches. Ask for a specific structure, such as headings or numbered steps. Provide an example of the output you want. Ask the model to think step by step for problems that need reasoning, such as troubleshooting or calculations. Also say what to avoid, for example "do not use advanced terms without explaining them". These techniques are small, but together they change the answer completely. A good habit is to keep your best prompts saved as templates and reuse them with small changes.

Order also matters. Put the role and context first, then the task, then the format rules at the end where they are freshest. If the answer ignores a rule, repeat that rule more clearly instead of rewriting everything. Small, controlled changes teach you which technique actually helped.

Example prompt: "You are a cloud teacher. Explain security groups step by step for a beginner: first the definition, then how inbound and outbound rules work, then one example rule for a web server."

### 126.5 Prompt Optimization Strategies
**Video:** https://www.youtube.com/watch?v=ELZHRfI2Yx0

Optimization means improving a prompt after seeing the first answer. The first answer is a draft, not the final result. If the answer is too long, ask for a shorter version. If it is too general, add your exact situation. If part of it is wrong or unclear, point to that part and ask for a correction or a simpler explanation. Changing one thing at a time shows you which change improved the answer. It also helps to ask the model what information it needs from you to answer better. Over time, you build a personal set of prompts that work well for your repeated tasks, such as study notes, error explanations, and documentation drafts.

Keep a simple record of what worked. When a prompt gives a great answer, save it with a short note about where you used it. Students who do this for a few weeks end up with a personal prompt library for study notes, summaries, and troubleshooting, and they stop starting from zero every time.

Example follow-up prompt: "That answer was too advanced. Explain the same thing again for a first-semester student, in under 150 words, with one daily-life example."

### 126.6 Advanced Prompting Methods
**Video:** https://www.youtube.com/watch?v=06rJPdgCTEA

Advanced methods are for harder tasks. Chain-of-thought prompting asks the model to reason in steps before giving the final answer, which improves accuracy on logic and troubleshooting problems. Self-check prompting asks the model to review its own answer for mistakes before presenting it. Decomposition breaks one big task into smaller prompts handled one by one, such as designing a system piece by piece. Constraint prompting sets strict rules, such as a word limit, a format, or "use only these services". These methods take a little more effort, so they are best saved for tasks where a wrong answer is costly, like architecture decisions or exam preparation. For simple questions, a clear basic prompt is enough.

One caution: advanced methods can produce long, confident reasoning that still ends in a wrong answer. The steps looking neat does not prove they are correct. Read the reasoning, question the assumptions, and verify the final result with documentation or a small test before you act on it.

Example prompt: "Design a small AWS setup for a student blog. First list the requirements, then choose services one by one with reasons, then check your design for security and cost problems, and only then give the final summary."

### 126.7 Prompt Engineering for Content Generation
**Video:** https://www.youtube.com/watch?v=jn0NQzYzgco

For content such as articles, posts, and documentation, the prompt should define the topic, the audience, the tone, the length, and the structure. Without these, AI content sounds generic and similar to everyone else's. Give your own points and examples and ask the model to organize and polish them; that keeps the content yours. Always read and edit the result, check facts, and remove anything you cannot explain yourself. This is especially important for public posts under your name: the words should sound like you, and every claim should be true. Used this way, AI speeds up drafting while you stay responsible for the final content.

A good workflow is outline first, draft second. Ask for headings and main points, fix the outline in your own words, and only then ask for a full draft. This keeps the structure and ideas yours, and the final editing becomes much easier.

Example prompt: "Help me draft a short LinkedIn post about what I learned in my DigiSkills cloud course this week. My points are: VPC subnets, NAT gateway, and one mistake I made. Keep it simple, honest, and under 120 words, in my own student voice."

---

### 126.8 Prompt Engineering for Code Generation
**Video:** https://www.youtube.com/watch?v=Pe_7a6XV9o0

For code, a good prompt states the language, the exact task, the inputs and outputs, and any limits, such as "use only the standard library". Asking for an explanation along with the code turns the answer into a lesson instead of a copy-paste. Always run and test generated code yourself, read it until you understand every line, and never paste secrets, passwords, or private data into a prompt. AI code can look correct and still contain bugs or unsafe patterns, for example opening a security group to the whole internet. The safe rule is simple: AI can draft code, but you are responsible for what you run and submit.

When the code fails, do not just say "it does not work". Paste the exact error message, say what you expected, and mention what you already tried. That context lets the model find the real cause instead of guessing, and the explanation teaches you debugging at the same time.

Example prompt: "Write a small Python script using boto3 that lists my S3 buckets and prints each bucket name. Explain each part in simple words, and tell me what IAM permission the script needs."

### 126.9 Prompt Engineering for Data Analysis
**Video:** https://www.youtube.com/watch?v=NZI2LxOSRrY

For data analysis, describe the data first: what the columns mean, how many rows there are, and what question you want answered. Then ask for the method before the result, such as which grouping, average, or comparison makes sense. AI tools can suggest formulas, write analysis code, and explain patterns in plain language. The risk is confident but wrong conclusions, so verify important numbers yourself and check whether the data actually supports the claim. Also protect private data: remove names, IDs, and other personal details before sharing data with any AI tool. Good analysis prompts ask "what can we honestly conclude from this data?" instead of pushing for a dramatic answer.

Also ask what the data cannot tell you. Missing values, a short time period, or one unusual day can make a summary misleading. A careful prompt asks for limits and warnings along with the result, so your conclusion stays honest.

Example prompt: "I have a CSV of my AWS practice costs with columns date, service, and cost. Suggest three useful summaries I can make from it, give the Python code for the first one, and explain what the result would tell me."

### 126.10 Ethical Considerations in Prompt Engineering
**Video:** https://www.youtube.com/watch?v=oghnS0XgHgA

Ethics in prompt engineering means using AI honestly and safely. Do not use AI to cheat in exams or graded work that must be your own. Do not present AI-written work as fully your own where disclosure is required. Do not put other people's private data, passwords, or confidential company information into prompts. Check AI answers for bias and false claims before sharing them, because a model can state wrong things confidently. Also respect copyright: asking a model to reproduce large parts of books, lyrics, or paid material is not fair use just because a machine produced it. The simple test is: would you be comfortable if your teacher or employer saw the prompt and the result? If not, do not do it.

There is also a fairness side. Prompts should not be used to create fake reviews, impersonate real people, or spread false information. If the output could harm someone or mislead readers, the responsibility is still yours, even though a model generated the words.

Example of an honest prompt: "Help me understand this topic so I can write my assignment myself. Explain the concept and give me practice questions, but do not write the assignment for me."

### 126.11 Prompt Engineering Tools and Platforms
**Video:** https://www.youtube.com/watch?v=U0UN59LfheI

Prompt engineering is used inside many tools: general AI chat assistants, code assistants inside editors, and cloud AI services such as Amazon Bedrock, which lets applications call foundation models through AWS. The platform changes, but the skill stays the same: clear task, context, format, and checking the output. When choosing a tool, look at what it is good at, what it costs, and how it handles your data. For a cloud student, knowing that AI features are also AWS services is useful: a Lambda function can call a model through an API, and the prompt becomes part of the application design. Start with one tool, learn it well, and keep your best prompts saved so they can move with you to other platforms.

Cost and privacy differ between tools as well. Some are free with limits, some charge per use, and each has its own rules about stored data. Before using a tool for project or client work, read those rules once instead of discovering them after a problem.

Example prompt: "Compare using an AI chat assistant for study help with using Amazon Bedrock inside an application. Give the main difference in simple words and one example of each."

### 126.12 Future Trends in Prompt Engineering
**Video:** https://www.youtube.com/watch?v=fr6aH9rAcrY

AI tools are moving from single answers toward agents that can plan steps, use tools, and complete longer tasks with supervision. Prompts are also becoming multimodal: text, images, voice, and files can be given together. As models improve, simple prompts will work better, but clear thinking about the task will matter even more, because someone must still define the goal, the limits, and how success is checked. For cloud careers, the growing area is building applications that use AI services safely: controlling cost, protecting data, and monitoring quality. The trend to remember is not that prompting disappears, but that it joins normal engineering skills like design, testing, and security.

For a student, the practical response is to learn the basics now and keep updating. The tools will change names and features, but clear instructions, verification, and data safety will stay valuable in every version of them.

Example prompt: "Explain in simple words how an AI agent is different from a normal chatbot, and give one example of a cloud task an agent could help with under human supervision."

### 126.13 Prompt Engineering Best Practices
**Video:** https://www.youtube.com/watch?v=FXTrUNO21AA

The best practices collect everything from this topic into habits. Be clear and specific about the task. Give context, audience, and level. State the format and length you want. Provide examples when style matters. Break big tasks into steps. Iterate: improve the prompt based on the answer instead of accepting the first draft. Verify facts, numbers, and code yourself, because the model can be wrong with full confidence. Protect private data and secrets. Save prompts that work well and reuse them as templates. Finally, keep your own voice and judgment in the final result, especially for anything published under your name. A good prompt is not a trick; it is clear communication plus careful checking.

Finally, judge a prompt by the result, not by how clever it sounds. A short, clear prompt that gives a correct, usable answer is better than a long, fancy one that does not. Simplicity plus checking is the whole secret.

Example template prompt: "Act as a [role]. Explain [topic] for [audience and level]. Use [format], keep it under [length], include one real-life example, and end with the points I should remember."

### Key Terms

- **Prompt** — The instruction or question given to an AI model.
- **Prompt engineering** — The practice of writing prompts clearly so AI tools give useful, correct answers.
- **Role prompt** — A prompt that asks the model to act as a specific person or professional.
- **Few-shot prompting** — Giving examples of the wanted output style inside the prompt.
- **Chain-of-thought prompting** — Asking the model to reason step by step before the final answer.
- **Iteration** — Improving a prompt based on the previous answer, one change at a time.
- **Foundation model** — A large AI model that can be used for many tasks through prompts or APIs.
- **Amazon Bedrock** — The AWS service for using foundation models inside applications.

### Remember / Exam Point

- The quality of the AI answer usually follows the quality of the prompt.
- A good prompt has a clear task, context, audience and level, format, and limits.
- Prompt types include instruction, question, role, example-based, and step-by-step chain prompts.
- Iterate: the first answer is a draft; improve the prompt and ask again.
- For code and data, always test and verify; never share secrets or private data in a prompt.
- Use AI ethically: no cheating, disclose where required, and check facts before publishing.
- Save your best prompts as templates and reuse them.

---

## Week 12 at a Glance

| Video | Topic | Remember |
| --- | --- | --- |
| 120. Phase 3: Application Tier III | Completing and testing the application tier | Users talk to the app tier; only the app tier talks to the database. Test layer by layer. |
| 121. Phase 4: Monitoring and Security I | CloudWatch metrics, logs, alarms, dashboards | Metrics show something is wrong; logs show what happened. Alarms notify through SNS. |
| 122. Phase 4: Monitoring and Security II | Least privilege, encryption, CloudTrail, secrets | Encrypt in transit and at rest; keep private resources private; never commit secrets. |
| 123. Project Review and Optimization | Reviewing the capstone and improving performance and cost | Measure, change one thing, measure again. Know your project's monthly cost. |
| 124. Production: Best Practices and Certifications | Production habits and the AWS certification path | IaC, CI/CD, monitoring, budgets. Cloud Practitioner first, then Solutions Architect – Associate. |
| 125. Course Conclusion & Future Directions | Course summary and next steps | Keep building small projects and documenting them; that habit matters most. |
| 126. Prompt Engineering | Writing clear prompts for AI tools (13 sub-videos) | Clear task, context, format, and limits; iterate and always verify the answer. |

## Glossary

- **Alarm (CloudWatch)** — A rule that reacts when a metric crosses a set limit, often by sending a notification.
- **Amazon Bedrock** — The AWS service for using foundation models inside applications.
- **Amazon CloudWatch** — The AWS service for metrics, logs, alarms, and dashboards.
- **Amazon SNS** — The AWS notification service used to send alarm messages, for example by email.
- **Application tier** — The middle layer of a system that runs the application logic and connects the user side with the database.
- **AWS Certified Cloud Practitioner** — The foundational AWS certification covering overall cloud and AWS concepts.
- **AWS Certified Solutions Architect – Associate** — The associate-level certification for designing systems on AWS.
- **AWS CloudTrail** — The AWS service that records API activity in an account: who did what, and when.
- **AWS KMS** — The AWS service for creating and managing encryption keys.
- **AWS Secrets Manager** — The AWS service for storing and rotating passwords and other secrets safely.
- **AWS Well-Architected Framework** — AWS guidance for reviewing systems across areas like security, reliability, performance, and cost.
- **Caching** — Storing copies of frequently used data closer to users so answers are faster and load is lower.
- **Capstone project** — The final project that joins the course topics into one complete system.
- **Chain-of-thought prompting** — Asking the model to reason step by step before the final answer.
- **CI/CD pipeline** — Automation that builds, tests, and deploys changes in small, repeatable steps.
- **Dashboard** — One screen showing the important graphs of a system together.
- **DevOps** — The practice of joining development and operations through automation, CI/CD, and monitoring.
- **Encryption at rest** — Protecting stored data by encrypting disks, databases, and objects.
- **Encryption in transit** — Protecting data while it moves over the network, usually with HTTPS/TLS.
- **Endpoint** — The address (and port) used to connect to a service, such as a database.
- **Environment variable** — A setting stored outside the code, such as a database endpoint, so the same code can run in different setups.
- **Few-shot prompting** — Giving examples of the wanted output style inside the prompt.
- **Foundation model** — A large AI model that can be used for many tasks through prompts or APIs.
- **Health check** — A regular test that checks whether a server is working, so traffic is sent only to healthy servers.
- **Idle resource** — A resource that is running or stored but not being used, while still costing money.
- **Infrastructure as Code (IaC)** — Defining cloud resources in code or templates so setups are repeatable.
- **Iteration** — Improving a prompt based on the previous answer, one change at a time.
- **Least privilege** — Giving each user, role, or service only the permissions needed for its job.
- **Log** — A timestamped record of events and errors produced by an application or service.
- **Metric** — A number measured over time, such as CPU usage or request count.
- **Monitoring** — Continuously watching the health and performance of a system.
- **Optimization** — Improving a working system for performance, cost, or simplicity without breaking it.
- **Portfolio** — A public collection of your projects and writing that shows your skills to employers.
- **Production** — The live system used by real users, where mistakes have real cost.
- **Prompt** — The instruction or question given to an AI model.
- **Prompt engineering** — The practice of writing prompts clearly so AI tools give useful, correct answers.
- **Right-sizing** — Choosing a resource size that matches the real load, neither too big nor too small.
- **Role prompt** — A prompt that asks the model to act as a specific person or professional.
- **Rollback** — Returning a system to the previous working version after a bad change.
- **Security group** — A virtual firewall controlling traffic to and from a resource.
- **Tagging** — Adding labels to resources so they are easy to identify, organize, and track costs for.
- **Three-tier architecture** — A design with a presentation tier, an application tier, and a database tier, each with its own job.
