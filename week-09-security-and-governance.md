# Week 9 — Security and Governance

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 00:55:47 | **Videos:** 5

This week is about keeping your AWS account and your applications safe, and proving that they are safe. It starts with general security best practices, then goes deeper into IAM policies, then covers encryption keys and secrets with KMS and Secrets Manager, then web protection with WAF and Shield, and ends with compliance and governance — the rules, audits and controls that companies need. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. Comparison tables are included where they help, and the file ends with a Week 9 at a Glance table and a glossary of the week's terms.

## Table of Contents

105. [AWS Security Best Practices](https://www.youtube.com/watch?v=rkK9DjIppjM) — 00:10:42
106. [IAM Advanced Policies](https://www.youtube.com/watch?v=vp9NbtbLgw4) — 00:11:15
107. [AWS KMS and Secrets Manager](https://www.youtube.com/watch?v=3rRslfJjero) — 00:10:46
108. [AWS WAF and Shield](https://www.youtube.com/watch?v=aTkcc29_yKI) — 00:12:08
109. [Compliance and Governance on AWS](https://www.youtube.com/watch?v=9Yk8MP9hNNo) — 00:10:56

---

## 105. AWS Security Best Practices
**Duration:** 00:10:42 | **Video:** https://www.youtube.com/watch?v=rkK9DjIppjM

### Definition

AWS security best practices are the habits that keep an account safe: protect root, use MFA, give least-privilege permissions, encrypt data, log everything, and never open doors to the whole internet. Most incidents happen not because AWS was hacked, but because a password leaked or a bucket was made public.

### In Detail

**Shared responsibility — your part of security**

From Week 1, remember the shared responsibility model. AWS secures the cloud itself: data centres, hardware and services. You secure what you put in the cloud: users, passwords, data, network settings and your application. If you make an S3 bucket public, AWS will not stop you — that is your side of the line.

**Protect the root user**

The root user can do everything, including closing the account. So: use a strong, unique password for it, turn on MFA for it, delete any root access keys if they exist, and do not use root for daily work. Create an IAM admin user or use IAM Identity Center for your normal work, and keep root only for the few account-level tasks that need it, like changing the account email or closing the account.

**MFA and strong sign-in**

MFA (multi-factor authentication) means a second proof besides the password, usually a code from an authenticator app on your phone. Turn it on for root and for every human IAM user. A leaked password alone should never be enough to enter your account. Also set a strong password policy for IAM users: minimum length, numbers, symbols, and expiry.

**Least privilege**

Give each user, group and role only the permissions needed for the job, and nothing more. A developer who only works with EC2 and S3 does not need billing or IAM permissions. Start small and add permissions when a real need appears. It is easy to add a permission later; it is hard to notice an extra permission that an attacker used. Use groups to give permissions to a team once, and roles for services instead of long-lived access keys.

**Access keys — handle with care**

Access keys are for programmatic access (CLI, SDKs). Never put them in code, never push them to GitHub, and never share them in chat or screenshots. If a key leaks, deactivate it immediately and create a new one. Rotate keys regularly, and prefer temporary credentials from roles wherever possible, because they expire on their own.

**Encrypt your data**

Encryption means scrambling data so only someone with the key can read it. Encrypt data at rest — stored data in S3, EBS volumes, RDS databases — using AWS KMS keys. Encrypt data in transit — data moving over the network — using HTTPS/TLS. Many services encrypt by default now, but you should still check the setting instead of assuming.

**Network safety**

Security groups are the firewall for your instances. Open only the ports you need, and only to the people who need them. The classic mistake is opening SSH (port 22) to 0.0.0.0/0 — the whole internet. Keep databases in private subnets, and use Session Manager for admin access instead of opening ports to everyone.

**Logging and monitoring**

You cannot protect what you cannot see. Turn on CloudTrail so every API call is recorded — who did what, and when. Use CloudWatch alarms for strange activity, like root sign-ins. Turn on GuardDuty for threat detection, Security Hub for one view of findings, and Access Analyzer to find resources shared outside your account. Review findings regularly; turning a service on and never looking at it does not help.

**Keep everything updated**

Patch your instances and applications, remove unused users and keys, and take regular backups. Security is a routine you repeat, not one setting you do once.

### Real-Life Example

A startup in Lahore launches its app on AWS. A developer pushes code to a public GitHub repo with an access key inside it. Bots find the key within hours and launch expensive EC2 instances for crypto mining; the bill jumps to thousands of dollars. With best practices — a role instead of a permanent key, no keys in code, a billing alarm, CloudTrail logs — the same leak would have been caught on day one.

### Key Terms

- **Root user** — The account owner identity with full power. Protect it with MFA and do not use it daily.
- **MFA (Multi-Factor Authentication)** — A second sign-in proof, usually a phone code, on top of the password.
- **Least privilege** — Giving only the permissions a job needs, and nothing extra.
- **Access key** — Credentials for CLI/SDK access. Treat them like passwords; never put them in code.
- **Encryption at rest** — Scrambling stored data so it cannot be read without the key.
- **Encryption in transit** — Protecting data while it moves over the network, using HTTPS/TLS.
- **CloudTrail** — The AWS service that records API activity in your account: who did what, and when.

### Remember / Exam Point

- AWS secures the cloud; you secure what you put in the cloud — users, data, network, application.
- Root user: strong password, MFA on, no access keys, no daily use.
- MFA for every human user; strong password policy for IAM users.
- Least privilege always: start small, add only when needed.
- Never put access keys in code or GitHub; rotate them; prefer roles and temporary credentials.
- Encrypt at rest with KMS and in transit with HTTPS.
- Never open SSH/RDP to 0.0.0.0/0; keep databases in private subnets.
- CloudTrail on, GuardDuty and Security Hub watched, billing alarms set.
- Most incidents come from leaked keys and public resources, not from AWS being hacked.

---

## 106. IAM Advanced Policies
**Duration:** 00:11:15 | **Video:** https://www.youtube.com/watch?v=vp9NbtbLgw4

### Definition

An IAM policy is a JSON document that says what is allowed and what is denied. In Week 2 you learned the basic structure — Effect, Action, Resource. This video goes further: conditions that limit when a permission works, the difference between identity-based and resource-based policies, permission boundaries, and how AWS decides the final answer when several policies apply at the same time. This decision logic is a favourite exam topic.

### In Detail

**Policy structure, one step deeper**

Every policy statement has an Effect (Allow or Deny), an Action (like `s3:GetObject`), and a Resource (the ARN of the bucket, instance, or other resource). Advanced policies add two more useful parts: Condition, which adds rules like "only from this IP address" or "only if MFA was used", and Principal, which appears in resource-based policies and says who the statement applies to.

**Identity-based vs resource-based policies**

An identity-based policy is attached to a user, group or role and says what that identity can do. A resource-based policy is attached to the resource itself — an S3 bucket policy is the common example — and says who can access that resource. Resource-based policies can even allow access from another AWS account. For access inside your own account, an Allow in either type can be enough. For cross-account access, both sides must allow: the identity policy in the caller's account and the resource policy in the owner's account.

**Conditions — permissions with rules**

Conditions make a permission smarter. Common examples:

- `aws:SourceIp` — allow only from your office IP address.
- `aws:MultiFactorAuthPresent` — allow sensitive actions only when the user signed in with MFA.
- `aws:RequestedRegion` — allow work only in approved regions, for example only `ap-south-1` or `us-east-1`.
- `s3:prefix` — allow a user to see only their own folder inside a bucket.

Here is a small example. This policy allows reading objects from one bucket, but only when MFA is present:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-reports/*",
      "Condition": {
        "Bool": { "aws:MultiFactorAuthPresent": "true" }
      }
    }
  ]
}
```

Read it line by line: Effect Allow, Action is getting objects, Resource is everything inside the `company-reports` bucket, and the Condition says MFA must be present. Without MFA, this statement simply does not apply.

**Explicit deny always wins**

The most important rule in IAM: an explicit Deny in any applicable policy beats every Allow. If one policy allows `s3:DeleteObject` and another policy denies it, the answer is deny. If there is no Allow at all, the answer is also deny — this is called implicit deny, the default. So access is granted only when there is an Allow and no explicit Deny anywhere.

**Permission boundaries**

A permission boundary is a managed policy attached to a user or role that sets the maximum permissions that identity can ever have. Even if someone attaches AdministratorAccess, the boundary still limits them — useful when team leads create roles for their projects.

**SCPs — guardrails for a whole organization**

In AWS Organizations, a Service Control Policy (SCP) sets the maximum permissions for every account in the organization. An SCP does not give permissions; it only limits them. For example, an SCP can deny leaving the organization, or deny using regions the company has not approved. Even the root user of a member account is limited by SCPs. Think of it this way: identity policies say what you can do, boundaries and SCPs say what you can never go beyond.

**How AWS evaluates a request**

AWS checks all applicable policies: SCPs, boundaries, identity-based and resource-based policies. The logic is simple: any explicit Deny means denied. Otherwise, an Allow (on both sides for cross-account) with nothing blocking it means allowed. Otherwise, denied by default.

**Testing policies safely**

Use the IAM Policy Simulator to test a policy before attaching it to real users, and Access Analyzer to check for public or cross-account access.

### Real-Life Example

A finance company keeps salary reports in a bucket. The policy allows the finance group to read it only from the office IP range and only with MFA. Working from home without VPN: denied. A developer with no Allow: denied by default. An SCP denies making any bucket public, so even an admin cannot expose the data by accident.

### Key Terms

- **Identity-based policy** — A policy attached to a user, group or role, saying what that identity can do.
- **Resource-based policy** — A policy attached to a resource, like a bucket policy, saying who can access it.
- **Principal** — The who in a resource-based policy: the user, role or account the statement applies to.
- **Condition** — Extra rules in a policy, such as source IP, MFA present, or allowed region.
- **Explicit deny** — A Deny statement that matches the request. It always wins over Allow.
- **Implicit deny** — The default: no Allow means no access.
- **Permission boundary** — A policy that sets the maximum permissions a user or role can ever have.
- **SCP (Service Control Policy)** — An Organizations policy that limits maximum permissions for whole accounts.

### Remember / Exam Point

- Policy = JSON with Effect, Action, Resource, and optionally Condition and Principal.
- Identity-based policies attach to users/groups/roles; resource-based attach to resources like S3 buckets.
- Cross-account access needs Allow on both sides.
- Explicit Deny always wins; no Allow means implicit deny.
- Conditions can check IP, MFA, region, tags and more.
- Permission boundaries cap one identity's maximum permissions; SCPs cap whole accounts.
- SCPs and boundaries never grant permissions — they only limit.
- Test with Policy Simulator; find public access with Access Analyzer.

---

## 107. AWS KMS and Secrets Manager
**Duration:** 00:10:46 | **Video:** https://www.youtube.com/watch?v=3rRslfJjero

### Definition

AWS KMS (Key Management Service) creates and controls the encryption keys that protect your data. AWS Secrets Manager stores sensitive values — database passwords, API keys, tokens — and can rotate them automatically. Together they answer two questions every application has: how do I encrypt my data, and where do I keep my passwords so they are not sitting in my code?

### In Detail

**The problem: secrets in code**

Applications need passwords: for databases, payment APIs, email. The lazy way is writing the password in code. Then the code goes to GitHub and anyone who sees the repo owns your database. Changing the password means changing code and redeploying. KMS and Secrets Manager fix exactly this.

**What KMS does**

KMS manages encryption keys. When you encrypt an EBS volume, S3 object or RDS database, the service uses a KMS key. You control who can use each key through key and IAM policies, and every use is logged in CloudTrail. The key material never leaves KMS.

**Types of KMS keys**

- **AWS owned keys** — Created and managed by AWS, used by some services automatically. You do not see or control them.
- **AWS managed keys** — Created in your account for a service, like `aws/s3` or `aws/ebs`. You can see them and view their use, but AWS manages rotation.
- **Customer managed keys** — Keys you create yourself. You control the policy, rotation, and deletion. Use these when you need control, for example to share encrypted data with another account or to prove to an auditor exactly who can decrypt.

**Envelope encryption**

KMS keys encrypt only small amounts of data directly (up to 4 KB). For big data, AWS uses envelope encryption: KMS generates a data key, the service encrypts your actual data with that data key, and then the data key itself is encrypted with the KMS key and stored next to the data. To decrypt, the service asks KMS to decrypt the data key, then uses it to decrypt the data. This is fast and still keeps the master key safe inside KMS.

**Key rotation and deletion**

Customer managed keys can rotate automatically once a year; old material is kept so old data still decrypts. Deleting a key has a 7–30 day waiting period, because everything encrypted with it would become unreadable forever.

**What Secrets Manager does**

Secrets Manager stores secrets as encrypted values. Your application asks Secrets Manager for the secret at runtime, using its IAM role, instead of reading a password from code. Access is controlled by IAM policies, every access is logged, and the secret itself is encrypted with a KMS key. Secrets can be a single password or a JSON object with username, password, host and port together.

**Automatic rotation**

The strongest feature of Secrets Manager is automatic rotation. For supported databases like RDS, Secrets Manager can change the database password on a schedule — for example every 30 days — using a Lambda function, and update the stored secret at the same time. Your application always fetches the current password, so rotation happens without downtime and without developers touching anything. If a password ever leaks, it is only valid until the next rotation.

**Secrets Manager vs Parameter Store**

Systems Manager Parameter Store also stores configuration values, and SecureString parameters are encrypted with KMS. Parameter Store standard tier is free and good for normal config like feature flags, URLs and non-critical settings. Secrets Manager costs per secret per month, but adds automatic rotation and is built for true secrets. A simple rule: config values go in Parameter Store, passwords and API keys that need rotation go in Secrets Manager.

**How an application uses them**

The EC2 instance or Lambda function has an IAM role allowed to read one specific secret (`secretsmanager:GetSecretValue`) and decrypt with its key (`kms:Decrypt`). At startup the application fetches the password and connects. No password exists in code, in Git, or on disk.

### Real-Life Example

An online store in Faisalabad keeps its RDS password in Secrets Manager with 30-day rotation; the EC2 role can read only that one secret. When a laptop is stolen, the team does not panic — the password was never on it, it rotates automatically, and CloudTrail shows every read. A password in a `config.php` shared on WhatsApp would have left the database open.

### Key Terms

- **KMS (Key Management Service)** — The AWS service that creates and controls encryption keys.
- **Customer managed key** — A KMS key you create and control: policy, rotation and deletion are yours.
- **AWS managed key** — A key AWS creates in your account for a service, like `aws/s3`.
- **Envelope encryption** — Encrypting data with a data key, then encrypting that data key with a KMS key.
- **Key policy** — The policy on a KMS key that says who can use and manage the key.
- **Secrets Manager** — A service that stores passwords and API keys encrypted, with automatic rotation.
- **Rotation** — Automatically changing a password or key on a schedule.
- **Parameter Store** — Systems Manager storage for config values; SecureString values are KMS-encrypted.

### Remember / Exam Point

- KMS manages encryption keys; key material never leaves KMS, and key use is logged in CloudTrail.
- Three key types: AWS owned, AWS managed (`aws/s3`), customer managed (full control).
- Envelope encryption: data key encrypts data, KMS key encrypts the data key.
- Customer managed keys can auto-rotate yearly; deletion has a 7–30 day waiting period.
- Secrets Manager stores passwords/API keys encrypted and rotates them automatically, e.g. RDS passwords.
- Applications fetch secrets at runtime with an IAM role — never hard-code secrets.
- Parameter Store is free config storage; Secrets Manager is for secrets that need rotation.

---

## 108. AWS WAF and Shield
**Duration:** 00:12:08 | **Video:** https://www.youtube.com/watch?v=aTkcc29_yKI

### Definition

AWS WAF (Web Application Firewall) protects web applications from common web attacks by inspecting HTTP requests and blocking the bad ones. AWS Shield protects against DDoS attacks — floods of traffic meant to knock your application offline. WAF works at the application layer, reading what is inside requests; Shield works at the network level, absorbing huge volumes of traffic. Together they guard the front door of your application.

### In Detail

**Two different kinds of attack**

A web attack tries to break into your application through its inputs: SQL injection (putting database commands into a form field), cross-site scripting or XSS (injecting malicious scripts into pages), or bots scraping your site and trying stolen passwords. A DDoS attack does not try to break in — it tries to drown you. Thousands of machines send traffic at once so real users cannot get through. WAF is built for the first kind, Shield for the second.

**How WAF works**

You create a Web ACL (access control list) and add rules to it. Each rule inspects incoming requests — the URL, headers, query string, body, source IP — and decides: allow, block, or count (only log, for testing). You attach the Web ACL to a CloudFront distribution, an Application Load Balancer, or an API Gateway. Requests that match a block rule get a 403 response and never reach your servers.

**Managed rules and custom rules**

AWS and its partners provide managed rule groups: ready-made protections against SQL injection, XSS, known bad bots, and common vulnerabilities like those in the OWASP Top 10. You can also write your own rules: block requests from a country you do not serve, block an IP address that is attacking you, or rate-based rules that block an IP sending too many requests in five minutes — useful against brute-force login attempts. A good habit is to start new rules in count mode, watch the logs, and switch to block when you are sure real users are not affected.

**WAF vs security groups**

A security group is a simple firewall: it checks ports and IP addresses, nothing more. It cannot see inside an HTTP request. WAF reads the request itself, so it can block a SQL injection coming through port 443, which the security group must leave open for normal users. They work at different layers and you need both: security groups control who can connect, WAF controls what connected users may send.

**AWS Shield Standard and Advanced**

Shield Standard is automatic and free for all AWS customers. It protects against common network and transport layer DDoS attacks (layers 3 and 4), like SYN floods and UDP reflection attacks, for services like CloudFront, Route 53 and load balancers. Shield Advanced is a paid service for applications that need stronger protection: it adds detection and mitigation for larger attacks, protection against application-layer (layer 7) attacks when combined with WAF, 24/7 access to the AWS DDoS Response Team, and cost protection — if a DDoS attack scales your resources and inflates your bill, AWS credits those charges back.

**Where protection sits**

The usual design puts CloudFront in front of the application, with WAF attached to CloudFront and Shield protecting the edge. Attack traffic is blocked or absorbed at AWS edge locations around the world, close to the attacker and far from your servers in one region. Your origin — the load balancer or EC2 instances — should accept traffic only from CloudFront, so attackers cannot bypass the protection by calling the origin directly.

**Logging and tuning**

WAF can log every request decision to S3 or CloudWatch Logs. Reviewing blocked requests shows what attackers are trying and whether rules are too strict — a rule that blocks real customers during a sale is its own kind of outage.

### Real-Life Example

An e-commerce site in Pakistan runs a big sale. Bots try thousands of stolen passwords on the login page while a DDoS flood tries to knock the site offline. WAF rate-based and bot rules block the login attacks; Shield absorbs the flood at the edge. Real customers keep shopping — without these layers, the site would go down on its biggest day.

### Key Terms

- **WAF (Web Application Firewall)** — Inspects HTTP requests and blocks web attacks like SQL injection and XSS.
- **Web ACL** — The set of WAF rules attached to CloudFront, an ALB or API Gateway.
- **Managed rule group** — Ready-made WAF rules from AWS or partners for common attacks.
- **Rate-based rule** — A WAF rule that blocks an IP sending too many requests in a time window.
- **DDoS attack** — A flood of traffic from many machines meant to make a service unavailable.
- **Shield Standard** — Free, automatic DDoS protection at layers 3 and 4 for all customers.
- **Shield Advanced** — Paid, stronger DDoS protection with response team and cost protection.
- **SQL injection** — Attacking a database through malicious input in a form or URL.
- **XSS (Cross-Site Scripting)** — Injecting malicious scripts into web pages viewed by other users.

### Remember / Exam Point

- WAF = application layer (layer 7), inspects HTTP requests, blocks SQL injection, XSS, bad bots.
- Shield = DDoS protection; Standard is free and automatic, Advanced is paid with extra support.
- Attach WAF to CloudFront, Application Load Balancer or API Gateway.
- Rate-based rules stop brute-force and flooding from single IPs.
- Security groups check ports/IPs only; WAF reads inside the request — you need both.
- Start WAF rules in count mode, check logs, then switch to block.
- Protect the origin so traffic cannot bypass CloudFront and WAF.

---

## 109. Compliance and Governance on AWS
**Duration:** 00:10:56 | **Video:** https://www.youtube.com/watch?v=9Yk8MP9hNNo

### Definition

Compliance means following the rules that apply to your data and your industry — laws about personal data, payment card rules, health record rules. Governance means how a company controls its cloud accounts: who can do what, in which regions, with what guardrails, and how all of it is checked. On AWS, compliance is shared: AWS proves its data centres and services meet standards, and you must configure and use them in a compliant way.

### In Detail

**Why compliance matters**

A bank or hospital cannot just say "trust us, our cloud is secure" — regulators ask for proof. Card payments bring PCI DSS rules, US health data brings HIPAA, European personal data brings GDPR. Failing an audit can mean fines or losing customers.

**Shared responsibility for compliance**

AWS is responsible for the compliance of the cloud: physical security, hardware, and the services themselves. AWS publishes audit reports for standards like ISO 27001, SOC 1/2/3, PCI DSS and HIPAA-eligible services. You are responsible for compliance in the cloud: how you configure services, who has access, whether data is encrypted, and whether you keep the logs an auditor asks for. Using a HIPAA-eligible service does not make your application HIPAA-compliant by itself — your configuration and processes complete the picture.

**AWS Artifact — the evidence library**

AWS Artifact is where you download AWS compliance reports and agreements, like SOC reports and PCI attestations, to show your auditors. It also holds agreements such as the HIPAA Business Associate Addendum (BAA) that a healthcare company must sign with AWS. When an auditor asks "prove your cloud provider is certified", Artifact is where the proof lives.

**Governance with AWS Organizations**

AWS Organizations lets you manage many accounts together: separate accounts for production, development and security logging. Separate accounts are a strong boundary — a dev mistake cannot touch production. SCPs (video 106) act as guardrails: deny unapproved regions, deny disabling CloudTrail. Control Tower sets up this structure with ready-made controls.

**Checking rules automatically: AWS Config**

AWS Config records the configuration of your resources and checks them against rules. For example: "S3 buckets must not be public", "EBS volumes must be encrypted", "MFA must be enabled for the root user". When a resource breaks a rule, Config marks it non-compliant and can notify you or even trigger automatic fixing through Systems Manager. Config also keeps history, so an auditor can see what a resource looked like last month, not only today.

**Audit trail: CloudTrail and Security Hub**

CloudTrail records API activity across accounts — the audit log of who did what. For governance, CloudTrail should be on in every account and every region, with logs sent to a separate security account that normal admins cannot change. Security Hub collects findings from GuardDuty, Inspector, Macie and Config, and checks them against standards like CIS AWS Foundations Benchmark and PCI DSS, giving one compliance score and list of failed checks. AWS Audit Manager can then collect this evidence automatically for an audit instead of people taking screenshots for weeks.

**Tagging and cost governance**

Tags label resources with owner, project and environment. Policies can require tags, budgets alert on spending, and SCPs can restrict expensive instance types in dev accounts. Good tags answer: whose resource is this, and why does it exist?

**Data residency and region choice**

Some rules say data must stay inside a country or region. Governance policies enforce this by allowing only approved regions through SCPs and IAM conditions, and by choosing services that keep data where you put it. This is why region choice is a compliance decision, not only a speed decision.

### Real-Life Example

A fintech startup in Karachi wants to work with a bank, whose security team asks: Is data encrypted? Who can access production? Are logs kept? The startup answers with its setup — production in its own account, SCPs blocking unapproved regions, CloudTrail logs in a separate security account, Config rules, Security Hub CIS results, Artifact PCI reports. The bank approves. Without that proof, the same app would have been rejected.

### Key Terms

- **Compliance** — Following the laws and standards that apply to your data and industry.
- **Governance** — How a company controls cloud accounts: guardrails, policies, checks and ownership.
- **PCI DSS** — Security standard for companies that handle payment card data.
- **HIPAA** — US rules for protecting health information.
- **GDPR** — European rules for protecting personal data.
- **AWS Artifact** — The library of AWS compliance reports and agreements for auditors.
- **AWS Organizations** — A service to manage many AWS accounts together with SCP guardrails.
- **Control Tower** — A service that sets up a governed multi-account AWS environment with ready-made controls.
- **AWS Config** — Records resource configuration and checks it against compliance rules.
- **CIS Benchmark** — A well-known set of security configuration best practices checked by Security Hub.
- **Audit Manager** — A service that collects compliance evidence automatically for audits.

### Remember / Exam Point

- Compliance is shared: AWS certifies the cloud, you configure and use it compliantly.
- AWS Artifact gives audit reports (SOC, PCI) and agreements like the HIPAA BAA.
- AWS Organizations + SCPs = guardrails across many accounts; separate accounts isolate production.
- Control Tower sets up a governed multi-account landing zone with controls.
- AWS Config checks resource rules continuously and keeps configuration history.
- CloudTrail everywhere, logs protected in a separate security account.
- Security Hub scores you against CIS and PCI checks; Audit Manager collects evidence.
- Tags, budgets and region restrictions are governance too, not only security.

---

## Comparison Tables

### KMS vs Secrets Manager vs Parameter Store

| Point | AWS KMS | Secrets Manager | Parameter Store |
| --- | --- | --- | --- |
| Main job | Create and control encryption keys | Store passwords and API keys | Store configuration values |
| What it holds | Keys (key material never leaves KMS) | Secrets, encrypted with a KMS key | Config values; SecureString encrypted with KMS |
| Automatic rotation | Key material can rotate yearly | Yes — e.g. RDS passwords on a schedule | No built-in rotation for values |
| Typical use | Encrypt S3, EBS, RDS data | Database passwords, API tokens | URLs, feature flags, settings |
| Cost idea | Per key and per request | Per secret per month plus requests | Standard tier free |

### WAF vs Shield vs Security Groups

| Point | AWS WAF | AWS Shield | Security Group |
| --- | --- | --- | --- |
| Protects against | Web attacks: SQL injection, XSS, bad bots | DDoS traffic floods | Unwanted connections to instances |
| Layer | Application layer (layer 7), reads HTTP requests | Network/transport layers (3 and 4); Advanced adds more | Network level, ports and IP addresses |
| Attached to | CloudFront, ALB, API Gateway | CloudFront, Route 53, load balancers, Elastic IPs | EC2 instances and other resources |
| Cost idea | Per Web ACL, rule and request | Standard free; Advanced paid | Free |
| Example rule | Block IPs with too many login attempts | Absorb a SYN flood at the edge | Allow port 443 from anywhere, SSH only from office IP |

---

## Week 9 at a Glance

| Video | Main idea | Remember this |
| --- | --- | --- |
| 105. AWS Security Best Practices | The basic habits that keep an account safe | Root protected with MFA and unused daily; least privilege; no keys in code; encrypt; CloudTrail on. |
| 106. IAM Advanced Policies | Conditions, boundaries, SCPs and policy evaluation | Explicit Deny always wins; no Allow means deny; boundaries and SCPs only limit, never grant. |
| 107. AWS KMS and Secrets Manager | Encryption keys and stored secrets with rotation | KMS keys never leave KMS; envelope encryption; Secrets Manager rotates passwords automatically. |
| 108. AWS WAF and Shield | Web attack filtering and DDoS protection | WAF reads HTTP requests (layer 7); Shield Standard is free, Advanced is paid. |
| 109. Compliance and Governance on AWS | Rules, audits and multi-account guardrails | Artifact for reports; Organizations and SCPs for guardrails; Config checks rules; Security Hub scores compliance. |

## Glossary

- **Access Analyzer** — IAM tool that finds resources shared with principals outside your account.
- **Artifact (AWS Artifact)** — Library of AWS compliance reports and agreements, such as SOC reports and the HIPAA BAA.
- **Audit Manager** — Service that automatically collects evidence for compliance audits.
- **CIS Benchmark** — A standard set of security configuration best practices.
- **CloudTrail** — Service that records API activity in your account: who did what, and when.
- **Compliance** — Following the laws and industry standards that apply to your data.
- **Condition** — Extra rules in an IAM policy, such as source IP, MFA present or allowed region.
- **Config (AWS Config)** — Service that records resource configuration and checks it against rules.
- **Control Tower** — Service that sets up a governed multi-account environment with ready-made controls.
- **Customer managed key** — A KMS key you create and control, including policy, rotation and deletion.
- **Data key** — A key generated by KMS to encrypt your actual data in envelope encryption.
- **DDoS attack** — A flood of traffic from many machines meant to make a service unavailable.
- **Envelope encryption** — Encrypting data with a data key, then encrypting the data key with a KMS key.
- **Explicit deny** — A matching Deny statement in a policy; it always beats Allow.
- **GDPR** — European data protection rules for personal data.
- **Governance** — How a company controls its cloud accounts with guardrails, policies and checks.
- **GuardDuty** — Threat-detection service that watches logs for suspicious activity.
- **HIPAA** — US rules for protecting health information.
- **Identity-based policy** — Policy attached to a user, group or role saying what that identity can do.
- **Implicit deny** — The default rule: without an Allow, access is denied.
- **KMS (Key Management Service)** — Service that creates and controls encryption keys.
- **Least privilege** — Giving only the permissions a job needs, nothing more.
- **Managed rule group** — Ready-made WAF rules from AWS or partners for common web attacks.
- **MFA (Multi-Factor Authentication)** — A second sign-in proof, usually a phone code, besides the password.
- **Organizations (AWS Organizations)** — Service to manage many AWS accounts together under SCP guardrails.
- **OWASP Top 10** — A well-known list of common web application security risks.
- **Parameter Store** — Systems Manager storage for configuration values; SecureString is KMS-encrypted.
- **PCI DSS** — Security standard for handling payment card data.
- **Permission boundary** — Policy setting the maximum permissions a user or role can ever have.
- **Principal** — The who in a resource-based policy.
- **Rate-based rule** — WAF rule blocking an IP that sends too many requests in a time window.
- **Resource-based policy** — Policy attached to a resource, like an S3 bucket policy, saying who can access it.
- **Rotation** — Automatically changing a password or key material on a schedule.
- **SCP (Service Control Policy)** — Organizations policy limiting maximum permissions for whole accounts.
- **Secrets Manager** — Service storing passwords and API keys encrypted, with automatic rotation.
- **Security Hub** — Dashboard collecting security findings and compliance checks in one place.
- **Shield** — AWS DDoS protection; Standard is free, Advanced is paid with extra support.
- **SQL injection** — Attacking a database through malicious input in a form or URL.
- **WAF (Web Application Firewall)** — Service that inspects HTTP requests and blocks web attacks.
- **Web ACL** — The set of WAF rules attached to CloudFront, an ALB or API Gateway.
- **XSS (Cross-Site Scripting)** — Injecting malicious scripts into pages viewed by other users.
