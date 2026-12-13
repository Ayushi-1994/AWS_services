# AWS Lambda

## Definition
 
AWS Lambda is a serverless compute service.

It executes code without managing servers.

AWS automatically runs and scales the code.

--------------------------------------------------

## Why Do We Need Lambda?

Traditional applications require servers.

With Lambda:

- No server management
- Automatic scaling
- Pay only when code runs

--------------------------------------------------

## Real Life Analogy

Think of Lambda as an employee waiting for tasks.

When a task arrives:

Wake Up
Execute Task
Finish Task
Sleep

--------------------------------------------------

## How Lambda Works

Event Occurs
      |
      v
Lambda Invoked
      |
      v
Code Executes
      |
      v
Result Returned

--------------------------------------------------

## Main Components

Function

Actual code executed.

--------------------------------------------------

Trigger

Event that starts Lambda.

--------------------------------------------------

Runtime

Python
Java
Node.js
C#
etc.

--------------------------------------------------

Timeout

Maximum execution duration.

--------------------------------------------------

Memory

Allocated RAM.

--------------------------------------------------

## Setup Steps

1. Open Lambda Console
2. Create Function
3. Select Runtime
4. Upload Code
5. Configure Trigger
6. Deploy

--------------------------------------------------

## How Lambda Can Be Invoked

API Gateway

API Gateway
      |
      v
Lambda

--------------------------------------------------

S3

Upload File
      |
      v
S3 Event
      |
      v
Lambda

--------------------------------------------------

SNS

SNS
 |
 v
Lambda

--------------------------------------------------

SQS

SQS
 |
 v
Lambda

--------------------------------------------------

EventBridge

Scheduled Job
 |
 v
Lambda

--------------------------------------------------

Another Lambda

Lambda A
 |
 v
Lambda B

--------------------------------------------------

Python Script

Python Script
 |
 v
AWS Lambda

Using boto3.

--------------------------------------------------

## Advantages

- Serverless
- Automatic scaling
- Cost effective
- Easy integration

--------------------------------------------------

## Limitations

- Cold starts
- Execution time limits
- Not suitable for long running applications

--------------------------------------------------

## Interview Questions

Q. Lambda vs EC2?

Lambda:
Event driven.

EC2:
Long running application hosting.

--------------------------------------------------

Q. Can Lambda connect to databases?

Yes.

RDS
DynamoDB

--------------------------------------------------

Q. Can Lambda access S3?

Yes.

Using IAM roles.

--------------------------------------------------

Q. Can Lambda be used for microservices?

Yes.

API Gateway
      |
      v
Lambda
      |
      v
DynamoDB

This is a common serverless microservice architecture.

--------------------------------------------------

## Real World Example

Image Processing Service

User Uploads Image
        |
        v
S3
        |
        v
Lambda
        |
        v
Resize Image
        |
        v
Store Image

--------------------------------------------------

## Summary

Lambda executes code without managing servers and is commonly used in event-driven architectures.
