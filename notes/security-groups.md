# Security Groups

A security group works like a virtual firewall for an EC2 instance. It controls which traffic can come in and which traffic can go out.

## Main points

- Rules are only allow rules. There is no deny rule in a security group.
- If traffic does not match an allow rule, it is blocked.
- Inbound rules control incoming traffic, for example port 22 for SSH or port 80 for HTTP.
- Outbound rules control outgoing traffic from the instance.
- A new security group has no inbound rules by default, so nothing can connect from outside until we add a rule.
- Security groups are stateful. If we allow incoming traffic on a port, the reply traffic is allowed automatically.

## Example

For a simple web server, we can allow:

- TCP 80 from anywhere, so people can open the website
- TCP 22 only from my own IP, so only I can log in with SSH

Opening SSH to the whole internet is risky, so it is better to allow only a trusted IP.

## Security group vs NACL

- Security group works at the instance level and is stateful.
- Network ACL works at the subnet level and is stateless, so inbound and outbound rules both need to be set.
- Network ACL can have both allow and deny rules.
