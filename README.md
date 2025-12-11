Understanding and Building an Amazon S3 File Storage System
Uploads • Retrieval • Versioning • Storage Classes • Lifecycle Policies

Amazon S3 (Simple Storage Service) is one of AWS's most powerful and widely used cloud services.
This guide explains how to build and understand an S3-based file storage system, including storing files, retrieving them, managing versions, choosing storage classes, and applying lifecycle rules.

📌 What Is Amazon S3?

Amazon S3 is an object storage service designed for storing any amount of data with high durability, scalability, and availability.
It’s used for:

Static website hosting

File uploads (images, documents, videos)

Backups and archival

Application asset storage

Big data workloads

🏗️ 1. Creating an S3 Bucket
Steps:

Log in to the AWS Management Console.

Search for S3 and open the service.

Click Create Bucket.

Provide:

Bucket Name (must be globally unique)

Region (use the closest region for performance)

Configure Bucket Options:

Block all public access (recommended unless hosting a public website)

Click Create Bucket.
<img width="1005" height="785" alt="image" src="https://github.com/user-attachments/assets/1af636c1-1c4d-48e9-9d6d-5026417bfb72" />

Your bucket is now ready for file storage.

📤 2. Uploading Files to S3

Files in S3 are stored as Objects inside buckets.

Upload via AWS Console:

Open your bucket.

Click Upload.

Add file(s).

Choose permissions (public or private).

Click Upload.
<img width="1866" height="796" alt="image" src="https://github.com/user-attachments/assets/e2554cb1-92da-4275-a532-5aea2928066c" />

Upload via AWS CLI:
aws s3 cp myfile.jpg s3://my-bucket/

Upload via SDK (Node.js example):
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "us-east-1" });

await s3.send(
  new PutObjectCommand({
    Bucket: "my-bucket",
    Key: "uploads/myfile.jpg",
    Body: fileBuffer,
  })
);

📥 3. Retrieving Files from S3
Public Object URL:

If an object is public:

https://<bucket-name>.s3.<region>.amazonaws.com/<key>

Download via AWS CLI:
aws s3 cp s3://my-bucket/uploads/myfile.jpg .

Generate a Pre-Signed URL (temporary access):
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const url = await getSignedUrl(
  s3,
  new GetObjectCommand({
    Bucket: "my-bucket",
    Key: "uploads/myfile.jpg",
  }),
  { expiresIn: 3600 }
);

console.log(url); // valid for 1 hour

🔁 4. Understanding S3 Versioning

Versioning allows S3 to keep multiple versions of the same object instead of replacing it.


Enable Versioning:

Open your bucket → Properties.

Scroll to Bucket Versioning.

Click Enable.
<img width="1815" height="306" alt="image" src="https://github.com/user-attachments/assets/94620ad6-b84b-4821-8c4a-264601db850c" />

Benefits:

Protects against accidental deletions

Allows restoring previous versions

Helps in auditing file changes

Example of versioned object keys:
myfile.txt (version ID: 1)
myfile.txt (version ID: 2)
myfile.txt (version ID: 3)


You can restore any version at any time.

🏷️ 5. S3 Storage Classes Explained

Amazon S3 provides different storage classes depending on cost, access frequency, and retention needs.

Storage Class	When to Use	Cost
S3 Standard	Frequently accessed data	Higher
S3 Standard-IA (Infrequent Access)	Data accessed occasionally	Lower
S3 One Zone-IA	Non-critical data, one AZ only	Lower
S3 Intelligent-Tiering	Automatically moves data between tiers	Adaptive
S3 Glacier Instant Retrieval	Archival with instant access	Cheap storage
S3 Glacier Flexible Retrieval	Archive with minutes-hours access	Very cheap
S3 Glacier Deep Archive	Long-term backups (years)	Cheapest

You can choose storage classes during upload or lifecycle policies.

♻️ 6. Lifecycle Policies
<img width="1895" height="807" alt="image" src="https://github.com/user-attachments/assets/e1890ef6-d354-46cf-b41e-c398c25f96cd" />

Lifecycle policies automate transitions between storage classes and the deletion of objects.
<img width="1862" height="808" alt="image" src="https://github.com/user-attachments/assets/808eab62-4051-46f0-8fb7-49bae3dac6a9" />

Example Use Cases:

Move files to Infrequent Access after 30 days

Archive old logs to Glacier Deep Archive after 180 days

Delete old versions automatically

Expire objects after 1 year

Steps to Create Lifecycle Policy:

Open your bucket.

Go to Management → Lifecycle Rules.

Click Create Lifecycle Rule.

Configure:

Rule name

Filter (e.g., /logs/*)

Actions:

Transition objects between storage classes

Expire objects

Clean up old versions

Save the rule.
<img width="1862" height="808" alt="image" src="https://github.com/user-attachments/assets/124defc7-28fb-4164-aa59-8009e7aeeb00" />

Example Lifecycle Rule (JSON):
{
  "Rules": [
    {
      "ID": "ArchiveOldFiles",
      "Prefix": "uploads/",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 180,
          "StorageClass": "DEEP_ARCHIVE"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    }
  ]
}
<img width="1856" height="867" alt="image" src="https://github.com/user-attachments/assets/db3e5882-0e56-4863-a4a1-76049e0490f6" />
<img width="1881" height="873" alt="image" src="https://github.com/user-attachments/assets/97711b02-94bc-40c5-a258-2327be98e0ab" />

🧠 7. Best Practices for S3 File Storage

Use pre-signed URLs for secure, temporary uploads and downloads.

Enable Versioning for protection against accidental deletion.

Turn on MFA Delete for high-security buckets.

Use Lifecycle Policies to save cost.

Use S3 Intelligent-Tiering when unsure of access patterns.

Never store credentials in your code.

Use Bucket Policies and IAM roles for secure access control.
