# Cost Considerations

## 1. Overview

The Ritual Roast application uses a serverless architecture to minimize infrastructure management and reduce costs associated with continuously running compute resources.

## 2. AWS Service Cost Drivers

| AWS Service | Primary Cost Drivers |
|---|---|
| Amazon CloudFront | Data transfer and HTTP/HTTPS requests |
| Amazon S3 | Object storage, requests and data transfer where applicable |
| Amazon API Gateway | API requests and applicable data transfer |
| AWS Lambda | Invocation count, execution duration and allocated memory |
| Amazon DynamoDB | Read/write capacity or requests, storage and backups |
| Amazon CloudWatch | Log ingestion, storage and monitoring |
| AWS IAM | No additional charge for standard IAM functionality |

## 3. Cost Optimization Decisions

- Used Lambda instead of continuously running EC2 instances.
- Used DynamoDB instead of a provisioned relational database.
- Hosted static frontend files in Amazon S3.
- Used CloudFront to cache and deliver static content.
- Avoided dedicated VPC infrastructure, NAT Gateways and load balancers.
- Did not enable AWS WAF for the lab.
- Deleted all project resources after successful validation.

## 4. Production Cost Optimization

- Configure AWS Budgets and billing alerts.
- Review Lambda memory allocation and execution duration.
- Configure appropriate CloudWatch log retention periods.
- Optimize CloudFront cache settings.
- Select DynamoDB capacity mode based on workload characteristics.
- Monitor API request volumes and configure appropriate throttling.
- Review service usage periodically using AWS Cost Explorer.

## 5. Cost Summary

The serverless architecture provides a usage-based cost model suitable for applications with variable or unpredictable traffic.

Actual deployment costs were not measured as part of this project.

## References

- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
- [Amazon DynamoDB Pricing](https://aws.amazon.com/dynamodb/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
