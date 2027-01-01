# Subnetting Basics

Subnetting means dividing one big network into smaller networks. Each smaller network is called a subnet.

## CIDR notation

An IP address written like `192.168.1.0/24` uses CIDR notation. The number after the slash shows how many bits are used for the network part.

- `/24` means 24 network bits and 8 host bits.
- Total addresses = 2^8 = 256.
- Usable host addresses = 256 - 2 = 254.

We subtract 2 because the first address is the network address and the last address is the broadcast address.

## Common subnet sizes

| CIDR | Total addresses | Usable hosts |
| --- | ---: | ---: |
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |

## Example in a VPC

A VPC can use `10.0.0.0/16`. Inside it, we can make smaller subnets:

- Public subnet: `10.0.1.0/24`
- Private subnet: `10.0.2.0/24`

Each /24 subnet has 254 usable IP addresses. In AWS, 5 addresses in every subnet are reserved by AWS, so a /24 subnet gives 251 usable addresses for resources.

## Key point

A bigger CIDR number means a smaller subnet. For example, /28 is smaller than /24.
