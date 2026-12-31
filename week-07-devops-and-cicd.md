# Week 7 — DevOps and CI/CD

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 01:02:31 | **Videos:** 5

This week is about DevOps and CI/CD. We learn how teams build, test and release software again and again without doing every step by hand. The week covers DevOps and CI/CD concepts, AWS CodePipeline and CodeBuild, CodeDeploy and CodeArtifact, GitHub Actions for AWS, and safe release styles like blue-green and canary deployments. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. Comparison tables are included where they help, and the file ends with a Week 7 at a Glance table and a glossary of the week's terms.

## Table of Contents

95. [DevOps and CI/CD Concepts](https://www.youtube.com/watch?v=89wkEuGLm8s) — 00:14:13
96. [AWS CodePipeline and CodeBuild](https://www.youtube.com/watch?v=mTYd1b1pKCk) — 00:12:15
97. [AWS CodeDeploy and CodeArtifact](https://www.youtube.com/watch?v=j0r12WOHIbE) — 00:12:28
98. [GitHub Actions for AWS](https://www.youtube.com/watch?v=eCyJI1YnAx8) — 00:12:11
99. [Blue-Green and Canary Deployments](https://www.youtube.com/watch?v=ffiWKNFVP20) — 00:11:24

---

## 95. DevOps and CI/CD Concepts
**Duration:** 00:14:13 | **Video:** https://www.youtube.com/watch?v=89wkEuGLm8s

### Definition

DevOps is a way of working where the people who write the software and the people who run it work as one team, with a lot of automation. CI/CD is the main practice of DevOps. CI means Continuous Integration: every code change is built and tested automatically. CD means Continuous Delivery or Continuous Deployment: the tested software is released to users quickly, safely and often, instead of in one big release after many months.

### In Detail

**The old way and its problems**

In the old way, developers wrote code for weeks or months and then handed it to an operations team to put on the server. The operations team often found problems at the last moment: the code worked on the developer's laptop but not on the server, a library was missing, or a setting was different. Releases were big, slow and stressful. Because releases were risky, teams released rarely, which made each release even bigger and more risky. If something broke after release, going back to the old version was also slow and manual.

**What DevOps changes**

DevOps removes the wall between development and operations. The same team is responsible for building the software and for running it in production. Manual steps are replaced with automation: building, testing, packaging and deploying are done by tools, in the same way every time. Small changes are released often, so each release is small and easy to understand. Monitoring and feedback from users come back to the team quickly, so problems are found and fixed fast. In short, DevOps is culture plus automation: shared responsibility, small steps, and tools doing the repeated work.

**Continuous Integration (CI)**

In CI, every developer pushes code to a shared repository, usually Git, many times a day. Each push automatically starts a build: the code is compiled, dependencies are downloaded, and automated tests run. If a test fails, the team knows within minutes, while the change is still fresh and small. This is much easier than finding the problem weeks later, when hundreds of changes are mixed together. CI needs automated tests to be useful; without tests, a green build only means the code compiled.

**Continuous Delivery and Continuous Deployment**

These two are often confused. In Continuous Delivery, every change that passes CI is automatically prepared for release — packaged and deployed to a test or staging environment — but a human still presses the final button to release it to production. In Continuous Deployment, even that last step is automatic: every change that passes all tests goes straight to production. Continuous Delivery is more common, because many teams want a person to decide the release time. The key point of both is that the software is always in a releasable state.

**The CI/CD pipeline**

All of this runs as a pipeline: a fixed series of stages, such as source, build, test, and deploy. Code enters at one end, and if it passes every stage, it comes out as a running release at the other end. If any stage fails, the pipeline stops and reports the failure, so bad code does not reach users. On AWS, CodePipeline is the service that runs this pipeline, CodeBuild does the building and testing, and CodeDeploy does the deploying. GitHub Actions can do the same job from GitHub. The next videos cover these tools one by one.

### Real-Life Example

Imagine a small team in Faisalabad making an online shop app. In the old way, they released a new version once in two months, and release day meant a full night of manual work and fear. With CI/CD, a developer pushes a small change in the morning, tests run automatically in ten minutes, and by afternoon the change is live for users. If a bug appears, they can see exactly which small change caused it and fix or roll back quickly.

### Key Terms

- **DevOps** — A way of working where development and operations teams share responsibility, using automation to release software fast and safely.
- **CI (Continuous Integration)** — Automatically building and testing every code change pushed to the shared repository.
- **Continuous Delivery** — Every passed change is automatically ready for release, but a human approves the final production release.
- **Continuous Deployment** — Every passed change is automatically released to production, with no manual step.
- **Pipeline** — The fixed series of automated stages (source, build, test, deploy) that code passes through.
- **Artifact** — The built, packaged output of a build, such as a zip file or a Docker image, ready to deploy.
- **Rollback** — Going back to the previous working version when a release has a problem.

### Remember / Exam Point

- DevOps = development + operations working together, with automation and shared responsibility.
- CI builds and tests every change automatically; fast feedback is the main benefit.
- Continuous Delivery keeps a manual final approval; Continuous Deployment releases automatically.
- Small, frequent releases are safer than big, rare releases.
- A pipeline stops when a stage fails, so broken code does not reach production.
- On AWS: CodePipeline runs the pipeline, CodeBuild builds and tests, CodeDeploy deploys.

---

## 96. AWS CodePipeline and CodeBuild
**Duration:** 00:12:15 | **Video:** https://www.youtube.com/watch?v=mTYd1b1pKCk

### Definition

AWS CodePipeline is a service that automates the release process as a pipeline of stages: source, build, test and deploy. AWS CodeBuild is a fully managed build service that compiles your code, runs your tests, and produces a deployable artifact. Together they form the CI part of CI/CD on AWS: CodePipeline moves the code through the stages, and CodeBuild does the building work inside one of those stages.

### In Detail

**How CodePipeline works**

A pipeline is made of stages, and each stage has one or more actions. A typical pipeline has a Source stage, a Build stage, and a Deploy stage. The Source stage watches a repository, such as GitHub or Amazon S3, and starts the pipeline when new code arrives. The output of one stage becomes the input of the next, and these files are stored in an S3 bucket called the artifact store. You can also add a manual approval action, where the pipeline waits for a person to approve before deploying to production. This is how Continuous Delivery is done on AWS: everything is automatic except the final approval.

**How CodeBuild works**

CodeBuild runs your build inside a managed container, so you do not maintain any build server. You choose an environment image with the language runtime you need, such as Python, Node.js or Java, and CodeBuild downloads your source code, runs your build commands, and uploads the result. You pay only for the build minutes you use. CodeBuild can also run on its own, without a pipeline, for example when code is pushed to GitHub.

**The buildspec file**

CodeBuild knows what to do from a YAML file called `buildspec.yml`, kept in the root of your repository. It has phases: install, pre_build, build and post_build, and an artifacts section that says which files to save as the output. A small example:

```yaml
version: 0.2
phases:
  install:
    runtime-versions:
      python: 3.11
  pre_build:
    commands:
      - pip install -r requirements.txt
  build:
    commands:
      - python -m pytest tests/
      - zip -r app.zip .
artifacts:
  files:
    - app.zip
```

If any command fails, for example a test fails, the build fails, and the pipeline stops. That is exactly what we want: broken code should not move to the deploy stage.

**Build environments and reports**

When you create a CodeBuild project, you choose the environment image, the compute size, and the source location. AWS provides ready images for common languages, and you can also use your own Docker image if your build needs special tools. CodeBuild keeps logs in CloudWatch Logs, and it can publish test reports, so you can see exactly which test failed instead of reading the whole log. It can also cache dependencies between builds, which makes repeated builds faster because packages do not need to be downloaded again every time. A service role gives CodeBuild permission to read the source, write logs, and upload the artifact to S3. As always, that role should have only the permissions the build really needs.

**Putting it together**

A common flow is this: a developer pushes code to GitHub, CodePipeline detects the change, CodeBuild builds and tests it and produces `app.zip`, then the Deploy stage sends the artifact to CodeDeploy or to Elastic Beanstalk, ECS or S3. Every step is logged, so the team can see where a release failed. Because the pipeline is defined once and runs the same way every time, releases become boring and predictable, which is a good thing.

### Real-Life Example

A student builds a small web app for a university project and pushes every change to GitHub. Each push starts the pipeline: CodeBuild installs the packages, runs the tests, and makes the zip file. If the tests pass, the new version is deployed to the server automatically. The student no longer copies files to the server by hand, and a broken change is caught by the tests before it goes live.

### Key Terms

- **CodePipeline** — AWS service that automates the release pipeline: source, build, test and deploy stages.
- **CodeBuild** — Fully managed build service that compiles code, runs tests and produces artifacts.
- **Stage** — One step group in a pipeline, such as Source, Build or Deploy.
- **Action** — A single task inside a stage, such as a build action or a manual approval.
- **buildspec.yml** — The YAML file that tells CodeBuild which commands to run in each phase.
- **Artifact store** — The S3 bucket where CodePipeline keeps the files passed between stages.
- **Manual approval** — A pipeline action that pauses and waits for a person to approve before continuing.

### Remember / Exam Point

- CodePipeline orchestrates the stages; CodeBuild does the actual building and testing.
- CodeBuild is fully managed — no build servers to maintain, pay per build minute.
- `buildspec.yml` phases: install, pre_build, build, post_build, plus artifacts.
- If a build or test command fails, the build fails and the pipeline stops.
- A manual approval action gives Continuous Delivery; without it, it is Continuous Deployment.
- Artifacts between stages are stored in S3.

---

## 97. AWS CodeDeploy and CodeArtifact
**Duration:** 00:12:28 | **Video:** https://www.youtube.com/watch?v=j0r12WOHIbE

### Definition

AWS CodeDeploy is a service that automates deploying your application to EC2 instances, on-premises servers, Lambda functions and ECS services. AWS CodeArtifact is a managed repository for software packages, such as npm, PyPI, Maven and NuGet packages, where your team can store its own packages and also fetch public packages through one secure place. CodeDeploy handles the release step of the pipeline, and CodeArtifact handles the packages your builds depend on.

### In Detail

**How CodeDeploy works**

CodeDeploy takes a revision — your application files, usually a zip from S3 or a commit from GitHub — and installs it on the target machines. On EC2, a small program called the CodeDeploy agent must be installed on each instance; it downloads the revision and runs the deployment steps. The steps are described in a file called `appspec.yml` in your application bundle. It says where to copy files and which scripts to run at each lifecycle event, such as before install, after install, start the application, and validate the service.

**Deployment types and safety**

CodeDeploy can deploy to one instance at a time, half at a time, or all at once. Deploying a few at a time is safer: if the new version fails on the first instances, the rest still run the old version. CodeDeploy also supports blue-green deployments on EC2 and canary and linear traffic shifting for Lambda and ECS. If a deployment fails, CodeDeploy can roll back automatically to the last working version. Health checks and CloudWatch alarms can trigger that rollback, so a bad release does not stay live.

**Why CodeArtifact is needed**

Every application uses outside packages: a Python app uses pip packages, a Node.js app uses npm packages. If every build downloads these directly from the public internet, builds are slow, and there is a risk: a public package can be removed, changed, or even replaced with a harmful one. CodeArtifact gives your team its own private package repository inside AWS. Your own shared libraries are published there, and public packages are fetched through it and cached, so builds keep working even if the public source changes.

**How CodeArtifact fits the pipeline**

In CodeBuild, instead of downloading packages from the public internet, the build logs in to CodeArtifact and installs packages from your repository. Access is controlled with IAM, so only your team and your builds can use it. This makes builds faster, more repeatable, and safer. CodeArtifact supports npm, PyPI, Maven, NuGet and generic packages, and it can connect to public registries like npmjs and PyPI as upstream sources.

**Choosing between the Code services**

A simple way to remember this week so far: CodePipeline is the manager that runs the whole release process, CodeBuild is the worker that builds and tests the code, CodeDeploy is the worker that installs the finished application on the targets, and CodeArtifact is the store room where the packages used by the build are kept. A pipeline can use all four together, but each service can also be used on its own. For example, a team may use only CodeBuild for testing pull requests, or only CodeDeploy for scheduled releases, without a full pipeline.

### Real-Life Example

A company runs its website on four EC2 instances behind a load balancer. With CodeDeploy, a new version is installed on one instance first, health checks pass, then it moves to the next, so users never see downtime. Their Python packages come from CodeArtifact, so when a public package was once removed from PyPI, their builds still worked because the package was already cached in their own repository.

### Key Terms

- **CodeDeploy** — AWS service that automates application deployment to EC2, on-premises servers, Lambda and ECS.
- **CodeDeploy agent** — The small program installed on EC2 or on-premises servers that performs the deployment.
- **appspec.yml** — The file that tells CodeDeploy where to copy files and which scripts to run at each step.
- **Revision** — The version of the application being deployed, such as a zip file in S3.
- **Deployment group** — The set of instances or targets that receive a deployment together.
- **CodeArtifact** — Managed private repository for npm, PyPI, Maven, NuGet and generic packages.
- **Upstream repository** — A public registry, like PyPI, that CodeArtifact fetches and caches packages from.

### Remember / Exam Point

- CodeDeploy automates the deploy step; EC2 targets need the CodeDeploy agent installed.
- `appspec.yml` defines file locations and lifecycle scripts for a deployment.
- Deploying a few instances at a time, with automatic rollback, makes releases safer.
- CodeDeploy supports blue-green on EC2 and canary/linear shifting for Lambda and ECS.
- CodeArtifact is your private package store; builds install packages from it instead of the public internet.
- CodeArtifact access is controlled by IAM, and it caches public packages from upstream registries.

---

## 98. GitHub Actions for AWS
**Duration:** 00:12:11 | **Video:** https://www.youtube.com/watch?v=eCyJI1YnAx8

### Definition

GitHub Actions is GitHub's built-in automation service. It runs workflows — YAML files in your repository — when events happen, such as a push or a pull request. For AWS work, GitHub Actions can test your code and deploy it to AWS services like S3, Lambda, ECS or Elastic Beanstalk, so your whole CI/CD pipeline can live in GitHub instead of, or together with, AWS CodePipeline.

### In Detail

**Workflows, jobs and steps**

A workflow is a YAML file in the `.github/workflows` folder of your repository. It starts with a trigger, written as `on`, for example on every push to the main branch. A workflow contains jobs, and each job runs on a fresh virtual machine called a runner, provided by GitHub. A job is made of steps: each step either runs a command or uses a ready-made action from the marketplace, such as `actions/checkout` to download your code. Jobs run in parallel by default, or one after another if you set a dependency.

**Connecting GitHub Actions to AWS**

To deploy to AWS, the workflow must prove who it is. The old way was to save an AWS access key and secret key as GitHub secrets. That works, but long-lived keys are risky: if they leak, anyone can use them until you delete them. The better way is OpenID Connect (OIDC). You create an IAM role in AWS that trusts GitHub, and the workflow assumes that role and receives temporary credentials that expire after the job. No permanent keys are stored anywhere. This is the method AWS and GitHub both recommend.

**A small example workflow**

This workflow tests a Python app on every push to main, and if the tests pass, syncs files to an S3 bucket:

```yaml
name: Deploy to AWS
on:
  push:
    branches: [main]
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Run tests
        run: |
          pip install -r requirements.txt
          python -m pytest tests/
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-role
          aws-region: ap-south-1
      - name: Deploy to S3
        run: aws s3 sync ./site s3://my-website-bucket --delete
```

Note the `permissions` block: `id-token: write` is what allows the workflow to request the OIDC token for assuming the IAM role. The role should have only the permissions the deployment needs, for example writing to one S3 bucket — least privilege, as learned in the IAM week.

**Useful triggers and checks**

Workflows do not only run on push. A common setup runs tests on every pull request, so broken code is caught before it is merged into the main branch. GitHub can even block merging until the workflow passes; this is called a required status check. Other triggers include a schedule, such as a nightly test run, a manual button called workflow_dispatch, and a release being published. Secrets and variables can be set per repository or per environment, and an environment can require a human approval before the deploy job runs. That approval gives the same Continuous Delivery safety as a manual approval action in CodePipeline.

**GitHub Actions or CodePipeline?**

Both can run a full pipeline. GitHub Actions is a natural choice when your code already lives on GitHub and you want tests on every pull request. CodePipeline fits when you want everything inside AWS, or when you need features like manual approvals in the AWS console. Many teams even combine them: GitHub Actions runs tests, and CodePipeline handles deployment. The concepts — stages, artifacts, approvals, rollback — are the same in both.

### Real-Life Example

A student keeps a portfolio website in a GitHub repository and hosts it on S3. Before, every small change meant opening the AWS console and uploading files by hand. Now, pushing to the main branch runs the workflow: tests run, then the site files are synced to S3 automatically using an IAM role with OIDC. The website updates in about a minute, and no AWS keys are stored in GitHub.

### Key Terms

- **GitHub Actions** — GitHub's automation service that runs workflows on events like push and pull request.
- **Workflow** — A YAML file in `.github/workflows` that defines the automation.
- **Job** — A set of steps that run together on one runner machine.
- **Runner** — The virtual machine, provided by GitHub or by you, that executes a job.
- **Step** — One task in a job: a command or a ready-made action.
- **OIDC (OpenID Connect)** — A way for GitHub Actions to assume an IAM role and get temporary AWS credentials, with no stored keys.
- **Secret** — An encrypted value stored in GitHub settings, used for sensitive data in workflows.

### Remember / Exam Point

- Workflows live in `.github/workflows` and are triggered by events such as push or pull request.
- A workflow has jobs; a job has steps; jobs run on runners.
- For AWS, use OIDC with an IAM role instead of storing long-lived access keys in GitHub.
- The workflow needs `id-token: write` permission to assume the role.
- Give the deployment role least-privilege permissions, only what the deploy needs.
- GitHub Actions and CodePipeline solve the same CI/CD problem; choose based on where your code and team already work.

---

## 99. Blue-Green and Canary Deployments
**Duration:** 00:11:24 | **Video:** https://www.youtube.com/watch?v=ffiWKNFVP20

### Definition

Blue-green and canary deployments are two safe ways to release a new version of an application. In a blue-green deployment, you run two identical environments — blue is the current live version, green is the new version — and switch all traffic from blue to green when green is ready. In a canary deployment, you send a small part of the traffic, such as 5 percent of users, to the new version first, watch it carefully, and slowly increase the traffic if everything looks good.

### In Detail

**The problem with a simple deployment**

The simplest release is to stop the old version and start the new one on the same servers. This causes downtime, and if the new version has a serious bug, all users are affected at once, and going back takes time. Safe deployment strategies exist to remove downtime and to limit the damage if the new version is bad. Both blue-green and canary keep the old version available, so rollback is quick.

**Blue-green deployment**

You keep two environments that are as identical as possible. Blue is live and serving all users. You deploy the new version to green, test it with no real users, and when you are confident, you switch the traffic — for example by changing the load balancer target group or a DNS record — so all users now reach green. If something goes wrong after the switch, you switch traffic back to blue, which is still running the old version. Rollback is therefore very fast. The cost is that you run double infrastructure during the release, and database changes need care, because both versions may use the same database.

**Canary deployment**

A canary release sends only a small percentage of real traffic to the new version first. The name comes from the old practice of taking a canary bird into a coal mine to detect danger early. You watch error rates, response times and other metrics for the canary group. If the numbers look good, you increase the traffic step by step — 5 percent, then 25, then 50, then 100. If errors rise, you stop and send all traffic back to the old version, and only a few users were affected. Canary is slower than blue-green, but it tests the new version with real users in a controlled way.

**Rolling deployment, for comparison**

A third common style is rolling deployment: instances are updated a few at a time, so old and new versions run together during the release. It needs no extra environment, but rollback is slower because updated instances must be changed back one by one. On AWS, CodeDeploy supports blue-green for EC2 and canary and linear (step-by-step) traffic shifting for Lambda and ECS. Application Load Balancer target groups and Route 53 weighted records are often used to control the traffic split.

**Choosing the right strategy**

There is no single best strategy for every team. Blue-green suits applications where a fast, complete rollback matters most and where running a second environment for a short time is affordable. Canary suits large, busy applications where a bug would hurt many users, and where the team has good monitoring to judge the canary group. Rolling suits smaller systems where cost matters and a slower rollback is acceptable. In every case, the strategy only works if monitoring and alarms are in place, because the team must know quickly whether the new version is healthy. A deployment strategy without monitoring is just a slower way to release a bug.

### Real-Life Example

An online shop is preparing a big sale and releases a new checkout page. With a canary release, 5 percent of shoppers see the new checkout first. The team watches the error rate for an hour; it stays normal, so they raise it to 50 percent, then to everyone. If the new checkout had a payment bug, only a few shoppers would have hit it, and the team could roll back before the sale traffic arrived.

### Key Terms

- **Blue-green deployment** — Two identical environments; traffic switches from the old (blue) to the new (green) in one step.
- **Canary deployment** — A small percentage of users gets the new version first, increasing slowly if metrics look good.
- **Rolling deployment** — Instances are updated a few at a time while the rest keep serving traffic.
- **Traffic shifting** — Gradually moving user traffic from the old version to the new version.
- **Rollback** — Returning traffic to the previous version when a release causes problems.
- **Target group** — The set of instances or containers behind a load balancer that receive traffic.
- **Linear deployment** — Shifting traffic in equal steps at fixed time intervals, such as 10 percent every 10 minutes.

### Remember / Exam Point

- Blue-green: two environments, switch all traffic at once, rollback is a fast switch back, but it costs double infrastructure during release.
- Canary: small traffic first, watch metrics, increase slowly; only a few users are affected if the new version is bad.
- Rolling: update instances in batches; no extra environment, but slower rollback.
- CodeDeploy supports blue-green on EC2 and canary/linear shifting for Lambda and ECS.
- Database changes are the hard part of blue-green, because both versions may share one database.
- Monitoring decides whether a canary continues: error rate and latency must stay healthy.

---

## Comparison Tables

### CI vs CD

| Point | CI (Continuous Integration) | CD (Continuous Delivery / Deployment) |
| --- | --- | --- |
| Main job | Build and test every code change | Release the tested software to users |
| Starts when | Code is pushed to the repository | CI passes and an artifact is ready |
| Human step | None | Delivery: manual approval. Deployment: none |
| Main benefit | Bugs are found in minutes, while changes are small | Releases are fast, small and repeatable |
| AWS tools | CodeBuild, GitHub Actions | CodePipeline, CodeDeploy, GitHub Actions |

### CodeBuild vs CodeDeploy vs CodePipeline

| Point | CodeBuild | CodeDeploy | CodePipeline |
| --- | --- | --- | --- |
| Role in pipeline | Builds code, runs tests, makes artifact | Installs the artifact on targets | Moves code through all stages |
| Key file | `buildspec.yml` | `appspec.yml` | Pipeline definition in console or code |
| Runs on | Managed build containers | EC2 (with agent), Lambda, ECS, on-premises | Managed service, no servers |
| Extra feature | Pay per build minute | Blue-green, canary, automatic rollback | Manual approval actions, artifact store in S3 |

### Blue-Green vs Canary vs Rolling

| Point | Blue-Green | Canary | Rolling |
| --- | --- | --- | --- |
| How traffic moves | All at once, blue to green | Small percent first, then increases | Instances updated in batches |
| Users affected by a bad release | All, until switch back | Only the small canary group | Users on updated instances |
| Rollback speed | Very fast (switch back) | Fast (stop shifting) | Slower (change instances back) |
| Extra cost | Double environment during release | Small extra capacity | No extra environment |
| Best for | Fast rollback, tested releases | Risky changes, real-user testing | Simple updates, low cost |

## Week 7 at a Glance

| Video | Topic | One line to remember |
| --- | --- | --- |
| 95. DevOps and CI/CD Concepts | DevOps culture, CI, delivery vs deployment, pipelines | Small, frequent, automated releases beat big, rare, manual ones. |
| 96. AWS CodePipeline and CodeBuild | Pipeline stages, managed builds, buildspec.yml | CodePipeline moves the code; CodeBuild builds and tests it. |
| 97. AWS CodeDeploy and CodeArtifact | Deployment agent, appspec.yml, private packages | CodeDeploy releases safely; CodeArtifact stores your packages. |
| 98. GitHub Actions for AWS | Workflows, jobs, steps, OIDC to AWS | Use OIDC and an IAM role, never stored access keys. |
| 99. Blue-Green and Canary Deployments | Safe release strategies and rollback | Blue-green switches all traffic; canary tests with a few users first. |

## Glossary

- **appspec.yml** — The file that tells CodeDeploy where to copy application files and which scripts to run at each deployment step.
- **Artifact** — The built, packaged output of a build, ready to be deployed.
- **Blue-green deployment** — Running two identical environments and switching all traffic from the old version to the new one.
- **buildspec.yml** — The YAML file that tells CodeBuild which commands to run during a build.
- **Canary deployment** — Releasing a new version to a small percentage of users first, then increasing traffic if metrics stay healthy.
- **CI (Continuous Integration)** — Automatically building and testing every code change pushed to the shared repository.
- **CodeArtifact** — AWS managed private repository for software packages such as npm, PyPI, Maven and NuGet.
- **CodeBuild** — AWS fully managed build service that compiles code, runs tests and produces artifacts.
- **CodeDeploy** — AWS service that automates application deployment to EC2, on-premises servers, Lambda and ECS.
- **CodePipeline** — AWS service that automates the release pipeline of source, build, test and deploy stages.
- **Continuous Delivery** — Every passed change is automatically ready for release, with a manual final approval for production.
- **Continuous Deployment** — Every passed change is automatically released to production with no manual step.
- **DevOps** — A way of working where development and operations share responsibility and automate building, testing and releasing.
- **GitHub Actions** — GitHub's automation service that runs workflows on events like push and pull request.
- **Job** — In GitHub Actions, a set of steps that run together on one runner machine.
- **OIDC (OpenID Connect)** — A method for GitHub Actions to assume an AWS IAM role and receive temporary credentials without stored keys.
- **Pipeline** — The fixed series of automated stages that code passes through from commit to release.
- **Rollback** — Returning to the previous working version when a release causes problems.
- **Rolling deployment** — Updating instances a few at a time while the rest continue serving traffic.
- **Runner** — The virtual machine that executes a GitHub Actions job.
- **Stage** — One group of actions in a pipeline, such as Source, Build or Deploy.
- **Traffic shifting** — Gradually moving user traffic from the old version of an application to the new version.
- **Workflow** — A YAML file in `.github/workflows` that defines a GitHub Actions automation.
