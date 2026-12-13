# AWS RDS

## Definition

Amazon RDS (Relational Database Service) is AWS managed relational database service.

Supported databases:

- MySQL
- PostgreSQL
- MariaDB
- SQL Server
- Oracle

--------------------------------------------------

## Why Do We Need RDS?

Applications require databases.

Managing databases manually is difficult.

RDS automates:

- Backups
- Patching
- Monitoring
- High Availability

--------------------------------------------------

## Real Life Analogy

Think of RDS as a managed database administrator.

Instead of manually maintaining the database,
AWS handles infrastructure tasks.

--------------------------------------------------

## Main Features

Automatic Backups

High Availability

Read Replicas

Scaling

Monitoring

--------------------------------------------------

## Setup Steps

1. Open RDS Console
2. Create Database
3. Select Engine
4. Configure Storage
5. Configure Security
6. Launch Database

--------------------------------------------------

## How It Works

Application
    |
    v
RDS Database

Application executes:

SELECT

INSERT

UPDATE

DELETE

queries.

--------------------------------------------------

## Advantages

- Supports SQL
- Supports joins
- ACID transactions
- Automated maintenance
- High reliability

--------------------------------------------------

## Limitations

- More expensive than self-managed databases
- Scaling has limits
- Not ideal for extremely large key-value workloads

--------------------------------------------------

## Interview Questions

Q. Why use RDS?

Answer:

AWS manages infrastructure and maintenance.

Developers focus on application logic.

--------------------------------------------------

Q. RDS vs DynamoDB?

Answer:

RDS

- Relational database
- SQL support
- Joins
- Transactions

DynamoDB

- NoSQL database
- Key-value storage
- Massive scalability
- Very low latency

--------------------------------------------------

Q. Can Lambda connect to RDS?

Answer:

Yes.

Common architecture:

API Gateway
   |
   v
Lambda
   |
   v
RDS

--------------------------------------------------

Q. Why use Read Replicas?

Answer:

To reduce load on the primary database.

Read traffic can be distributed.

--------------------------------------------------

Q. When should we choose RDS?

Answer:

When the application requires:

- SQL
- Joins
- Foreign Keys
- Transactions

--------------------------------------------------

## Common Integrations

Lambda
EC2
API Gateway
CloudWatch

--------------------------------------------------

## Real World Example

E-commerce System

Users
Orders
Products

Stored in PostgreSQL RDS.

Application performs:

JOIN
GROUP BY
Transactions

--------------------------------------------------

## Summary

RDS is a managed relational database service used when applications require SQL and relational data modeling.
