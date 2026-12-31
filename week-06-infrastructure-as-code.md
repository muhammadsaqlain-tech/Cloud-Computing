# Week 6 — Infrastructure as Code

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 01:00:34 | **Videos:** 5

This week is about Infrastructure as Code, usually called IaC. Until now, most resources in this course were created by clicking in the AWS Management Console. That is fine for learning, but it is slow and hard to repeat. In this week we learn how to write our infrastructure in files, keep those files in Git, and let a tool create the same VPC, EC2 instance, S3 bucket, or database again and again. The week starts with the main IaC concepts, then covers AWS CloudFormation, and ends with Terraform, which works with many cloud providers.

## Table of Contents

90. [Infrastructure as Code Concepts](https://www.youtube.com/watch?v=qdVAmhhE5R0) — 00:13:27
91. [AWS CloudFormation Fundamentals](https://www.youtube.com/watch?v=owVd0ewvE3M) — 00:12:28
92. [CloudFormation Templates and Stacks](https://www.youtube.com/watch?v=7lyDEIYjNck) — 00:15:11
93. [Terraform Fundamentals](https://www.youtube.com/watch?v=wGWDDWFd95Y) — 00:09:54
94. [Terraform Configuration and State](https://www.youtube.com/watch?v=b0wUwGwuF6w) — 00:09:34

---

## 90. Infrastructure as Code Concepts
**Duration:** 00:13:27 | **Video:** https://www.youtube.com/watch?v=qdVAmhhE5R0

### Definition

Infrastructure as Code means we describe our cloud infrastructure in code files instead of creating every resource by hand in the console. The file says what we want, for example one VPC, two subnets, one EC2 instance, and one S3 bucket. A tool reads the file and creates those resources for us. If we need the same setup again in another region or another account, we run the same file again.

### In Detail

**The problem with manual work**

Creating resources in the console is easy to understand because we see every button and every option. The problem starts when the same work must be done many times. A student may create a VPC for practice, delete it, and then need it again next week. A company may need three environments: development, testing, and production. If a person creates all three by clicking, small differences will come in. One security group may allow port 22 from everywhere, another may allow it from one IP only. One subnet may have the wrong route. Nobody remembers every click after a few days.

Manual work is also hard to review. If a team member changes something in the console, the team may not know who changed it, why it was changed, or what the old setting was. This slow difference between environments is called **configuration drift**. IaC helps us control that drift because the file is the record of what should exist.

**Declarative and imperative styles**

Most IaC tools use a **declarative** style. Declarative means we write the final result we want, and the tool decides the steps. For example, we write that an S3 bucket named `my-app-files` should exist with versioning turned on. The tool checks the current state, sees that the bucket does not exist, and creates it. If we run the same file again, the tool sees that the bucket already exists with the correct setting, so it does nothing.

An **imperative** style is a list of commands in order: create this, then click that, then change this setting. A shell script with AWS CLI commands is closer to this style. Scripts are useful, but they can fail if a resource already exists, and they do not always know how to fix a half-finished setup. Declarative tools are better for infrastructure because they compare the desired state with the real state.

**Idempotency**

A very important word in IaC is **idempotent**. It means running the same code many times gives the same final result, without creating duplicates. If our file says one EC2 instance should exist, running it five times should still leave one instance, not five. CloudFormation and Terraform both try to work in this way. This makes IaC safe to run again after a small change.

**Version control and review**

Because infrastructure is now in text files, we can keep it in Git like normal application code. Every change has a commit. A team can review a pull request before a change reaches production. If a change causes a problem, the team can go back to the previous version. This is a big benefit for students too: our practice setup is saved, and we can rebuild it after deleting resources to save cost.

**Repeatable environments**

IaC makes environments repeatable. The same template can create a small development environment with one `t3.micro` instance and a bigger production environment with larger instances, only by changing input values. The structure stays the same, so testing becomes more reliable. What we test in the development environment is close to what will run in production.

**Where IaC fits in DevOps, and its limits**

IaC is one part of DevOps: both developers and operations teams work with files, reviews, and automation, and later a CI/CD pipeline can run the IaC tool automatically. But IaC does not remove the need to understand AWS. A wrong security group rule in code will be created very fast, in every environment. IaC makes good work repeatable, but it also makes mistakes repeatable, so review and testing matter.

### Real-Life Example

Imagine a small software house in Faisalabad builds a website for a client. For testing, they create a VPC, an EC2 instance, and an RDS database by clicking in the console. Two weeks later the client asks for the same setup in another AWS region. The engineer tries to remember all the settings but forgets one route table entry, so the website cannot reach the database. With IaC, the whole setup is in one file. The engineer changes the region value, runs the file, and gets the same VPC, instance, and database with the same settings. The work that took one full day of clicking now takes a few minutes.

### Key Terms

- **Infrastructure as Code (IaC)** — Managing cloud resources through code files instead of manual console clicks.
- **Declarative** — Writing the final state we want; the tool decides the steps to reach it.
- **Imperative** — Writing step-by-step commands that must run in order.
- **Idempotent** — Running the same code many times gives the same result, with no duplicates.
- **Configuration drift** — Slow, unrecorded differences between what should exist and what really exists.
- **Desired state** — The infrastructure described in our code file.
- **Environment** — A separate copy of a setup, such as development, testing, or production.
- **Version control** — Keeping files in a system like Git so every change is recorded.

### Remember / Exam Point

- IaC means infrastructure is defined in code files, not by manual clicking.
- Declarative tools describe the desired final state; imperative scripts list the steps.
- Idempotency means repeated runs do not create duplicate resources.
- IaC gives repeatability, version control, review, and faster environment creation.
- IaC does not fix bad design; a wrong rule in code will be created everywhere.

---

## 91. AWS CloudFormation Fundamentals
**Duration:** 00:12:28 | **Video:** https://www.youtube.com/watch?v=owVd0ewvE3M

### Definition

AWS CloudFormation is the native IaC service of AWS. We write a template file in JSON or YAML that describes AWS resources, and CloudFormation creates and manages those resources for us. Because it is an AWS service, it understands AWS resources deeply and works directly with IAM permissions in our account. There is no extra charge for CloudFormation itself; we only pay for the resources it creates.

### In Detail

**Template and stack**

Two words are used again and again in CloudFormation. A **template** is the file we write. It is like a recipe. A **stack** is the group of real resources created from that template. It is like the food made from the recipe. One template can create many stacks, for example a development stack and a production stack, if we give different input values.

When we create a stack, CloudFormation reads the template, checks it, and creates resources in the correct order. If an EC2 instance needs a security group, CloudFormation creates the security group first and then the instance. We do not need to write the order ourselves; CloudFormation understands dependencies between resources.

**Why use CloudFormation**

The first benefit is repeatability. A VPC with subnets, route tables, an internet gateway, and NAT gateways has many parts. Creating it by hand is long and error-prone. A template creates the same network every time.

The second benefit is clean deletion. When we delete a stack, CloudFormation deletes the resources in that stack in the correct order. This is very useful for practice and for temporary environments. We can build a full setup, test it, and delete everything with one action, so we do not leave costly resources running by mistake.

The third benefit is change control. When we update a template and apply it to a stack, CloudFormation can show a **change set** first. A change set is a preview: it tells us which resources will be created, changed, or replaced before we approve the update. This preview helps us avoid surprises, such as an EC2 instance being replaced when we only wanted to change a tag.

**How CloudFormation handles errors**

If something fails during stack creation, for example an invalid AMI ID, CloudFormation rolls back by default. Rollback means it deletes the resources it already created in that operation, so we are not left with a half-built setup. The stack then shows a rollback status, and the Events tab shows which resource failed and why. Reading the events is the first step when a stack fails.

**Permissions**

CloudFormation works with our IAM permissions. If our user is not allowed to create an IAM role, the stack will fail when it tries to create that role. For some resources, such as IAM roles and policies, CloudFormation asks us to acknowledge that the template may create IAM resources. This is a safety check, because IAM changes can give wide access if written carelessly.

We can also give CloudFormation a **service role**. With a service role, CloudFormation uses that role's permissions to create resources, instead of the permissions of the person who started the stack. Companies use this to control exactly what a stack is allowed to create.

**CloudFormation and other AWS services**

CloudFormation supports most AWS services: EC2, VPC, S3, RDS, Lambda, API Gateway, ECS, and many more. The AWS CDK also lets developers write infrastructure in Python or TypeScript, which is converted into a CloudFormation template. In this course, we focus on writing templates directly.

**Drift detection**

If someone changes a stack resource manually in the console, the real resource no longer matches the template. CloudFormation has **drift detection** to find such differences. It compares the template with the real resources and reports which ones have drifted. This helps teams keep the code as the single source of truth.

### Real-Life Example

A student practices VPC creation every weekend and deletes the resources after practice to avoid cost. By hand, creating the VPC, subnets, route tables, and an EC2 instance takes about forty minutes each time. With a CloudFormation template, the student uploads the same file, gives the stack a name, and the full setup is ready in a few minutes. After practice, the student deletes the stack, and CloudFormation removes everything in the right order. Next weekend, the same template builds the same environment again. The student's practice time is now spent learning, not repeating clicks.

### Key Terms

- **CloudFormation** — The AWS native service for creating and managing resources from template files.
- **Template** — A JSON or YAML file that describes the AWS resources we want.
- **Stack** — The real group of resources created from a template.
- **Change set** — A preview of what an update will create, modify, or replace.
- **Rollback** — Automatically undoing a failed stack operation by deleting created resources.
- **Service role** — An IAM role that CloudFormation uses to create resources on our behalf.
- **Drift detection** — Checking whether real resources still match the template.
- **Dependency** — A relationship where one resource must exist before another can be created.

### Remember / Exam Point

- CloudFormation is AWS's own IaC service; templates are written in JSON or YAML.
- Template is the recipe; stack is the resources created from it.
- Deleting a stack deletes its resources in the correct order.
- Change sets preview updates before we apply them.
- On failure, CloudFormation rolls back and the Events tab shows the reason.
- CloudFormation itself is free; we pay only for the resources created.

---

## 92. CloudFormation Templates and Stacks
**Duration:** 00:15:11 | **Video:** https://www.youtube.com/watch?v=7lyDEIYjNck

### Definition

A CloudFormation template is a text file, in JSON or YAML, that describes AWS resources and their settings. When we submit the template, CloudFormation creates a stack, which is the collection of real resources made from that template. This video explains the main sections of a template and how stacks are created, updated, and deleted.

### In Detail

**Main sections of a template**

A template can have several sections, but only one is required: **Resources**. This section lists every resource we want, with its type and properties. Other common sections are **Parameters**, **Mappings**, **Conditions**, **Outputs**, and **Metadata**.

**Parameters** are input values we give when creating the stack, such as an instance type or an environment name. With parameters, one template can serve many situations. For example, the development stack can use `t3.micro`, while the production stack uses `t3.large`, from the same file.

**Outputs** are values the stack shows after creation, such as a website URL, an instance public IP, or a bucket name. Outputs save us from searching the console for these values. Other stacks can also import an output value, which is called a cross-stack reference.

**Mappings** are small lookup tables, for example choosing an AMI ID by region. **Conditions** create a resource only when a condition is true, for example a NAT gateway only in production.

**A small YAML example**

YAML is usually easier to read than JSON because it uses indentation instead of many brackets. Here is a small template that creates an S3 bucket and shows its name as an output:

```yaml
AWSTemplateFormatVersion: 2010-09-09
Description: Simple S3 bucket for practice

Parameters:
  BucketName:
    Type: String
    Description: Name of the bucket

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref BucketName
      VersioningConfiguration:
        Status: Enabled

Outputs:
  BucketNameOutput:
    Description: Name of the created bucket
    Value: !Ref MyBucket
```

`MyBucket` is the logical ID, the name we use inside the template. `AWS::S3::Bucket` is the resource type. `!Ref` is an intrinsic function that refers to a parameter or another resource. Intrinsic functions are built-in helpers of CloudFormation, such as `Ref`, `Fn::GetAtt` for getting an attribute of a resource, and `Fn::Sub` for building strings.

**Logical ID and physical ID**

Every resource in a template has a **logical ID**, which is our chosen name in the file. After creation, AWS gives the resource a **physical ID**, such as an instance ID like `i-0abc123` or a bucket name. If we rename a logical ID in the template, CloudFormation may think it is a new resource and replace the old one. So logical IDs should be chosen carefully and not changed without a reason.

**Creating and updating a stack**

To create a stack, we upload the template in the console, give the stack a name, enter parameter values, and confirm. CloudFormation then creates resources and shows progress in the Events tab. When all resources are ready, the stack status becomes `CREATE_COMPLETE`.

To update a stack, we edit the template and submit it again. CloudFormation compares the new template with the current stack. Some changes are done in place, such as changing a tag. Some changes need **replacement**, such as changing certain properties of an EC2 instance, which means the old resource is deleted and a new one is created. Replacement can cause downtime or data loss if we are not careful, so we should check the change set before applying an update.

**Deleting a stack**

Deleting a stack deletes its resources. Some resources need care: an S3 bucket that still contains objects cannot be deleted, so stack deletion may fail until the bucket is emptied. We can also set a **DeletionPolicy** in the template, for example `Retain`, to keep a resource, such as a database, even when the stack is deleted. This protects important data from accidental loss.

**Stack policies and protection**

For production stacks, **termination protection** stops a stack being deleted by mistake, and a **stack policy** can protect important resources from update or replacement.

### Real-Life Example

A team keeps one template for a simple web server: a security group, an EC2 instance, and an output showing the public IP. For a class demo, the teacher creates a stack named `demo-stack` with a small instance type. Students open the website using the IP from the Outputs tab. After the class, the teacher deletes the stack, and the instance and security group are removed together. Next month, the same template creates the demo again in minutes, with exactly the same settings. Nobody needs to remember which ports were opened or which AMI was used, because the template remembers.

### Key Terms

- **Resources section** — The required template section that lists the AWS resources to create.
- **Parameters** — Input values given at stack creation, such as instance type or environment name.
- **Outputs** — Values shown after stack creation, such as a URL or public IP.
- **Logical ID** — The name of a resource inside the template, chosen by us.
- **Physical ID** — The real AWS identifier of the created resource, such as an instance ID.
- **Intrinsic function** — A built-in CloudFormation helper, such as `Ref` or `Fn::GetAtt`.
- **Replacement** — An update that deletes the old resource and creates a new one.
- **DeletionPolicy** — A template setting that controls what happens to a resource when the stack is deleted.
- **Termination protection** — A setting that stops a stack from being deleted by mistake.

### Remember / Exam Point

- Only the Resources section is required in a template; Parameters and Outputs are common extras.
- Templates can be written in JSON or YAML; YAML is easier to read.
- `Ref` refers to a parameter or resource; `Fn::GetAtt` gets a resource attribute.
- Renaming a logical ID can cause resource replacement.
- Always check the change set before updating a stack.
- A non-empty S3 bucket can block stack deletion; DeletionPolicy `Retain` protects data.

---

## 93. Terraform Fundamentals
**Duration:** 00:09:54 | **Video:** https://www.youtube.com/watch?v=wGWDDWFd95Y

### Definition

Terraform is an open-source Infrastructure as Code tool made by HashiCorp. Unlike CloudFormation, which works only with AWS, Terraform works with many providers, such as AWS, Azure, Google Cloud, and many other services. We write configuration files in HCL, the HashiCorp Configuration Language, and Terraform creates and manages the resources described in those files.

### In Detail

**Why Terraform is popular**

Many companies use more than one cloud, or they use cloud services together with other tools like GitHub, Cloudflare, or Kubernetes. Terraform can manage all of these with one tool and one style of writing. The skills also transfer between jobs: a person who learns Terraform for AWS can use the same workflow for Azure. This is a big reason Terraform is asked for in many cloud and DevOps job descriptions.

**Providers**

Terraform talks to a platform through a **provider**, which is a plugin. The AWS provider knows how to create EC2 instances, VPCs, S3 buckets, and other AWS resources. When we start a project, Terraform downloads the providers we need. Each resource type in our file belongs to a provider; for example, `aws_instance` and `aws_s3_bucket` belong to the AWS provider.

**Configuration files and HCL**

Terraform files usually end with `.tf`. The language, HCL, is designed to be readable for humans. A small example that creates an S3 bucket looks like this:

```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "practice" {
  bucket = "my-practice-bucket-12345"

  tags = {
    Name        = "Practice bucket"
    Environment = "dev"
  }
}
```

The `provider` block tells Terraform which cloud and region to use. The `resource` block describes one real resource. `aws_s3_bucket` is the resource type, and `practice` is the local name we use inside our files. Together they form the address `aws_s3_bucket.practice`, which Terraform uses to track this bucket.

**The Terraform workflow**

Working with Terraform follows a simple cycle of commands:

- `terraform init` — prepares the project and downloads the required providers. We run it once at the start, and again when providers change.
- `terraform plan` — shows a preview of what Terraform will create, change, or destroy. Nothing is changed yet.
- `terraform apply` — shows the plan again and, after we type `yes`, makes the real changes.
- `terraform destroy` — deletes all resources managed by this configuration.

The plan step is very important. It is like the CloudFormation change set: we read the preview carefully before approving. In the plan output, a `+` sign means a resource will be created, a `-` means it will be destroyed, and `~` means it will be changed in place. A `-/+` means the resource will be replaced.

**Variables and outputs**

Like CloudFormation parameters, Terraform has **variables** for input values, such as region or instance type, and **outputs** for values we want to see after apply, such as an instance public IP. Variables make one configuration reusable for development and production with different values.

**Modules**

Terraform also supports **modules**, which are reusable groups of configuration. For example, a VPC module can contain subnets, route tables, and gateways, and many projects can use that same module. Modules help teams avoid copying the same code again and again. The public Terraform Registry has many ready-made modules, but we should read a module before using it, just like any other code.

**Credentials**

Terraform uses our AWS credentials to talk to AWS, usually from the AWS CLI configuration or environment variables. We should never write access keys directly inside `.tf` files, because those files are shared in Git. Keys in Git are a common cause of account compromise. Use an IAM user or role with only the permissions needed, and keep secrets outside the code.

### Real-Life Example

A freelancer builds small websites for clients. One client uses AWS, and another client uses Azure. If the freelancer learns only CloudFormation, the Azure work must be done by hand or with a different tool. With Terraform, the freelancer uses the same workflow for both clients: write the configuration, run `plan`, check the preview, and run `apply`. The resource names change between providers, but the way of working stays the same. This saves learning time and makes the freelancer's work more consistent.

### Key Terms

- **Terraform** — An open-source IaC tool by HashiCorp that works with many cloud providers.
- **HCL** — HashiCorp Configuration Language, the language used in Terraform files.
- **Provider** — A plugin that lets Terraform talk to a platform, such as AWS or Azure.
- **Resource** — A real infrastructure object managed by Terraform, such as an EC2 instance.
- **Plan** — A preview of the changes Terraform will make, shown before applying.
- **Apply** — The command that makes the planned changes real.
- **Variable** — An input value for a Terraform configuration.
- **Module** — A reusable package of Terraform configuration.

### Remember / Exam Point

- Terraform is multi-cloud; CloudFormation works only with AWS.
- Terraform files use HCL and usually end with `.tf`.
- The basic workflow is `init`, `plan`, `apply`, and `destroy` when finished.
- Always read the plan before typing `yes` at apply.
- Never put AWS access keys inside Terraform files that go to Git.

---

## 94. Terraform Configuration and State
**Duration:** 00:09:34 | **Video:** https://www.youtube.com/watch?v=b0wUwGwuF6w

### Definition

Terraform configuration is the set of `.tf` files that describe our desired infrastructure. Terraform state is a file, usually named `terraform.tfstate`, where Terraform records the real resources it manages and their IDs. Terraform compares three things when we run a plan: our configuration, the state file, and the real resources in AWS. Understanding state is the key to using Terraform safely.

### In Detail

**Why state is needed**

Our configuration says we want an EC2 instance named `web`. But AWS knows that instance by its ID, such as `i-0abc123`. Terraform needs a record that connects the name in our code with the real ID in AWS. That record is the state file. It also stores attributes of resources, such as IP addresses, so Terraform can show outputs and detect changes.

When we run `terraform plan`, Terraform refreshes its knowledge of the real resources, compares them with the configuration, and shows the difference. If someone changed a security group rule manually in the console, the plan will show that Terraform wants to change it back to match the code. This is how Terraform fights configuration drift.

**Local state and its problems**

By default, state is stored in a local file, `terraform.tfstate`, in our project folder. For personal practice this is fine. For a team it causes problems. If two people run Terraform at the same time with their own copies of state, they can overwrite each other's work and create confusion or duplicate resources. State also contains sensitive values in plain text, such as database passwords, so it must not be shared carelessly or committed to a public Git repository.

**Remote state with S3 and locking**

The common solution on AWS is **remote state**: store the state file in an S3 bucket, so the whole team uses the same state. Versioning on the bucket keeps older copies of state, which helps if something goes wrong. To stop two people from applying at the same time, Terraform uses **state locking**. Traditionally this was done with a DynamoDB table; newer Terraform versions can also use S3 native locking. When one person is applying, the lock stops another apply until the first one finishes.

A backend configuration for remote state looks like this:

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state-bucket"
    key    = "dev/terraform.tfstate"
    region = "ap-south-1"
  }
}
```

The `key` is the path of the state file inside the bucket. Different environments should use different keys, for example `dev/terraform.tfstate` and `prod/terraform.tfstate`, so their state files do not mix.

**Configuration structure**

A clean project separates files by purpose: `main.tf`, `variables.tf`, `outputs.tf`, and `providers.tf`. Terraform reads all `.tf` files together, so this is only for readability. Variable values can go in a `terraform.tfvars` file, but secrets should not be committed to Git.

**Data sources** read existing information, for example looking up the latest Amazon Linux AMI instead of hard-coding an AMI ID. Resources create and manage things; data sources only read. This is a common exam point.

**Importing and removing from state**

`terraform import` connects an existing manually created resource to our configuration so Terraform starts tracking it in state. A resource can also be removed from state so Terraform stops managing it, without deleting the real resource. Use these carefully, and run a plan afterwards to confirm.

**Handling state with care**

The state file should not be edited by hand. If state is lost, Terraform no longer knows which real resources it manages, and the next plan may try to create everything again. If state is corrupted, recovery is painful. So the rules are simple: use remote state for team work, enable versioning and encryption on the state bucket, restrict who can access it, and never delete state to "fix" a problem without understanding the result.

### Real-Life Example

Two students work on a group project and both use Terraform from their own laptops with local state. The first student creates a VPC and an EC2 instance. The second student, whose state file is empty, runs apply and Terraform tries to create a second VPC and instance, because it does not know about the first student's resources. The project now has duplicate resources and extra cost. The fix is remote state: both students point Terraform to the same S3 backend, so they share one state file, and locking stops them from applying at the same moment. Now both see the same plan and manage the same resources.

### Key Terms

- **State file** — The `terraform.tfstate` file where Terraform records managed resources and their real IDs.
- **Backend** — The place where Terraform stores state, such as local disk or an S3 bucket.
- **Remote state** — State stored in a shared location, commonly S3, for team use.
- **State locking** — A mechanism that stops two applies from running at the same time on the same state.
- **Data source** — A block that reads existing information, such as the latest AMI, without creating anything.
- **Import** — Bringing an existing real resource under Terraform management.
- **Drift** — A difference between the configuration, the state, and the real resources.
- **tfvars file** — A file that provides values for Terraform variables.

### Remember / Exam Point

- Terraform compares configuration, state, and real resources to build a plan.
- State connects names in code with real AWS resource IDs.
- State can contain secrets in plain text; protect it and do not commit it to public Git.
- Teams should use remote state in S3 with versioning and locking.
- Data sources read existing information; resources create and manage infrastructure.
- Never edit or delete the state file by hand to fix a problem.

---

## Comparison Tables

### Manual Console Work vs Infrastructure as Code

| Point | Manual console work | Infrastructure as Code |
| --- | --- | --- |
| How resources are created | Clicking in the AWS console | Running a code file with a tool |
| Repeatability | Hard; settings are forgotten | Easy; run the same file again |
| Environments | Dev and prod slowly become different | Same structure, different input values |
| Change record | No clear record of who changed what | Git commits and pull request reviews |
| Deleting a setup | Delete each resource by hand, in order | Delete the stack, or run `terraform destroy` |
| Speed for big setups | Slow and error-prone | Fast and consistent |
| Main risk | Human mistakes and drift | A wrong rule in code is created everywhere |

### CloudFormation vs Terraform

| Point | AWS CloudFormation | Terraform |
| --- | --- | --- |
| Made by | AWS | HashiCorp |
| Works with | AWS only | AWS, Azure, Google Cloud, and many other providers |
| Language | JSON or YAML templates | HCL in `.tf` files |
| Unit of deployment | Stack | Configuration with its state file |
| Preview of changes | Change set | `terraform plan` |
| State handling | Managed by AWS inside the stack | State file managed by us, local or remote in S3 |
| Deleting everything | Delete the stack | `terraform destroy` |
| Cost | No extra charge; pay for resources | Open-source tool; pay for resources |
| Best fit | AWS-only projects that want a native AWS service | Multi-cloud work and teams that want one tool for everything |

## Week 6 at a Glance

| Video | Topic | Main point to remember |
| --- | --- | --- |
| 90. Infrastructure as Code Concepts | IaC basics, declarative style, idempotency | Describe the desired state in code; repeated runs must not create duplicates. |
| 91. AWS CloudFormation Fundamentals | Templates, stacks, change sets, rollback | Template is the recipe, stack is the created resources; preview updates with change sets. |
| 92. CloudFormation Templates and Stacks | Template sections, parameters, outputs, updates | Only Resources is required; check for replacement before updating a stack. |
| 93. Terraform Fundamentals | Providers, HCL, init/plan/apply/destroy | Terraform is multi-cloud; always read the plan before apply. |
| 94. Terraform Configuration and State | State file, remote state in S3, locking | State connects code names to real IDs; teams must share state safely with locking. |

## Glossary

- **Apply** — The Terraform command that makes the planned changes real after approval.
- **Backend** — The storage location for Terraform state, such as local disk or an S3 bucket.
- **Change set** — A CloudFormation preview showing what a stack update will create, modify, or replace.
- **CloudFormation** — The AWS native IaC service that creates resources from JSON or YAML templates.
- **Configuration drift** — Differences that appear when real resources no longer match the code.
- **Data source** — A Terraform block that reads existing information without creating resources.
- **Declarative** — Describing the desired final state and letting the tool decide the steps.
- **DeletionPolicy** — A CloudFormation setting that decides what happens to a resource when its stack is deleted.
- **Desired state** — The infrastructure described in our IaC files.
- **Drift detection** — Checking whether real resources still match the template or configuration.
- **HCL** — HashiCorp Configuration Language, used in Terraform `.tf` files.
- **Idempotent** — Safe to run many times with the same final result and no duplicates.
- **Imperative** — A step-by-step list of commands that must run in order.
- **Infrastructure as Code (IaC)** — Managing infrastructure through code files instead of manual clicks.
- **Intrinsic function** — A built-in CloudFormation helper such as `Ref` or `Fn::GetAtt`.
- **Logical ID** — The name of a resource inside a CloudFormation template.
- **Module** — A reusable package of Terraform configuration.
- **Outputs** — Values shown after deployment, such as a public IP or website URL.
- **Parameters** — Input values given to a CloudFormation template at stack creation.
- **Physical ID** — The real AWS identifier of a created resource.
- **Plan** — The Terraform preview of changes, shown before apply.
- **Provider** — A Terraform plugin for a platform such as AWS or Azure.
- **Remote state** — Terraform state stored in a shared location, commonly an S3 bucket.
- **Replacement** — An update that deletes the old resource and creates a new one.
- **Rollback** — Automatically undoing a failed CloudFormation operation.
- **Service role** — An IAM role that CloudFormation uses to create resources.
- **Stack** — The group of real AWS resources created from one CloudFormation template.
- **State file** — The file where Terraform records the resources it manages and their real IDs.
- **State locking** — Preventing two Terraform applies from using the same state at the same time.
- **Template** — A CloudFormation JSON or YAML file describing AWS resources.
- **Terraform** — An open-source, multi-cloud IaC tool by HashiCorp.
- **Termination protection** — A setting that prevents a CloudFormation stack from being deleted by mistake.
- **Variable** — An input value for a Terraform configuration.
