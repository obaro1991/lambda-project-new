Project Overview

Build a serverless URL shortener using AWS services.

Technologies Used
Frontend: HTML + JavaScript hosted on S3
Backend: AWS Lambda (Python)
API: API Gateway (HTTP API)
Storage: S3 Bucket
Redirect System: S3 Static Website Hosting
Project Architecture
User → Frontend (S3 Website)
        ↓
    API Gateway
        ↓
     Lambda Function
        ↓
   S3 Bucket Database
        ↓
 Short URL Redirect
Prerequisites

Before starting, ensure you have:

AWS account
Basic AWS knowledge
Text editor
GitHub repository files:
index.html
lambda_function.py
STEP 1 — Create S3 Buckets

You need 2 S3 buckets.

Bucket A — URL Storage Bucket

This bucket stores shortened URL mappings.

Steps
Open AWS Console
Go to S3
Click Create Bucket
Configuration
Setting	Value
Bucket Name	url-shortener-data-12345
Region	Closest region
Block Public Access	Disable

Bucket name must be globally unique.

Important
Uncheck:
Block all public access
Check acknowledgment box
Click Create Bucket
Bucket B — Frontend Bucket

This bucket hosts your frontend website.

Steps
Create another bucket
Bucket name example:
url-shortener-frontend-12345
Important

Again:

Disable Block all public access
STEP 2 — Enable Static Website Hosting

Do this for both buckets.

Steps
Open bucket
Go to:
Properties → Static website hosting
Click:
Enable
Set:
Field	Value
Index Document	index.html
Error Document	error.html
Save changes
STEP 3 — Create Lambda Function
Create Function
Steps
Go to:
AWS Lambda
Click:
Create Function
Configuration
Setting	Value
Function Name	url-shortener-backend
Runtime	Python 3.14
Architecture	x86_64
Click:
Create Function
STEP 4 — Configure Lambda Environment Variables
Add Environment Variables
Steps
Open Lambda function
Go to:
Configuration → Environment Variables
Click:
Edit
Add Variables
Key	Value
BUCKET_NAME	url-shortener-data-12345
BASE_URL	http://url-shortener-data-12345.s3-website-us-east-1.amazonaws.com
Save
STEP 5 — Upload Lambda Code
Steps
Open lambda_function.py
Copy all code
Paste into Lambda editor
Click:
Deploy
STEP 6 — Add Lambda Permissions

Lambda needs permission to access S3.

Steps
In Lambda:
Configuration → Permissions
Click the execution role
IAM page opens
Click:
Add Permissions → Attach Policies
Search:
AmazonS3FullAccess
Attach policy
STEP 7 — Create API Gateway

Use HTTP API.

Create API
Steps
Go to:
API Gateway
Click:
Create API
Select:
HTTP API
Click:
Build
STEP 8 — Connect Lambda to API Gateway
Add Integration
Setting	Value
Integration Type	Lambda
Lambda Function	url-shortener-backend
Version	2.0

Click:
Create

STEP 9 — Create API Routes
Route 1 — Shorten URL
Setting	Value
Method	POST
Path	/shorten

Connect to Lambda.

Route 2 — Stats
Setting	Value
Method	GET
Path	/stats

Connect to Lambda.

Route 3 — CORS Route
Setting	Value
Method	OPTIONS
Path	/{proxy+}

Connect to Lambda.

STEP 10 — Configure CORS
Settings
Setting	Value
Allow Origin	*
Allow Methods	GET, POST, OPTIONS
Allow Headers	Content-Type

Click:
Create

STEP 11 — Copy API Endpoint

After API creation:

You’ll receive an Invoke URL like:

https://abcdef123.execute-api.us-east-1.amazonaws.com

Save this URL.

You will use it inside the frontend.

STEP 12 — Deploy Frontend
Upload Frontend
Steps
Open frontend bucket
Click:
Upload
Upload:
index.html
STEP 13 — Make Frontend Public
Add Bucket Policy

Go to:

Permissions → Bucket Policy

Paste:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::url-shortener-frontend-12345/*"
    }
  ]
}

Save changes.

STEP 14 — Set Content-Type
Steps
Open:
index.html
Go to:
Properties → Metadata

Ensure:

Content-Type = text/html
STEP 15 — Configure Redirect Bucket Policy

Your storage bucket must also allow public reads.

Add Policy

Go to:

Permissions → Bucket Policy

Paste:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::url-shortener-data-12345/*"
    }
  ]
}

Save changes.

STEP 16 — Test the API
Example Request
curl -X POST \
https://your-api-id.execute-api.us-east-1.amazonaws.com/shorten \
-H "Content-Type: application/json" \
-d '{"url":"https://www.example.com"}'
Example Response
{
  "shortUrl": "http://bucket.s3-website-us-east-1.amazonaws.com/abc123",
  "shortCode": "abc123",
  "originalUrl": "https://www.example.com"
}
STEP 17 — Test URL Redirection
Steps
Copy generated short URL
Open in browser
Verify redirect works
STEP 18 — Open Frontend Website
Steps
Open S3 static website endpoint
Enter long URL
Click:
Shorten
Copy generated short URL
OPTIONAL — Custom Domain Setup

Use your own domain:

https://go.yourdomain.com/abc123
Steps
1. Purchase Domain

Use:

Route 53
GoDaddy
Namecheap
2. Create CloudFront Distribution

Point CloudFront to:

Your S3 bucket
3. Configure DNS

Point domain/subdomain to CloudFront.

Final Project Structure
Frontend (S3)
│
├── index.html
│
Backend (Lambda)
│
├── lambda_function.py
│
API Gateway
│
└── /shorten
    /stats
Final Result

You now have:

A serverless URL shortener
Public frontend website
API-based backend
URL redirection system
AWS cloud deployment