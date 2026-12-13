# AWS SNS

## Definition

SNS (Simple Notification Service) is AWS publish-subscribe messaging service.

One message can be delivered to multiple subscribers.

--------------------------------------------------

## Why Do We Need SNS?

Sometimes a single event needs to notify multiple systems.

SNS broadcasts messages to many subscribers.

--------------------------------------------------

## Real Life Analogy

Think of a WhatsApp group.

One person sends a message.

Everyone receives it.

--------------------------------------------------

## How It Works

Publisher
   |
   v
SNS Topic
 /  |  \
/   |   \
A   B   C

All subscribers receive the message.

--------------------------------------------------

## Main Components

Topic

Channel used for publishing messages.

--------------------------------------------------

Publisher

Sends messages.

--------------------------------------------------

Subscriber

Receives messages.

--------------------------------------------------

## Setup Steps

1. Open SNS Console
2. Create Topic
3. Add Subscribers
4. Publish Message

--------------------------------------------------

## Advantages

- Fan-out architecture
- Event driven systems
- Easy integration
- Scalable

--------------------------------------------------

## Interview Questions

Q. SNS vs SQS?

Answer:

SNS:

One message → Many consumers

SQS:

One message → One consumer

--------------------------------------------------

Q. Can SNS trigger Lambda?

Answer:

Yes.

--------------------------------------------------

Q. Can SNS send notifications?

Answer:

Yes.

Email

SMS

Lambda

SQS

--------------------------------------------------

Q. What is Pub/Sub?

Answer:

Publisher sends messages.

Subscribers receive messages.

--------------------------------------------------

## Common Integrations

Lambda
SQS
Email
SMS

--------------------------------------------------

## Real World Example

Order Created Event

Application
      |
      v
SNS Topic
  /    |    \
 /     |     \
Email Queue Analytics

All systems receive the event.

--------------------------------------------------

## Summary

SNS is AWS publish-subscribe service used for broadcasting messages to multiple consumers.
