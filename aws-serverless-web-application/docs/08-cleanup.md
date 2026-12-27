# Resource Cleanup

## 1. Objective

Decommission all AWS resources provisioned for the Ritual Roast serverless web application to avoid unnecessary ongoing charges.

## 2. Resource Cleanup

Resources were deleted in reverse dependency order following successful application validation.

| AWS Service | Resource | Status |
|---|---|---|
| Amazon CloudFront | Serverless distribution | Deleted |
| Amazon CloudFront | Origin Access Control | Deleted |
| Amazon S3 | `ritual-roast-serverless-recipes-025` | Deleted |
| Amazon API Gateway | Recipe REST API | Deleted |
| AWS Lambda | AddRecipe function | Deleted |
| AWS Lambda | GetRecipe function | Deleted |
| Amazon DynamoDB | `recipes` table | Deleted |
| Amazon CloudWatch | Associated Lambda log groups | Deleted |
| AWS IAM | `ritual-roast-lambda-dynamodb-access` | Deleted |

## 3. Cleanup Considerations

- Disable the CloudFront distribution before deleting it.
- Remove the associated Origin Access Control after deleting the distribution.
- Empty the S3 bucket before deleting it.
- Remove API Gateway and Lambda resources.
- Delete the DynamoDB table and any unnecessary project-specific backups.
- Remove CloudWatch log groups to avoid unnecessary storage charges.
- Delete the IAM execution role after removing dependent Lambda functions.

## 4. Cleanup Result

All AWS resources provisioned for this project were deleted following successful application validation.

The project documentation and implementation screenshots are retained in the GitHub repository for future reference.

AWS Billing and Cost Explorer should be reviewed for any delayed usage charges.
