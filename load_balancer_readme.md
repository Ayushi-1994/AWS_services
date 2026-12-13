# AWS Load Balancer

## Definition

A Load Balancer distributes incoming traffic across multiple servers.

Instead of sending all requests to one server,
requests are distributed among multiple servers.

--------------------------------------------------

## Why Do We Need Load Balancer?

Without Load Balancer:

Client
   |
   v
EC2

If EC2 crashes:

Application becomes unavailable.

--------------------------------------------------

With Load Balancer:

Client
   |
   v
Load Balancer
  / | \
 /  |  \
EC2 EC2 EC2

Traffic is distributed.

If one server fails,
traffic goes to remaining servers.

--------------------------------------------------

## Real Life Analogy

Think of a restaurant manager.

Customers arrive.

The manager assigns customers to available tables.

The manager prevents overcrowding at a single table.

--------------------------------------------------

## Types

Application Load Balancer (ALB)

Used for:

HTTP
HTTPS

Most common for web applications.

--------------------------------------------------

Network Load Balancer (NLB)

Used for:

TCP
UDP

Very high performance workloads.

--------------------------------------------------

## Setup Steps

1. Launch Multiple EC2 Instances
2. Create Load Balancer
3. Create Target Group
4. Register EC2 Instances
5. Configure Health Checks
6. Route Traffic

--------------------------------------------------

## How It Works

Client
   |
   v
Load Balancer
  / | \
 /  |  \
EC2 EC2 EC2

Request arrives.

Load Balancer selects a healthy server.

Response returns to client.

--------------------------------------------------

## Advantages

- High Availability
- Scalability
- Fault Tolerance
- Better Performance

--------------------------------------------------

## Interview Questions

Q. Why do we need a Load Balancer?

Answer:

To distribute traffic and avoid overloading a single server.

--------------------------------------------------

Q. What happens if one EC2 instance fails?

Answer:

Load Balancer stops sending traffic to that instance.

--------------------------------------------------

Q. How does Load Balancer know server is healthy?

Answer:

Using Health Checks.

--------------------------------------------------

Q. Difference between API Gateway and Load Balancer?

Answer:

API Gateway:
API management.

Load Balancer:
Traffic distribution.

--------------------------------------------------

## Common Integrations

EC2
Auto Scaling
Route53

--------------------------------------------------

## Real World Example

Django Application

Users
   |
   v
Load Balancer
   |
-------------------
|        |        |
EC2     EC2      EC2

--------------------------------------------------

## Summary

Load Balancer distributes traffic across multiple servers and improves availability.
