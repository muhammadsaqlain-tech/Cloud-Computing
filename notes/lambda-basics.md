# AWS Lambda basics

Lambda is a serverless compute service from AWS. It runs code without
managing a server. There is no EC2 instance to start or patch.

## How it works

- Code is uploaded as a function.
- The function runs only when an event triggers it.
- Examples of triggers are an API Gateway request, a file upload in S3,
  or a schedule from EventBridge.
- After the work is done, the function stops.

## Billing

Payment is based on the number of requests and the time the code runs.
If the function does not run, there is no compute charge for it.

## Important points

- Each function has a timeout. The maximum timeout is 15 minutes.
- Memory can be set for the function, and CPU power increases with memory.
- Lambda is good for small tasks, APIs, and event based work.
- Long running jobs are not a good fit for Lambda.

## Example

When a user uploads an image to an S3 bucket, Lambda can create a small
thumbnail of that image automatically.
