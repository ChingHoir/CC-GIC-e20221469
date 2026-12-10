# Midterm Practical Exam — Variant 4 (Cross-AZ EBS Recovery & Secure S3)

- **Student name:** Huy Chanchhinghoir
- **Student ID:** e20221469
- **Learner Lab user name:** voclabs/user5619305=HUY_CHANCHHINGHOIR
- **S3 Bucket name:** midterm-assets-e20221469
- **Date completed:** 2026-12-03

## 1. Custom Multi-AZ VPC & /25 Subnets
![dr-vpc subnets across AZ A and AZ B](images/01-vpc-subnets-rt.png)

## 2. AZ-A EBS Data & Completed Snapshot
![AZ-A EBS volume and completed snapshot](images/02-ebs-aza-and-snap.png)

## 3. AZ-A Failure & Cross-AZ Recovery in AZ-B
![AZ-A terminated and AZ-B recovered volume](images/03-aza-terminated.png)
![Recovered data verified in the us-east-1b terminal](images/04-ebs-azb-recovered.png)

## 4. Selective-Public S3 Policy (`public/*` vs `private/*`)
![S3 bucket policy JSON](images/05-s3-bucket-policy.png)
![public/banner.html 200 OK](images/06-s3-public-ok.png)
![private/secret.txt AccessDenied](images/07-s3-private-denied.png)

## 5. S3 Versioning & 30-Day Standard-IA Lifecycle
![Versioning enabled and 30d Standard-IA lifecycle](images/08-s3-versioning-lifecycle.png)

## Clean-Up Confirmation
- [x] `web-az-b`, `recovered-vol`, `app-data-snap`, S3 bucket (all versions emptied), `web-sg`, `dr-igw`, and `dr-vpc` deleted.
