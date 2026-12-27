# Security Design

## 1. Security Overview

The Ritual Roast application uses AWS-native security controls to manage service permissions, protect application data, and secure communication between components.

## 2. IAM Configuration

A dedicated IAM execution role has been created for the Lambda functions.

**Role name:** `ritual-roast-lambda-dynamodb-access`

### Permission Policies

| Policy | Purpose |
|---|---|
| `AmazonDynamoDBFullAccess` | Allows Lambda to access DynamoDB |
| `AWSLambdaBasicExecutionRole` | Allows Lambda to write logs to CloudWatch |

### Trust Relationship

The role must allow the Lambda service (`lambda.amazonaws.com`) to assume it.

### Design Tradeoff

The lab uses `AmazonDynamoDBFullAccess` to simplify implementation. In production, permissions should be restricted to the required DynamoDB table and operations.

## 3. Security Controls

| Component | Security Control | Status |
|---|---|---|
| IAM | Lambda execution role and permission policies | Configured |
| IAM | Lambda trust relationship | Configured |
| Lambda | Role-based access without hardcoded credentials | Configured |
| DynamoDB | IAM-based access and encryption at rest | Configured |
| API Gateway | HTTPS, CORS and Lambda invocation permissions | Configured |
| Amazon S3 | Block Public Access and encryption at rest | Configured |
| CloudFront | Origin Access Control and HTTPS | Configured |
| CloudWatch | Lambda execution logging | Planned |

## 4. S3 Origin Protection

The S3 bucket will remain private. CloudFront Origin Access Control (OAC) and a restricted bucket policy will allow the authorized CloudFront distribution to retrieve application files.

The bucket policy will be documented after implementation.

## 5. Production Recommendations

- Implement least-privilege IAM policies.
- Use separate execution roles for each Lambda function.
- Implement API authentication and authorization.
- Restrict CORS to trusted origins.
- Enable AWS WAF and appropriate API throttling.
- Configure DynamoDB point-in-time recovery.
- Configure security monitoring and alerts.

These recommendations are outside the current lab scope.

## 6. Implementation Evidence

- [IAM Configuration Screenshots](../screenshots/01-iam/)

## 7. References

- [AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Lambda Execution Roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [CloudFront Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
