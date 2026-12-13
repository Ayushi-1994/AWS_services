# AWS S3

## Definition

Amazon S3 (Simple Storage Service) is AWS object storage service.

Used for storing:

- Images
- Videos
- PDFs
- Documents
- Application backups
- Logs

--------------------------------------------------

## Why Do We Need S3?

Applications generate files.

Storing files on EC2 is risky.

If EC2 fails, files may be lost.

S3 provides durable and scalable storage.

--------------------------------------------------

## Real Life Analogy

Think of S3 as a cloud hard drive.

Instead of:

C:\Files

files are stored inside AWS Buckets.

--------------------------------------------------

## Main Components

Bucket

Container for storing objects.

--------------------------------------------------

Object

Actual file stored in S3.

Examples:

photo.jpg
video.mp4
report.pdf

--------------------------------------------------

Key

Unique path of an object.

--------------------------------------------------

Versioning

Maintains multiple versions of a file.

--------------------------------------------------

## Setup Steps

1. Open S3 Console
2. Create Bucket
3. Configure Permissions
4. Upload Objects
5. Access Objects

--------------------------------------------------

## Advantages

- Highly scalable
- Durable
- Low maintenance
- Cost effective

--------------------------------------------------

## Common Integrations

Lambda
CloudFront
SNS
SQS

--------------------------------------------------

## Interview Questions

Q. Why use S3 instead of EC2 storage?

S3 is managed, scalable and durable.

--------------------------------------------------

Q. Can S3 trigger Lambda?

Yes.

Uploading a file can invoke Lambda.

--------------------------------------------------

Q. What is a Bucket?

Logical container for storing objects.

--------------------------------------------------

## Real World Example

User uploads profile picture.

User
 |
 v
S3 Bucket
 |
 v
Store Image

--------------------------------------------------

## Summary

S3 is AWS object storage used for files and backups.
