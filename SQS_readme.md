# AWS SQS

## Definition

SQS (Simple Queue Service) is AWS message queue service.

It allows applications to communicate asynchronously.

--------------------------------------------------

## Why Do We Need SQS?

Sometimes systems receive large amounts of traffic.

Processing everything immediately may overload applications.

Queue helps process requests gradually.

--------------------------------------------------

## Real Life Analogy

Think of a ticket counter.

Customers take tokens.

Employees process tokens one by one.

Queue manages workload.

--------------------------------------------------

## How It Works

Producer
   |
   v
SQS Queue
   |
   v
Consumer

Messages stay in queue until processed.

--------------------------------------------------

## Main Components

Queue

Stores messages.

--------------------------------------------------

Producer

Sends messages.

--------------------------------------------------

Consumer

Processes messages.

--------------------------------------------------

## Queue Types

Standard Queue

High throughput.

May deliver messages more than once.

--------------------------------------------------

FIFO Queue

First In First Out.

Maintains order.

--------------------------------------------------

## Setup Steps

1. Open SQS Console
2. Create Queue
3. Configure Queue Type
4. Send Messages
5. Create Consumer

--------------------------------------------------

## Advantages

- Decouples systems
- Reliable messaging
- Handles traffic spikes
- Improves scalability

--------------------------------------------------

## Interview Questions

Q. Why use SQS?

Answer:

To process tasks asynchronously.

--------------------------------------------------

Q. What is the advantage of a queue?

Answer:

Prevents application overload.

--------------------------------------------------

Q. Can Lambda consume SQS messages?

Answer:

Yes.

Very common pattern.

--------------------------------------------------

Q. FIFO vs Standard Queue?

Answer:

FIFO:
Order guaranteed.

Standard:
Higher throughput.

--------------------------------------------------

## Common Integrations

Lambda
SNS
EC2

--------------------------------------------------

## Real World Example

E-commerce Order Processing

User Places Order
       |
       v
SQS Queue
       |
       v
Lambda
       |
       v
Process Order

--------------------------------------------------

## Summary

SQS is AWS message queue service used for asynchronous processing.
