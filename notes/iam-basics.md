# IAM Basics

IAM means Identity and Access Management. It controls who can use AWS and what they can do.

## Main parts

- **User** - one person or app that needs access to AWS.
- **Group** - a collection of users. It is easy to give the same permissions to many users with a group.
- **Role** - temporary permissions. A service like EC2 or Lambda can use a role, so we do not need to save access keys in the code.
- **Policy** - a JSON document that says what is allowed or denied.

## Important points

- The root user has full power, so it should not be used for daily work.
- Turn on MFA for extra safety.
- Give only the permissions that are needed. This is called least privilege.
- Do not share access keys with anyone.
- IAM is a global service, it is not tied to one region.

## Simple example

If a student only needs to read files from one S3 bucket, give only read permission for that bucket. Do not give full S3 or full AWS access.
