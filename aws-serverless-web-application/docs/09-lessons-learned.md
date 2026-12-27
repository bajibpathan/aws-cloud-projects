# Lessons Learned

## 1. Serverless Architecture

- Build an end-to-end web application using AWS managed services without provisioning servers.
- Separate frontend delivery, API management, application logic and data persistence.
- Understand how serverless components communicate with each other.

## 2. AWS Service Integration

- Configure API Gateway REST API methods to invoke Lambda functions.
- Integrate Lambda functions with DynamoDB for data persistence.
- Configure frontend JavaScript to communicate with deployed API endpoints.
- Deliver static application content through CloudFront using Amazon S3 as the origin.

## 3. Security

- Use IAM execution roles to grant Lambda functions access to AWS services.
- Keep S3 buckets private using Block all public access.
- Configure CloudFront Origin Access Control to access private S3 objects.
- Restrict S3 bucket policy permissions to a specific CloudFront distribution.
- Understand the role of CORS in cross-origin browser communication.

## 4. Troubleshooting

- Use AWS CLI as an alternative to console-based configuration.
- Inspect existing API Gateway configurations before creating new resources.
- Understand the relationship between method responses and integration responses.
- Declare response headers before configuring integration response mappings.
- Redeploy REST APIs after configuration changes.

## 5. Application Validation

- Validate frontend accessibility through CloudFront.
- Verify recipe submission and retrieval through API Gateway and Lambda.
- Confirm data persistence in DynamoDB.
- Validate CORS functionality and private S3 access restrictions.

## 6. Cost Management

- Understand the usage-based pricing model of serverless services.
- Avoid unnecessary infrastructure components for small applications.
- Remove AWS resources after completing hands-on projects.

## 7. Future Improvements

- Implement least-privilege IAM policies.
- Introduce API authentication and authorization using Amazon Cognito.
- Restrict CORS to the application origin.
- Implement API request validation and throttling.
- Configure AWS WAF for application protection.
- Implement CloudWatch dashboards and alarms.
- Automate infrastructure deployment using Terraform.
- Introduce CI/CD pipelines for application deployments.
- Perform performance, scalability and resilience testing.
