# VPC Basics

A VPC (Virtual Private Cloud) is my own private network inside AWS. It is like a separate room in a big building where I decide who can come in and who can go out.

## Main parts

- **CIDR block:** The IP range of the VPC, for example `10.0.0.0/16`. This decides how many IP addresses the network can have.
- **Subnet:** A smaller part of the VPC. A public subnet can reach the internet, a private subnet cannot directly.
- **Internet Gateway:** The door that connects a public subnet to the internet.
- **Route table:** Rules that tell traffic where to go. A public subnet route table sends `0.0.0.0/0` traffic to the Internet Gateway.
- **Security group:** A firewall for a resource like an EC2 instance. It controls which ports and IPs are allowed in and out.

## Simple example

A small website setup can have one public subnet for the web server and one private subnet for the database. Users can open the website, but nobody from the internet can directly reach the database. This is safer.

## Remember

- Public subnet = route to Internet Gateway
- Private subnet = no direct internet route
- Security groups are stateful, so return traffic is allowed automatically
