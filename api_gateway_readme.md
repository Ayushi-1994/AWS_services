# AWS API Gateway

## Definition

AWS API Gateway is a service used to create, publish and manage APIs.

It acts as an entry point for client requests.

Clients do not directly call Lambda or backend services.
They send requests to API Gateway.

--------------------------------------------------

## Why Do We Need API Gateway?

Without API Gateway:

Client
  |
  v
Lambda

Clients must know Lambda details.

Security and management become difficult.

With API Gateway:

Client
  |
  v
API Gateway
  |
  v
Lambda

API Gateway becomes the single entry point.

--------------------------------------------------

## Real Life Analogy

Think of API Gateway as a receptionist.

Customers do not directly meet employees.

They first talk to the receptionist.

The receptionist forwards requests to the correct person.

--------------------------------------------------

## Main Features

Routing

Authentication

Authorization

Rate Limiting

Monitoring

Request Validation

--------------------------------------------------

## Setup Steps

1. Open API Gateway Console
2. Create API
3. Define Routes
4. Connect Backend Service
5. Deploy API
6. Test API

--------------------------------------------------

## How It Works

Client
  |
  v
API Gateway
  |
  v
Lambda
  |
  v
Database

Response follows the reverse path.

--------------------------------------------------

## Advantages

- Centralized API management
- Security controls
- Easy Lambda integration
- Request throttling
- Monitoring support

--------------------------------------------------

## Limitations

- Additional cost
- Extra network hop
- Configuration complexity

--------------------------------------------------

## Interview Questions

Q. Why not call Lambda directly?

Answer:

API Gateway provides:

- Security
- Authentication
- Monitoring
- Rate limiting

--------------------------------------------------

Q. API Gateway vs Load Balancer?

Answer:

API Gateway is designed for APIs.

Load Balancer distributes traffic across servers.

--------------------------------------------------

Q. Can API Gateway invoke Lambda?

Answer:

Yes.

This is one of the most common architectures in AWS.

--------------------------------------------------

Q. What is the request flow?

Answer:

Client
  |
  v
API Gateway
  |
  v
Lambda
  |
  v
RDS or DynamoDB
  |
  v
Response

--------------------------------------------------

## Common Integrations

Lambda
EC2
ECS
CloudWatch

--------------------------------------------------

## Real World Example

User Login API

POST /login

Client
  |
  v
API Gateway
  |
  v
Lambda
  |
  v
RDS

--------------------------------------------------

## Summary

API Gateway provides a secure and managed entry point for APIs.
