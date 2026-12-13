# AWS Route 53

## Definition

Route 53 is AWS DNS (Domain Name System) service.

It converts domain names into IP addresses.

--------------------------------------------------

## Why Do We Need Route 53?

Humans prefer:

www.myapp.com

Computers use:

192.168.1.10

Route 53 translates the domain name to the correct IP address.

--------------------------------------------------

## Real Life Analogy

Think of Route 53 as a phone contact list.

You call:

Mom

instead of:

9876543210

Similarly:

www.myapp.com

instead of:

54.123.100.200

--------------------------------------------------

## Important Concepts

Domain Name

Example:

www.myapp.com

--------------------------------------------------

DNS Record

Maps domain to resource.

--------------------------------------------------

Hosted Zone

Container for DNS records.

--------------------------------------------------

Name Server

Servers responsible for DNS resolution.

--------------------------------------------------

## Setup Steps

1. Purchase Domain
2. Open Route 53
3. Create Hosted Zone
4. Create DNS Records
5. Point Domain to Resources

--------------------------------------------------

## How It Works

User Enters:

www.myapp.com

        |
        v

Route 53

        |
        v

Resolves Domain

        |
        v

Load Balancer

        |
        v

EC2

--------------------------------------------------

## Advantages

- Highly available
- Fast DNS resolution
- Easy AWS integration
- Supports routing policies

--------------------------------------------------

## Interview Questions

Q. What is DNS?

Answer:

A system that translates domain names into IP addresses.

--------------------------------------------------

Q. Why do we need Route 53?

Answer:

To route users to AWS applications using domain names.

--------------------------------------------------

Q. Can Route 53 route traffic to a Load Balancer?

Answer:

Yes.

Very common architecture.

--------------------------------------------------

Q. What is a Hosted Zone?

Answer:

A collection of DNS records for a domain.

--------------------------------------------------

Q. Typical production request flow?

Answer:

User
  |
  v
Route 53
  |
  v
Load Balancer
  |
  v
EC2
  |
  v
Application

--------------------------------------------------

## Common Integrations

Load Balancer

EC2

CloudFront

S3

API Gateway

--------------------------------------------------

## Real World Example

Django Application

User
  |
  v
www.company.com
  |
  v
Route 53
  |
  v
Load Balancer
  |
  v
EC2
  |
  v
Django Application

--------------------------------------------------

## Summary

Route 53 is AWS DNS service used to route users to AWS resources using domain names.
