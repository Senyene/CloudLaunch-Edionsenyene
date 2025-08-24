# My CloudLaunch Project Setup

## Introduction: My Journey with CloudLaunch

I created this repository to document my work on the CloudLaunch project, a lightweight platform I built using AWS. I used S3 for hosting a static website and storing private documents, IAM for managing access, and VPC for designing a network layout. I kept everything within the AWS Free Tier, avoiding paid services like EC2, NAT Gateways, or RDS, and I did all the setup manually in the AWS Management Console. I prepared this project for my instructor’s assessment, and I set up `cloudlaunch-user` specifically for their use.

## Task 1: Setting Up My S3 Buckets and IAM

### My Public Website Bucket: cloudlaunch-site-bucket-edionsenyene

I set up `cloudlaunch-site-bucket-edionsenyene` to host my static website. I uploaded a simple `index.html` file with the content `<html><body><h1>Welcome to CloudLaunch</h1></body></html>`. I enabled static website hosting and set `index.html` as the index document. To make it publicly accessible, I added this bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cloudlaunch-site-bucket-edionsenyene/*"
    }
  ]
}
```

I disabled public access blocks for bucket policies to ensure it works. My instructor can access the website at http://cloudlaunch-site-bucket-edionsenyene.s3-website-us-east-1.amazonaws.com.

### My CloudFront Setup for Better Performance

I added a CloudFront distribution named `cloudlaunch` to enhance my website with HTTPS and global caching. I configured it to use the origin `cloudlaunch-site-bucket-edionsenyene.s3-website-us-east-1.amazonaws.com`. I set the viewer protocol policy to redirect HTTP to HTTPS (I confirmed this in the behaviors tab) and set the default root object to `index.html`. The CloudFront URL is https://d3smfwds9c264y.cloudfront.net, and I tested it to ensure it loads securely for my instructor’s assessment.

### My Private Storage Bucket: cloudlaunch-private-bucket

I created `cloudlaunch-private-bucket` for storing internal documents. I enabled "Block all public access" to keep it secure. I rely on IAM to control access, allowing `cloudlaunch-user` to upload and download files but not delete them, which my instructor can verify.

### My Restricted View Bucket: cloudlaunch-visible-only-bucket

I set up `cloudlaunch-visible-only-bucket` to list objects without accessing their contents. I enabled "Block all public access" here, and I use IAM to limit permissions to listing only, which my instructor can test with `cloudlaunch-user`.

### My IAM User Setup: Preparing cloudlaunch-user for Assessment

I created `cloudlaunch-user` for my instructor’s assessment instead of using it myself. I enabled console access and required a password reset on the first login. I attached this custom policy to manage the resources:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListAllMyBuckets"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::cloudlaunch-site-bucket-edionsenyene",
        "arn:aws:s3:::cloudlaunch-private-bucket",
        "arn:aws:s3:::cloudlaunch-visible-only-bucket"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::cloudlaunch-site-bucket-edionsenyene/*"]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": ["arn:aws:s3:::cloudlaunch-private-bucket/*"]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeVpcs",
        "ec2:DescribeSubnets",
        "ec2:DescribeRouteTables",
        "ec2:DescribeInternetGateways",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["cloudfront:GetDistribution", "cloudfront:ListDistributions"],
      "Resource": "*"
    }
  ]
}
```

This policy lets `cloudlaunch-user` list all buckets, download from the public bucket, upload and download from the private bucket (but not delete), list objects in the restricted bucket without downloading, view VPC components, and see the CloudFront distribution. My instructor can log in to verify these permissions.

## Task 2: Designing My VPC Network

### My VPC Creation: cloudlaunch-vpc

I created a VPC named `cloudlaunch-vpc` with a CIDR block of `10.0.0.0/16` to set up a secure network for future expansion, which my instructor can inspect.

### My Subnets Setup

- **Public Subnet**: I named it `cloudlaunch-public-subnet` with CIDR `10.0.1.0/24`. I enabled auto-assign public IP for future public-facing services.
- **Application Subnet**: I called it `cloudlaunch-app-subnet` with CIDR `10.0.2.0/24`, keeping it private.
- **Database Subnet**: I set up `cloudlaunch-db-subnet` with CIDR `10.0.3.0/28`, also private for database services.

### My Internet Gateway: cloudlaunch-igw

I added an Internet Gateway named `cloudlaunch-igw` and attached it to `cloudlaunch-vpc` to allow internet access for my public subnet, which my instructor can review.

### My Route Tables Configuration

- **Public Route Table**: I named it `cloudlaunch-public-rt` and associated it with `cloudlaunch-public-subnet`. I added a route sending all internet traffic (`0.0.0.0/0`) to `cloudlaunch-igw`.
- **Private Route Tables**: I created `cloudlaunch-app-rt` for the app subnet and `cloudlaunch-db-rt` for the database subnet. I kept these private with only the local route (`10.0.0.0/16`), avoiding internet access.

### My Security Groups

- **App Security Group**: I named it `cloudlaunch-app-sg`. I allowed inbound HTTP (port 80) traffic only from within my VPC (`10.0.0.0/16`).
- **Database Security Group**: I called it `cloudlaunch-db-sg`. I permitted inbound MySQL (port 3306) traffic only from the app subnet (`10.0.2.0/24`).

## My AWS Account Details for Assessment

- **Console URL**: I provide https://6038....signin.aws.amazon.com/console for my instructor (I’ll replace the ellipsis with my full account ID).
- **Account ID**: My account ID is 6038... (I’ll provide the complete ID).
- **Account Alias**: I might set an alias, but if not, my instructor can use my account ID.
- **User**: I prepared `cloudlaunch-user` for my instructor’s assessment. It requires a password reset on the first login, and I set this up at 01:49 PM WAT on Sunday, August 24, 2025.

## My Cleanup Plan

To avoid any charges after assessment, I plan to:
- Delete my S3 buckets after emptying them.
- Disable and delete my CloudFront distribution.
- Remove VPC components, including security groups, route tables, subnets, the internet gateway, and the VPC.