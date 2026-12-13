# AWS IAM

## Definition

IAM (Identity and Access Management) is the AWS service used to control who can access AWS resources and what actions they are allowed to perform.

IAM provides authentication and authorization.

Authentication:
Who are you?

Authorization:
What are you allowed to do?

--------------------------------------------------

## Why Do We Need IAM?

AWS contains resources such as:

- S3 Buckets
- Lambda Functions
- EC2 Instances
- Databases

Not every user should access every resource.

IAM allows us to control permissions.

--------------------------------------------------

## Real Life Analogy

Think of IAM as the security guard of a company.

Employee A:
Can enter Floor 1

Employee B:
Can enter Floor 2

Manager:
Can enter all floors

IAM works similarly.

--------------------------------------------------

## Main Components

User

An individual person or application.

Example:
Piyush

--------------------------------------------------

Group

Collection of users.

Example:

Developers Group
Admins Group

--------------------------------------------------

Role

Temporary permissions assigned to AWS services or users.

Example:

Lambda accessing S3.

--------------------------------------------------

Policy

JSON document defining permissions.

Example:

Allow:
Read S3

Deny:
Delete S3

--------------------------------------------------

## Setup Steps

1. Open AWS Console
2. Open IAM Service
3. Create User
4. Create Group
5. Attach Policies
6. Assign Permissions

--------------------------------------------------

## Advantages

- Fine grained access control
- Improved security
- Centralized permission management

--------------------------------------------------

## Interview Questions

Q. Difference between User and Role?

User:
Permanent identity.

Role:
Temporary permissions.

--------------------------------------------------

Q. Why use Roles instead of Access Keys?

Roles are more secure because credentials are temporary.

--------------------------------------------------

Q. Can Lambda access S3 directly?

Yes.

Using IAM Role.

--------------------------------------------------

## Real World Example

Lambda needs to upload files to S3.

Flow:

Lambda
  |
  v
IAM Role
  |
  v
S3 Bucket

IAM Role grants permission.

--------------------------------------------------

## Summary

IAM controls authentication and authorization in AWS.
