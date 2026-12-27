# Deployment Process

## 1. Deployment Overview

The Ritual Roast serverless application is deployed manually using the AWS Management Console.

**AWS Region:** eu-west-2 (London)

## 2. Deployment Sequence

| Phase | Component | Status |
|---|---|---|
| 1 | IAM execution role | Created |
| 2 | DynamoDB table | Created |
| 3 | Lambda functions | Pending |
| 4 | API Gateway | Pending |
| 5 | S3 frontend hosting | Pending |
| 6 | CloudFront distribution | Pending |
| 7 | Application validation | Pending |

## 3. IAM Configuration

### Objective

Create an IAM execution role that allows Lambda functions to access DynamoDB and write execution logs to CloudWatch.

### Implementation

1. Navigate to IAM → Roles → Create role.
2. Select AWS service as the trusted entity.
3. Select Lambda as the use case.
4. Attach the following AWS-managed policies:
   - `AmazonDynamoDBFullAccess`
   - `AWSLambdaBasicExecutionRole`
5. Enter the role name: `ritual-roast-lambda-dynamodb-access`.
6. Review and create the role.

### Validation

- IAM execution role created successfully.
- Required permission policies attached.
- Lambda trust relationship pending verification.
- Runtime permissions will be validated after deploying the Lambda functions.

### Implementation Evidence

- [Lambda Execution Role](../screenshots/01-iam/01-lambda-execution-role.png)
- [Lambda Trust Relationship](../screenshots/01-iam/02-lambda-role-trust-relationship.png)

## 4. DynamoDB Configuration

### Objective

Create a DynamoDB table to store customer recipes.

### Implementation

1. Navigate to DynamoDB → Tables → Create table.
2. Enter the table name as `recipes`.
3. Configure the partition key as `id` with the String data type.
4. Retain the default table settings with on-demand capacity mode.
5. Create the table.

### Validation

- DynamoDB table created successfully.
- Application read and write operations will be validated after Lambda deployment.

### Implementation Evidence

- [DynamoDB Table Configuration](../screenshots/02-dynamodb/01-dynamodb-table-configuration.png)


## 5. Lambda Configuration

### Objective

Deploy two Lambda functions to store and retrieve recipe information from DynamoDB.

### Implementation

1. Navigate to AWS Lambda → Create function.
2. Select Author from scratch.
3. Create the `AddRecipe` function using Python 3.13 and x86_64 architecture.
4. Associate the existing `ritual-roast-lambda-dynamodb-access` execution role.
5. Update the course-provided Python code with the DynamoDB table name `recipes` and Region `eu-west-2`.
6. Replace the default Lambda code and deploy.
7. Repeat the same process for the `GetRecipe` function using its corresponding source code.

### Validation

- Both Lambda functions created successfully.
- Functional testing and DynamoDB access validation are pending.
- CloudWatch execution logs will be verified during testing.

### Implementation Evidence

- [Lambda Functions](../screenshots/03-lambda/01-lambda-functions.png)
- [Add Recipe Configuration](../screenshots/03-lambda/02-add-recipe-configuration.png)
- [Get Recipe Configuration](../screenshots/03-lambda/03-get-recipe-configuration.png)


## 6. API Gateway Configuration

### Objective

Expose the Lambda functions through REST API endpoints for recipe submission and retrieval.

### Implementation

1. Navigate to API Gateway → Create API.
2. Create a REST API named Recipe REST API.
3. Select Edge-optimized endpoint type and IPv4.
4. Create a POST method on the root resource and integrate it with the AddRecipe Lambda function.
5. Create a GET method on the root resource and integrate it with the GetRecipe Lambda function.
6. Deploy the API to the `prod` stage.
7. Copy the API invocation URL for frontend integration.
8. Configure CORS using AWS CLI.
9. Redeploy the API to the `prod` stage.

### Validation

- REST API created successfully.
- GET and POST methods configured.
- OPTIONS mock integration configured.
- CORS preflight response headers configured.
- API deployed to the prod stage.
- End-to-end application validation pending.

### Troubleshooting

An issue was encountered while enabling CORS through the AWS Management Console. The configuration was completed using AWS CLI.

See [Troubleshooting](06-troubleshooting.md) for the root cause and resolution.

## 7. S3 Configuration

### Objective

Host the static frontend application files in a private S3 bucket for delivery through CloudFront.

### Implementation

1. Create a general purpose S3 bucket named `ritual-roast-serverless-recipes-025` in the London region.
2. Retain the Block all public access settings.
3. Keep static website hosting disabled.
4. Copy the API Gateway invocation URL from the prod stage.
5. Update both API URL references in `recipe_api.js`.
6. Update the countdown timer in `index.html` to a future date.
7. Upload the frontend application files and images to the S3 bucket.

### Validation

- S3 bucket created successfully.
- Frontend application files uploaded.
- Application image assets uploaded.
- Screenshots captured.
- Frontend accessibility and functional validation pending CloudFront deployment.

### Screenshots

- [S3 Bucket Objects](../screenshots/05-s3/01-s3-bucket-objects.png)
- [S3 Block Public Access](../screenshots/05-s3/02-s3-block-public-access.png)

## 8. CloudFront Configuration

### Objective

Provide secure access to the frontend application hosted in the private S3 bucket through a CloudFront distribution.

### Implementation

1. Create a CloudFront distribution.
2. Select Amazon S3 as the origin type.
3. Select the `ritual-roast-serverless-recipes-025` bucket.
4. Enable private S3 bucket access using Origin Access Control.
5. Allow CloudFront to configure the S3 bucket policy.
6. Proceed without enabling AWS WAF.
7. Create the distribution and wait for deployment.
8. Configure `index.html` as the default root object.
9. Verify the distribution settings and S3 bucket policy.
10. Access the application using the CloudFront distribution URL.

### Validation

- CloudFront distribution deployed successfully.
- Frontend application accessible through CloudFront.
- End-to-end application flow validated successfully.

### Screenshots

- [CloudFront Distribution](../screenshots/06-cloudfront/01-cloudfront-distribution.png)
- [CloudFront Origin Configuration](../screenshots/06-cloudfront/02-cloudfront-origin-configuration.png)
- [S3 Bucket Policy](../screenshots/06-cloudfront/03-s3-bucket-policy.png)



## 4. Related Documentation

- [Technical Overview](../TECHNICAL_OVERVIEW.md)
- [Security Design](03-security-design.md)
- [Build Tracker](../BUILD_TRACKER.md)
