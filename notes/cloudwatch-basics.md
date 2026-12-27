# Amazon CloudWatch basics

CloudWatch is the monitoring service in AWS. It collects data from AWS
services and shows how they are working.

## Main parts

- **Metrics** - numbers like CPU use, network traffic and disk reads.
  EC2 sends basic metrics every 5 minutes. Detailed monitoring sends
  them every 1 minute, but it costs extra.
- **Logs** - log files from applications and services. CloudWatch Logs
  can store them and search them.
- **Alarms** - an alarm watches one metric. If the value crosses the
  limit I set, the alarm can send a notification or take an action,
  for example stop an EC2 instance.
- **Dashboards** - one page with graphs of the metrics I care about.

## Example

If an EC2 instance uses more than 80% CPU for 10 minutes, a CloudWatch
alarm can send me an email through SNS. Then I can check why the server
is busy before users face a problem.

## Remember

- CloudWatch is for monitoring, CloudTrail is for recording API calls.
  These two are easy to mix up.
- Some metrics, like memory use inside EC2, do not come by default.
  For those I need the CloudWatch agent on the instance.
