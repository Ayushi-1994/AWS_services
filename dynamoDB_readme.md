# AWS DynamoDB

## Definition

DynamoDB is AWS fully managed NoSQL database.

It stores data using:

- Key Value
- Document Structure

instead of traditional relational tables.

--------------------------------------------------

## Why Do We Need DynamoDB?

Some applications require:

- Massive scalability
- Very low latency
- Millions of requests

Traditional SQL databases may become bottlenecks.

DynamoDB is designed for large scale workloads.

--------------------------------------------------

## Real Life Analogy

Think of a dictionary.

Input:

User ID

Output:

User Details

Fast lookup.

--------------------------------------------------

## Example Data

{
    "user_id": 1,
    "name": "Piyush",
    "city": "Mumbai"
}

--------------------------------------------------

## Main Concepts

Table

Collection of items.

--------------------------------------------------

Item

Single record.

--------------------------------------------------

Partition Key

Used to identify data.

--------------------------------------------------

Sort Key

Used to organize records.

--------------------------------------------------

## Setup Steps

1. Open DynamoDB Console
2. Create Table
3. Define Partition Key
4. Configure Capacity
5. Start Inserting Items

--------------------------------------------------

## Advantages

- Extremely fast
- Serverless
- Automatic scaling
- Highly available

--------------------------------------------------

## Limitations

- No SQL joins
- Different query patterns
- Data modeling requires planning

--------------------------------------------------

## Interview Questions

Q. DynamoDB vs RDS?

Answer:

DynamoDB:

- NoSQL
- Massive scale
- Low latency

RDS:

- SQL
- Joins
- Transactions

--------------------------------------------------

Q. When would you use DynamoDB?

Answer:

User profiles

Session storage

Shopping carts

Large scale applications

--------------------------------------------------

Q. Does DynamoDB support joins?

Answer:

No.

--------------------------------------------------

Q. Can Lambda connect to DynamoDB?

Answer:

Yes.

Very common architecture.

--------------------------------------------------

## Common Integrations

Lambda
API Gateway
SNS
SQS

--------------------------------------------------

## Real World Example

User Service

API Gateway
      |
      v
Lambda
      |
      v
DynamoDB

Store User Profile

--------------------------------------------------

## Summary

DynamoDB is AWS NoSQL database optimized for speed and scalability.
