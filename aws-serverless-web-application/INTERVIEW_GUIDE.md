# Interview Guide — Ritual Roast Serverless Web Application

## 1. Project Introduction

### Q1. Can you explain your serverless AWS project?

I implemented an end-to-end serverless web application on AWS called Ritual Roast.

The frontend was hosted in a private S3 bucket and delivered through CloudFront using Origin Access Control.

API Gateway exposed REST API endpoints that invoked separate Lambda functions for recipe submission and retrieval. DynamoDB was used for data persistence, and IAM execution roles provided the required AWS service permissions.

I also resolved a CORS configuration issue using AWS CLI, successfully validated eight application scenarios and deleted the AWS resources after completing the project.

## 2. Architecture and Design

### Q2. Why did you choose a serverless architecture?

The application did not require continuously running compute resources or complex infrastructure.

Serverless architecture provided:

- Reduced infrastructure management.
- Usage-based pricing.
- Automatic scaling capabilities.
- Independent application components.
- Native integration between AWS managed services.

The trade-offs include cold-start latency, service quotas and dependency on AWS managed services.

### Q3. Explain the end-to-end application request flow.

The browser retrieves static frontend assets from CloudFront, which accesses the private S3 bucket using Origin Access Control.

When a user submits a recipe, frontend JavaScript sends a POST request directly to API Gateway.

API Gateway invokes the recipe submission Lambda function, which writes the data to DynamoDB.

For recipe retrieval, the browser sends a GET request to API Gateway, which invokes the retrieval Lambda function to read data from DynamoDB.

### Q4. Why did you choose DynamoDB instead of Amazon RDS?

The application requires simple recipe storage and retrieval without complex relational queries or joins.

DynamoDB provides a managed NoSQL database with native Lambda integration, flexible data modeling and scaling capabilities without traditional database connection management.

For workloads requiring relational integrity, complex joins or SQL-based reporting, I would evaluate RDS or Aurora.

### Q5. Why did you use two Lambda functions instead of one?

Separate Lambda functions provide independent responsibilities for recipe submission and retrieval.

This approach supports:

- Separation of concerns.
- Independent deployment.
- Independent monitoring.
- Granular IAM permissions in production.
- Simplified troubleshooting.

For a small application, a single Lambda function could also be used to handle multiple operations.

### Q6. Does this architecture require a VPC?

No. The application uses AWS managed services and does not require a customer-managed VPC.

Lambda communicates with DynamoDB using AWS service endpoints without requiring customer-managed subnets or NAT Gateways.

A VPC configuration would be considered if Lambda needed access to private resources such as an RDS database or internal application services.

## 3. API Gateway and Lambda

### Q7. Why did you use REST API instead of HTTP API?

REST API was used as part of the project implementation to demonstrate method-level integrations, deployment stages and CORS configuration.

REST API also supports advanced API management capabilities such as request validation, API keys and usage plans.

For a simpler production workload that does not require these capabilities, HTTP API may provide a more cost-effective solution.

### Q8. What HTTP methods were configured?

| Method | Responsibility |
|---|---|
| POST | Submit recipe information |
| GET | Retrieve recipe information |
| OPTIONS | Handle browser CORS preflight requests |

GET and POST were integrated with their respective Lambda functions. OPTIONS used a mock integration to return the required CORS response headers.

### Q9. What is an API Gateway deployment stage?

A stage represents a named reference to a deployed API configuration.

The application used the `prod` stage.

Changes to the REST API configuration must be deployed to the stage before they become available through its deployed endpoint.

### Q10. What is a Lambda cold start?

A cold start occurs when Lambda initializes a new execution environment before processing an invocation.

Initialization can introduce additional latency.

Potential mitigation techniques include:

- Reducing deployment package size.
- Optimizing initialization code.
- Reusing SDK clients across invocations.
- Evaluating provisioned concurrency for latency-sensitive workloads.

Cold-start performance was not measured in this project.

## 4. Security

### Q11. How did you secure the S3 bucket?

The S3 bucket was configured as a private origin with public access blocked.

CloudFront Origin Access Control was used to access the bucket.

The bucket policy granted the CloudFront service principal permission to retrieve objects, restricted to the associated distribution ARN.

Direct anonymous access to S3 was denied and validated successfully.

### Q12. What is the difference between OAI and OAC?

Origin Access Identity is the older mechanism for restricting CloudFront access to S3 origins.

Origin Access Control uses AWS Signature Version 4 request signing and supports additional capabilities, including SSE-KMS encrypted objects when the required permissions are configured.

OAC is the preferred approach for new supported S3 origin configurations.

### Q13. How did Lambda access DynamoDB without access keys?

Both Lambda functions used an IAM execution role.

Lambda assumed the role and obtained temporary AWS credentials automatically.

This avoided storing long-term AWS access keys in application code.

### Q14. Did you implement least-privilege IAM permissions?

The lab used a shared IAM execution role with the following AWS-managed policies:

- `AmazonDynamoDBFullAccess`
- `AWSLambdaBasicExecutionRole`

Although this simplified implementation, the DynamoDB permissions were broader than necessary.

For production, I would create separate execution roles and restrict each role to the required DynamoDB operations on the `recipes` table.

### Q15. Does CORS provide API authentication?

No. CORS is a browser-enforced mechanism that controls whether frontend JavaScript can access cross-origin responses.

It does not authenticate users or prevent direct API requests from non-browser clients.

For production, I would implement authentication and authorization using an appropriate mechanism such as Amazon Cognito.

## 5. Troubleshooting

### Q16. What technical challenge did you encounter?

I encountered an issue configuring CORS for the API Gateway REST API through the AWS Management Console.

I switched to AWS CLI to inspect and update the existing configuration.

The main challenge was configuring integration response headers before the corresponding method response parameters were declared.

### Q17. How did you resolve the CORS issue?

I performed the following steps:

1. Inspected the existing OPTIONS method configuration.
2. Configured the OPTIONS mock integration.
3. Inspected the existing method response.
4. Added the required method response header parameters.
5. Configured the integration response header mappings.
6. Redeployed the API to the `prod` stage.
7. Validated application functionality.

The application successfully submitted and retrieved recipes after the configuration was completed.

### Q18. What errors did you encounter during troubleshooting?

| Error | Cause |
|---|---|
| ConflictException | Attempted to create a method response that already existed |
| BadRequestException | Integration response mapping referenced an undeclared method response header |

The issue was resolved by updating the existing method response before configuring integration response mappings.

### Q19. How would you troubleshoot an HTTP 403 error from CloudFront?

I would verify:

- S3 origin endpoint configuration.
- CloudFront Origin Access Control association.
- S3 bucket policy and distribution ARN.
- Default root object configuration.
- Requested object path and object existence.
- CloudFront deployment status and cached error responses.

These are troubleshooting steps I would follow for a CloudFront access issue.

## 6. Observability and Performance

### Q20. How would you monitor this application in production?

I would implement observability across the application components.

| Service | Key Metrics |
|---|---|
| CloudFront | Requests, cache hit rate, 4xx and 5xx error rates |
| API Gateway | Request count, latency, integration latency, 4xx and 5xx errors |
| Lambda | Invocations, duration, errors, throttles and concurrency |
| DynamoDB | Consumed capacity, throttled requests and successful request latency |

I would also configure CloudWatch dashboards, alarms, structured logging and distributed tracing where supported.

### Q21. How would you investigate slow API response times?

I would correlate API Gateway latency and integration latency with Lambda execution duration and DynamoDB request latency.

The investigation would include:

- Lambda cold starts.
- Function memory allocation.
- DynamoDB access patterns.
- Inefficient database operations.
- Lambda concurrency and throttling.
- API Gateway throttling.
- Client-side network latency.

This would help identify whether the bottleneck is in the frontend, API layer, application logic or database.

### Q22. How would you performance-test this application?

I would use Apache JMeter to simulate GET and POST API requests under controlled workloads.

The test scenarios would include:

- Baseline testing.
- Load testing.
- Stress testing.
- Spike testing.
- Endurance testing.

I would correlate response times, throughput and error rates with AWS service metrics.

Performance testing was not executed as part of this capstone project.

### Q23. How would you define SLOs for this application?

I would define service-level indicators for:

- API availability.
- Successful recipe submission rate.
- Successful recipe retrieval rate.
- API response latency.
- Frontend availability.

Example SLO targets could include 99.9% API availability and a p95 API response time below 500 milliseconds over an agreed measurement window.

These targets are illustrative and would require business requirements, baseline measurements and workload analysis before adoption.

## 7. Cost and Scalability

### Q24. How does this architecture scale?

CloudFront distributes frontend content through its global edge network.

API Gateway and Lambda provide managed scaling capabilities subject to service quotas and concurrency limits.

DynamoDB supports scaling through on-demand capacity or provisioned capacity with auto scaling.

Although the architecture supports scaling, actual scalability was not load-tested in this project.

### Q25. What are the major cost drivers?

- CloudFront requests and data transfer.
- S3 storage and requests.
- API Gateway request volume.
- Lambda invocations and execution duration.
- DynamoDB capacity usage and storage.
- CloudWatch log ingestion and retention.

I would monitor these costs using AWS Budgets and Cost Explorer.

### Q26. Is serverless always cheaper than EC2 or ECS?

No. Serverless is often cost-effective for intermittent or unpredictable workloads.

For sustained high-volume workloads, continuously running compute resources may provide better cost efficiency.

The decision should be based on traffic patterns, execution duration, resource requirements and operational costs.

## 8. Production Readiness

### Q27. What would you improve before deploying this application to production?

- Implement API authentication and authorization.
- Configure least-privilege IAM roles.
- Restrict CORS to trusted origins.
- Enable API request validation and throttling.
- Implement AWS WAF where appropriate.
- Configure monitoring, alarms and distributed tracing.
- Enable appropriate DynamoDB backup and recovery capabilities.
- Automate infrastructure using Terraform.
- Implement CI/CD pipelines.
- Perform performance, security and resilience testing.

### Q28. Is this application highly available?

The application uses AWS managed services designed for availability and managed scaling.

However, the backend was deployed in a single AWS region.

Multi-region disaster recovery, failover behavior and application-level resilience were not implemented or validated.

I would not claim a specific availability target without appropriate testing and operational evidence.

### Q29. How would you automate this deployment?

I would use Terraform to provision:

- IAM execution roles and policies.
- DynamoDB table.
- Lambda functions.
- API Gateway resources and integrations.
- S3 bucket and bucket policy.
- CloudFront distribution and Origin Access Control.
- CloudWatch log groups and alarms.

A CI/CD pipeline would validate infrastructure changes, deploy application artifacts and execute post-deployment smoke tests.

### Q30. What was your contribution to this project?

The application source code was provided through the IaaS Academy training program.

My hands-on contribution included AWS infrastructure deployment, service configuration, security configuration, API Gateway troubleshooting using AWS CLI, end-to-end validation, architecture documentation and resource cleanup.

## 9. Key Interview Takeaways

- Explain the architecture before discussing individual AWS services.
- Explain why a service was selected and its trade-offs.
- Clearly distinguish implemented features from proposed improvements.
- Use the CORS troubleshooting issue as a practical problem-solving example.
- Connect observability and performance engineering experience to cloud architecture.
- Avoid claiming production readiness or performance results without supporting evidence.
