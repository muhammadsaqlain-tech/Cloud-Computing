# Auto Scaling basics

Auto Scaling in AWS means the number of EC2 instances can increase or decrease automatically based on demand.

## Main parts

- Launch template: the settings for new instances, like AMI, instance type, and security group.
- Auto Scaling group: the group of instances that AWS manages together.
- Minimum size: the smallest number of instances that should always run.
- Desired capacity: the number of instances we want right now.
- Maximum size: the highest number of instances allowed.

## How it works

If traffic increases, AWS can launch more instances. If traffic goes down, AWS can remove extra instances. This helps with both performance and cost.

Auto Scaling is often used with a load balancer. The load balancer sends traffic to healthy instances, and Auto Scaling keeps enough instances running.

## Health checks

If an instance becomes unhealthy, Auto Scaling can replace it with a new one. This is useful when one instance fails but the application still needs to stay online.

## Simple example

For a small website, minimum can be 1, desired can be 2, and maximum can be 4. In normal time 2 instances run. In busy time it can go up to 4.
