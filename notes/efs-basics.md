# EFS Basics

Amazon EFS is a shared file storage service in AWS. Many EC2 instances can use the same EFS file system at the same time.

## EFS, EBS and S3

- EBS is a block storage volume. It is mostly attached to one EC2 instance in the same Availability Zone, like a hard disk for that instance.
- EFS is a file storage service. It can be mounted on many EC2 instances at the same time, so they can share the same files.
- S3 is object storage. It is good for storing files, backups and static website files, but it is not mounted like a normal file system.

## Main points

- EFS uses the NFS protocol.
- Its size grows and shrinks automatically as files are added or removed, so I do not need to fix the size first.
- It is useful when many servers need the same files, for example a shared uploads folder for a website.
- EFS is normally used inside a VPC, and security groups control which instances can access it.

## Simple example

If two EC2 instances run the same website and users upload files, both instances can save those uploads in one EFS file system. Then both instances can see the same uploaded files.
