# Week 5 — Docker, ECS, and EKS

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 01:01:00 | **Videos:** 5

This week is about containers. First we learn Docker — what a container is, how images are built, and the basic commands to run containers on our own machine. Then we move to AWS: Amazon ECS, which runs containers the AWS way, and Amazon EKS, which is managed Kubernetes on AWS. The last video joins everything together and shows the full path of deploying a container on AWS, from writing a Dockerfile to running it behind a load balancer. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. Comparison tables are included at the end, along with a Week 5 at a Glance table and a glossary.

## Table of Contents

85. [Docker Fundamentals](https://www.youtube.com/watch?v=iBP-hJYEYjI) — 00:13:44
86. [Docker Images and Containers](https://www.youtube.com/watch?v=kE58teucEmw) — 00:15:30
87. [Amazon ECS Fundamentals](https://www.youtube.com/watch?v=4OK_KMeSXlc) — 00:13:09
88. [Amazon EKS and Kubernetes Basics](https://www.youtube.com/watch?v=OfQjvjKOOcA) — 00:09:38
89. [Container Deployment on AWS](https://www.youtube.com/watch?v=9lrVf2dz8N0) — 00:08:59

---

## 85. Docker Fundamentals
**Duration:** 00:13:44 | **Video:** https://www.youtube.com/watch?v=iBP-hJYEYjI

### Definition

Docker is a tool that packages an application together with everything it needs — code, libraries, settings, and runtime — into one unit called a **container**. That container then runs the same way on any machine that has Docker: your laptop, your friend's laptop, a test server, or AWS. This video explains the problem Docker solves, what a container really is, how containers are different from virtual machines, and the main parts of Docker.

### In Detail

**The problem: "it works on my machine"**

You build an app on your laptop and it runs perfectly. You deploy it on a server, and it breaks. The reason is usually not your code — it is the environment: a different Python version, a missing library, or a forgotten setting. Before Docker, fixing this meant long setup guides and hoping everyone followed them.

Docker removes this problem by shipping the environment with the app. Instead of saying "install Python 3.11, then these five libraries, then set these settings," you pack all of that inside the container. Whoever runs the container gets exactly the same setup you tested with.

**What is a container?**

A container is a running, isolated copy of an application. Isolated means the app inside thinks it has its own little computer: its own file system, its own network, its own processes. But in reality, all containers on a machine share the host machine's operating system kernel. That is the key point — a container does not carry a full operating system inside it, only the app and the files it needs.

Because of this, containers are small (often tens or hundreds of MB, not GBs), they start in seconds, and you can run many of them on one machine without wasting resources.

**Container vs virtual machine**

A virtual machine (VM), like an EC2 instance, is a full computer inside a computer, with its own operating system and kernel. It reserves CPU and RAM even when idle, and starting it takes minutes.

A container shares the host kernel and only packages the app layer, so it starts in seconds. The trade-off is isolation: a VM is more strongly separated, while containers share the kernel. For most applications, containers win on speed and cost, which is why modern cloud work uses them so much.

**The main parts of Docker**

Docker has a few pieces you should know by name:

- **Docker Engine** — the software installed on your machine that actually builds and runs containers.
- **Docker client** — the `docker` command you type in the terminal. It talks to the Engine and tells it what to do.
- **Image** — a read-only template that contains the app and its environment. You build an image once and run containers from it.
- **Container** — a running instance of an image. One image can create many containers.
- **Registry** — a storage place for images, like Docker Hub. You push your image there and pull it on another machine. On AWS, the registry is Amazon ECR, which comes in later videos.

**Basic commands to try**

After installing Docker, these are the first commands everyone runs:

```bash
docker --version          # check Docker is installed
docker run hello-world    # download and run a test container
docker images             # list images on your machine
docker ps                 # list running containers
docker ps -a              # list all containers, including stopped ones
```

The `hello-world` container is a small test. If it prints a welcome message, Docker is working correctly on your machine.

**Why containers matter in cloud**

In Week 1 we launched EC2 instances and installed things manually. That works, but it is slow to repeat and easy to get wrong. With containers, you build the image once and run the same thing everywhere — local machine, testing, and production on AWS. Need more capacity? Run more copies of the same container. ECS and EKS, covered in this week, exist to run and manage these containers for you.

### Real-Life Example

A student builds a web app for a class project. On his laptop it works, but on the university lab PC it fails because of an older Node.js version. With Docker, he shares one image, and the lab PC, his friend's laptop, and later an AWS server all run the same thing. No setup guide, no version fights.

### Key Terms

- **Docker** — A tool to package an application with its environment into a container and run it anywhere.
- **Container** — A running, isolated instance of an application, sharing the host machine's kernel.
- **Image** — A read-only template used to create containers.
- **Virtual machine (VM)** — A full virtual computer with its own operating system, heavier than a container.
- **Kernel** — The core part of an operating system that talks to the hardware.
- **Docker Engine** — The background software that builds and runs containers.
- **Registry** — A place to store and share images, such as Docker Hub or Amazon ECR.
- **Docker Hub** — The public registry where ready-made images (nginx, mysql, python, etc.) are available.

### Remember / Exam Point

- Docker solves the "it works on my machine" problem by packaging the app with its environment.
- A container shares the host kernel; a VM has its own full operating system.
- Containers are smaller, start in seconds, and use fewer resources than VMs.
- Image = template, container = running instance of that image.
- Docker Engine runs containers, the `docker` command is the client, and a registry stores images.
- `docker run hello-world` is the standard test that Docker is installed correctly.

---

## 86. Docker Images and Containers
**Duration:** 00:15:30 | **Video:** https://www.youtube.com/watch?v=kE58teucEmw

### Definition

This video goes one level deeper into the two most important Docker ideas: **images** and **containers**. An image is built from a text file called a **Dockerfile**, it is made of layers, and it never changes once built. A container is created from that image, runs for some time, and can be stopped, restarted, and deleted. Understanding this difference clearly makes everything else in Docker easy.

### In Detail

**The Dockerfile**

A Dockerfile is a simple text file with step-by-step instructions to build an image. Each line is one instruction. A basic example for a Python app looks like this:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python", "app.py"]
```

- `FROM` — the base image to start from, for example an official Python image.
- `WORKDIR` — the working folder inside the container.
- `COPY` — copy files from your machine into the image.
- `RUN` — run a command while building, like installing libraries.
- `EXPOSE` — tell Docker which port the app listens on.
- `CMD` — the command that runs when a container starts.

You build the image with one command, and give it a name and a tag (version):

```bash
docker build -t myapp:1.0 .
```

Here `myapp` is the image name, `1.0` is the tag, and `.` means "use the Dockerfile in this folder."

**Images are made of layers**

Every instruction in the Dockerfile creates one **layer** in the image. Layers are cached. If you change only your app code and rebuild, Docker reuses the earlier layers (like the Python base and installed libraries) and only rebuilds the changed part. This makes rebuilds fast. It also means the order of instructions matters: put things that change rarely (installing libraries) before things that change often (copying your code), so the cache is used well.

**Running containers**

To run a container from an image:

```bash
docker run -d -p 8080:5000 --name myapp-container myapp:1.0
```

- `-d` runs it in the background (detached mode).
- `-p 8080:5000` maps port 8080 on your machine to port 5000 inside the container, so you can open the app at `localhost:8080`.
- `--name` gives the container a friendly name.

Other daily commands:

```bash
docker ps                    # running containers
docker logs myapp-container  # see the app's output/logs
docker stop myapp-container  # stop the container
docker start myapp-container # start it again
docker rm myapp-container    # delete the container
docker rmi myapp:1.0         # delete the image
docker exec -it myapp-container bash   # open a shell inside the container
```

**Container life cycle**

A container is created, then running, then stopped, and finally removed. Stopping a container does not delete it — you can start it again. Removing it deletes that copy, but the image stays, so you can create a fresh container any time. This is the normal way of working: containers are disposable, images are the permanent thing you keep and share.

**Data inside containers**

By default, files created inside a container disappear when the container is removed. For data that must survive — like a database's files — Docker uses **volumes**, which store data outside the container on the host machine:

```bash
docker run -d -v mydata:/var/lib/mysql mysql
```

Here `mydata` is a named volume. Even if the container is deleted and recreated, the database files remain in the volume.

**Environment variables**

Settings like passwords or database addresses should not be written inside the image. They are passed when the container starts, using `-e`:

```bash
docker run -d -e DB_HOST=mydb.example.com myapp:1.0
```

This way the same image can run in testing and production with different settings.

**Sharing images**

To share an image, you push it to a registry and pull it on the other side:

```bash
docker push username/myapp:1.0
docker pull username/myapp:1.0
```

On AWS, Amazon ECR is the private registry used with ECS and EKS.

### Real-Life Example

Think of an image like a recipe plus a sealed pack of ingredients, and a container like the cooked dish. The recipe (Dockerfile) and pack (image) stay the same, and you can cook many dishes (containers) from it. If one dish is finished, you throw it away and cook a fresh one from the same pack. You never edit the pack itself — if the recipe changes, you make a new version of the pack with a new tag.

### Key Terms

- **Dockerfile** — A text file with instructions to build an image.
- **Layer** — One step of an image; layers are cached and reused in rebuilds.
- **Tag** — The version label of an image, like `myapp:1.0`.
- **Detached mode (`-d`)** — Running a container in the background.
- **Port mapping (`-p`)** — Connecting a port on your machine to a port inside the container.
- **Volume** — Storage outside the container, so data survives when the container is removed.
- **Environment variable** — A setting passed to the container at start time, using `-e`.
- **Base image** — The starting image in a Dockerfile, named in the `FROM` line.

### Remember / Exam Point

- A Dockerfile builds an image; an image creates containers. One image, many containers.
- Each Dockerfile instruction is a layer, and layers are cached — order instructions from rarely-changing to often-changing.
- `docker build -t name:tag .` builds, `docker run -d -p host:container` runs in the background with port mapping.
- Containers are disposable; important data must go in a volume or it is lost on removal.
- Pass settings with environment variables, never hard-code secrets in the image.
- `docker ps`, `docker logs`, `docker stop`, `docker rm`, and `docker exec` are the daily-use commands.

---

## 87. Amazon ECS Fundamentals
**Duration:** 00:13:09 | **Video:** https://www.youtube.com/watch?v=4OK_KMeSXlc

### Definition

Amazon ECS (Elastic Container Service) is AWS's own service for running Docker containers. Instead of launching EC2 instances yourself, installing Docker, and starting containers by hand, you tell ECS what to run and how many copies you want, and ECS runs them, restarts them if they fail, and scales them when needed. This video covers the main ECS parts — cluster, task definition, task, and service — and the two ways containers can run: Fargate and EC2.

### In Detail

**Why not just run Docker on EC2?**

You can run Docker manually on EC2 for learning, but real work brings problems: What if the instance crashes at night? Who restarts the container? What if you suddenly need ten copies instead of two, or a new version must replace the old one without downtime? ECS handles all of this. It is a **container orchestrator** — a manager that keeps the right number of containers running.

**The main parts of ECS**

- **Cluster** — a logical group where your containers run. Think of it as the boundary for one application or one environment, like `myapp-cluster`.
- **Task definition** — a blueprint, written in JSON, that describes how to run a container: which image to use, how much CPU and memory, which ports, environment variables, and logging. It is like a recipe card for ECS.
- **Task** — one running copy created from a task definition. If the task definition is the recipe, the task is one cooked dish.
- **Service** — keeps a desired number of tasks running at all times. If you ask for 3 tasks and one crashes, the service starts a new one automatically. The service also connects tasks to a load balancer and handles rolling updates when you deploy a new version.

**Where do the images come from?**

ECS pulls container images from a registry, normally **Amazon ECR** (Elastic Container Registry), AWS's private Docker registry. The normal flow is: build the image on your machine, push it to ECR, then ECS pulls it from ECR when starting tasks. ECR is private by default, so only your account can pull your images.

**Fargate vs EC2 launch type**

ECS gives two choices for where tasks actually run:

- **AWS Fargate** — serverless. You do not manage any servers. You only say how much CPU and memory each task needs, and AWS runs it. You pay for the resources your tasks use. This is the easier option and the best starting point for most students and small teams.
- **EC2 launch type** — your tasks run on EC2 instances that you manage inside the cluster. You control the instance types and can sometimes save money at large scale, but you also patch, scale, and look after those instances yourself.

For learning and most real projects, Fargate is the recommended default because there is no server management.

**Networking and load balancing**

Each Fargate task gets its own IP address inside your VPC, and security groups control who can reach it. For a web app, an **Application Load Balancer (ALB)** sits in front of the service, spreads traffic across healthy tasks, and stops sending traffic to any task that fails its health check.

**Scaling and updates**

An ECS service can scale automatically — for example, add tasks when CPU usage goes above 70% and remove them when traffic falls. When you deploy a new image version, ECS does a rolling update: it starts tasks with the new version, waits until they are healthy, then stops the old ones. Users see no downtime.

**IAM roles in ECS**

Two roles matter. The **task execution role** lets ECS pull the image from ECR and write logs to CloudWatch. The **task role** gives the application inside the container permission to call AWS services, like reading from S3 or DynamoDB. Keeping these separate is good security practice: the app gets only the permissions it needs.

### Real-Life Example

A small online store runs its website as a container. With ECS on Fargate, the owner asks for 2 tasks behind a load balancer. During a sale, traffic grows, so the service scales to 6 tasks automatically, and scales back down at night. One evening a task crashes, but the service replaces it within a minute and customers never notice. The owner never logs in to a server or restarts anything by hand.

### Key Terms

- **ECS (Elastic Container Service)** — AWS's managed service for running Docker containers.
- **Cluster** — A logical group in ECS where tasks run.
- **Task definition** — The JSON blueprint describing a container: image, CPU, memory, ports, environment.
- **Task** — One running copy created from a task definition.
- **Service** — Keeps the desired number of tasks running and replaces failed ones.
- **Fargate** — The serverless way to run ECS tasks without managing servers.
- **ECR (Elastic Container Registry)** — AWS's private registry for storing Docker images.
- **Container orchestrator** — A system that schedules, runs, restarts, and scales containers automatically.

### Remember / Exam Point

- ECS is AWS's own container orchestrator; it runs, restarts, and scales your containers.
- Cluster = where tasks run, task definition = blueprint, task = running copy, service = keeps the desired count.
- Images are normally stored in Amazon ECR and pulled by ECS.
- Fargate = serverless, no servers to manage; EC2 launch type = your own instances in the cluster.
- An ALB in front of the service spreads traffic and health-checks tasks.
- Task execution role is for ECS (pull image, write logs); task role is for the app's own AWS permissions.

---

## 88. Amazon EKS and Kubernetes Basics
**Duration:** 00:09:38 | **Video:** https://www.youtube.com/watch?v=OfQjvjKOOcA

### Definition

Kubernetes is the most popular open-source system for running containers at scale, and **Amazon EKS** (Elastic Kubernetes Service) is AWS's managed version of it. With EKS, AWS runs the Kubernetes control plane for you, and you run your containers on worker nodes. This video explains the basic Kubernetes ideas — pods, deployments, and services — and when EKS makes sense compared to ECS.

### In Detail

**What is Kubernetes?**

Kubernetes, often written as **K8s**, was created by Google and is now used by companies all over the world. Like ECS, it is a container orchestrator: you describe the state you want — for example, "run 3 copies of my app" — and Kubernetes continuously works to make reality match that description. If a copy crashes, it starts a new one. If a server dies, it moves the work to another server.

The big difference from ECS is that Kubernetes is not tied to AWS. The same Kubernetes skills and configuration files work on AWS, on other clouds, and on your own servers. That portability is why many large companies standardize on it.

**Control plane and worker nodes**

A Kubernetes cluster has two parts:

- **Control plane** — the brain of the cluster. It decides where containers run, watches their health, and stores the cluster's state. In EKS, AWS manages this part for you, spread across Availability Zones for high availability.
- **Worker nodes** — the machines (usually EC2 instances) where your containers actually run. You can manage these nodes yourself, use EKS managed node groups, or use Fargate so AWS manages the compute too.

**Pods, deployments, and services**

Three objects cover most of what a beginner needs:

- **Pod** — the smallest unit in Kubernetes. A pod usually holds one container (sometimes a few that must work closely together). Pods are temporary; they can be deleted and recreated at any time, so you never rely on a single pod staying alive.
- **Deployment** — manages pods for an application. You tell the deployment how many copies (replicas) you want and which image to use. It creates the pods, replaces failed ones, and performs rolling updates when you change the image version.
- **Service** — gives pods a stable network address. Pods come and go and their IPs change, but the service name stays the same, so other apps can always reach your app through the service. A service of type LoadBalancer creates an AWS load balancer for outside traffic.

You describe these objects in YAML files and apply them with the `kubectl` command-line tool:

```bash
kubectl apply -f deployment.yaml   # create or update from a YAML file
kubectl get pods                   # list pods and their status
kubectl get services               # list services
kubectl logs <pod-name>            # see a pod's logs
```

**ECS vs EKS — which one to choose?**

ECS is simpler. It is fully AWS-native, has fewer concepts, and is quicker to learn. If your app will stay on AWS and your team is small, ECS on Fargate is usually enough.

EKS is the choice when you need Kubernetes itself: your company already uses Kubernetes, you want portability across clouds, or you need the large Kubernetes ecosystem of tools. The cost is more complexity — more concepts to learn and more moving parts to manage.

A simple rule: start with ECS for simplicity; choose EKS when there is a clear Kubernetes requirement.

**Cost note**

EKS charges a small hourly fee for the cluster control plane, plus the cost of the worker nodes or Fargate tasks. ECS has no extra charge for the service itself — you pay only for the compute your tasks use. For student projects, this makes ECS on Fargate the cheaper and simpler place to practice.

### Real-Life Example

A software company runs its platform on Kubernetes in its own data center and wants to move to AWS without rewriting everything. With EKS, the same deployment YAML files work almost unchanged, and the team's existing Kubernetes skills still apply. A small startup with no Kubernetes history would make the opposite choice: ECS on Fargate, because it gets containers running with much less to learn and manage.

### Key Terms

- **Kubernetes (K8s)** — The popular open-source container orchestrator, not tied to any one cloud.
- **EKS (Elastic Kubernetes Service)** — AWS's managed Kubernetes; AWS runs the control plane.
- **Control plane** — The brain of a Kubernetes cluster that schedules and watches containers.
- **Worker node** — A machine where pods actually run.
- **Pod** — The smallest Kubernetes unit, usually containing one container.
- **Deployment** — Keeps the desired number of pod replicas running and handles rolling updates.
- **Service (Kubernetes)** — A stable network address in front of changing pods.
- **kubectl** — The command-line tool used to control a Kubernetes cluster.

### Remember / Exam Point

- Kubernetes is open-source and portable; EKS is managed Kubernetes on AWS.
- In EKS, AWS manages the control plane; you manage worker nodes (or use Fargate).
- Pod = smallest unit, Deployment = keeps replicas running, Service = stable address for pods.
- `kubectl apply -f file.yaml` creates/updates objects; `kubectl get pods` checks status.
- ECS is simpler and AWS-only; EKS fits teams that need Kubernetes or portability.
- EKS has a cluster fee plus node costs; ECS itself has no extra service charge.

---

## 89. Container Deployment on AWS
**Duration:** 00:08:59 | **Video:** https://www.youtube.com/watch?v=9lrVf2dz8N0

### Definition

This video joins the whole week together: taking an application from your laptop to running on AWS as a container. The path is always the same — write a Dockerfile, build the image, push it to Amazon ECR, then run it with ECS (or EKS) behind a load balancer, with logs, scaling, and security set up properly. Once you understand this flow, you can deploy almost any containerized app on AWS.

### In Detail

**Step 1: Containerize the app**

Everything starts with a Dockerfile in your project, as covered in video 86. Build and test the image locally first:

```bash
docker build -t myapp:1.0 .
docker run -d -p 8080:5000 myapp:1.0
```

Open the app in your browser and confirm it works. Never deploy an image you have not run locally — most deployment problems are really local problems that were not tested.

**Step 2: Push the image to Amazon ECR**

Create a repository in ECR, log Docker in to it, tag your image with the ECR address, and push:

```bash
aws ecr create-repository --repository-name myapp
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
docker tag myapp:1.0 <account-id>.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
```

ECR is private, so only your AWS account can pull the image. Use clear version tags like `1.0`, `1.1` instead of always using `latest`, so you always know exactly which version is running and can roll back if needed.

**Step 3: Create the ECS cluster and task definition**

Create an ECS cluster, then a task definition that points to your ECR image and sets CPU, memory, the container port, environment variables, and CloudWatch logging. For Fargate, a small app might start with 0.25 vCPU and 512 MB of memory, and you increase it only if monitoring shows it is needed.

**Step 4: Create the service with a load balancer**

Create an ECS service from the task definition, choose Fargate, set the desired number of tasks (for example 2, spread across Availability Zones), and attach an Application Load Balancer. The load balancer gives users one stable address, health-checks each task, and only sends traffic to healthy ones. Security groups should allow traffic to the tasks only from the load balancer, not directly from the internet.

**Step 5: Configuration, secrets, and permissions**

Pass normal settings as environment variables in the task definition. Pass secrets — database passwords, API keys — from AWS Secrets Manager or Systems Manager Parameter Store, never baked into the image. Give the task role only the AWS permissions the app needs, such as reading one S3 bucket. This follows the least-privilege rule from the IAM week.

**Step 6: Logs, monitoring, and scaling**

Send container logs to CloudWatch Logs so you can debug problems after deployment. Watch CPU and memory in CloudWatch, and set up auto scaling on the service — for example, scale out when average CPU passes 70%. Add alarms so you know when tasks are failing instead of hearing it from users.

**Step 7: Updating and rolling back**

To deploy a new version, build a new image with a new tag, push it to ECR, create a new revision of the task definition, and update the service. ECS performs a rolling update with no downtime. If the new version has a bug, update the service back to the previous task definition revision — rollback is just pointing to the old, known-good version.

**The same flow on EKS**

On EKS the steps are similar: push the image to ECR, update the tag in your deployment YAML, and run `kubectl apply`. The tools differ, but the idea — image in a registry, orchestrator runs copies, load balancer in front — is identical.

**Cleaning up**

For practice projects, delete the service, cluster, load balancer, and old ECR images when you finish — they cost money every hour, even when nobody is using the app.

### Real-Life Example

A student finishes a Flask API for his portfolio. He tests the container on his laptop, pushes the image to ECR, and creates an ECS Fargate service with 2 tasks behind a load balancer, then shares that link on his portfolio. A week later he pushes version 1.1 and updates the service — the new version goes live with no downtime, and the old one is still there for rollback.

### Key Terms

- **ECR repository** — A private storage place in AWS for one application's Docker images.
- **Image tag** — The version label of an image; clear tags make rollback easy.
- **Rolling update** — Replacing old tasks/pods with new ones gradually, with no downtime.
- **Health check** — A regular test by the load balancer to confirm a task is working.
- **Secrets Manager** — AWS service for storing passwords and API keys safely.
- **Auto scaling (ECS)** — Automatically changing the number of tasks based on load, like CPU usage.
- **Rollback** — Returning to a previous working version when a new deployment has problems.
- **CloudWatch Logs** — AWS service where container logs are collected for debugging.

### Remember / Exam Point

- The deployment flow: Dockerfile → build → test locally → push to ECR → task definition → ECS service → load balancer.
- Always test the image locally before deploying it.
- Use version tags, not only `latest`, so you know what is running and can roll back.
- Secrets come from Secrets Manager or Parameter Store, never from inside the image.
- Tasks should accept traffic only from the load balancer's security group.
- Logs go to CloudWatch; auto scaling adjusts task count with load.
- Delete practice resources (service, load balancer, images) to stop hourly costs.

---

## Comparison Tables

### Virtual Machine vs Container

| Point | Virtual Machine | Container |
| --- | --- | --- |
| Operating system | Own full OS and kernel | Shares the host kernel |
| Size | GBs | Usually MBs |
| Start time | Minutes | Seconds |
| Resource use | Reserves CPU/RAM even when idle | Uses only what the app needs |
| Isolation | Stronger (separate OS) | Good, but kernel is shared |
| Example | EC2 instance | Docker container on ECS/EKS |

### Docker Image vs Container

| Point | Image | Container |
| --- | --- | --- |
| What it is | Read-only template | Running instance of an image |
| Created by | `docker build` from a Dockerfile | `docker run` from an image |
| Changes | Never changes; new version = new tag | Can be stopped, restarted, removed |
| Count | One image | Many containers from one image |
| Stored in | Registry (Docker Hub, ECR) | Runs on a machine/cluster |
| Data | Contains app + environment | Runtime data is lost on removal unless a volume is used |

### ECS vs EKS

| Point | Amazon ECS | Amazon EKS |
| --- | --- | --- |
| What it is | AWS's own container orchestrator | Managed Kubernetes on AWS |
| Portability | AWS only | Kubernetes works on any cloud/on-premises |
| Complexity | Simpler, fewer concepts | More concepts to learn and manage |
| Control plane | Fully managed by AWS | Managed by AWS; you manage nodes or use Fargate |
| Extra charge | No charge for ECS itself | Hourly cluster fee plus node/Fargate cost |
| Best for | Most AWS apps, small teams, beginners | Teams already using Kubernetes, portability needs |

### ECS Fargate vs EC2 Launch Type

| Point | Fargate | EC2 Launch Type |
| --- | --- | --- |
| Servers | None to manage (serverless) | You manage EC2 instances in the cluster |
| You choose | CPU and memory per task | Instance types and cluster capacity |
| Patching/scaling of hosts | AWS handles it | Your responsibility |
| Cost style | Pay for task CPU/memory used | Pay for instances, busy or idle |
| Best for | Most apps, learning, small teams | Large scale, special instance needs, cost tuning |

---

## Week 5 at a Glance

| Video | Main idea | Remember this |
| --- | --- | --- |
| 85. Docker Fundamentals | Why containers exist and how they differ from VMs | Docker packages the app with its environment; containers share the host kernel and start in seconds. |
| 86. Docker Images and Containers | Dockerfile, layers, running and managing containers | Image = template, container = running copy; use volumes for data and `-e` for settings. |
| 87. Amazon ECS Fundamentals | Running containers the AWS way | Cluster, task definition, task, service; Fargate is serverless, images live in ECR. |
| 88. Amazon EKS and Kubernetes Basics | Managed Kubernetes on AWS | Pod, Deployment, Service; EKS for Kubernetes/portability, ECS for simplicity. |
| 89. Container Deployment on AWS | Full path from laptop to AWS | Build → test → push to ECR → ECS service + load balancer → logs, scaling, rollback. |

## Glossary

- **Application Load Balancer (ALB)** — An AWS load balancer that spreads web traffic across healthy tasks or pods and health-checks them.
- **Base image** — The starting image named in the `FROM` line of a Dockerfile, such as `python:3.11-slim`.
- **Cluster** — A logical group where containers run, in both ECS and Kubernetes.
- **Container** — A running, isolated instance of an application that shares the host machine's kernel.
- **Container orchestrator** — A system like ECS or Kubernetes that schedules, restarts, and scales containers automatically.
- **Control plane** — The brain of a Kubernetes cluster; in EKS it is managed by AWS.
- **Deployment (Kubernetes)** — An object that keeps the desired number of pod replicas running and handles rolling updates.
- **Docker** — A tool to package an application with its environment into a container and run it anywhere.
- **Docker Engine** — The background software on a machine that builds and runs containers.
- **Docker Hub** — The public registry for ready-made Docker images.
- **Dockerfile** — A text file with step-by-step instructions to build an image.
- **ECR (Elastic Container Registry)** — AWS's private registry for storing Docker images.
- **ECS (Elastic Container Service)** — AWS's own managed service for running Docker containers.
- **EKS (Elastic Kubernetes Service)** — AWS's managed Kubernetes service.
- **Environment variable** — A setting passed to a container at start time, instead of being written inside the image.
- **Fargate** — The serverless compute option for ECS and EKS; you pay for task CPU/memory and manage no servers.
- **Health check** — A regular test that confirms a task or pod is working before it receives traffic.
- **Image** — A read-only template, built in layers, used to create containers.
- **Kernel** — The core of an operating system that talks to the hardware; containers share the host kernel.
- **kubectl** — The command-line tool for controlling a Kubernetes cluster.
- **Kubernetes (K8s)** — The popular open-source container orchestrator, portable across clouds.
- **Layer** — One step of a Docker image; layers are cached and reused when rebuilding.
- **Pod** — The smallest unit in Kubernetes, usually containing one container.
- **Port mapping** — Connecting a port on the host machine to a port inside a container, using `-p`.
- **Registry** — A service that stores and shares Docker images, such as Docker Hub or Amazon ECR.
- **Rolling update** — Gradually replacing old tasks/pods with new ones so there is no downtime.
- **Service (ECS)** — Keeps the desired number of ECS tasks running and replaces failed ones.
- **Service (Kubernetes)** — A stable network address in front of pods whose IPs keep changing.
- **Tag** — The version label of an image, such as `myapp:1.0`.
- **Task** — One running copy created from an ECS task definition.
- **Task definition** — The JSON blueprint in ECS describing a container's image, CPU, memory, ports, and settings.
- **Task execution role** — The IAM role ECS uses to pull images from ECR and write logs to CloudWatch.
- **Task role** — The IAM role that gives the application inside a container its AWS permissions.
- **Virtual machine (VM)** — A full virtual computer with its own operating system, heavier than a container.
- **Volume** — Docker storage outside a container, so data survives when the container is removed.
- **Worker node** — A machine in a Kubernetes cluster where pods actually run.
