# Load Balancer Basics

A load balancer sits in front of servers and spreads incoming traffic
between them. If one server gets too busy or stops working, the load
balancer sends new requests to the other healthy servers.

## Why use it

- No single server takes all the traffic
- The website stays up if one server fails
- More servers can be added behind it when traffic grows

## Health checks

The load balancer keeps checking each server. If a server does not
reply properly, it is marked unhealthy and stops getting traffic
until it is fixed.

## Types in AWS

- Application Load Balancer works at the HTTP/HTTPS level. It can
  route by path, for example `/api` to one group and `/images` to
  another.
- Network Load Balancer works at the TCP/UDP level and is very fast.
  It is used when low delay matters.
- Gateway Load Balancer is used with security tools like firewalls.

## Simple example

A website runs on two EC2 instances. Users open the load balancer
address, not the instance address directly. Requests go to both
instances turn by turn, so the load is shared.

## Remember

A load balancer alone does not fix a slow app. The servers behind it
still need enough CPU and memory for the traffic they get.
