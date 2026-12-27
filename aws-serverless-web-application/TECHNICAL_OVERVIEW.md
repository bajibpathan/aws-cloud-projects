# Technical Overview — Ritual Roast Serverless Web Application

## 1. Environment Details

| Parameter | Configuration |
|---|---|
| Application | Ritual Roast |
| Architecture | Serverless |
| Cloud Provider | AWS |
| AWS Region | eu-west-2 (London) |
| Deployment method | AWS Management Console and AWS CLI |
| Environment | Training / Lab |
| Implementation status | Completed |
| Application validation | Passed — 8/8 |
| Resource cleanup | Completed |

This document describes the AWS resource configurations used during the implementation. All project resources were deleted following successful application validation.

## 2. AWS Resource Inventory

| AWS Service | Resource | Implementation | Cleanup |
|---|---|---|---|
| IAM | `ritual-roast-lambda-dynamodb-access` | Completed | Deleted |
| DynamoDB | `recipes` table | Completed | Deleted |
| Lambda | AddRecipe function | Completed | Deleted |
| Lambda | GetRecipe function | Completed | Deleted |
| API Gateway | Recipe REST API | Completed | Deleted |
| S3 | `ritual-roast-serverless-recipes-025` | Completed | Deleted |
| CloudFront | Frontend distribution | Completed | Deleted |
| CloudFront | Origin Access Control | Completed | Deleted |
| CloudWatch | Associated Lambda log groups | Logging permissions configured | Cleanup completed |

## 3. IAM Configuration

### Lambda Execution Role

| Parameter | Configuration |
|---|---|
| Role name | `ritual-roast-lambda-dynamodb-access` |
| Trusted entity | AWS Service — Lambda |
| Trust principal | `lambda.amazonaws.com` |
| Service scope | Global |
| Associated resources | AddRecipe and GetRecipe Lambda functions |

### Attached Permission Policies

| Policy | Type | Purpose |
|---|---|---|
| `AmazonDynamoDBFullAccess` | AWS managed | DynamoDB access |
| `AWSLambdaBasicExecutionRole` | AWS managed | CloudWatch logging permissions |

Both Lambda functions used the shared execution role to obtain temporary AWS credentials and access DynamoDB.

The DynamoDB full-access policy was used to simplify the lab implementation. Production implementations should use dedicated least-privilege execution roles restricted to the required DynamoDB table and operations.

## 4. Amazon DynamoDB

| Parameter | Configuration |
|---|---|
| Table name | `recipes` |
| Region | eu-west-2 (London) |
| Partition key | `id` |
| Partition key data type | String |
| Sort key | None |
| Capacity mode | On-demand |
| Table settings | Default |

The table provided persistent storage for recipe information submitted through the application.

Both Lambda functions interacted with the DynamoDB table using the AWS SDK.

Recipe storage and retrieval were successfully validated during end-to-end application testing.

## 5. AWS Lambda

| Parameter | Add Recipe | Get Recipe |
|---|---|---|
| Function name | `AddRecipe` | `GetRecipe` |
| Region | eu-west-2 | eu-west-2 |
| Runtime | Python 3.13 | Python 3.13 |
| Architecture | x86_64 | x86_64 |
| Execution role | `ritual-roast-lambda-dynamodb-access` | `ritual-roast-lambda-dynamodb-access` |
| DynamoDB table | `recipes` | `recipes` |
| VPC attachment | None | None |
| API Gateway integration | POST | GET |
| Purpose | Store recipes | Retrieve recipes |

Both functions used the course-provided Python source code configured to access the `recipes` table in eu-west-2.

### Functional Responsibilities

| Function | Responsibility |
|---|---|
| AddRecipe | Process recipe submission requests and persist recipe information in DynamoDB |
| GetRecipe | Retrieve recipe information from DynamoDB and return it to the application |

Both functions were successfully validated through the application's recipe submission and retrieval workflows.

Function memory allocation, timeout and handler settings were not separately recorded in this document.

## 6. Amazon API Gateway

| Parameter | Configuration |
|---|---|
| API name | Recipe REST API |
| API type | REST API |
| Region | eu-west-2 (London) |
| Endpoint type | Edge-optimized |
| IP address type | IPv4 |
| Resource path | `/` |
| Deployment stage | `prod` |
| Backend integration | AWS Lambda |
| CORS preflight | Configured using AWS CLI |
| Allowed origins | `*` |
| Allowed methods | GET, POST, OPTIONS |

### API Methods

| Method | Resource | Integration | Purpose |
|---|---|---|---|
| POST | `/` | AddRecipe Lambda | Submit recipes |
| GET | `/` | GetRecipe Lambda | Retrieve recipes |
| OPTIONS | `/` | Mock integration | Handle CORS preflight requests |

### Invocation URL

The deployed API invocation URL was configured in the frontend JavaScript file, `recipe_api.js`.

The frontend application communicated directly with API Gateway for backend operations.

### Implementation Notes

CORS preflight configuration was completed using AWS CLI after encountering an issue with the AWS Management Console.

The resolution involved:

- Inspecting the existing OPTIONS method configuration.
- Configuring the mock integration.
- Updating method response header parameters.
- Configuring integration response header mappings.
- Redeploying the REST API to the `prod` stage.

End-to-end application integration and CORS functionality were successfully validated.

Wildcard CORS was used for the lab. Production implementations should restrict allowed origins to trusted application domains.

See [Troubleshooting Documentation](docs/06-troubleshooting.md).

## 7. Amazon S3

Amazon S3 hosted the static frontend application files, which were delivered through CloudFront.

| Parameter | Configuration |
|---|---|
| Bucket name | `ritual-roast-serverless-recipes-025` |
| Region | eu-west-2 (London) |
| Bucket type | General purpose |
| Block public access | Enabled |
| Static website hosting | Disabled |
| Bucket access | Private |
| CloudFront origin access | Origin Access Control (OAC) |

### Frontend Application Files

| File / Directory | Purpose |
|---|---|
| `index.html` | Frontend application interface |
| `recipe_api.js` | Integration with API Gateway |
| `images/` | Application image assets |

### Design Considerations

- The S3 bucket was configured as a private origin.
- CloudFront delivered the frontend application content.
- The frontend communicated directly with API Gateway.
- Origin Access Control and the S3 bucket policy permitted access by the associated CloudFront distribution.
- Direct anonymous access to S3 was blocked and successfully validated.

## 8. Amazon CloudFront

Amazon CloudFront provided global delivery of the static frontend application hosted in the private S3 bucket.

| Parameter | Configuration |
|---|---|
| Distribution name | `ritual-roast-serverless-distribution` |
| Service scope | Global |
| Origin type | Amazon S3 |
| Origin bucket | `ritual-roast-serverless-recipes-025` |
| Origin Access Control | Enabled |
| Default root object | `index.html` |
| Supported HTTP version | HTTP/2 |
| AWS WAF | Disabled |
| Custom domain | Not configured |

### Design Considerations

- CloudFront provided global delivery and caching capabilities for frontend content.
- Origin Access Control enabled authenticated access to the private S3 origin.
- The S3 bucket policy restricted CloudFront access to the configured distribution.
- Backend API requests were sent directly to API Gateway rather than through the application's CloudFront distribution.
- AWS WAF was not enabled for the purposes of this lab.

Frontend accessibility and application functionality through CloudFront were successfully validated.

## 9. Amazon CloudWatch

| Parameter | Configuration |
|---|---|
| Lambda logging permissions | Configured through `AWSLambdaBasicExecutionRole` |
| Default log group naming | `/aws/lambda/<function-name>` |
| Log retention | Not separately recorded |
| Custom alarms | Not configured |
| Custom dashboards | Not configured |

The Lambda execution role provided the permissions required to publish function logs to CloudWatch.

Detailed log analysis, custom monitoring dashboards and alarm configuration were outside the scope of this implementation.

### Operational Metrics

The following AWS service metrics are relevant for monitoring this architecture in production.

| Service | Relevant Metrics |
|---|---|
| Lambda | Invocations, Errors, Duration, Throttles, ConcurrentExecutions |
| API Gateway | Count, Latency, IntegrationLatency, 4XXError, 5XXError |
| DynamoDB | ConsumedReadCapacityUnits, ConsumedWriteCapacityUnits, ThrottledRequests, SuccessfulRequestLatency |
| CloudFront | Requests, TotalErrorRate, 4xxErrorRate, 5xxErrorRate |

These metrics represent monitoring opportunities rather than performance measurements collected during the project.

## 10. Service Dependencies

| Component | Dependencies |
|---|---|
| Add Recipe Lambda | IAM execution role, DynamoDB |
| Get Recipe Lambda | IAM execution role, DynamoDB |
| API Gateway | Lambda functions and invocation permissions |
| CloudFront | S3 bucket, OAC, S3 bucket policy |
| Frontend application | API Gateway invocation URL |
| CloudWatch Logs | Lambda execution role permissions |

The application did not require customer-managed VPCs, subnets, NAT Gateways or load balancers.

## 11. Security Configuration Summary

| Security Control | Implementation Status |
|---|---|
| Lambda execution role | Implemented |
| DynamoDB access permissions | Configured through AWS-managed policy |
| CloudWatch logging permissions | Configured through AWS-managed policy |
| Temporary IAM role credentials | Implemented |
| S3 Block Public Access | Implemented |
| CloudFront Origin Access Control | Implemented |
| Restricted S3 bucket policy | Implemented |
| HTTPS endpoints | Implemented |
| API Gateway CORS | Implemented — wildcard origin |
| Direct anonymous S3 access restriction | Validated |
| Least-privilege DynamoDB permissions | Production recommendation |
| API authentication and authorization | Not implemented |
| AWS WAF | Outside lab scope |

The implemented security controls were appropriate for the learning objectives of the project. Additional security hardening would be required before production deployment.

See [Security Design](docs/03-security-design.md).

## 12. Resource Lifecycle Summary

| Milestone | Status |
|---|---|
| Infrastructure provisioning | Completed |
| AWS service integration | Completed |
| Application deployment | Completed |
| CORS troubleshooting | Resolved |
| Functional and security validation | 8/8 Passed |
| AWS resource cleanup | Completed |

All project-specific AWS resources were deleted following successful application validation.

Performance testing, scalability testing, disaster recovery testing and detailed operational monitoring were outside the scope of this implementation.

Actual AWS deployment costs were not measured.

## 13. Related Documentation

- [Project Summary](PROJECT_SUMMARY.md)
- [Solution Architecture](architecture/README.md)
- [Architecture Decision Records](architecture/decisions/)
- [Project Requirements](docs/01-project-requirements.md)
- [Serverless Design](docs/02-serverless-design.md)
- [Security Design](docs/03-security-design.md)
- [Deployment Process](docs/04-deployment-process.md)
- [Application Validation](docs/05-validation.md)
- [Troubleshooting](docs/06-troubleshooting.md)
- [Cost Considerations](docs/07-cost-considerations.md)
- [Resource Cleanup](docs/08-cleanup.md)
- [Build Tracker](BUILD_TRACKER.md)
