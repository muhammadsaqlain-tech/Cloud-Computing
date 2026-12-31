# Week 8 — Monitoring, Logging, and Cost Management

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 00:56:48 | **Videos:** 5

This week is about watching what your AWS resources are doing, and what they are costing you. You will learn Amazon CloudWatch for metrics, logs and alarms, AWS CloudTrail and AWS Config for audit and compliance, AWS X-Ray and Application Insights for finding slow parts of an application, and finally cost management with Cost Explorer and AWS Budgets. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. Comparison tables are included where they help, and the file ends with a Week 8 at a Glance table and a glossary of the week's terms.

## Table of Contents

100. [Amazon CloudWatch Monitoring](https://www.youtube.com/watch?v=A6FCpKZiGeE) — 00:13:21
101. [CloudWatch Logs and Alarms](https://www.youtube.com/watch?v=_n2J9AlRKxM) — 00:10:59
102. [AWS CloudTrail and Config](https://www.youtube.com/watch?v=jj0QA7UruKc) — 00:10:41
103. [AWS X-Ray and Application Insights](https://www.youtube.com/watch?v=bCqbu63lZ5Y) — 00:10:24
104. [Cost Management and Budgets](https://www.youtube.com/watch?v=ecOEvxCl-58) — 00:11:23

---

## 100. Amazon CloudWatch Monitoring
**Duration:** 00:13:21 | **Video:** https://www.youtube.com/watch?v=A6FCpKZiGeE

### Definition

Amazon CloudWatch is the monitoring service of AWS. It collects numbers called **metrics** from your resources — for example, how busy an EC2 instance's CPU is, how many requests a load balancer received, or how many errors a Lambda function had — and shows them as graphs over time. In simple words, CloudWatch is the health meter of your AWS account. Without it, you only find out that your server is in trouble when your users start complaining.

### In Detail

**Why monitoring matters**

When you run a website on EC2, many things can go wrong quietly. The CPU can stay at 100% for hours, the disk can fill up, or the database can become slow. The website may still open, but very slowly, and users leave without telling you. Monitoring means AWS keeps recording these numbers all the time, so you can see a problem starting before it becomes a full failure. It also helps you answer questions like: was the server busy yesterday at 8 pm? Is this instance too small for my traffic? Do I really need this big instance, or can I save money with a smaller one?

**Metrics, namespaces, and dimensions**

A **metric** is one measured value over time, such as `CPUUtilization` for EC2. Metrics are grouped into **namespaces**, which work like folders. EC2 metrics live in the `AWS/EC2` namespace, Lambda metrics in `AWS/Lambda`, and S3 metrics in `AWS/S3`. Inside a namespace, **dimensions** tell you which exact resource the number belongs to — for example, the instance ID. So `CPUUtilization` with dimension `InstanceId = i-0123` means the CPU of that one instance, not of all instances. Each recorded value is a **data point**, with a timestamp and a unit like Percent, Bytes, or Count.

When you look at a graph, you choose a **period** (for example, 5 minutes) and a **statistic** (for example, Average, Maximum, or Sum). CloudWatch combines the data points in each period using that statistic. Average CPU is good for the general picture, but Maximum is better when you want to catch short spikes that the average can hide.

**Default metrics and detailed monitoring**

Many AWS services send metrics to CloudWatch automatically, with no setup from you. For EC2, the default is **basic monitoring**, which sends data every 5 minutes and is free. You can turn on **detailed monitoring**, which sends data every 1 minute and costs a small amount per instance. Detailed monitoring is useful when you use Auto Scaling, because the group can react faster to changes in load.

One very important exam point: by default, EC2 does **not** send memory (RAM) usage or disk space usage to CloudWatch. AWS can see the instance from outside, so it knows CPU and network, but it cannot see inside your operating system. For memory, disk, and your own application numbers, you install the **CloudWatch agent** inside the instance, and it sends those extra metrics for you. The same agent can also send log files, which is covered in the next video.

**Custom metrics and dashboards**

You are not limited to AWS's own metrics. Your application can publish **custom metrics**, for example "orders placed per minute" or "students logged in". This is done through the CloudWatch API, and you choose your own namespace name. Custom metrics cost money per metric, so publish only numbers you will really look at.

A **dashboard** is one page where you place important graphs side by side — for example EC2 CPU, load balancer requests, database connections, and Lambda errors — so during a problem you open one page instead of searching service by service.

CloudWatch keeps metric data for 15 months, with older data stored at lower resolution.

### Real-Life Example

A student in Faisalabad runs a small online shop on one EC2 instance. Every Friday evening, customers complain that the site is slow. He opens CloudWatch and sees that CPU goes above 90% every Friday from 7 pm to 10 pm, while the rest of the week it stays below 30%. The problem is not a broken server — it is weekly sale traffic. He now knows exactly when to expect load, and he can plan a bigger instance or Auto Scaling for those hours instead of guessing.

### Key Terms

- **Amazon CloudWatch** — The AWS monitoring service that collects metrics and logs, shows graphs and dashboards, and raises alarms.
- **Metric** — A measured value over time, such as CPU utilization or number of requests.
- **Namespace** — A folder-like group for metrics, for example `AWS/EC2` or `AWS/Lambda`.
- **Dimension** — A label that identifies which resource a metric belongs to, for example an instance ID.
- **Basic monitoring** — Free EC2 monitoring with data every 5 minutes.
- **Detailed monitoring** — Paid EC2 monitoring with data every 1 minute.
- **CloudWatch agent** — Software you install inside an instance to send memory, disk, and log data to CloudWatch.
- **Custom metric** — A metric your own application publishes, for example orders per minute.
- **Dashboard** — A page of graphs you arrange yourself to watch important metrics together.

### Remember / Exam Point

- CloudWatch is the AWS service for monitoring metrics and logs, dashboards, and alarms.
- A metric is identified by its namespace, its name, and its dimensions.
- EC2 basic monitoring is free and reports every 5 minutes; detailed monitoring reports every 1 minute and costs extra.
- Memory and disk usage are NOT sent by default — you need the CloudWatch agent inside the instance.
- Average can hide spikes; use Maximum when you want to see the worst point.
- Custom metrics let your application publish its own business numbers to CloudWatch.

---

## 101. CloudWatch Logs and Alarms
**Duration:** 00:10:59 | **Video:** https://www.youtube.com/watch?v=_n2J9AlRKxM

### Definition

CloudWatch Logs is the part of CloudWatch that collects and stores **log files** — the text lines your servers and applications write, such as error messages and login records. CloudWatch **alarms** watch a metric and take an action when it crosses a limit you set, for example sending you an email when CPU stays above 80%. Together they answer two questions: what exactly happened inside my application, and how will I know quickly when something goes wrong?

### In Detail

**Log groups, log streams, and log events**

Logs in CloudWatch are organized in three levels. A **log group** is a collection of logs from one application or service, for example `/aws/lambda/my-function`. Inside a group there are **log streams**, usually one stream per instance or per running copy of the application. Inside a stream are the **log events** — the individual lines, each with a timestamp and a message. Lambda functions send their logs to CloudWatch Logs automatically. For EC2, you install the CloudWatch agent and tell it which files to send, for example `/var/log/messages` or your application's own log file.

By default, logs are kept forever, and you pay for the storage. In practice you set a **retention period** on the log group — for example 14 days or 30 days — after which old logs are deleted automatically. Forgetting this is a common reason for a slowly growing CloudWatch bill.

**Searching logs with Logs Insights**

Storing logs is only useful if you can search them. **CloudWatch Logs Insights** lets you run queries over your log groups, for example: show all lines containing "ERROR" in the last hour, or count errors grouped by hour. This is much faster than logging into each server and searching files by hand, especially when your application runs on many instances. Logs from all instances come to one place, so one query searches everything.

**Metric filters and subscription filters**

A **metric filter** watches incoming log lines for a pattern, such as the word "ERROR", and turns matches into a CloudWatch metric. Once errors become a metric, you can graph them and put an alarm on them. This is how you get alerted about application errors, not just CPU.

A **subscription filter** sends log events to another service in near real time, for example to a Lambda function that reacts to a specific error, or to Kinesis for further processing. In simple words: metric filters count log lines, subscription filters forward them.

**How alarms work**

An alarm watches one metric (or a calculation from metrics) and compares it with a **threshold** over a number of **evaluation periods**. For example: "CPUUtilization Average above 80% for 3 periods of 5 minutes". Requiring several periods stops false alarms from one short spike.

An alarm is always in one of three states. **OK** means the metric is within the limit. **ALARM** means it crossed the threshold. **INSUFFICIENT_DATA** means there is not enough data yet, for example just after the alarm is created. When the state changes, the alarm can take actions. The most common action is sending a message to an **SNS topic**, which can email you or send an SMS. Alarms can also trigger Auto Scaling (add or remove instances), stop or terminate an EC2 instance, or recover an instance that has failed a system check.

A **composite alarm** combines several alarms with AND/OR logic into one alert, reducing alert noise. Also choose alarms about the user's experience, not only the server: load balancer 5xx errors above 10 in 5 minutes tells you users are actually failing, which CPU alone does not.

### Real-Life Example

A small software house runs a client's website on two EC2 instances. One night the application starts throwing database connection errors, but CPU looks normal, so nobody notices until the client calls in the morning. After this lesson, they add a metric filter that counts "ERROR" lines in the application log and an alarm that emails the team when errors go above 20 in 5 minutes. The next time it happens, the team gets an email within minutes and fixes it before the client wakes up.

### Key Terms

- **Log group** — A collection of logs from one application or service.
- **Log stream** — A sequence of log events from one source, for example one instance.
- **Retention period** — How long CloudWatch keeps logs before deleting them automatically.
- **Logs Insights** — The query tool for searching and analyzing logs in CloudWatch.
- **Metric filter** — A pattern that turns matching log lines into a CloudWatch metric.
- **Subscription filter** — A rule that forwards log events to another service, such as Lambda or Kinesis.
- **Alarm** — A rule that watches a metric against a threshold and takes action when it is crossed.
- **SNS topic** — A messaging channel alarms use to send email, SMS, or other notifications.
- **Composite alarm** — An alarm that combines other alarms with AND/OR logic into one alert.

### Remember / Exam Point

- Logs are organized as log group → log stream → log event.
- Lambda sends logs to CloudWatch Logs automatically; EC2 needs the CloudWatch agent.
- Always set a retention period, otherwise logs are kept forever and storage cost keeps growing.
- Metric filters turn log patterns into metrics; subscription filters forward logs to other services.
- Alarm states are OK, ALARM, and INSUFFICIENT_DATA.
- Alarms commonly notify through SNS, and can also drive Auto Scaling or EC2 actions.
- Use several evaluation periods so one short spike does not create a false alarm.

---

## 102. AWS CloudTrail and Config
**Duration:** 00:10:41 | **Video:** https://www.youtube.com/watch?v=jj0QA7UruKc

### Definition

AWS CloudTrail and AWS Config are the record-keeping services of AWS. **CloudTrail** records who did what in your account — every API call, such as creating an EC2 instance or deleting an S3 bucket, with the user, time, and source IP address. **AWS Config** records how your resources are configured over time and checks them against rules, for example "no S3 bucket should be public". In short: CloudTrail watches actions, Config watches settings.

### In Detail

**The problem these services solve**

Imagine a security group rule is deleted and your website stops working. Who deleted it, and when? Without records you are guessing. Audits ask the same kind of question: who accessed data, and do resources follow security rules? CloudTrail and Config answer from records, not memory.

**What CloudTrail records**

Almost everything you do in AWS — in the console, CLI, or SDK — is an API call, and CloudTrail records these calls as **events**. Each event shows who made the call (IAM user, role, or root), what action was taken, which resource it touched, when it happened, and from which IP address. Even failed attempts, such as an Access Denied error, are recorded, which is very useful for spotting someone probing your account.

Events come in two main types. **Management events** are control-plane actions, like creating an instance, changing a policy, or deleting a bucket. **Data events** are actions on the data inside a resource, like reading an object from S3 or invoking a Lambda function. Data events are far more numerous, so they are not recorded by default and cost extra when you turn them on. For most student and small-company accounts, management events are the important ones.

By default, CloudTrail keeps the last **90 days** of management events in **Event history**, which you can search in the console for free. For a longer record, you create a **trail**, which delivers log files to an S3 bucket you own, where you can keep them as long as you want. A trail can cover all regions at once, which is the recommended setup, because an attacker or a mistake can happen in any region. Trails can also use **log file validation**, which lets you prove the log files were not changed after delivery.

**What AWS Config records**

AWS Config continuously records the **configuration** of your resources: for example, a security group's rules, an S3 bucket's public access setting, or whether an EBS volume is encrypted. Every change creates a configuration item, so you get a timeline — you can open a resource and see exactly how its settings looked last week and what changed since.

On top of this record, Config runs **rules** that check whether resources follow your requirements. AWS provides many **managed rules**, such as "S3 buckets must not allow public read", "EBS volumes must be encrypted", or "instances must not allow SSH from 0.0.0.0/0". You can also write custom rules with Lambda. Each resource is marked **compliant** or **noncompliant**, and you can see a dashboard of everything that breaks your rules. Groups of rules can be deployed together as a **conformance pack**, for example a pack for a security standard.

Config can also fix problems automatically through **remediation** (an SSM Automation document), for example turning bucket versioning back on. Test auto-remediation first, because a fix at the wrong moment can break a working application.

**CloudTrail vs Config, and how they work together**

The easiest way to remember the difference: CloudTrail answers "who did what, and when?" while Config answers "what does this resource look like now, how did it change, and does it follow our rules?" When something goes wrong, you often use both. Config shows that a security group became noncompliant at 2:15 pm because port 22 was opened to the world. CloudTrail then shows which IAM user made that change and from which IP address. One service finds the bad setting, the other finds the person or process behind it.

### Real-Life Example

A student shares his AWS account with a friend for a group project. One day an EC2 instance is terminated and both say they did not do it. CloudTrail Event history, filtered for `TerminateInstances`, shows the exact IAM user, time, and IP address. After that, each person gets their own IAM user — audit records only help when every person has their own identity.

### Key Terms

- **AWS CloudTrail** — The service that records API calls in your account: who did what, when, and from where.
- **Event** — One recorded API call in CloudTrail.
- **Management event** — A control-plane action, such as creating or deleting a resource.
- **Data event** — An action on data inside a resource, such as reading an S3 object; not recorded by default.
- **Event history** — The free, searchable record of the last 90 days of management events.
- **Trail** — A CloudTrail setup that delivers log files to your S3 bucket for long-term storage.
- **AWS Config** — The service that records resource configurations over time and checks them against rules.
- **Config rule** — A check that marks resources compliant or noncompliant, for example "no public S3 buckets".
- **Remediation** — Automatic fixing of a noncompliant resource, usually through SSM Automation.

### Remember / Exam Point

- CloudTrail = who did what and when (API audit). Config = resource settings over time and rule compliance.
- CloudTrail records console, CLI, and SDK actions, including failed Access Denied attempts.
- Event history keeps 90 days of management events for free; a trail stores logs in S3 for longer.
- Data events (for example S3 object reads) are off by default and cost extra.
- Make trails multi-region so activity in every region is recorded.
- Config rules mark resources compliant or noncompliant; remediation can fix them automatically.
- Audit records only help if each person uses their own IAM identity — never share one user.

---

## 103. AWS X-Ray and Application Insights
**Duration:** 00:10:24 | **Video:** https://www.youtube.com/watch?v=bCqbu63lZ5Y

### Definition

AWS X-Ray is a **tracing** service. When one user request passes through several parts of your application — for example a load balancer, an EC2 server, a Lambda function, and a database — X-Ray follows that single request from start to end and shows how much time it spent in each part. CloudWatch Application Insights watches your application resources together and automatically highlights problems, such as errors and unusual behaviour, with suggested causes. In short: X-Ray finds where a request is slow, and Application Insights points at what looks wrong.

### In Detail

**Why metrics and logs are not always enough**

CloudWatch metrics can tell you "the website is slow" and logs can tell you "there were errors", but in a modern application one request may touch five services. The page loads in 4 seconds — but is the delay in your code, in a database query, or in a call to another service? Guessing wastes hours. Tracing solves this by giving each request an ID and recording the timing of every step under that ID, so the whole journey can be viewed as one picture.

**Segments, subsegments, and the service map**

In X-Ray, the work done by one service for a request is a **segment**. Inside a segment, smaller pieces of work — a database query, an HTTP call to another service — are **subsegments**. All the segments for one request join together into a **trace**. The X-Ray console draws a **service map**: boxes for each service with lines between them, showing request counts, error rates, and average response time. A red or slow box on the map immediately shows you where to look. You can then open individual traces and see a timeline, like a waterfall, of exactly where the milliseconds went.

To use X-Ray, your application includes the X-Ray SDK (or uses services that support tracing directly, like Lambda and API Gateway), and a small **X-Ray daemon** or agent collects the segment data and sends it to the X-Ray service. You also control **sampling rules**, which decide what percentage of requests are traced. Tracing every single request in a busy application costs money and adds overhead, so teams often trace a sample — for example, the first request each second plus 5% of the rest — while still catching problems.

**Annotations and metadata**

You can attach extra information to segments. **Annotations** are key-value pairs that are indexed, so you can search and filter traces by them — for example, `userType = premium` or `orderId = 12345`. **Metadata** is extra information stored with the trace but not indexed, useful for debugging details you only read after opening the trace. A common exam point is exactly this difference: annotations are searchable, metadata is not.

**CloudWatch Application Insights**

Application Insights is aimed at applications running on AWS resources such as EC2, RDS, and load balancers, especially common stacks like .NET with SQL Server. You select the resources that belong to one application, and it sets up monitoring automatically: it watches metrics and logs, detects anomalies, and creates **problems** — grouped findings with related metrics, logs, and suggested next steps. Instead of you building every dashboard and alarm by hand, it gives you a starting point and tells you "this database is showing unusual CPU and these errors started at the same time".

So X-Ray is deep and request-level, while Application Insights is broad and application-level. Together with CloudWatch, this week covers the three classic monitoring signals: **metrics** (numbers over time), **logs** (text records of events), and **traces** (one request's journey). A real investigation moves through all three: an alarm says something is wrong, logs say what error occurred, and a trace shows which service caused the delay.

### Real-Life Example

An online admission portal becomes slow during result week. CloudWatch shows high response time, but EC2 CPU is normal, so the servers are not the problem. The team opens X-Ray's service map and sees that most of the time is spent in one database call inside the results service. Opening a trace shows a single query taking 3 of the 4 seconds. They fix that query with an index, and the page becomes fast again — without buying bigger servers they did not need.

### Key Terms

- **AWS X-Ray** — The AWS tracing service that follows one request through all the services it touches.
- **Trace** — The complete record of one request's journey across services.
- **Segment** — The work one service does for a request, with its timing.
- **Subsegment** — A smaller piece of work inside a segment, such as a database query.
- **Service map** — A diagram of your services and the connections between them, with health and timing.
- **Sampling rule** — A rule deciding what percentage of requests X-Ray traces.
- **Annotation** — Indexed key-value data on a segment, used to search and filter traces.
- **Metadata** — Extra data stored with a trace for debugging, not indexed for search.
- **Application Insights** — A CloudWatch feature that monitors an application's resources together and automatically highlights problems.

### Remember / Exam Point

- X-Ray traces a single request across services; it answers "where did the time go?"
- A trace is made of segments, and segments contain subsegments.
- The service map shows each service's request count, errors, and latency at a glance.
- Sampling rules control how many requests are traced, to manage cost and overhead.
- Annotations are indexed and searchable; metadata is stored but not searchable.
- Application Insights automatically detects problems across an application's resources.
- Metrics, logs, and traces are the three monitoring signals: numbers, text events, and request journeys.

---

## 104. Cost Management and Budgets
**Duration:** 00:11:23 | **Video:** https://www.youtube.com/watch?v=ecOEvxCl-58

### Definition

Cost management on AWS means knowing where your money is going and putting guardrails on it before the bill surprises you. The main tools are **AWS Cost Explorer**, which shows and analyzes your past and forecasted spending, and **AWS Budgets**, which alerts you when your actual or forecasted cost crosses a limit you set. In simple words: Cost Explorer is the report, Budgets is the alarm bell for money.

### In Detail

**Why cloud bills surprise people**

In the cloud you pay for what you use — but a forgotten EC2 instance, unattached EBS volume, or NAT Gateway left running after a lab keeps charging every hour. This is how students get their first surprise bill: the practice is finished, but the resources are still running. Cost management means checking spending regularly and setting alerts early, while the amount is still small.

**AWS Cost Explorer**

Cost Explorer shows your costs in graphs and tables, grouped by service, region, account, or tag, over daily or monthly periods. You can see, for example, that EC2 cost $40 this month, data transfer cost $12, and CloudWatch logs cost $3. It also gives a **forecast** of what the rest of the month may cost if usage continues the same way. When a bill looks wrong, Cost Explorer is the first place to look: group by service, find the biggest bar, then group by usage type to see exactly what is being charged.

**Tags and cost allocation**

To answer "how much does each project cost?", you label resources with **tags**, such as `Project = shop-website` or `Environment = dev`. After you activate those tags as **cost allocation tags** in the Billing console, Cost Explorer and Budgets can group and filter costs by them. Tags only work if everyone applies them consistently, so decide your tagging rules early — for example, every resource must have a Project tag.

**AWS Budgets**

A budget sets a limit and tells you when you are approaching it. Budgets can be based on **cost** (for example, $50 per month), **usage** (for example, 100 GB of data transfer), or coverage of Reserved Instances and Savings Plans. For each budget you add alert thresholds based on **actual** cost ("email me at 80% of $50 spent") or **forecasted** cost ("email me if the month is predicted to go over $50"). Forecast alerts are especially valuable because they warn you before the money is spent, not after.

Alerts are sent by email or through SNS. Budgets can also take **actions** when a threshold is crossed — for example, applying an IAM policy that blocks creating new expensive resources, or stopping specific EC2 instances. One important point for exams and real life: a budget by itself does **not** stop your spending or shut down your account. It is an alert and control tool, not a hard spending cap. If you ignore the emails, the bill keeps growing.

The first two budgets in an account are free, which is enough for a student to set a monthly cost budget and a zero-spend style alert. A common beginner setup is a small monthly budget, for example $10, with alerts at 50%, 80%, and 100% of actual cost, plus one forecasted alert at 100%.

**Other cost tools worth knowing**

Other tools: the **Cost and Usage Report (CUR)** delivers detailed billing data to S3 for deep analysis; **Trusted Advisor** suggests savings such as idle instances; **Compute Optimizer** recommends right-sized instances; and **Savings Plans / Reserved Instances** discount steady workloads in exchange for a one- or three-year commitment. Simple habits also matter: stop unused instances, delete unattached volumes and old snapshots, and set log retention. You can also alarm on estimated charges in CloudWatch, but billing data lives in **us-east-1**, so that alarm must be created there — a classic exam point.

### Real-Life Example

A BSCS student forgets to delete a NAT Gateway and two instances after a lab, and the bill reaches $38. He then creates a $10 monthly budget with alerts at 50%, 80%, and 100%, plus a forecasted alert. Next month an email warns him on the 10th; Cost Explorer shows the NAT Gateway is the biggest cost, he deletes it, and finishes under $6. The budget did not save money by itself — it warned him early enough to act.

### Key Terms

- **AWS Cost Explorer** — The tool for viewing, grouping, and forecasting your AWS costs.
- **Forecast** — A prediction of future cost based on current usage.
- **AWS Budgets** — The service that alerts you when actual or forecasted cost or usage crosses your limit.
- **Actual cost alert** — An alert based on money already spent.
- **Forecasted cost alert** — An alert based on predicted spending for the period.
- **Cost allocation tag** — A resource tag activated for billing so costs can be grouped by project or team.
- **Cost and Usage Report (CUR)** — Detailed billing data delivered to S3 for deep analysis.
- **Trusted Advisor** — A service that checks your account and recommends cost savings and best practices.
- **Compute Optimizer** — A service that recommends right-sized resources based on usage.
- **Savings Plans / Reserved Instances** — Discounts in exchange for committing to usage for one or three years.

### Remember / Exam Point

- Cost Explorer shows and forecasts spending; AWS Budgets alerts you at thresholds you set.
- A budget does NOT stop spending automatically — it alerts, and can optionally take actions.
- Forecasted alerts warn you before the money is spent; actual alerts warn after.
- The first two budgets are free — every student account should have at least one.
- Cost allocation tags let you split the bill by project, team, or environment.
- CloudWatch billing alarms must be created in us-east-1.
- Forgotten resources (instances, NAT Gateways, volumes) are the most common cause of surprise bills.

---

## Comparison Tables

### CloudWatch vs CloudTrail vs Config

| Point | CloudWatch | CloudTrail | AWS Config |
| --- | --- | --- | --- |
| Main question | How is it performing? | Who did what, and when? | How is it configured, and does it follow rules? |
| Data collected | Metrics and logs | API call events | Resource configuration snapshots |
| Example | EC2 CPU at 90% | IAM user deleted a bucket at 2:15 pm from a given IP | S3 bucket became public, marked noncompliant |
| Typical action | Alarm, dashboard, Auto Scaling | Audit, security investigation | Compliance report, automatic remediation |
| Retention note | Metrics 15 months; logs by retention setting | Event history 90 days; trails store in S3 | Configuration history kept while recording |

### Metrics vs Logs vs Traces

| Point | Metrics | Logs | Traces |
| --- | --- | --- | --- |
| What it is | Numbers over time | Text lines recording events | Journey of one request across services |
| AWS service | CloudWatch | CloudWatch Logs | AWS X-Ray |
| Example | CPU 80%, 500 requests/minute | `ERROR: database connection failed` | Request spent 3s in one database query |
| Best for | Graphs, alarms, trends | Finding exact error messages | Finding the slow step in a request |
| Question answered | Is something wrong? | What error happened? | Where did the time go? |

## Week 8 at a Glance

| Video | Topic | One line to remember |
| --- | --- | --- |
| 100. Amazon CloudWatch Monitoring | Metrics, namespaces, dimensions, dashboards | Memory/disk need the CloudWatch agent; basic EC2 monitoring is 5-minute and free. |
| 101. CloudWatch Logs and Alarms | Log groups/streams, Logs Insights, alarms | Set log retention; alarms have OK, ALARM, and INSUFFICIENT_DATA states. |
| 102. AWS CloudTrail and Config | API audit and configuration compliance | CloudTrail = who did what; Config = settings and rules over time. |
| 103. AWS X-Ray and Application Insights | Tracing requests, automatic problem detection | Annotations are searchable, metadata is not; sampling controls trace cost. |
| 104. Cost Management and Budgets | Cost Explorer, Budgets, tags, savings | Budgets alert but do not stop spending; use actual and forecasted alerts. |

## Glossary

- **Alarm (CloudWatch)** — A rule that watches a metric against a threshold and takes action when it is crossed.
- **Annotation (X-Ray)** — Indexed key-value data on a trace segment, used for searching and filtering traces.
- **Application Insights** — A CloudWatch feature that monitors an application's resources together and automatically highlights problems.
- **AWS Budgets** — The service that alerts you when actual or forecasted cost or usage crosses a limit you set.
- **AWS Config** — The service that records resource configurations over time and checks them against compliance rules.
- **AWS X-Ray** — The tracing service that follows one request through all the services it touches.
- **CloudTrail** — The service that records API calls in your account: who did what, when, and from where.
- **CloudWatch** — The AWS monitoring service for metrics, logs, dashboards, and alarms.
- **CloudWatch agent** — Software installed inside an instance to send memory, disk, and log data to CloudWatch.
- **Composite alarm** — An alarm combining other alarms with AND/OR logic into a single alert.
- **Config rule** — A check marking resources compliant or noncompliant against a requirement.
- **Cost allocation tag** — A tag activated for billing so costs can be grouped by project or team.
- **Cost Explorer** — The tool for viewing, grouping, and forecasting AWS spending.
- **Custom metric** — A metric your own application publishes to CloudWatch.
- **Dashboard** — A page of graphs arranged to watch important metrics together.
- **Data event** — A CloudTrail event for actions on data inside a resource, such as reading an S3 object; off by default.
- **Dimension** — A label identifying which resource a metric belongs to, such as an instance ID.
- **Event history** — CloudTrail's free searchable record of the last 90 days of management events.
- **Forecast** — A prediction of future cost based on current usage.
- **Log group / stream / event** — The three levels of CloudWatch Logs: collection, source sequence, and single log line.
- **Logs Insights** — The query tool for searching and analyzing logs in CloudWatch.
- **Management event** — A CloudTrail event for a control-plane action, such as creating or deleting a resource.
- **Metadata (X-Ray)** — Extra debugging data stored with a trace, not indexed for search.
- **Metric** — A measured value over time, such as CPU utilization.
- **Metric filter** — A pattern that turns matching log lines into a CloudWatch metric.
- **Namespace** — A folder-like group for metrics, such as `AWS/EC2`.
- **Remediation** — Automatic fixing of a noncompliant resource found by AWS Config.
- **Retention period** — How long CloudWatch keeps logs before deleting them automatically.
- **Right-sizing** — Matching resource size to real usage to avoid paying for unused capacity.
- **Sampling rule** — A rule deciding what percentage of requests X-Ray traces.
- **Segment / subsegment** — The work one service does for a request, and smaller pieces of work inside it.
- **Service map** — X-Ray's diagram of services and connections with health and timing.
- **SNS topic** — A messaging channel used by alarms and budgets to send notifications.
- **Subscription filter** — A rule forwarding log events to another service such as Lambda or Kinesis.
- **Trace** — The complete record of one request's journey across services.
- **Trail** — A CloudTrail setup delivering log files to an S3 bucket for long-term storage.
- **Trusted Advisor** — A service that checks your account and recommends savings and best practices.
