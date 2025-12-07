# AWS S3 → Lambda → DynamoDB File Metadata Pipeline (Python)

This project implements a simple serverless pipeline:
when a file is uploaded to an S3 bucket, an AWS Lambda function (written in Python) is triggered and stores the file's metadata in a DynamoDB table.

---

## 🎯 Use Case

- User uploads any file to S3 (image, pdf, txt, etc.)
- S3 event triggers a Lambda function
- Lambda extracts metadata:
  - `objectKey` (file name / key)
  - `bucket` (bucket name)
  - `size` (file size in bytes)
  - `eventTime` (upload timestamp)
- Lambda writes this information into a DynamoDB table called `FileMetadata`.

---

## 🧱 Architecture

```text
S3 Bucket  →  S3 Event Trigger  →  Lambda (Python)  →  DynamoDB (FileMetadata table)


AWS Services used:

Amazon S3
AWS Lambda (Python)
Amazon DynamoDB
IAM Roles & Policies
Amazon CloudWatch Logs (for debugging)

⚙️ Components

1️⃣ S3 Bucket

Created an S3 bucket (example name): balaram-file-uploads-123
Block Public Access: ON
Used only for file uploads (no public hosting)

2️⃣ DynamoDB Table

Table name: FileMetadata
Partition key: objectKey (String)
Other attributes stored:
bucket (String)
size (Number)
eventTime (String)

3️⃣ Lambda Function (Python)

Function name (example):s3_file_metadata_logger
Runtime: Python 3.x
Handler code (simplified):

import json
import boto3
from datetime import datetime

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("FileMetadata")  # DynamoDB table name

def lambda_handler(event, context):
    print("Received event:", json.dumps(event))

    records = event.get("Records", [])
    for record in records:
        s3_info = record.get("s3", {})
        bucket_name = s3_info.get("bucket", {}).get("name")
        object_key = s3_info.get("object", {}).get("key")
        obj_size = s3_info.get("object", {}).get("size", 0)
        event_time = record.get("eventTime", datetime.utcnow().isoformat())

        if not bucket_name or not object_key:
            print("Missing bucket or object key, skipping.")
            continue

        table.put_item(
            Item={
                "objectKey": object_key,
                "bucket": bucket_name,
                "size": int(obj_size),
                "eventTime": event_time
            }
        )

        print(f"Stored metadata for {object_key} in DynamoDB.")

    return {
        "statusCode": 200,
        "body": json.dumps({"message": "Processed S3 event"})
    }

The Lambda execution role was given permission to write to DynamoDB (for learning, AmazonDynamoDBFullAccess was attached; in production, a least-privilege policy is recommended).

4️⃣ S3 Trigger

In Lambda, an S3 trigger was added:
Event source: the S3 bucket used for uploads
Event type: All object create events
Every time a file is uploaded to S3, Lambda is automatically invoked.

🧪 Testing

Upload a file to the S3 bucket (any png, jpg, pdf, or txt file).
Wait a few seconds.
Go to DynamoDB → FileMetadata table → Explore table items.
Confirm that a new item appears with:
objectKey
bucket
size
eventTime

CloudWatch Logs can be used to debug or inspect the raw event and Lambda prints.

