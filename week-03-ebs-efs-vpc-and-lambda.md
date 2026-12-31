# Week 3 — EBS, EFS, VPC, and Lambda

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 03:26:02 | **Videos:** 20

This file covers the third week of the course in detail: EBS volume management, Amazon EFS, the full VPC topic (fundamentals, IP addressing and CIDR, public and private subnets, Internet Gateway and NAT Gateway, route tables, creating a custom VPC, launching instances in a VPC, Security Groups vs Network ACLs, VPC Peering and Endpoints), and AWS Lambda. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. Comparison tables are included where they help, and the file ends with a Week 3 at a Glance table and a glossary of the week's terms.

## Table of Contents

55. [EBS Volume Management](https://www.youtube.com/watch?v=aUOL0JZo95Q) — 00:12:45
56. [Amazon EFS Overview](https://www.youtube.com/watch?v=D4cLfbu9hcw) — 00:09:18
57. [EFS Console Lab](https://www.youtube.com/watch?v=YpM6p3H0v6o) — 00:14:27
58. [VPC Fundamentals Part I](https://www.youtube.com/watch?v=5cEcCLpMuVw) — 00:08:49
59. [VPC Fundamentals Part II](https://www.youtube.com/watch?v=83W0YE1OtdA) — 00:09:43
60. [IP Addressing and CIDR Notation](https://www.youtube.com/watch?v=csWlLIHwrio) — 00:17:44
61. [Public and Private Subnets Part I](https://www.youtube.com/watch?v=ZN0adU7v3rQ) — 00:06:46
62. [Public and Private Subnets Part II](https://www.youtube.com/watch?v=DPfJe0QPHzU) — 00:05:48
63. [Internet Gateway and NAT Gateway Part I](https://www.youtube.com/watch?v=bQ6wFhW3uC0) — 00:09:31
64. [Internet Gateway and NAT Gateway Part II](https://www.youtube.com/watch?v=doggkDq678E) — 00:09:00
65. [Route Tables and Traffic Control](https://www.youtube.com/watch?v=5n_JS0EyUEM) — 00:08:41
66. [Creating Custom VPC Part I](https://www.youtube.com/watch?v=aaugpQ3vczI) — 00:09:45
67. [Creating Custom VPC Part II](https://www.youtube.com/watch?v=u6nLp79jYzM) — 00:07:36
68. [Launching Instances in VPC Part I](https://www.youtube.com/watch?v=7it9WmS0qkw) — 00:07:27
69. [Launching Instances in VPC Part II](https://www.youtube.com/watch?v=FywFSPD-WgY) — 00:18:03
70. [Security Groups vs Network ACLs](https://www.youtube.com/watch?v=cw6F25IL5QA) — 00:12:02
71. [VPC Peering and Endpoints Part I](https://www.youtube.com/watch?v=MHyXmR2gkEQ) — 00:09:53
72. [VPC Peering and Endpoints Part II](https://www.youtube.com/watch?v=TwCMnxkMfvA) — 00:10:48
73. [AWS Lambda Fundamentals](https://www.youtube.com/watch?v=BFQ-NJGIOzM) — 00:10:16
74. [Lambda Triggers and Use Cases](https://www.youtube.com/watch?v=zcFCuGCGDGQ) — 00:07:40

---

## 55. EBS Volume Management
**Duration:** 00:12:45 | **Video:** https://www.youtube.com/watch?v=aUOL0JZo95Q

### Definition

Amazon EBS (Elastic Block Store) is the hard-disk service for EC2. An EBS volume is a virtual disk that you attach to an EC2 instance, and the instance uses it like a normal hard drive for the operating system, applications and data. In Week 2 we studied the volume types. This video is about managing a volume in real life: creating it, attaching it, using it inside Linux, making it bigger, taking a snapshot of it, and removing it safely when it is not needed.

### In Detail

**Creating a volume**

In the EC2 console, under Elastic Block Store, you click Volumes and then Create volume. You choose the volume type, for example gp3, the size in GB, and very important, the Availability Zone. An EBS volume lives in one Availability Zone only. It can attach only to an instance in the same Availability Zone. So if your instance is in ap-south-1a, the volume must also be created in ap-south-1a. This is the most common beginner mistake: the volume is created, but it does not appear in the attach list because the zone is different.

You can also turn on encryption at creation time. An encrypted volume protects the data on the disk, and AWS handles the keys through KMS. For most work, encryption should stay on.

**Attaching the volume to an instance**

After creation, select the volume and choose Attach volume. You select the instance and a device name, for example /dev/sdf. AWS may show it inside Linux with a different name, like /dev/xvdf or /dev/nvme1n1 on newer instance types, so after attaching you always check the real name inside the instance.

One normal EBS volume attaches to one instance at a time. There is a special Multi-Attach feature for io2 volumes, but for normal study and normal work, remember: one volume, one instance. If many instances need the same files at the same time, that is the job of EFS, which comes in the next video.

**Making the volume usable in Linux**

Attaching is not enough. A new empty volume has no file system, so Linux cannot store files on it yet. First you check the disks with the `lsblk` command. Then you create a file system, for example `sudo mkfs -t xfs /dev/xvdf`. Be careful here: mkfs erases the disk, so never run it on a volume that already has data.

Next you make a folder, called a mount point, for example `sudo mkdir /data`, and attach the disk to that folder with `sudo mount /dev/xvdf /data`. Now anything saved in /data is saved on the EBS volume. But this mount is lost when the instance restarts. To make it permanent, you add a line in the /etc/fstab file, using the volume UUID from `sudo blkid`, so the disk mounts automatically on every boot.

**Increasing the size of a volume**

A good thing about EBS is that you can increase the size of a volume while it is in use, without stopping the instance in most cases. In the console you select the volume, choose Modify volume, and increase the size or change IOPS and throughput. But AWS only increases the disk. Inside Linux you still have to grow the partition and file system, with tools like `growpart` and then `resize2fs` for ext4 or `xfs_growfs` for XFS. Many students increase the volume in the console and then wonder why `df -h` still shows the old size. The second step inside Linux is the answer.

Remember, you can increase an EBS volume, but you cannot decrease its size directly. If you need a smaller volume, you create a new smaller volume and copy the data.

**Snapshots, detach and delete**

A snapshot is a backup copy of a volume, stored in S3 by AWS. From a snapshot you can create a new volume, even in another Availability Zone, which also solves the zone problem. Snapshots are incremental, so only the changed blocks are saved after the first snapshot, and you pay only for the changed data.

When you terminate an instance, the root volume is deleted by default if Delete on Termination is on, but extra data volumes usually stay and keep charging you. So after practice, always check the Volumes page and delete volumes you do not need. Before deleting, detach the volume first, and unmount it inside Linux so no data is being written at that moment.

### Real-Life Example

A student in Faisalabad runs a small website on EC2 for his final year project. The root disk fills up with uploaded images. Instead of making a new server, he creates a 50 GB gp3 volume in the same Availability Zone, attaches it, formats it, mounts it on /data, and moves the images there. Later the project grows, so he modifies the volume to 100 GB and grows the file system. Before his viva, he takes a snapshot, so even if he breaks something in practice, he can restore the disk from the snapshot.

### Key Terms

- **EBS volume** — A virtual hard disk for an EC2 instance, stored in one Availability Zone.
- **Availability Zone (AZ)** — One data centre location inside an AWS Region. A volume and its instance must be in the same AZ.
- **Attach / detach** — Connecting a volume to an instance, or disconnecting it.
- **Mount point** — The folder in Linux where a disk is connected, for example /data.
- **File system** — The method Linux uses to store files on a disk, for example XFS or ext4.
- **Snapshot** — A backup copy of a volume, from which a new volume can be created.
- **Delete on Termination** — A setting that decides if the volume is deleted when the instance is terminated.
- **IOPS and throughput** — How many read/write operations per second, and how much data per second, a volume can handle.

### Remember / Exam Point

- An EBS volume can attach only to an instance in the same Availability Zone.
- A new volume must be formatted and mounted before Linux can use it, and fstab makes the mount permanent.
- You can increase volume size, but not decrease it directly.
- After increasing size in the console, grow the partition and file system inside the instance.
- A snapshot can create a volume in another AZ, so snapshots are also used to move volumes.
- Unused volumes keep charging money, so delete practice volumes after the lab.

---

## 56. Amazon EFS Overview
**Duration:** 00:09:18 | **Video:** https://www.youtube.com/watch?v=D4cLfbu9hcw

### Definition

Amazon EFS (Elastic File System) is a managed shared file storage service from AWS. It works like a network drive: many EC2 instances can mount the same EFS file system at the same time and read and write the same files. The word elastic means the storage grows and shrinks automatically as you add and remove files. You do not choose a size in advance like EBS.

### In Detail

**The problem EFS solves**

With EBS, one volume normally belongs to one instance. But many applications need shared files. For example, a website running on three EC2 instances behind a load balancer needs the same uploaded images on all three servers. If a user uploads a picture to server one, server two and three must also see it. Copying files between servers again and again is painful and error-prone. EFS solves this: all instances mount one shared file system, so there is only one copy of every file.

**How EFS works**

EFS uses the NFS protocol, the standard network file system protocol of Linux. Because of this, EFS is for Linux instances. Windows instances cannot mount EFS in the normal way; for Windows shared storage AWS has FSx for Windows.

When you create an EFS file system, you choose a VPC. AWS creates mount targets in the Availability Zones of that VPC. A mount target is like a door in each AZ through which instances in that AZ connect to the file system. For good design, there should be a mount target in every AZ where your instances run, so traffic stays inside the AZ.

**Elastic size and storage classes**

You never set the size of EFS. If you store 5 GB, you pay for about 5 GB. If your files grow to 500 GB, EFS grows automatically, and if you delete files, it shrinks. This is very different from EBS, where you pay for the full volume size you created, even if it is mostly empty.

EFS has storage classes. Standard is for files used often. Infrequent Access, called EFS IA, is cheaper for files that are rarely opened, and Archive is even cheaper for files almost never used. With lifecycle policies, EFS can move files to a cheaper class automatically after some days of no access, for example after 30 days.

**Performance modes**

EFS gives two performance modes. General Purpose is the default and is right for most websites and applications, because it gives low latency. Max I/O is for very large numbers of instances working on the same files at the same time, but with higher latency. There are also throughput modes: Bursting, where throughput grows with the size of stored data; Provisioned, where you set throughput yourself; and Elastic, where throughput scales up and down automatically with your workload. For a student lab, the defaults are fine.

**Security of EFS**

EFS is protected in layers. Security groups control which instances can connect to the mount targets, using NFS port 2049. IAM policies can control who can mount and with what permission. EFS also supports encryption at rest with KMS and encryption in transit with TLS. Access points can give an application its own entry point into the file system, with a fixed folder and user identity, which is useful for containers and Lambda.

**EBS, EFS and S3 compared**

These three services confuse every beginner, so fix the difference clearly. EBS is a disk for one instance, in one AZ, and you choose the size. EFS is a shared folder for many Linux instances, across AZs, and the size is automatic. S3 is object storage for files accessed through the internet and APIs, not mounted as a normal disk or folder. If the question says shared file system for many instances, the answer is EFS.

### Real-Life Example

An online academy in Lahore runs its learning website on two EC2 instances so the site stays up if one server fails. Students upload assignment files. With EBS, an assignment uploaded to server one would not exist on server two, and the teacher might open the site on server two and not find the file. With EFS, both servers mount the same file system, so every upload is visible on both servers immediately, and the academy pays only for the storage actually used.

### Key Terms

- **EFS (Elastic File System)** — Managed shared file storage that many Linux instances can mount at the same time.
- **NFS** — Network File System protocol, used by Linux to mount shared folders over a network.
- **Mount target** — The connection point of an EFS file system in one Availability Zone.
- **Elastic storage** — Storage that grows and shrinks automatically with your data.
- **EFS IA / Archive** — Cheaper storage classes for files that are rarely accessed.
- **Lifecycle policy** — A rule that moves files to a cheaper class after some days without access.
- **Access point** — A controlled entry point into EFS for one application, with its own folder and user.
- **Port 2049** — The NFS port that security groups must allow for EFS.

### Remember / Exam Point

- EFS is shared storage: many instances can mount it at the same time. EBS is normally for one instance.
- EFS works with Linux through NFS on port 2049. It is not for Windows.
- EFS size is automatic; you pay for the data stored, not for a fixed disk size.
- Mount targets are created per Availability Zone inside a VPC.
- Shared files for a load-balanced website is the classic EFS use case.
- EBS = disk, EFS = shared folder, S3 = object storage.

---

## 57. EFS Console Lab
**Duration:** 00:14:27 | **Video:** https://www.youtube.com/watch?v=YpM6p3H0v6o

### Definition

This video is the practical side of EFS. In the lab, an EFS file system is created from the AWS console, it is mounted on EC2 instances, and then it is tested that a file created on one instance is visible on another instance. This is the proof that EFS is truly shared storage. The lab also shows the correct way to clean up, because EFS and EC2 both charge money if left running.

### In Detail

**Step 1: Create the file system**

In the AWS console, open Amazon EFS and click Create file system. Give it a name, for example my-efs, and choose the VPC where your EC2 instances are running. The file system and the instances must be in the same VPC, otherwise they cannot talk to each other. Keep the default settings for the lab: General Purpose performance mode and Bursting or Elastic throughput. Encryption stays on.

When the file system is created, AWS automatically creates mount targets in the Availability Zones of the VPC. Each mount target gets a security group. This is the point most students miss: the mount target security group must allow inbound NFS traffic on port 2049 from the EC2 instances. If port 2049 is closed, the mount command will hang and then fail with a timeout, even though everything else looks correct.

**Step 2: Prepare the EC2 instance**

Launch or use an existing Linux EC2 instance in the same VPC. Its security group is the one that should be allowed in the mount target security group. A clean way is: the EFS mount target security group allows port 2049 from the EC2 security group. That way only your instances can connect, not the whole internet.

Connect to the instance with SSH. Then install the EFS helper package. On Amazon Linux the command is `sudo yum install -y amazon-efs-utils`. On Ubuntu, you install the NFS client with `sudo apt install -y nfs-common`. These packages give Linux the tools to mount the network file system.

**Step 3: Mount EFS on the instance**

Create a folder for the mount, for example `sudo mkdir /mnt/efs`. Then mount the file system. With the EFS helper, the command looks like `sudo mount -t efs fs-0123456789abcdef0:/ /mnt/efs`, where the fs-id is your file system ID from the console. Without the helper, you can mount with NFS directly using the mount target DNS name and the nfs4 type.

Check the mount with `df -h`. You should see the EFS file system mounted on /mnt/efs. Now create a test file, for example `echo "hello efs" > /mnt/efs/test.txt`. To make the mount permanent after a restart, add an entry in /etc/fstab, just like we did for EBS, so the instance mounts EFS again on boot.

**Step 4: Test sharing with a second instance**

This is the real test of the lab. Mount the same EFS file system on a second EC2 instance, ideally in another Availability Zone, using the same steps. Then run `cat /mnt/efs/test.txt` on the second instance. The file created on the first instance is already there. Nothing was copied. Both instances are looking at the same shared storage. This is exactly what a load-balanced website needs for uploaded files.

**Step 5: Clean up properly**

After the lab, unmount EFS from the instances, terminate the practice instances if they were made only for this lab, and delete the EFS file system from the console. EFS charges for stored data, and mount targets and instances also cost money while they exist. Deleting in the wrong order gives errors, so first remove the mounts and instances, then delete the file system. Always check the EFS and EC2 pages at the end to confirm nothing is left running.

**Common errors in this lab**

If mount times out, check the security group for port 2049 first. If the instance cannot resolve the EFS DNS name, check that DNS hostnames are enabled in the VPC. If permission is denied when writing a file, check the folder permissions with chmod or chown. Most EFS lab problems are network or permission problems, not EFS itself.

### Real-Life Example

Two students are making a group project, a small photo-sharing website, on two EC2 instances for high availability. In the lab they mount one EFS file system on both instances. One student uploads a photo through the website on instance one, and the other student refreshes the website on instance two and sees the same photo. Their teacher asks how the file reached the second server, and they explain that there is no copying; both servers share one EFS folder.

### Key Terms

- **File system ID** — The ID of an EFS file system, like fs-0123456789abcdef0, used in the mount command.
- **amazon-efs-utils** — The helper package on Amazon Linux for mounting EFS easily.
- **Mount command** — The Linux command that connects a file system to a folder, for example /mnt/efs.
- **df -h** — Linux command to check mounted disks and free space.
- **Security group rule for NFS** — Allowing inbound port 2049 so instances can connect to mount targets.
- **Cleanup** — Deleting lab resources after practice so they stop charging money.

### Remember / Exam Point

- EFS and EC2 must be in the same VPC for mounting.
- Port 2049 must be open in the mount target security group, otherwise mount times out.
- Install amazon-efs-utils on Amazon Linux, or nfs-common on Ubuntu, before mounting.
- The sharing test: a file created on one instance appears on the second instance without copying.
- Add the mount to /etc/fstab so it survives a restart.
- Delete the file system and practice instances after the lab to stop charges.

---

## 58. VPC Fundamentals Part I
**Duration:** 00:08:49 | **Video:** https://www.youtube.com/watch?v=5cEcCLpMuVw

### Definition

A VPC, or Virtual Private Cloud, is your own private network inside AWS. It is a logically isolated section of the AWS cloud where you launch your resources, like EC2 instances and databases, and you control the IP addresses, subnets, routing and security of that network. Almost everything you build on AWS sits inside a VPC, so this is one of the most important topics of the whole course.

### In Detail

**Why a private network is needed**

In the old days, a company had its own office network. Servers inside the office had private IP addresses, the office router connected them to the internet, and a firewall decided what traffic could come in and go out. A VPC is the same office network, but built inside AWS. Your instances get private IP addresses from a range you choose. Other AWS customers cannot see or enter your VPC. It is your own separated space in a shared cloud.

Without a VPC, your servers would sit on a shared public network with no control. With a VPC, you decide the network design: which resources face the internet, which stay hidden, and how traffic moves between them.

**A VPC belongs to one Region**

A VPC is created in one AWS Region, for example ap-south-1 (Mumbai). Inside that Region, the VPC spreads across the Availability Zones of the Region through subnets. So a VPC is regional, but a subnet is in one AZ. If you want resources in another Region, you create another VPC there and, if needed, connect the two VPCs later with VPC peering.

**The CIDR block: your IP range**

When you create a VPC, you give it a CIDR block, which is a range of private IP addresses, for example 10.0.0.0/16. This range is the total address space of your network. Every instance inside the VPC gets a private IP from this range. The CIDR topic is explained in detail in video 60, but for now remember: /16 is a big range with 65,536 addresses, and it is the most common choice for a VPC. The CIDR of a VPC cannot overlap with a network you want to connect to later, so it should be planned, not guessed.

**Default VPC and custom VPC**

Every AWS account gets a default VPC in each Region, ready-made, with a default subnet in each AZ, an internet gateway already attached, and public IPs given automatically. It is made so beginners can launch an instance quickly without learning networking first. For learning and for real projects, you create your own custom VPC, where you design the subnets, routes and security yourself. In interviews, they almost always ask about custom VPC design, not the default VPC.

**Main parts of a VPC**

A VPC is not one thing; it is a group of parts working together. Subnets divide the VPC into smaller networks inside AZs. Route tables decide where traffic goes. An internet gateway connects the VPC to the internet. A NAT gateway lets private resources reach the internet without being reachable from it. Security groups act as a firewall for instances, and network ACLs act as a firewall for subnets. The next videos take these parts one by one: subnets in 61 and 62, gateways in 63 and 64, and route tables after that.

**Other VPC settings**

A VPC has DNS settings. Enable DNS hostnames gives instances public DNS names, and DNS resolution lets instances resolve names using the Amazon DNS server. EFS mounting and many other things depend on DNS working inside the VPC. A VPC can also have IPv6 addresses in addition to IPv4, and a tenancy setting that decides if instances run on shared hardware or dedicated hardware. For normal work, default tenancy is used.

### Real-Life Example

Think of a housing society in Islamabad. The society boundary wall is the VPC. Inside, there are streets and blocks, which are subnets. Each house has its own address inside the society, which is the private IP. The main gate connects the society to the city roads, which is the internet gateway. Guards at the gate and at each house decide who can enter, like security groups and ACLs. Another society next door is another VPC; people cannot walk between them unless a connecting road is built, which is VPC peering.

### Key Terms

- **VPC (Virtual Private Cloud)** — Your own isolated private network inside AWS.
- **Region** — A geographical area with multiple Availability Zones. A VPC lives in one Region.
- **CIDR block** — The range of private IP addresses of the VPC, for example 10.0.0.0/16.
- **Subnet** — A smaller part of the VPC inside one Availability Zone.
- **Default VPC** — The ready-made VPC AWS gives in every Region for quick starts.
- **Custom VPC** — A VPC you design yourself with your own subnets and routing.
- **Private IP** — The internal address of a resource inside the VPC, not reachable from the internet directly.

### Remember / Exam Point

- A VPC is a logically isolated private network inside one AWS Region.
- You choose the CIDR block, and all private IPs inside come from that range.
- A VPC is regional; a subnet is inside one Availability Zone.
- The default VPC is for quick starts; real design questions are about custom VPCs.
- Main VPC parts: subnets, route tables, internet gateway, NAT gateway, security groups, network ACLs.
- Other customers cannot access your VPC; it is separated from their networks.

---

## 59. VPC Fundamentals Part II
**Duration:** 00:09:43 | **Video:** https://www.youtube.com/watch?v=83W0YE1OtdA

### Definition

Part I introduced what a VPC is. Part II goes inside it and explains the building blocks: subnets, route tables, internet gateway, NAT gateway, security groups and network ACLs, and how traffic actually flows through them. If Part I was the map of the city, Part II is how the roads and gates of that city work.

### In Detail

**Subnets: dividing the VPC**

A subnet is a range of IP addresses inside the VPC, placed in one Availability Zone. For example, from a 10.0.0.0/16 VPC, you can make subnet 10.0.1.0/24 in AZ-a and 10.0.2.0/24 in AZ-b. Resources are always launched into a subnet, never directly into the VPC. To make an application highly available, you place resources in subnets of different AZs, so if one AZ has a problem, the other keeps working. Subnets are of two kinds, public and private, which are explained fully in the next two videos.

**Route tables: the traffic directions**

Every subnet is associated with a route table. A route table is a list of rules that says: traffic for this destination goes to that target. For example, traffic for 10.0.0.0/16 stays local inside the VPC, and traffic for 0.0.0.0/0, which means everywhere else, goes to the internet gateway. AWS always chooses the most specific route, the one with the longest matching prefix. The local route for the VPC range is always present and cannot be deleted, because instances inside the VPC must always be able to talk to each other.

**Internet gateway and NAT gateway**

An internet gateway, or IGW, is the door between the VPC and the internet. It is attached to the VPC, and a subnet becomes public when its route table sends internet traffic to the IGW. A NAT gateway sits in a public subnet and lets resources in private subnets go out to the internet, for example to download updates, without allowing the internet to come in to them. These two gateways are the topic of videos 63 and 64.

**Security groups and network ACLs**

Two firewall layers protect the VPC. A security group works at the instance level. It is stateful, which means if you allow incoming traffic, the reply traffic is automatically allowed back. A network ACL works at the subnet level. It is stateless, so incoming and outgoing rules must both be written, and rules are checked in number order. In daily work, security groups do most of the job, and ACLs are an extra layer for the whole subnet. Their full comparison comes later in this week.

**How a request flows through a VPC**

Put it all together with a simple website. A user on the internet sends a request to your web server. The request enters the VPC through the internet gateway. The route table of the public subnet directs it to the instance. The network ACL of the subnet checks it, then the security group of the instance checks it, and if both allow, the web server receives it. The web server talks to the database in a private subnet using private IPs and the local route; the database has no route to the internet gateway, so nobody from the internet can reach it directly. If the database server needs a software update, its traffic goes out through the NAT gateway. This one picture contains almost the whole VPC story.

**Default VPC parts**

The default VPC already contains these parts: a /16 CIDR block (172.31.0.0/16), one default subnet in each AZ, an internet gateway attached, a main route table with a route to the IGW, and instances get public IPs automatically. That is why an instance launched in the default VPC is reachable from the internet as soon as its security group allows it. In a custom VPC, none of this is automatic; you build each part yourself, which gives control but also means a missing route or gateway is your own mistake to find.

**Limits to know**

By default, an account can have 5 VPCs per Region, and this limit can be increased by request. A VPC CIDR can be from /16 to /28 in size. These small numbers are favourite exam points.

### Real-Life Example

A software house in Karachi designs its VPC like its office building. The reception and meeting rooms near the main gate are the public subnet, where visitors can come. The development team and the database room are on the inner floor, the private subnet, where visitors cannot go. The receptionist's directions are the route table. The main gate is the internet gateway. When inner staff need to order food from outside, it comes through the gate office, like a NAT gateway: they can reach out, but outsiders cannot walk in.

### Key Terms

- **Subnet** — A part of the VPC IP range inside one Availability Zone, where resources are launched.
- **Route table** — Rules that decide where network traffic goes from a subnet.
- **Local route** — The built-in route that keeps VPC-internal traffic inside the VPC.
- **Internet gateway (IGW)** — The VPC component that connects the VPC to the internet.
- **NAT gateway** — Lets private resources reach the internet without being reachable from it.
- **Security group** — Stateful firewall at the instance level.
- **Network ACL** — Stateless firewall at the subnet level, rules checked in order.
- **0.0.0.0/0** — The route that means all destinations, used for internet traffic.

### Remember / Exam Point

- Resources launch into subnets, and each subnet is in one AZ.
- Every subnet has a route table; the most specific route wins.
- The local route cannot be deleted.
- IGW makes internet access possible; NAT gateway gives private subnets outbound-only internet.
- Security group = instance level and stateful. Network ACL = subnet level and stateless.
- Default VPC: 172.31.0.0/16, IGW attached, public IPs automatic. Custom VPC: you build everything.
- Default limit is 5 VPCs per Region; VPC CIDR size is /16 to /28.

---

## 60. IP Addressing and CIDR Notation
**Duration:** 00:17:44 | **Video:** https://www.youtube.com/watch?v=csWlLIHwrio

### Definition

An IP address is the network address of a device, like a house address for a computer. CIDR notation is the short way of writing a range of IP addresses, for example 10.0.0.0/16. Every VPC and every subnet is defined by a CIDR block, so if CIDR is not clear, VPC design will always feel like guesswork. This video makes the calculation simple with examples.

### In Detail

**What an IPv4 address is**

An IPv4 address has four numbers separated by dots, for example 192.168.1.10. Each number is one octet, 8 bits, so the full address is 32 bits. Each octet can be from 0 to 255. In binary, 192.168.1.10 is a line of 32 zeros and ones. Computers read the binary; humans read the dotted numbers.

**Public and private IP addresses**

Public IP addresses are unique on the whole internet and are used to reach servers from anywhere. Private IP addresses are used inside private networks, like your home Wi-Fi or a VPC, and the same private ranges are reused by millions of networks. The private ranges are: 10.0.0.0 to 10.255.255.255, 172.16.0.0 to 172.31.255.255, and 192.168.0.0 to 192.168.255.255. Your VPC CIDR must come from these private ranges. A device with only a private IP cannot be reached from the internet directly; it needs a public IP or a NAT gateway for outgoing traffic.

**What the / number means**

In CIDR notation, the number after the slash tells how many bits are fixed for the network part. The remaining bits are free for host addresses. The formula is simple: total addresses = 2 raised to the power of (32 minus the slash number).

Take 10.0.0.0/16. Here 16 bits are fixed and 16 bits are free, so total addresses = 2^16 = 65,536. The range runs from 10.0.0.0 to 10.0.255.255. This is why /16 is a big, comfortable size for a VPC.

Take 10.0.1.0/24. Now 24 bits are fixed and 8 are free, so total addresses = 2^8 = 256, from 10.0.1.0 to 10.0.1.255. This is the most common subnet size.

Take 10.0.1.0/28. Only 4 bits are free, so 2^4 = 16 addresses, from 10.0.1.0 to 10.0.1.15. This is a very small subnet.

Notice the pattern: a bigger slash number means a smaller network. /16 is big, /24 is medium, /28 is small. Students often read it backwards in the beginning, so fix this line in memory: slash up, size down.

**AWS reserves 5 addresses in every subnet**

In a normal network, the first address is the network address and the last is the broadcast address, so a /24 gives 254 usable hosts. AWS reserves 5 addresses in every subnet: the network address (.0), the VPC router (.1), the DNS server (.2), one address reserved for future use (.3), and the broadcast address (.255). So a /24 subnet in AWS gives 256 minus 5 = 251 usable IP addresses. A /28 gives 16 minus 5 = only 11 usable addresses. This is a favourite exam question.

**Worked example: dividing a VPC into subnets**

Suppose your VPC is 10.0.0.0/16. You want separate subnets for public and private resources in two AZs. You cut /24 subnets from it: public subnet in AZ-a is 10.0.1.0/24, public subnet in AZ-b is 10.0.2.0/24, private subnet in AZ-a is 10.0.3.0/24, and private subnet in AZ-b is 10.0.4.0/24. Each subnet has 251 usable addresses, and you still have room for hundreds of more /24 subnets inside the /16. Subnet CIDRs inside one VPC must never overlap each other.

**Choosing CIDR sizes with planning**

Choose the VPC CIDR big enough for future growth, because the main CIDR cannot be changed later, although you can add secondary CIDR blocks. Avoid ranges that overlap with your office network or another VPC you may connect later, because overlapping ranges cannot be routed between each other. Also remember the AWS limits: a VPC CIDR can be from /16 to /28, and a subnet CIDR also from /16 to /28.

**Special CIDR to remember**

0.0.0.0/0 means all IP addresses, the whole internet. You will see it in route tables for internet traffic and in security groups when a port is open to everyone. Opening SSH port 22 to 0.0.0.0/0 is dangerous, because anyone on the internet can try to log in. In security groups, your own IP is written as a /32, for example 203.0.113.5/32, which means exactly one address.

### Real-Life Example

A student plans a VPC for his cloud project. He chooses 10.0.0.0/16 for the VPC, giving him 65,536 addresses, far more than he needs, but free to use. He makes two public subnets, 10.0.1.0/24 and 10.0.2.0/24, for web servers in two AZs, and two private subnets, 10.0.3.0/24 and 10.0.4.0/24, for the database. Each subnet can hold 251 resources. In his project report he writes the calculation, and in the viva he explains why /24 gives 251 usable addresses in AWS, not 256.

### Key Terms

- **IPv4 address** — A 32-bit address written as four numbers, for example 192.168.1.10.
- **Octet** — One of the four numbers in an IPv4 address, 8 bits, from 0 to 255.
- **Private IP range** — Address ranges for internal networks: 10.x, 172.16–31.x and 192.168.x.
- **CIDR notation** — Writing an IP range as address/slash-number, for example 10.0.0.0/16.
- **Network bits and host bits** — Fixed bits that name the network, and free bits that name devices.
- **Usable addresses** — Total addresses minus the 5 that AWS reserves in every subnet.
- **0.0.0.0/0** — All addresses; the whole internet.
- **/32** — Exactly one single IP address.

### Remember / Exam Point

- Total addresses = 2^(32 − slash number). /16 = 65,536, /24 = 256, /28 = 16.
- Bigger slash number means smaller network.
- AWS reserves 5 addresses per subnet, so /24 gives 251 usable and /28 gives 11 usable.
- VPC CIDR must be a private range and can be /16 to /28.
- Subnet CIDRs inside a VPC must not overlap.
- 0.0.0.0/0 means everywhere; a single IP is written as /32.
- Plan CIDR before creating the VPC; overlapping ranges cannot connect later.

---

## 61. Public and Private Subnets Part I
**Duration:** 00:06:46 | **Video:** https://www.youtube.com/watch?v=ZN0adU7v3rQ

### Definition

Inside a VPC, subnets are of two kinds: public subnets and private subnets. A public subnet is a subnet whose route table sends internet traffic to an internet gateway, so resources in it can talk directly with the internet. A private subnet has no route to the internet gateway, so resources in it cannot be reached from the internet. This one difference decides where every resource in your design should live.

### In Detail

**What makes a subnet public**

A subnet is not public because of its name or a checkbox. It is public only because of its route table. If the route table associated with the subnet has a route 0.0.0.0/0 pointing to an internet gateway, the subnet is public. Remove that route, and the same subnet becomes private. This is the most important line of this video: public and private are decided by routing, not by naming.

For an instance in a public subnet to actually be reachable from the internet, three things must be true together. One, the subnet route table points to the IGW. Two, the instance has a public IP address or an Elastic IP. Three, the security group allows the incoming traffic, for example port 80 or 443 for a website. If any one of these is missing, the website will not open, and checking these three points solves most beginner problems.

**What makes a subnet private**

A private subnet's route table has only the local route for VPC-internal traffic, and possibly a route to a NAT gateway for outgoing internet access. There is no route to the internet gateway, so no one from the internet can start a connection to resources inside it. Even if someone knows the private IP of your database, that address means nothing on the public internet. The database can still talk to your web servers inside the VPC through the local route.

**Where each resource belongs**

The rule of design is simple: only resources that must face the internet go in public subnets. Web servers, load balancers and NAT gateways live in public subnets. Everything else goes in private subnets: application servers, databases, cache servers and internal tools. A database should almost never be in a public subnet, because if its security group is opened by mistake, the whole internet can try to attack it. In a private subnet, even a wrong security group rule cannot expose it directly, because there is no road from the internet to it. This layered safety is called defence in depth.

**Public IP auto-assign setting**

A subnet has a setting called auto-assign public IP. If it is on, every instance launched in that subnet automatically gets a public IP. The default VPC subnets have it on. In your own public subnets you may turn it on for convenience, but in private subnets it must stay off, because a private resource should not get a public address at all.

### Real-Life Example

A small e-commerce site from Pakistan is hosted on AWS. The load balancer and web servers are in public subnets, because customers from the internet must open the website. The MySQL database with customer orders is in a private subnet. Customers can use the website normally, because the web server talks to the database inside the VPC. But no hacker on the internet can even see the database server, because it has no public road to it. If the owner had placed the database in the public subnet with a weak password, anyone could have tried to log in to it directly.

### Key Terms

- **Public subnet** — A subnet whose route table has a route to an internet gateway.
- **Private subnet** — A subnet with no route to the internet gateway; not reachable from the internet.
- **Route table association** — The link between a subnet and the route table that controls its traffic.
- **Public IP** — An internet-reachable address given to a resource in a public subnet.
- **Elastic IP** — A static public IP that you own and can attach to resources.
- **Defence in depth** — Using multiple layers of security, so one mistake does not expose everything.
- **Auto-assign public IP** — Subnet setting that gives public IPs automatically at launch.

### Remember / Exam Point

- Public or private is decided by the route table, not by the subnet name.
- A public subnet has a 0.0.0.0/0 route to the internet gateway.
- Internet access needs three things: IGW route, public IP, and security group permission.
- Databases and internal servers belong in private subnets.
- A private subnet can still talk inside the VPC through the local route.
- Keep auto-assign public IP off in private subnets.

---

## 62. Public and Private Subnets Part II
**Duration:** 00:05:48 | **Video:** https://www.youtube.com/watch?v=DPfJe0QPHzU

### Definition

Part I explained what public and private subnets are. Part II shows how to use them together in a real design: public and private subnets in more than one Availability Zone, with the right route tables, so the application is both secure and highly available. This is the standard VPC design that appears again and again in exams, interviews and real projects.

### In Detail

**The standard two-AZ design**

A common design uses a 10.0.0.0/16 VPC with four subnets. In AZ-a: public subnet 10.0.1.0/24 and private subnet 10.0.3.0/24. In AZ-b: public subnet 10.0.2.0/24 and private subnet 10.0.4.0/24. Web servers run in both public subnets behind a load balancer, so if one AZ fails, the other AZ still serves the website. The database runs in the private subnets, with its standby copy in the second AZ. This is high availability and security together.

**Route tables in this design**

The public subnets share a public route table: local route for 10.0.0.0/16, and 0.0.0.0/0 to the internet gateway. The private subnets use a private route table: local route, and 0.0.0.0/0 to a NAT gateway, so private resources can download updates and call external APIs, but cannot receive connections from the internet. For full high availability, each AZ should have its own NAT gateway, and each private subnet should route to the NAT gateway in its own AZ. One shared NAT gateway is cheaper for a student lab, but if that AZ fails, private subnets in both AZs lose internet access.

**How traffic flows in the design**

A customer opens the website. The request comes through the internet gateway to the load balancer in a public subnet. The load balancer sends it to a healthy web server. The web server queries the database in a private subnet using private IPs. The reply travels back the same way. At night, the database server downloads a security update: its request goes from the private subnet to the NAT gateway in the public subnet, then out through the internet gateway, and the reply comes back through the NAT. Nobody from the internet can start a connection to the database, because the NAT only allows replies to connections started from inside.

**Common design mistakes**

The first mistake is putting everything in public subnets because it is easier, including the database. The second mistake is making only one public and one private subnet in a single AZ, then calling the design highly available. The third mistake is forgetting that a private subnet with a NAT route is still private; NAT gives outgoing access only, it does not make the subnet public. The fourth mistake is giving a public IP to an instance in a private subnet and expecting the internet to reach it; without an IGW route in the subnet, the public IP is useless.

**Bastion host idea**

Sometimes an admin needs to log in to a private instance for maintenance. The old way is a bastion host, a small instance in the public subnet that the admin logs in to first, and from there logs in to private instances. Today AWS Systems Manager Session Manager can do this without any bastion and without opening SSH ports, but the bastion idea is still asked in interviews, so know what it is.

### Real-Life Example

A final year project team builds a hospital appointment system. They design their VPC with public and private subnets in two AZs. The website runs in public subnets, patient records stay in a database in private subnets. In the viva, the examiner asks why the database is not with the website servers. The team answers: the website must face the internet, patient data must not; the private subnet has no route from the internet, and it only reaches out through a NAT gateway for updates. That one answer shows they understand real cloud design, not just console clicks.

### Key Terms

- **High availability** — Designing so the application keeps working if one AZ or server fails.
- **Two-AZ design** — Placing public and private subnets in at least two Availability Zones.
- **Public route table** — Route table with 0.0.0.0/0 to the internet gateway.
- **Private route table** — Route table with 0.0.0.0/0 to a NAT gateway, and no IGW route.
- **Load balancer** — Distributes incoming traffic across healthy servers in public subnets.
- **Bastion host** — A jump server in a public subnet used to access private instances.
- **Session Manager** — AWS tool to connect to instances without opening SSH ports.

### Remember / Exam Point

- Standard design: public + private subnets in at least two AZs.
- Public route table points to IGW; private route table points to NAT gateway.
- A private subnet with NAT is still private; NAT is outgoing only.
- A public IP in a private subnet does not make the instance reachable.
- For high availability, use one NAT gateway per AZ.
- Web tier in public subnets, database tier in private subnets.

---

## 63. Internet Gateway and NAT Gateway Part I
**Duration:** 00:09:31 | **Video:** https://www.youtube.com/watch?v=bQ6wFhW3uC0

### Definition

The internet gateway and the NAT gateway are the two doors of a VPC. The internet gateway connects the VPC to the internet in both directions, for resources in public subnets. The NAT gateway allows resources in private subnets to go out to the internet, but does not allow the internet to come in. Understanding the difference between these two is necessary for every VPC design question.

### In Detail

**What an internet gateway does**

An internet gateway, or IGW, is a VPC component that you create and attach to a VPC. One VPC can have only one IGW attached at a time. By itself, attaching the IGW does nothing. A subnet becomes public only when its route table has a route sending internet traffic, 0.0.0.0/0, to the IGW. So two steps are always needed: attach the IGW to the VPC, and add the route in the subnet's route table.

The IGW also performs address translation for instances with public IPs. Inside the VPC, the instance knows only its private IP. When traffic leaves through the IGW, the source is changed to the instance's public IP, and when replies come back, they are changed back to the private IP. The instance itself never sees its public IP in its own network settings.

**IGW is highly available and free**

The internet gateway is managed by AWS, horizontally scaled, and highly available by design. You do not size it, you do not patch it, and there is no hourly charge for the IGW itself. You pay for the data transfer, not for the gateway. It is not a bottleneck for your bandwidth in normal use. This makes it different from the NAT gateway, which does have an hourly cost.

**The problem NAT solves**

Private subnet resources often need the internet for outgoing work: downloading operating system updates, installing packages, calling a payment API, or sending data to an external service. But we do not want the internet to connect back to them. NAT, Network Address Translation, solves this. The NAT gateway sits in a public subnet with an Elastic IP. Private instances send their internet traffic to the NAT gateway. The NAT changes the source address to its own Elastic IP and forwards the traffic through the IGW. When the reply comes back, the NAT remembers which private instance started the connection and sends the reply to it. A connection started from the internet towards the NAT gateway is dropped, because there is no remembered connection for it.

**IGW and NAT compared**

The IGW serves public subnets and allows traffic in both directions, for resources that have public IPs. The NAT gateway serves private subnets and allows only outgoing connections started from inside. The IGW is attached to the VPC, one per VPC, and is free. The NAT gateway is created inside one public subnet in one AZ, needs an Elastic IP, and charges per hour plus per GB of data processed. A website server needs the IGW. A database server that only downloads updates needs the NAT.

**Why private instances cannot use the IGW directly**

A student may ask: why not just add an IGW route to the private subnet too? Because then it stops being private. With an IGW route and a public IP, the resource becomes reachable from the whole internet. The whole purpose of the private subnet is that there is no such road. NAT gives the benefit of outgoing internet while keeping the inbound door closed.

### Real-Life Example

Think of a university hostel. The main gate is the internet gateway: students and visitors both pass through it, in and out. The hostel office counter is like a NAT gateway: students inside hand over their parcels and requests at the counter, the office sends them outside using the office address, and replies come back to the counter, which passes them to the right student. An outsider cannot walk past the counter into the rooms. Private subnet resources are the students in their rooms: they can reach the outside world through the counter, but the outside world cannot reach them directly.

### Key Terms

- **Internet gateway (IGW)** — VPC component that connects the VPC to the internet for public subnets.
- **NAT (Network Address Translation)** — Changing private IP addresses to a public address for internet traffic, and back for replies.
- **NAT gateway** — Managed AWS service in a public subnet that gives private subnets outgoing-only internet.
- **Elastic IP** — Static public IP attached to the NAT gateway.
- **Attach** — Connecting an IGW to a VPC; one IGW per VPC.
- **Stateful translation** — The NAT remembers connections started from inside, so replies can return.

### Remember / Exam Point

- One IGW per VPC, and it must be attached plus routed to in the route table.
- IGW is highly available, AWS-managed and has no hourly charge.
- NAT gateway lives in a public subnet and needs an Elastic IP.
- NAT allows outgoing connections only; inbound connections from the internet are blocked.
- Public subnet uses IGW. Private subnet uses NAT for updates and API calls.
- NAT gateway costs money per hour and per GB, so delete it after labs.

---

## 64. Internet Gateway and NAT Gateway Part II
**Duration:** 00:09:00 | **Video:** https://www.youtube.com/watch?v=doggkDq678E

### Definition

Part I explained what the internet gateway and NAT gateway are. Part II is about using them correctly in practice: creating and attaching an IGW, creating a NAT gateway with an Elastic IP, writing the routes for public and private subnets, making the design highly available, and avoiding the cost and troubleshooting mistakes students make in labs.

### In Detail

**Setting up the internet gateway**

In the VPC console, open Internet gateways and click Create internet gateway. Give it a name, create it, then attach it to your VPC. A newly created IGW that is not attached does nothing, and this is a common lab mistake: the gateway exists, the route exists, but the website still does not open because the IGW was never attached. After attaching, go to the public subnet's route table and add the route: destination 0.0.0.0/0, target the internet gateway. Now the subnet is truly public.

**Setting up the NAT gateway**

Open NAT gateways in the VPC console and click Create NAT gateway. Choose a public subnet for it; this choice is important, because a NAT gateway placed in a private subnet cannot reach the internet itself, and then it is useless. Allocate an Elastic IP and attach it to the NAT gateway. Wait for its status to become Available, which takes a few minutes. Then go to the private subnet's route table and add the route: destination 0.0.0.0/0, target the NAT gateway. Now private instances can go out to the internet through the NAT, while staying unreachable from outside.

**High availability for NAT**

A NAT gateway lives in one Availability Zone. If that AZ fails, private subnets routing to it lose internet access, even if the private instances themselves are healthy in another AZ. The production design is one NAT gateway in each AZ's public subnet, and each private subnet routes to the NAT gateway of its own AZ. This costs more, because each NAT gateway charges hourly, so for student labs one NAT gateway is enough. But in an exam question that says highly available and fault tolerant, the answer expects a NAT gateway per AZ.

**NAT gateway vs NAT instance**

In old AWS designs, people ran a special EC2 instance as a NAT instance to do the same job. A NAT instance is cheaper for tiny workloads, but you must manage it yourself: patching, sizing, and making it highly available is your problem, and its bandwidth depends on the instance type. The NAT gateway is fully managed, scales automatically to high bandwidth, and is the recommended choice today. Know the NAT instance name for older exam questions, but design with the NAT gateway.

**IPv6 note: egress-only internet gateway**

For IPv6, private resources use an egress-only internet gateway. It works like NAT for IPv6: outgoing connections are allowed, incoming connections from the internet are blocked. IPv6 addresses are globally unique, so there is no address translation; the gateway simply controls the direction of connections.

**Cost and cleanup**

The NAT gateway charges for every hour it exists and for each GB of data it processes, and the Elastic IP also has cost rules when it is not attached to a running resource. In labs, students often finish the VPC practice and leave the NAT gateway running for days, and then see an unexpected bill. The correct cleanup is: delete the NAT gateway, then release the Elastic IP, then delete the VPC parts. Make this a habit after every networking lab.

**Troubleshooting checklist**

If a public instance is not reachable, check: IGW attached to the VPC, route 0.0.0.0/0 to IGW in the subnet route table, instance has a public IP, and the security group allows the port. If a private instance cannot reach the internet, check: NAT gateway is in a public subnet, NAT status is Available, private route table points 0.0.0.0/0 to the NAT gateway, and the public subnet itself has a working IGW route. Almost every VPC lab problem is one of these points.

### Real-Life Example

A student builds a VPC for his cloud assignment with one public and one private subnet. His web server opens in the browser, but the private database server cannot download updates. He checks the list: the NAT gateway exists, but he placed it in the private subnet by mistake, so it has no road to the internet. He deletes it, creates a new NAT gateway in the public subnet with an Elastic IP, adds the route in the private route table, and updates start working. After submitting the assignment, he deletes the NAT gateway and releases the Elastic IP so his free tier account is not charged.

### Key Terms

- **Attach IGW** — Connecting the internet gateway to the VPC so routes can use it.
- **Allocate Elastic IP** — Reserving a static public IP from AWS for the NAT gateway.
- **Available status** — The NAT gateway is ready to use; creation takes a few minutes.
- **NAT instance** — The old, self-managed EC2-based way of doing NAT.
- **Egress-only internet gateway** — IPv6 gateway that allows outgoing connections only.
- **Release Elastic IP** — Giving the Elastic IP back to AWS after deleting the NAT gateway.
- **Fault tolerant design** — One NAT gateway per AZ, so one AZ failure does not stop the others.

### Remember / Exam Point

- IGW steps: create, attach to VPC, add 0.0.0.0/0 route in the public route table.
- NAT gateway must be placed in a public subnet with an Elastic IP.
- Private route table: 0.0.0.0/0 to the NAT gateway.
- One NAT gateway per AZ for high availability; one is enough for labs.
- NAT gateway is managed and recommended; NAT instance is old and self-managed.
- Egress-only internet gateway is the IPv6 version of outgoing-only access.
- Delete the NAT gateway and release the Elastic IP after practice to avoid charges.

---

## 65. Route Tables and Traffic Control
**Duration:** 00:08:41 | **Video:** https://www.youtube.com/watch?v=5n_JS0EyUEM

### Definition

A **route table** is a set of rules, called routes, that decides where network traffic from a subnet should go. Every subnet in a VPC must be linked with one route table, and that table works like a signboard at a road crossing: for each destination, it tells the traffic which road to take next. This video explains how route tables control traffic inside a VPC, what the local route is, and how a route to an Internet Gateway or a NAT Gateway makes a subnet public or private.

### In Detail

**Why a VPC needs route tables**

Creating a VPC, subnets, an Internet Gateway, and a NAT Gateway is not enough by itself. The VPC still does not know which traffic should go to the internet, which traffic should go through the NAT Gateway, and which traffic should stay inside. Route tables give these directions. Without the correct route, a server may have a public IP address and still not open in a browser, because the traffic has no road to follow.

**What one route looks like**

Every route has two main parts. The **destination** is the IP range the traffic is going to, written in CIDR form, for example `0.0.0.0/0`, which means all IPv4 addresses, in simple words "everywhere else". The **target** is where that traffic should be sent, for example `local`, an Internet Gateway (`igw-...`), a NAT Gateway (`nat-...`), a VPC peering connection, or a VPC endpoint. When a packet leaves a subnet, AWS checks the route table, finds the route whose destination matches best, and sends the packet to that target.

**The local route — traffic inside the VPC**

Every route table automatically has a **local route**. If your VPC CIDR is `10.0.0.0/16`, the local route is `10.0.0.0/16 -> local`. This means any traffic for an IP address inside your own VPC stays inside and is delivered directly to the right subnet. This local route is added by AWS, and you cannot delete it or change it. It is the reason a web server in one subnet can talk to a database in another subnet of the same VPC without any internet connection.

**The default route — traffic to the internet**

The route `0.0.0.0/0` is called the **default route**, because it matches every address that no other route matched. Its target decides the nature of the subnet:

- If `0.0.0.0/0` points to an **Internet Gateway**, the subnet is a **public subnet**. Servers there can reach the internet and can also receive traffic from the internet if they have a public IP.
- If `0.0.0.0/0` points to a **NAT Gateway**, the subnet is a **private subnet** with outbound-only internet access. Servers can download updates, but nobody from the internet can start a connection to them.
- If there is **no default route at all**, the subnet is fully private and isolated. It can only talk inside the VPC through the local route.

So a subnet is not public or private because of its name. It becomes public or private only because of the route in its route table. This is a very common exam point.

**Main route table and custom route tables**

When you create a VPC, AWS automatically creates a **main route table**. Any subnet that you do not link with another table automatically uses the main route table. You can also create your own **custom route tables** — for example one public route table for public subnets and one private route table for private subnets — and link each subnet with the right table. This linking is called **subnet association**. One route table can be associated with many subnets, but one subnet can have only one route table at a time.

**Longest prefix match — which route wins**

Sometimes two routes can match the same destination. In that case AWS uses the **longest prefix match** rule: the most specific route, the one with the bigger number after the slash, wins. For example, `10.0.1.0/24` is more specific than `10.0.0.0/16`, and both are more specific than `0.0.0.0/0`. So the local route always wins for VPC-internal traffic, and the default route is used only when nothing else matches. You do not need to arrange routes in order; AWS picks the best match itself.

**Checking route tables in the console**

In the VPC console, open **Route tables** on the left side. Select a table and open the **Routes** tab to see destination and target pairs, and the **Subnet associations** tab to see which subnets use it. The **Edit routes** button is where you add a route, for example destination `0.0.0.0/0` with target as your Internet Gateway. Whenever a server cannot reach the internet, the route table is one of the first things to check, along with the security group.

### Real-Life Example

Think of a university campus in Faisalabad with different blocks. The route table is like the signboard at the main chowk. One sign says "CS Block, Admin Block, Library — inside campus" (the local route). Another sign says "City Road — main gate" (the default route to the Internet Gateway). Students going to another block never leave the campus, and only those going to the city use the main gate. If the city sign is removed, nobody can go out, even though the gate exists. In the same way, an Internet Gateway attached to a VPC does nothing until a route table sends traffic to it.

### Key Terms

- **Route table** — A set of routes linked with a subnet that decides where its network traffic goes.
- **Route** — One rule in a route table: a destination CIDR and a target.
- **Destination** — The IP range the traffic is going to, for example `0.0.0.0/0`.
- **Target** — Where the traffic is sent next, for example `local`, an Internet Gateway, or a NAT Gateway.
- **Local route** — The automatic route for traffic inside the VPC CIDR. It cannot be deleted.
- **Default route** — The route `0.0.0.0/0`, meaning all IPv4 addresses. Its target decides if a subnet is public or private.
- **Main route table** — The route table AWS creates automatically with the VPC. Unassociated subnets use it.
- **Custom route table** — A route table you create yourself, for example separate public and private tables.
- **Subnet association** — Linking a subnet with a route table. One subnet has exactly one route table.
- **Longest prefix match** — When two routes match, the most specific one (bigger prefix number) is used.

### Remember / Exam Point

- A route table decides where subnet traffic goes; every subnet must be associated with one route table.
- Every route = destination + target. The local route for the VPC CIDR is automatic and cannot be removed.
- `0.0.0.0/0` to an Internet Gateway = public subnet. `0.0.0.0/0` to a NAT Gateway = private subnet with outbound-only access. No default route = fully isolated private subnet.
- A subnet is public or private because of its route table, not because of its name.
- One route table can serve many subnets, but one subnet uses only one route table at a time.
- If two routes match, the longest prefix (most specific) wins.
- If a public server is not reachable, check the route table, the public IP, and the security group.

---

## 66. Creating Custom VPC Part I
**Duration:** 00:09:45 | **Video:** https://www.youtube.com/watch?v=aaugpQ3vczI

### Definition

A **custom VPC** is a Virtual Private Cloud that you design and create yourself, instead of using the default VPC that AWS gives in every region. In this video the practical work starts: planning the VPC, choosing its CIDR block, and creating the VPC with public and private subnets in the AWS console. Part II then finishes the gateways and route tables so the network actually works.

### In Detail

**Why create a custom VPC**

Every AWS account gets a **default VPC** in each region, with a public subnet in every Availability Zone and an Internet Gateway already attached. It is easy for quick practice, but it is not good for real work: everything is public by design, the IP range is fixed, and you do not control the design. A custom VPC lets you decide the IP range, make private subnets for databases, spread subnets across Availability Zones for high availability, and follow security best practices. In interviews and exams, the custom VPC design is the standard expected answer.

**Planning before clicking**

Before opening the console, plan on paper. A simple and common design is:

- VPC CIDR: `10.0.0.0/16` — this gives about 65,536 IP addresses, more than enough for learning and most projects.
- Public subnet 1: `10.0.1.0/24` in Availability Zone A — for the web server.
- Public subnet 2: `10.0.2.0/24` in Availability Zone B — for a second web server or a load balancer.
- Private subnet 1: `10.0.3.0/24` in Availability Zone A — for the database.
- Private subnet 2: `10.0.4.0/24` in Availability Zone B — for a standby database.

Notice the pattern: the VPC is `/16`, each subnet is `/24` (256 addresses, of which AWS reserves 5, so 251 are usable), and subnet ranges never overlap. Choosing private IP ranges like `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16` is the normal practice, because these ranges are made for private networks.

**Creating the VPC in the console**

Go to the **VPC console** and click **Create VPC**. AWS gives two options: **VPC only**, where you create each piece yourself step by step, and **VPC and more**, where a wizard creates subnets, route tables, and gateways together. For learning, "VPC only" teaches you what each piece does; for speed, "VPC and more" is helpful, but always check what it created.

With "VPC only", the steps are:

1. Give a **name tag**, for example `my-custom-vpc`. Good names save a lot of confusion later.
2. Choose **IPv4 CIDR manual input** and enter `10.0.0.0/16`.
3. Leave IPv6 as none for now, and tenancy as **Default**.
4. Click **Create VPC**.

At this moment you have only an empty network boundary. There are no subnets, no internet access, and nothing can run inside it yet. AWS also automatically creates a main route table, a default security group, and a default network ACL for the new VPC.

**Creating the subnets**

Now open **Subnets** and click **Create subnet**:

1. Select your VPC, `my-custom-vpc`.
2. Name the subnet, for example `public-subnet-1`.
3. Choose an **Availability Zone**, for example `ap-south-1a` if you are working in the Mumbai region.
4. Enter the subnet CIDR, `10.0.1.0/24`, and create it.
5. Repeat for `public-subnet-2` in a different AZ with `10.0.2.0/24`, then `private-subnet-1` with `10.0.3.0/24`, and `private-subnet-2` with `10.0.4.0/24`.

A subnet always lives in exactly one Availability Zone; it cannot spread across zones. That is why high availability means creating subnets in at least two AZs. Also remember that right now these subnets are only named public and private — they will truly become public or private in Part II, when route tables point to an Internet Gateway or a NAT Gateway.

**Auto-assign public IP**

For public subnets, there is one useful setting: select the subnet, open **Actions**, and enable **auto-assign public IPv4 address**. After this, every EC2 instance launched in that subnet automatically gets a public IP. Without a public IP, even a correct route to the Internet Gateway cannot make the server reachable from the internet. Do not enable this on private subnets.

### Real-Life Example

A student in Faisalabad is building a final-year project: a website with a database. In the default VPC, his database server would sit in a public subnet where anyone on the internet could try to reach it. Instead, he creates a custom VPC `10.0.0.0/16`, puts the web server in `public-subnet-1`, and the database in `private-subnet-1`. Visitors reach the website, but the database has no public path at all. This small design decision is exactly what separates a practice setup from a professional one, and it is the same design used in real companies, only at a bigger scale.

### Key Terms

- **Custom VPC** — A VPC you design yourself: your CIDR, your subnets, your gateways and routes.
- **Default VPC** — The ready-made VPC AWS provides in every region, with public subnets and an Internet Gateway.
- **CIDR block** — The IP address range of the VPC or subnet, for example `10.0.0.0/16`.
- **Name tag** — The name you give a resource so you can recognize it in the console.
- **Tenancy** — Whether instances run on shared hardware (Default) or dedicated hardware. Default is normal.
- **Availability Zone (AZ)** — One or more data centers in a region. A subnet exists in exactly one AZ.
- **Auto-assign public IP** — A subnet setting that automatically gives a public IP to instances launched in it.
- **Reserved IP addresses** — AWS reserves 5 IPs in every subnet, so a `/24` subnet gives 251 usable addresses.

### Remember / Exam Point

- The default VPC is for quick practice; real projects use a custom VPC with public and private subnets.
- Plan first: VPC `/16` is a common choice, subnets `/24`, no overlapping ranges, subnets in at least two AZs.
- A subnet belongs to one Availability Zone only. High availability = subnets in multiple AZs.
- Creating a VPC alone gives no internet access — subnets, gateways, and routes are still needed.
- AWS reserves 5 IP addresses in every subnet; a `/24` gives 251 usable IPs.
- Enable auto-assign public IP only on public subnets.
- A subnet's name does not make it public or private; its route table does.

---

## 67. Creating Custom VPC Part II
**Duration:** 00:07:36 | **Video:** https://www.youtube.com/watch?v=u6nLp79jYzM

### Definition

Part I created the VPC and its subnets. This video completes the network: attaching an **Internet Gateway** for the public subnets, creating a **NAT Gateway** for the private subnets, and setting up **route tables** so public subnets reach the internet directly and private subnets reach it only in the outbound direction. After this video, the custom VPC is a working network ready for EC2 instances.

### In Detail

**Step 1 — Create and attach the Internet Gateway**

In the VPC console, open **Internet gateways** and click **Create internet gateway**. Give it a name like `my-igw` and create it. A newly created Internet Gateway is not connected to anything yet, so select it, open **Actions**, and choose **Attach to VPC**, then select `my-custom-vpc`. One VPC can have only one Internet Gateway attached, and one Internet Gateway can be attached to only one VPC. Remember, attaching alone still does not give internet access — the route table must send traffic to it.

**Step 2 — Public route table**

Open **Route tables** and click **Create route table**. Name it `public-rt` and select your VPC. Then:

1. Select `public-rt`, open the **Routes** tab, and click **Edit routes**.
2. Add a route: destination `0.0.0.0/0`, target = Internet Gateway, and choose `my-igw`. Save the changes. You will now see two routes: the local route for `10.0.0.0/16` and the default route to the Internet Gateway.
3. Open the **Subnet associations** tab, click **Edit subnet associations**, tick both public subnets, and save.

From this moment, `public-subnet-1` and `public-subnet-2` are truly public subnets, because their route table sends internet traffic to the Internet Gateway.

**Step 3 — Create the NAT Gateway**

Private subnets also need outbound internet, for example to download software updates, but they must not accept incoming connections. For this, open **NAT gateways** and click **Create NAT gateway**:

1. Name it, for example `my-nat-gw`.
2. Choose a **public subnet** for it — this is very important. A NAT Gateway itself needs internet access through the Internet Gateway, so it always lives in a public subnet.
3. Allocate an **Elastic IP** for it. An Elastic IP is a fixed public IP address from AWS. The NAT Gateway uses it so that private servers appear to the internet with this one public address.
4. Create the gateway and wait until its status becomes **Available**. This can take a few minutes.

A NAT Gateway is a managed AWS service: AWS handles its availability and scaling. It is charged per hour plus per GB of data, so for student practice, delete it when the lab is finished, otherwise it keeps costing money even when you are not using it.

**Step 4 — Private route table**

Create another route table named `private-rt` in your VPC. Edit its routes and add destination `0.0.0.0/0` with target = NAT Gateway, choosing `my-nat-gw`. Then associate `private-rt` with both private subnets. Now a database server in a private subnet can go out to the internet for updates through the NAT Gateway, but nobody on the internet can start a connection back to it, because it has no public IP and no route from the Internet Gateway.

**Checking the full design**

At the end, verify three things. First, public subnets are associated with `public-rt`, whose default route points to the Internet Gateway. Second, private subnets are associated with `private-rt`, whose default route points to the NAT Gateway. Third, the NAT Gateway sits in a public subnet and has an Elastic IP. If all three are correct, the VPC design is complete and correct. Most VPC problems in practice come from one of these three being wrong — for example, a NAT Gateway created in a private subnet, or a public subnet still using the main route table with no internet route.

**One NAT Gateway or one per AZ**

For learning, one NAT Gateway is enough. In production, the best practice is one NAT Gateway in each Availability Zone, with each private subnet using the NAT Gateway of its own AZ. If the single AZ with the NAT Gateway fails, private subnets in other AZs would also lose outbound internet. This is a cost-versus-availability decision, and it is a favourite interview question.

### Real-Life Example

Think of a hostel in Lahore. The reception and the visitors' waiting area are near the main gate — anyone can come in and go out, like a public subnet with an Internet Gateway. The students' rooms are inside; students can go out to the bazaar and come back, but a stranger cannot walk straight into a room. The hostel guard at the gate checks who is going out and lets only the returning students back in. That guard is the NAT Gateway: private servers can start connections to the internet, replies come back, but new incoming connections from outside are not allowed.

### Key Terms

- **Internet Gateway (IGW)** — The VPC component that connects public subnets to the internet, in both directions.
- **NAT Gateway** — A managed AWS gateway in a public subnet that lets private subnet resources reach the internet outbound only.
- **Elastic IP (EIP)** — A fixed public IPv4 address you allocate from AWS. A NAT Gateway needs one.
- **Public route table** — A route table whose default route `0.0.0.0/0` points to an Internet Gateway.
- **Private route table** — A route table whose default route `0.0.0.0/0` points to a NAT Gateway.
- **Attach** — Connecting an Internet Gateway to a VPC. One IGW per VPC.
- **Managed service** — A service where AWS runs and maintains the underlying system for you, like the NAT Gateway.

### Remember / Exam Point

- Order of work: VPC → subnets → Internet Gateway (create + attach) → public route table → NAT Gateway → private route table.
- An Internet Gateway must be attached to the VPC and added as a route target; attaching alone is not enough.
- A NAT Gateway always sits in a public subnet and needs an Elastic IP.
- Public subnet = default route to IGW. Private subnet = default route to NAT Gateway.
- NAT Gateway allows outbound connections and their replies, never new inbound connections.
- NAT Gateway costs money per hour — delete it after practice labs.
- Production best practice: one NAT Gateway per Availability Zone.

---

## 68. Launching Instances in VPC Part I
**Duration:** 00:07:27 | **Video:** https://www.youtube.com/watch?v=7it9WmS0qkw

### Definition

Now that the custom VPC is ready, this video launches EC2 instances inside it — a web server in a public subnet and a database-style server in a private subnet. The main learning is how the **network settings during launch** (VPC, subnet, public IP, and security group) decide whether an instance is reachable from the internet or stays hidden inside the VPC.

### In Detail

**Choosing the VPC and subnet at launch**

When you launch an EC2 instance, the **Network settings** section is where the VPC design becomes real. You select your custom VPC instead of the default VPC, and then choose the subnet. This one choice decides the instance's Availability Zone, its private IP range, and — through the subnet's route table — whether it can talk to the internet. Once an instance is launched, you cannot move it to another subnet or VPC. If you chose wrong, you must terminate it and launch again. So this selection deserves full attention.

**Launching the public web server**

The steps follow the normal EC2 launch flow you learned in Week 1, with network choices added:

1. Name the instance, for example `web-server`.
2. Choose an AMI, for example Amazon Linux or Ubuntu, and an instance type like `t2.micro` or `t3.micro` for free-tier practice.
3. Select or create a **key pair** for SSH login. Download the `.pem` file and keep it safe.
4. In **Network settings**, click Edit, select `my-custom-vpc`, choose `public-subnet-1`, and set **Auto-assign public IP** to Enable (or rely on the subnet setting you enabled earlier).
5. Create a security group, for example `web-sg`, allowing SSH (port 22) from your own IP only, and HTTP (port 80) from anywhere (`0.0.0.0/0`) so visitors can open the website.
6. Keep storage at the default gp3 volume and launch the instance.

After a minute the instance shows a **public IPv4 address** and a **private IPv4 address** from the subnet range, for example `10.0.1.25`. The private IP is its address inside the VPC; the public IP is how the internet reaches it through the Internet Gateway.

**Launching the private instance**

The second instance, for example `db-server`, is launched the same way but with two differences: it goes into `private-subnet-1`, and auto-assign public IP stays **Disabled**. Its security group, for example `db-sg`, does not open anything to the internet. Instead, it can allow traffic only from the web server's security group — for example MySQL port 3306 from `web-sg`. This is called **security group referencing**, and it is a clean, professional way to control traffic between tiers.

This private instance will have only a private IP, like `10.0.3.40`. There is no public IP, so nobody on the internet can connect to it directly, not even you. In Part II you will see how to still reach it safely through the public web server.

**Private IP, public IP, and Elastic IP**

Every instance always gets a private IP from its subnet. A public IP is optional and is given only if auto-assign is enabled or you attach an Elastic IP. The auto-assigned public IP is **temporary**: if you stop and start the instance, it changes. An **Elastic IP** is a fixed public IP that stays with your account until you release it, so it is used when a stable public address is needed. For practice, the temporary public IP is fine; just remember it can change after a stop/start.

**Why the subnet choice matters so much**

The same instance type, same AMI, and same security group rules can be fully open to the world in a public subnet and completely hidden in a private subnet. The difference is the network around it: route table, gateway, and public IP. This is the heart of VPC design — security is not only about passwords and firewall rules, it is also about where you place the server.

### Real-Life Example

A small online store in Karachi runs its website on a web server in a public subnet, so customers from all over Pakistan can open it. The database server with customer names, phone numbers, and orders sits in a private subnet. Even if an attacker finds the website's public IP, there is no road from the internet to the database. Only the web server can talk to the database, on one specific port. This two-tier placement is the first real architecture most students build, and it is exactly what this video sets up.

### Key Terms

- **Network settings** — The launch section where you choose VPC, subnet, public IP, and security group.
- **Private IP** — The instance's address inside the VPC, taken from the subnet range. Every instance has one.
- **Public IP** — The address used to reach the instance from the internet. Temporary if auto-assigned.
- **Elastic IP** — A fixed public IP that does not change on stop/start, until you release it.
- **Security group referencing** — Allowing traffic from another security group instead of an IP range, for example database access only from `web-sg`.
- **Key pair** — The SSH key used to log in to a Linux instance. The `.pem` file is downloaded once.
- **AMI** — Amazon Machine Image, the template with the operating system used to launch an instance.

### Remember / Exam Point

- At launch you choose VPC + subnet; an instance cannot be moved to another subnet later.
- Public subnet + public IP + IGW route = reachable from the internet.
- Private subnet instance gets only a private IP and cannot be reached from the internet.
- Auto-assigned public IP changes after stop/start; an Elastic IP stays fixed.
- Allow database ports only from the web server's security group, never from `0.0.0.0/0`.
- SSH port 22 should be open only to your own IP, not to the whole internet.

---

## 69. Launching Instances in VPC Part II
**Duration:** 00:18:03 | **Video:** https://www.youtube.com/watch?v=FywFSPD-WgY

### Definition

This is the longest practical video of the week. It tests the VPC you built: connecting to the public web server over SSH, installing a web server so the site opens in a browser, reaching the private instance through the public instance as a **jump host** (also called a bastion host), and checking that the private instance can reach the internet outbound through the NAT Gateway while staying unreachable from outside.

### In Detail

**Connecting to the public instance**

Select `web-server` in the EC2 console and note its public IP. From your own computer, connect with SSH using the key pair:

```bash
ssh -i my-key.pem ec2-user@<public-ip>
```

For Ubuntu images the user name is usually `ubuntu` instead of `ec2-user`. If the connection times out, check three things in order: the instance is in a public subnet with a route to the Internet Gateway, it actually has a public IP, and the security group allows port 22 from your current IP. Note that your home internet IP can change, so an SSH rule that worked yesterday may need updating today. A timeout almost always means a network or security group issue, while "permission denied" usually means the wrong key or wrong user name.

**Installing a web server and testing HTTP**

Once logged in, install and start a simple web server, for example Apache on Amazon Linux:

```bash
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
```

Then open `http://<public-ip>` in your browser. If the Apache test page appears, the full public path is working: browser → Internet Gateway → public subnet → instance, and the security group is allowing port 80. This small success proves your VPC, route table, gateway, public IP, and security group are all correct together. If the page does not open but SSH works, port 80 is probably not open in the security group, or the web server service is not running.

**Reaching the private instance — the jump host idea**

The private instance has no public IP, so SSH from your laptop cannot reach it directly. The standard solution is to first SSH into the public instance, and from there SSH again into the private instance using its **private IP**. The public instance used this way is called a **jump host** or **bastion host**. For this to work, the private instance's security group must allow SSH (port 22) from the web server — best done by referencing the web server's security group, or by allowing the VPC CIDR `10.0.0.0/16`.

To log in from the jump host, the private key must be available there, or you can use SSH agent forwarding. Copying your `.pem` key onto a public server is risky in real production, because if that server is compromised, the key is also lost. In real companies, a dedicated, hardened bastion host or AWS Systems Manager Session Manager is used instead. For a student lab, the jump host method teaches the concept clearly: one controlled door into the private network.

**Testing outbound internet from the private subnet**

From the private instance, test internet access with a simple command:

```bash
ping -c 3 8.8.8.8
curl -I https://example.com
```

If these work, the private route table is correctly sending traffic to the NAT Gateway, and replies are coming back. Software updates with `yum` or `apt` should also work. At the same time, try to understand the opposite direction: there is no public IP to connect to from outside, so an attacker cannot even start a connection to this instance. Outbound yes, inbound no — that is exactly the NAT Gateway's job.

**Testing communication inside the VPC**

From the web server, ping the private instance's private IP, or connect to its database port. This traffic uses the **local route** and never leaves the VPC. If the ping fails, the problem is usually the security group of the private instance not allowing the traffic, because routing inside a VPC is automatic. Remember that ping uses the ICMP protocol, which security groups block unless you allow it, so a failed ping does not always mean the server is down.

**Common mistakes this lab exposes**

This practical is valuable because it surfaces the classic VPC mistakes: instance launched in the wrong subnet, public IP not assigned, route table not associated with the subnet, NAT Gateway placed in a private subnet, security group opened to the wrong IP, and using the wrong SSH user name. Learning to check these one by one, in order, is the real skill. Cloud engineers spend much of their time on exactly this kind of step-by-step checking.

**Cleaning up**

At the end of the lab, terminate the instances if you do not need them, and remember the NAT Gateway and Elastic IP also cost money while they exist. Deleting the whole custom VPC in the right order — instances, NAT Gateway, release Elastic IP, detach and delete Internet Gateway, subnets, route tables, then the VPC — is also good practice and protects your bill.

### Real-Life Example

A BSCS student builds his semester project on AWS. His website runs on the public instance and his teacher opens it from the university using the public IP — it works. The database stays private. When the student needs to fix something in the database, he SSHs into the web server first and from there into the database server, like entering a house through the main door and then walking to an inner room. There is no separate door from the street to the inner room, and that is the whole point of the design.

### Key Terms

- **SSH** — Secure Shell, the protocol used to log in to a Linux server remotely on port 22.
- **Jump host / bastion host** — A public instance used as the single controlled entry point to reach private instances.
- **HTTP** — The web protocol on port 80 used by browsers to open websites.
- **Timeout vs permission denied** — Timeout usually means network/security group blocking; permission denied usually means wrong key or user.
- **ICMP** — The protocol used by ping. Security groups block it unless allowed.
- **Agent forwarding** — Using your local SSH key through the jump host without copying the key file onto it.
- **Session Manager** — An AWS Systems Manager feature to connect to instances without opening SSH ports.

### Remember / Exam Point

- Public instance: SSH with key pair to its public IP; web page opens if port 80 is allowed and the service is running.
- Private instance is reached through a jump/bastion host using its private IP.
- Private subnet outbound internet works through the NAT Gateway; inbound connections are not possible.
- Traffic between subnets in the same VPC uses the automatic local route.
- Connection timeout = check route table, public IP, and security group. Permission denied = check key and user name.
- Delete the NAT Gateway and release the Elastic IP after practice to avoid charges.

---

## 70. Security Groups vs Network ACLs
**Duration:** 00:12:02 | **Video:** https://www.youtube.com/watch?v=cw6F25IL5QA

### Definition

AWS gives two firewall layers inside a VPC. A **security group** works at the instance level and is **stateful**. A **network ACL (NACL)** works at the subnet level and is **stateless**. This video compares the two in detail — where they apply, how their rules work, and when to use each — because this comparison is one of the most repeated questions in AWS exams and interviews.

### In Detail

**Security groups — the instance firewall**

A security group is attached to an instance (actually to its network interface) and controls traffic in and out of that instance. Its main properties are:

- **Stateful:** if you allow incoming traffic on port 80, the reply traffic automatically goes out, even without an outbound rule for it. AWS remembers the connection.
- **Allow rules only:** you can only write "allow" rules. There is no explicit deny rule. If traffic is not allowed, it is blocked by default.
- **All rules are evaluated:** there is no order or priority. If any rule allows the traffic, it passes.
- A new security group by default allows **no inbound traffic** and **all outbound traffic**. You open inbound ports one by one, for example 22 for SSH and 80 for HTTP.
- Rules can reference IP ranges or other security groups, which is how the database allows traffic only from the web tier.

**Network ACLs — the subnet firewall**

A network ACL is attached to a subnet and controls all traffic entering and leaving that subnet, for every instance inside it. Its properties are almost the opposite:

- **Stateless:** it does not remember connections. If you allow inbound port 80, you must separately allow the outbound reply traffic on **ephemeral ports** (roughly 1024–65535), otherwise replies are blocked.
- **Allow and deny rules:** you can explicitly deny a specific IP address, which a security group cannot do.
- **Rules have numbers and order:** rules are checked from the lowest number upward, and the first matching rule decides. A deny rule with a low number can block traffic before a later allow rule is seen.
- Every VPC gets a **default NACL** that allows all inbound and outbound traffic. A **custom NACL** you create starts by denying everything until you add rules.
- One subnet is associated with one NACL at a time; one NACL can be associated with many subnets.

**How traffic passes through both**

For traffic from the internet to reach an instance, it must pass the subnet's NACL first and then the instance's security group. If either layer blocks it, the traffic does not reach the server. In daily work, most engineers manage security groups carefully and leave the default NACL allowing everything. NACLs are added when an extra subnet-level guard is needed, for example blocking a known attacking IP range for a whole subnet, or meeting a strict compliance requirement.

**Which one should you use**

Use security groups as your main, everyday firewall: they are simpler, stateful, and attached exactly where the application runs. Use NACLs as an additional, coarse layer at the subnet boundary, especially when you need an explicit deny. A good memory line is: **security group = instance level, stateful, allow only; NACL = subnet level, stateless, allow + deny, numbered rules.**

**A practical warning about ephemeral ports**

The most common NACL mistake is forgetting ephemeral ports. A student adds a NACL rule allowing inbound port 80 and the website still does not load, because the server's replies leave on a high-numbered temporary port that the NACL blocks. Whenever you write custom NACL rules, always think about both directions of the conversation, not only the incoming request.

### Real-Life Example

Think of a university building. The NACL is the guard at the building gate: he checks everyone entering or leaving the whole building, keeps a written list in order, and can turn away a specific person by name (explicit deny). The security group is the lock and guard at each classroom door: it only knows who is allowed in, and if you were allowed to enter, you are automatically allowed to leave (stateful). A visitor must pass the building gate first and then the classroom door. In the same way, AWS traffic must pass the NACL and then the security group.

### Key Terms

- **Security group** — Instance-level, stateful firewall with allow rules only.
- **Network ACL (NACL)** — Subnet-level, stateless firewall with numbered allow and deny rules.
- **Stateful** — Return traffic of an allowed connection is automatically allowed.
- **Stateless** — Return traffic must be allowed by its own rule; nothing is remembered.
- **Ephemeral ports** — Temporary high-numbered ports (about 1024–65535) used for reply traffic. Important in NACL rules.
- **Explicit deny** — A rule that directly blocks traffic. Possible in NACLs, not in security groups.
- **Default NACL** — The NACL AWS creates with the VPC; it allows all traffic.
- **Custom NACL** — A NACL you create; it denies all traffic until you add rules.

### Remember / Exam Point

- Security group: instance level, stateful, allow rules only, all rules evaluated, default = no inbound, all outbound.
- NACL: subnet level, stateless, allow + deny, rules evaluated in number order, first match wins.
- Default NACL allows everything; custom NACL denies everything until rules are added.
- With NACLs, always allow ephemeral ports for return traffic.
- To block one specific IP address explicitly, use a NACL — a security group cannot deny.
- Traffic must pass both the NACL and the security group to reach an instance.

---

## 71. VPC Peering and Endpoints Part I
**Duration:** 00:09:53 | **Video:** https://www.youtube.com/watch?v=MHyXmR2gkEQ

### Definition

So far, everything lived inside one VPC. This video introduces two ways to connect beyond a single VPC, privately. **VPC peering** connects two VPCs so their resources can talk using private IP addresses, as if they were one network. A **VPC endpoint** connects your VPC privately to an AWS service like S3 or DynamoDB, so traffic never goes over the public internet. Part I explains the concepts and rules; Part II does the practical setup.

### In Detail

**Why connect VPCs at all**

In real organizations there is rarely one VPC. There may be a development VPC and a production VPC, or one VPC per department, or VPCs in different AWS accounts after a company merger. Sometimes these networks need to talk to each other — for example, an application in one VPC needs a database in another. Sending that traffic over the public internet would be slow and risky. VPC peering creates a private connection between two VPCs inside the AWS network, so instances communicate with private IPs, with low delay and no internet exposure.

**How VPC peering works**

One VPC sends a **peering request** and the other VPC **accepts** it. After acceptance, the connection is active, but traffic still does not flow until both sides update their **route tables**: each VPC adds a route pointing the other VPC's CIDR to the peering connection. Both sides must add routes — peering is a two-way agreement, and forgetting the return route is the most common mistake. Security groups can then control which instances may actually talk.

Peering works between VPCs in the same account or different accounts, and in the same region or different regions (inter-region peering). The traffic stays on the AWS backbone network and is encrypted between regions.

**The rules and limits of peering**

Three rules are very important for exams:

1. **CIDR blocks must not overlap.** If both VPCs use `10.0.0.0/16`, they cannot be peered, because routing would be confused about where `10.0.1.5` lives. This is why planning unique CIDR ranges for each VPC matters from day one.
2. **Peering is not transitive.** If VPC A is peered with VPC B, and B is peered with C, A cannot reach C through B. Each pair needs its own peering connection. For many VPCs, this becomes messy, and AWS Transit Gateway is the better solution at that scale.
3. **No edge-to-edge routing.** A peered VPC cannot use the other VPC's Internet Gateway, NAT Gateway, or VPN connection. Peering is only for direct VPC-to-VPC traffic.

**What a VPC endpoint is**

A VPC endpoint is a private connection from your VPC to an AWS service. Without an endpoint, an instance in a private subnet reaching S3 must go out through the NAT Gateway and over the internet path to S3's public endpoint. With an endpoint, the traffic stays inside the AWS private network. This improves security, can reduce NAT Gateway data charges, and is required in strict environments where private subnets have no internet route at all.

**Gateway endpoints and interface endpoints**

There are two types. A **gateway endpoint** is used only for **S3** and **DynamoDB**. It is added as a target in the route table, it is free, and it works at the route level. An **interface endpoint**, powered by AWS PrivateLink, creates a network interface with a private IP inside your subnet and is used for most other AWS services, for example EC2, Lambda, or Secrets Manager APIs. Interface endpoints are charged per hour and per GB. A simple memory line: **S3 and DynamoDB = gateway endpoint, free; most other services = interface endpoint, paid.**

### Real-Life Example

Two software houses in Lahore merge into one company. Each has its own AWS account and VPC, and both unfortunately used `10.0.0.0/16`. They want the billing system in one VPC to read data from the other, but peering is refused because the CIDR ranges overlap — exactly the planning mistake this video warns about. Meanwhile, their private database servers need to back up to S3 every night. Instead of sending backups through the NAT Gateway over the internet path, they add a free gateway endpoint for S3, and the backup traffic stays private inside AWS.

### Key Terms

- **VPC peering** — A private connection between two VPCs so resources communicate with private IPs.
- **Peering request / accepter** — One VPC requests the connection; the owner of the other VPC must accept it.
- **Non-transitive** — Peering does not pass through: A–B and B–C peering does not connect A to C.
- **Overlapping CIDR** — Two VPCs using the same IP range. Such VPCs cannot be peered.
- **VPC endpoint** — A private connection from a VPC to an AWS service, without using the public internet.
- **Gateway endpoint** — Endpoint for S3 and DynamoDB only, added in route tables, free of charge.
- **Interface endpoint (PrivateLink)** — Endpoint that places a private IP interface in your subnet, for most other AWS services, charged hourly.
- **Transit Gateway** — An AWS hub service that connects many VPCs and networks, used when peering becomes too complex.

### Remember / Exam Point

- VPC peering connects two VPCs privately; both sides must accept and add routes in their route tables.
- Peering needs non-overlapping CIDR blocks.
- Peering is not transitive and does not allow using the other VPC's IGW, NAT, or VPN.
- Peering works across accounts and across regions.
- VPC endpoints keep traffic to AWS services private, off the public internet.
- Gateway endpoint = S3 and DynamoDB, free, route-table based. Interface endpoint = other services, PrivateLink, paid.

---

## 72. VPC Peering and Endpoints Part II
**Duration:** 00:10:48 | **Video:** https://www.youtube.com/watch?v=TwCMnxkMfvA

### Definition

This video does the practical work for Part I's concepts: creating a **VPC peering connection** between two VPCs, accepting it, updating route tables on both sides, and testing private communication between instances. It also creates a **gateway VPC endpoint for S3** so a private instance can reach S3 without the NAT Gateway or the public internet.

### In Detail

**Preparing the second VPC**

The lab needs a second VPC with a different CIDR, for example `172.16.0.0/16`, with at least one subnet and an instance inside it. This again shows why unique CIDR planning matters: because the first VPC is `10.0.0.0/16` and the second is `172.16.0.0/16`, peering is allowed. If both were `10.0.0.0/16`, the request would fail at the start.

**Creating and accepting the peering connection**

In the VPC console, open **Peering connections** and click **Create peering connection**:

1. Name it, for example `vpc-a-to-vpc-b`.
2. Select the **requester VPC** — your custom VPC.
3. Choose the **accepter VPC** — in the same account for this lab, select the second VPC. For another account you would enter that account ID, and for another region you would select the region.
4. Create the connection. Its status shows **Pending acceptance**.
5. Select the connection, open **Actions**, and click **Accept request**. In a different account, the other account's owner must accept it in their own console.

After acceptance the status becomes **Active**, but remember: active peering alone moves no traffic. Routes are still missing.

**Updating route tables on both sides**

This is the step students forget most. In VPC A's route table, add a route with destination `172.16.0.0/16` (VPC B's CIDR) and target = the peering connection (`pcx-...`). Then go to VPC B's route table and add the return route: destination `10.0.0.0/16`, target = the same peering connection. Only now can packets travel in both directions. You can add routes for the full CIDR or only for specific subnets if you want to limit which parts of the VPCs can talk.

**Testing the peering**

From an instance in VPC A, ping or SSH to the private IP of an instance in VPC B. If it works, private cross-VPC communication is established. If it fails, check in order: peering status is Active, routes exist on **both** sides, and the security group of the destination instance allows the traffic from VPC A's CIDR. A very common case is that ping works one way in the student's mind but replies cannot return because the second route table was not updated.

**Creating a gateway endpoint for S3**

Now the endpoint practical. In the VPC console, open **Endpoints** and click **Create endpoint**:

1. Name it, for example `s3-endpoint`.
2. Choose **AWS services** and select the S3 service for your region. Notice it is marked as a **Gateway** type endpoint.
3. Select your VPC.
4. Select the **route tables** that should use it — especially the private route table.
5. Keep the default endpoint policy (full access) for the lab, or write a policy limiting access to specific buckets.
6. Create the endpoint.

AWS then automatically adds a route in the selected route tables pointing S3's address ranges to the endpoint. From now on, instances in those subnets reach S3 privately. You can test from the private instance with an AWS CLI command like `aws s3 ls`, provided the instance has an IAM role with S3 permission. The traffic no longer needs the NAT Gateway for S3, which saves NAT data-processing charges and keeps the data off the internet path.

**Endpoint policies**

An endpoint can have a policy, similar to an IAM policy, controlling which buckets or actions are allowed through it. In production this is used to make sure private servers can reach only the company's own buckets and nothing else. It is one more layer of control, and a good point to mention in interviews.

**Cleaning up**

After the lab, delete the peering connection and the endpoint if they are not needed. Deleting a peering connection also removes its routes automatically. Gateway endpoints are free, so forgetting one does not hurt the bill, but interface endpoints are charged hourly and should be deleted after practice.

### Real-Life Example

A company has a production VPC and a separate VPC for its data team. The data team needs to read reports from a database in production, but the company does not want either network open to the internet. They peer the two VPCs, add routes on both sides, and open the database port in the security group only for the data team's subnet. At the same time, the production servers upload backups to S3 through a gateway endpoint, so backup traffic stays inside AWS and the NAT Gateway bill goes down. Both connections are private, controlled, and exactly what this video builds.

### Key Terms

- **Requester VPC** — The VPC that starts the peering request.
- **Accepter VPC** — The VPC that must accept the request before peering becomes active.
- **Pending acceptance** — The status of a peering connection waiting for the other side to accept.
- **pcx-** — The ID prefix of a VPC peering connection, used as a route target.
- **Return route** — The route in the second VPC pointing back to the first VPC. Both sides need routes.
- **Endpoint policy** — A policy on a VPC endpoint controlling which resources can be reached through it.
- **IAM role for EC2** — Permissions attached to an instance so it can call AWS services like S3 without stored keys.

### Remember / Exam Point

- Peering steps: create request → accept → add routes in both VPCs' route tables → allow traffic in security groups → test.
- Active peering without routes moves no traffic. The return route is the most forgotten step.
- CIDR blocks of peered VPCs must not overlap.
- Gateway endpoint for S3 is created under Endpoints, attached to route tables, and adds its route automatically.
- S3/DynamoDB gateway endpoints are free; interface endpoints cost per hour.
- Private instance + S3 gateway endpoint = S3 access with no NAT Gateway and no internet path.

---

## 73. AWS Lambda Fundamentals
**Duration:** 00:10:16 | **Video:** https://www.youtube.com/watch?v=BFQ-NJGIOzM

### Definition

**AWS Lambda** is a serverless compute service that runs your code in response to events, without you creating or managing any server. You upload a function, choose what triggers it, and AWS runs it, scales it, and charges you only for the time your code actually runs. This video explains what serverless means, how Lambda works, its main limits, and how its pricing is different from EC2.

### In Detail

**What "serverless" really means**

Serverless does not mean there are no servers. It means **you** do not manage them. With EC2, you choose the instance size, patch the operating system, keep the server running all month, and pay even at 3 a.m. when nobody is using your website. With Lambda, there is no instance to look after. Your code sleeps until an event arrives, runs for a few milliseconds or seconds, and stops. AWS handles the hardware, the operating system, scaling, and availability behind the scenes.

**How a Lambda function works**

A Lambda function is a small piece of code with a **handler**, the entry point AWS calls when the function is triggered. You write it in a supported language — Python, Node.js, Java, C#, Go, and others — or upload it as a container image. Each run receives an **event** (input data, for example details of a file uploaded to S3) and a **context** object (information about the run, like time remaining). The function does its job, returns a result, and ends.

Every function also needs an **IAM execution role**: the permissions the function uses while running, for example permission to write logs to CloudWatch and read from a specific S3 bucket. This connects directly to the IAM roles you learned in Week 2 — a Lambda function is one of the most common users of roles.

**Automatic scaling**

If one event arrives, one copy of your function runs. If ten thousand events arrive together, Lambda runs many copies in parallel automatically. You do not create load balancers or auto scaling groups for this. When the traffic stops, the copies stop too, and the cost stops with them. This makes Lambda very good for work that is bursty — quiet most of the time, busy for short periods.

**Memory, timeout, and other limits**

You configure a function's **memory** (from 128 MB up to 10 GB), and CPU power increases along with memory. The maximum running time, the **timeout**, is **15 minutes** — a function cannot run longer than that in one invocation. Temporary disk space in `/tmp` is available for scratch files. These limits tell you what Lambda is for: short, event-based tasks. A job that must run for hours belongs on EC2 or another service, not Lambda.

**Cold starts**

When a function has not run for a while, AWS must prepare a fresh environment before the first run. This extra delay is called a **cold start**. Later runs reuse the warm environment and start faster. Cold starts are usually small, but for very sensitive APIs they are a known design consideration. Keeping functions small and choosing lighter runtimes like Python or Node.js reduces them.

**Pricing — pay per request and per millisecond**

Lambda pricing has two parts: the number of **requests** (invocations) and the **compute time**, measured in GB-seconds based on memory and running duration, billed per millisecond. There is also a generous free tier of one million requests per month. The key idea for students is simple: an idle Lambda function costs nothing, while an idle EC2 instance costs money every hour. For small projects and learning, Lambda is often completely free.

**Where Lambda fits in this course**

Lambda is the first serverless service in the course, and it prepares you for the coming weeks: API Gateway with Lambda, DynamoDB, SQS, SNS, and full serverless architecture design. The VPC work of this week also connects here, because a Lambda function can be placed inside your VPC's private subnets when it needs to reach a private database.

### Real-Life Example

A student in Islamabad makes a small website where users upload profile pictures. On EC2, he would need a server running 24 hours just to resize pictures, even though uploads come only a few times a day. With Lambda, every upload to an S3 bucket triggers a function that creates a small thumbnail and then stops. On a quiet day it runs five times and costs almost nothing. On the day his project goes viral in his university, it runs five thousand times in parallel without him changing anything. That is the serverless idea in one example.

### Key Terms

- **Serverless** — Running code without managing servers; the cloud provider handles infrastructure and scaling.
- **Lambda function** — A small unit of code that runs in response to an event.
- **Handler** — The entry-point function AWS calls when the Lambda function is triggered.
- **Event** — The input data that triggers the function, for example an S3 upload notification.
- **Execution role** — The IAM role giving the function permission to use other AWS services.
- **Invocation** — One run of a Lambda function.
- **Cold start** — The extra delay when AWS prepares a fresh environment for a function that has been idle.
- **Timeout** — The maximum time one invocation may run. For Lambda it is 15 minutes.
- **GB-second** — The unit of Lambda compute pricing: memory size multiplied by running time.

### Remember / Exam Point

- Lambda = serverless, event-driven compute. No servers to manage, patch, or keep running.
- You pay per request and per millisecond of running time; an idle function costs nothing.
- Maximum timeout is 15 minutes per invocation. Memory ranges from 128 MB to 10 GB, and CPU scales with memory.
- Every function needs an IAM execution role for its permissions.
- Lambda scales automatically in parallel with the number of events.
- Cold start = first-run delay after idle time.
- Long-running jobs do not belong on Lambda; short event-based tasks do.

---

## 74. Lambda Triggers and Use Cases
**Duration:** 00:07:40 | **Video:** https://www.youtube.com/watch?v=zcFCuGCGDGQ

### Definition

A Lambda function does nothing until something **triggers** it. This video explains the main trigger sources — S3, API Gateway, DynamoDB, SQS, SNS, EventBridge, and others — the difference between synchronous and asynchronous invocation, and the real use cases where Lambda is the right choice. It closes Week 3 and prepares the ground for the serverless topics of Week 4.

### In Detail

**What a trigger is**

A trigger is an event source connected to your function. When the event happens, AWS invokes the function automatically and passes the event data to it. In the Lambda console, triggers are shown on the left side of the function diagram, and destinations and permissions on the right. Adding a trigger also creates the permission that allows that service to invoke your function — this permission is called a **resource-based policy** on the function.

**The main trigger sources**

- **Amazon S3:** a file is uploaded, deleted, or changed in a bucket. Classic use: resize images, convert files, or scan uploads.
- **API Gateway:** an HTTP request arrives at an API. This is how serverless REST APIs are built, and it is the topic of the next videos in Week 4.
- **Amazon DynamoDB Streams:** an item in a table is inserted, updated, or deleted. Used for reacting to data changes.
- **Amazon SQS:** messages arrive in a queue. Lambda polls the queue and processes messages in batches. Used for background jobs.
- **Amazon SNS:** a notification is published to a topic, and the function reacts, for example sending a custom alert.
- **Amazon EventBridge:** events from AWS services or your own applications, and also **scheduled events** — for example, run a cleanup function every night at 2 a.m., like a cron job without a server.
- **CloudWatch Logs and others:** log events, CodeCommit, Alexa skills, and more can also trigger functions.

**Synchronous and asynchronous invocation**

With **synchronous** invocation, the caller waits for the function to finish and receives the result directly — API Gateway works this way, because the user's browser is waiting for the API response. With **asynchronous** invocation, the caller hands over the event and moves on; Lambda runs the function in the background and can retry if it fails — S3 and SNS triggers work this way. Queue-based triggers like SQS are a third pattern, where Lambda polls the queue and processes batches. Knowing which pattern a service uses helps you design error handling correctly.

**Real use cases of Lambda**

- **File processing:** thumbnails from uploaded images, video or document conversion, checking uploaded files.
- **Serverless APIs and web backends:** API Gateway + Lambda + DynamoDB, with no server to manage.
- **Data processing:** reacting to DynamoDB changes, transforming streaming data, ETL steps.
- **Automation:** scheduled cleanup of old snapshots, starting/stopping EC2 instances at set times to save cost, reacting to security events.
- **Notifications and chatbots:** processing messages, sending custom alerts, answering chat commands.
- **IoT and mobile backends:** handling device data and mobile app requests that arrive in bursts.

The common thread is always the same: short tasks, triggered by events, with traffic that goes up and down.

**When not to use Lambda**

Lambda is not the answer for everything. Jobs running longer than 15 minutes, applications needing a fixed server with special software, heavy continuous computing, and workloads needing very large local disk or GPU are better on EC2 or container services like ECS, which you will meet in Week 5. Choosing the right compute service for the job — EC2, Lambda, or containers — is a core cloud architect skill.

**Monitoring and logs**

Every Lambda run writes logs to **Amazon CloudWatch Logs**, including your own print statements and any errors. When a function fails, the logs are the first place to look. CloudWatch also shows metrics like invocations, errors, and duration. A function without checking its logs is like a server you never look at — always test with sample events in the console and read the output.

### Real-Life Example

An online academy in Pakistan records lectures and uploads them to S3. Each upload triggers a Lambda function that creates a smaller preview version and updates the course page data. Students ask questions through a website API built with API Gateway and Lambda, so the academy pays only when students are actually active. Every night at 2 a.m., an EventBridge schedule triggers another function that deletes temporary files and emails a daily report. No server runs all day for any of this — three small functions, three triggers, almost no cost. That is a complete serverless design built only from this video's ideas.

### Key Terms

- **Trigger** — An event source that automatically invokes a Lambda function.
- **Synchronous invocation** — The caller waits and receives the function's result, for example API Gateway.
- **Asynchronous invocation** — The caller hands over the event and continues; Lambda runs in the background with retries, for example S3 and SNS.
- **Resource-based policy** — The permission on a function that allows a service like S3 to invoke it.
- **EventBridge schedule** — A time-based trigger, like a cron job, that runs a function at set times.
- **SQS trigger** — Lambda polls a queue and processes messages in batches.
- **CloudWatch Logs** — Where Lambda writes its run logs and errors for checking and debugging.
- **Destination** — Where Lambda can send the result of an asynchronous invocation, success or failure.

### Remember / Exam Point

- A Lambda function runs only when triggered by an event source.
- S3 trigger = file events. API Gateway = HTTP requests. DynamoDB Streams = data changes. SQS = queue messages. SNS = notifications. EventBridge = events and schedules.
- Synchronous = caller waits for the result. Asynchronous = background run with retries.
- Best use cases: file processing, serverless APIs, automation, notifications, bursty workloads.
- Not for jobs over 15 minutes or heavy continuous computing.
- Logs and errors of every run go to CloudWatch Logs.

---

## Comparison Tables

### EBS vs EFS

| Point | Amazon EBS | Amazon EFS |
| --- | --- | --- |
| Storage type | Block storage, like a hard disk | File storage, like a shared network folder (NFS) |
| Attached to | One EC2 instance at a time (normally) | Many instances at the same time |
| Availability Zones | Lives in one AZ, same as its instance | Regional — mount targets in multiple AZs |
| Size | You choose the size, for example 100 GB | Grows and shrinks automatically as files change |
| Best use | Boot volumes, databases, single-server disks | Shared files, web content, home directories |
| Pricing idea | Pay for provisioned GB per month | Pay for GB actually stored |

### Public Subnet vs Private Subnet

| Point | Public subnet | Private subnet |
| --- | --- | --- |
| Default route `0.0.0.0/0` | Points to Internet Gateway | Points to NAT Gateway, or no default route |
| Public IP | Instances can have public IPs | Instances have only private IPs |
| Inbound from internet | Possible | Not possible |
| Outbound to internet | Direct through IGW | Through NAT Gateway (if route exists) |
| Typical resources | Web servers, load balancers, bastion hosts | Databases, application servers, internal services |

### Internet Gateway vs NAT Gateway

| Point | Internet Gateway | NAT Gateway |
| --- | --- | --- |
| Purpose | Connects public subnets to the internet, both ways | Lets private subnets reach the internet outbound only |
| Lives where | Attached to the VPC (not in a subnet) | Inside a public subnet |
| Public IP | Instances use their own public IPs | Needs an Elastic IP of its own |
| Inbound connections | Allowed to instances with public IPs | Never allowed from the internet |
| Cost | Free | Charged per hour + per GB processed |
| Per VPC | Only one attached | Can create several, best practice one per AZ |

### Security Group vs Network ACL

| Point | Security group | Network ACL |
| --- | --- | --- |
| Level | Instance (network interface) | Subnet |
| Stateful or stateless | Stateful — replies auto-allowed | Stateless — replies need their own rule |
| Rule types | Allow only | Allow and deny |
| Rule evaluation | All rules checked, no order | Numbered order, first match wins |
| Default behaviour | No inbound, all outbound | Default NACL allows all; custom NACL denies all |
| Can block one IP | No | Yes, with an explicit deny rule |

### VPC Peering vs VPC Endpoint

| Point | VPC peering | VPC endpoint |
| --- | --- | --- |
| Connects | Two VPCs with each other | A VPC to an AWS service (S3, DynamoDB, others) |
| Traffic | Private IPs between the VPCs | Private path to the service, off the internet |
| Main condition | CIDR blocks must not overlap | Choose gateway (S3/DynamoDB) or interface (others) |
| Routes | Must add routes in both VPCs | Gateway endpoint adds route automatically |
| Cost | No hourly charge; data transfer may apply | Gateway endpoint free; interface endpoint hourly + per GB |
| Transitive | No — each pair needs its own peering | Not applicable |

---

## Week 3 at a Glance

| Video | Main idea | Remember this |
| --- | --- | --- |
| 55. EBS Volume Management | Creating, attaching, resizing, and detaching EBS volumes | A volume and its instance must be in the same AZ; snapshots back up volumes. |
| 56. Amazon EFS Overview | Shared file storage for many instances | EFS is NFS file storage, regional, and grows automatically. |
| 57. EFS Console Lab | Creating and mounting an EFS file system | Mount targets go in subnets; security group must allow NFS port 2049. |
| 58. VPC Fundamentals Part I | What a VPC is and why you need your own network | A VPC is your isolated private network inside AWS. |
| 59. VPC Fundamentals Part II | VPC components: subnets, gateways, route tables | Subnets live in one AZ; design public and private tiers. |
| 60. IP Addressing and CIDR Notation | Private IP ranges and CIDR calculation | `/16` VPC, `/24` subnets is a common plan; AWS reserves 5 IPs per subnet. |
| 61. Public and Private Subnets Part I | The idea of public and private subnets | Web tier public, database tier private. |
| 62. Public and Private Subnets Part II | How routes make subnets public or private | The route table decides, not the subnet name. |
| 63. Internet Gateway and NAT Gateway Part I | IGW for public access, NAT for private outbound | IGW is two-way; NAT is outbound only. |
| 64. Internet Gateway and NAT Gateway Part II | Gateway setup details and placement | NAT Gateway sits in a public subnet with an Elastic IP. |
| 65. Route Tables and Traffic Control | Routes, local route, default route, associations | `0.0.0.0/0` to IGW = public; to NAT = private; longest prefix wins. |
| 66. Creating Custom VPC Part I | Planning and creating VPC + subnets in console | Plan CIDRs first; subnets in at least two AZs. |
| 67. Creating Custom VPC Part II | IGW, NAT Gateway, and route tables practical | Public RT → IGW, private RT → NAT; delete NAT after labs. |
| 68. Launching Instances in VPC Part I | Web server in public, DB server in private subnet | Subnet choice at launch cannot be changed later. |
| 69. Launching Instances in VPC Part II | SSH, web test, jump host, NAT outbound test | Private instance is reached through a bastion host. |
| 70. Security Groups vs Network ACLs | Instance firewall vs subnet firewall | SG = stateful, allow only. NACL = stateless, allow + deny, ordered. |
| 71. VPC Peering and Endpoints Part I | Concepts: peering two VPCs, endpoints to services | Peering needs non-overlapping CIDRs and is not transitive. |
| 72. VPC Peering and Endpoints Part II | Practical peering routes and S3 gateway endpoint | Add routes on both sides; S3 gateway endpoint is free. |
| 73. AWS Lambda Fundamentals | Serverless, event-driven compute | Pay per request + millisecond; max timeout 15 minutes. |
| 74. Lambda Triggers and Use Cases | S3, API Gateway, SQS, SNS, EventBridge triggers | Sync = caller waits; async = background with retries. |

## Glossary

- **Availability Zone (AZ)** — One or more data centers in an AWS region. A subnet exists in exactly one AZ.
- **Bastion host / jump host** — A public instance used as the single entry point to reach private instances over SSH.
- **CIDR notation** — Writing an IP range like `10.0.0.0/16`; the number after the slash shows how many addresses the range contains.
- **Cold start** — The extra delay when Lambda prepares a fresh environment for a function that has been idle.
- **Custom VPC** — A VPC you design yourself, with your own CIDR, subnets, gateways, and routes.
- **Default route** — The route `0.0.0.0/0`, matching all IPv4 addresses. Its target decides if a subnet is public or private.
- **Default VPC** — The ready-made VPC AWS provides in every region, with public subnets and an Internet Gateway.
- **EBS (Elastic Block Store)** — Block storage volumes for EC2, like hard disks. A volume lives in one AZ.
- **EFS (Elastic File System)** — Shared NFS file storage that many instances can mount at the same time. Regional and auto-growing.
- **Elastic IP** — A fixed public IPv4 address allocated to your account. A NAT Gateway needs one.
- **Ephemeral ports** — Temporary high-numbered ports used for reply traffic; must be allowed in NACL rules.
- **Event** — The data that triggers a Lambda function, for example an S3 upload notification.
- **Execution role** — The IAM role that gives a Lambda function permission to use other AWS services.
- **Gateway endpoint** — A VPC endpoint for S3 and DynamoDB only, added through route tables, free of charge.
- **Handler** — The entry-point function AWS calls when a Lambda function is triggered.
- **Interface endpoint (PrivateLink)** — A VPC endpoint that places a private IP interface in your subnet, for most AWS services other than S3/DynamoDB. Charged hourly.
- **Internet Gateway (IGW)** — The VPC component connecting public subnets to the internet in both directions. One per VPC.
- **Invocation** — One run of a Lambda function.
- **Lambda** — AWS serverless compute service that runs code in response to events, with no servers to manage.
- **Local route** — The automatic route for traffic inside the VPC CIDR. It cannot be deleted.
- **Longest prefix match** — When two routes match a destination, the most specific route is used.
- **Mount target** — An EFS endpoint inside a subnet that instances use to mount the file system.
- **NAT Gateway** — A managed gateway in a public subnet that lets private resources reach the internet outbound only.
- **Network ACL (NACL)** — A subnet-level, stateless firewall with numbered allow and deny rules.
- **NFS** — Network File System protocol, used by EFS on port 2049.
- **Private subnet** — A subnet with no route to an Internet Gateway; instances have only private IPs.
- **Public subnet** — A subnet whose route table sends `0.0.0.0/0` to an Internet Gateway.
- **Route table** — A set of routes associated with a subnet that decides where its traffic goes.
- **Security group** — An instance-level, stateful firewall with allow rules only.
- **Security group referencing** — Allowing traffic from another security group instead of an IP range.
- **Serverless** — Running code without managing servers; AWS handles infrastructure, scaling, and availability.
- **Snapshot** — A point-in-time, incremental backup of an EBS volume, stored in S3.
- **Stateful / stateless** — Stateful firewalls auto-allow reply traffic; stateless firewalls need explicit rules for replies.
- **Subnet** — A range of IP addresses inside a VPC, located in one Availability Zone.
- **Subnet association** — Linking a subnet with a route table or NACL. One subnet uses one route table at a time.
- **Synchronous / asynchronous invocation** — Sync: caller waits for Lambda's result. Async: Lambda runs in the background with retries.
- **Trigger** — An event source, like S3 or API Gateway, that automatically invokes a Lambda function.
- **VPC (Virtual Private Cloud)** — Your isolated private network inside AWS, where you launch resources.
- **VPC endpoint** — A private connection from a VPC to an AWS service, without using the public internet.
- **VPC peering** — A private connection between two VPCs. CIDRs must not overlap, and it is not transitive.
