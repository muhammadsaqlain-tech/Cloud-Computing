# Route 53 basics

Amazon Route 53 is the DNS service of AWS. DNS changes a domain name, like example.com, into an IP address so the browser can find the server.

## Hosted zone

A hosted zone is a container for the DNS records of one domain. When we register a domain or add it in Route 53, we create a hosted zone for it and add records inside it.

## Common record types

- **A record** - points a name to an IPv4 address.
- **AAAA record** - points a name to an IPv6 address.
- **CNAME record** - points a name to another name. It cannot be used for the root domain (the apex, like example.com).
- **MX record** - tells where email for the domain should go.
- **TXT record** - stores text, often used to prove domain ownership.

For the root domain pointing to an AWS resource like a load balancer, Route 53 has a special **Alias record**. It works like a CNAME but can be used at the root, and Route 53 does not charge for alias queries to AWS resources.

## TTL

TTL means time to live. It tells other DNS servers how long, in seconds, they can keep a record in cache. A small TTL means changes spread fast, but more DNS queries come. A large TTL means fewer queries, but changes take longer to spread.

## Routing policies

Route 53 can also decide which server to send a user to:

- **Simple** - one answer, no health check.
- **Weighted** - split traffic by percentage, useful for testing a new version.
- **Latency** - send the user to the AWS Region with the lowest delay.
- **Failover** - use a backup server when the main one is down. This needs a health check.

## Small example

If my website is on a load balancer, I add an Alias A record for the root domain pointing to the load balancer, and a CNAME record for www pointing to the root domain. Then both names open the same website.
