# Serverless Design

## 1. Design Objective

The objective of the serverless architecture is to modernize the Ritual Roast application by replacing server-based and container-based infrastructure with AWS-managed serverless services.

The design focuses on:

- Reduced infrastructure management.
- Independent scaling of application components.
- Global content delivery.
- Consumption-based pricing.
- Separation of frontend, backend, and data layers.
- Reduced operational overhead.

## 2. Application Design

The application follows a decoupled, three-layer serverless architecture.

| Layer | AWS Services | Responsibility |
|---|---|---|
| Presentation | Amazon S3, CloudFront | Static frontend hosting and content delivery |
| Application | API Gateway, AWS Lambda | API management and business logic execution |
| Data | Amazon DynamoDB | Persistent recipe storage |

Each layer can be managed and scaled independently without provisioning dedicated servers.

## 3. Frontend Design

The frontend consists of static HTML, JavaScript, and image files hosted in Amazon S3.

Amazon CloudFront is used as the content delivery layer to:

- Deliver static content through globally distributed edge locations.
- Reduce latency for geographically distributed users.
- Reduce requests to the S3 origin through caching.
- Provide HTTPS access to the application.
- Maintain private access to the S3 origin through Origin Access Control.

The browser communicates directly with API Gateway for dynamic application operations.

CloudFront is responsible for static content delivery and is not configured as a proxy for the application REST API.

## 4. API Design

Amazon API Gateway provides the interface between the frontend and backend application components.

The REST API supports two primary operations:

| HTTP Method | Operation |
|---|---|
| POST | Submit a new recipe |
| GET | Retrieve recipe information |

An edge-optimized REST API is selected to provide a globally accessible API endpoint while maintaining backend resources in a single AWS Region.

API Gateway separates frontend clients from the underlying Lambda implementation and provides capabilities such as request routing, throttling, and API monitoring.

## 5. Compute Design

AWS Lambda provides the backend compute layer.

The application separates recipe submission and retrieval into two Lambda functions.

### Design Characteristics

- Independent function deployment.
- Independent scaling based on invocation demand.
- Stateless application execution.
- Event-driven invocation through API Gateway.
- No customer-managed operating systems or compute instances.
- Execution-based compute pricing.

Persistent application data is maintained in DynamoDB rather than within the Lambda execution environment.

## 6. Database Design

Amazon DynamoDB replaces the relational database used in the previous application architecture.

DynamoDB is suitable for the application's key-based recipe storage requirements without requiring relational joins or complex transactions.

The on-demand capacity mode is selected to accommodate variable request volumes without manually provisioning read and write capacity.

### Design Considerations

- Efficient partition key selection.
- Access-pattern-driven data modelling.
- Independent database scaling.
- Regional multi-Availability Zone replication.
- Reduced database administration.

The actual read and write operations will be documented after reviewing the application source code.

## 7. Scalability Design

| Component | Scaling Mechanism |
|---|---|
| CloudFront | Distributed edge infrastructure and caching |
| Amazon S3 | Managed object storage scaling |
| API Gateway | Managed request processing within service quotas |
| AWS Lambda | Automatic concurrency scaling |
| DynamoDB | On-demand read and write capacity |

The architecture eliminates the need to configure EC2 Auto Scaling Groups, ECS Service Auto Scaling, or database instance scaling.

However, serverless scaling remains subject to service quotas, concurrency limits, throttling, and database access patterns.

## 8. Availability and Resilience

The architecture relies on the built-in availability capabilities of AWS-managed services.

- CloudFront provides globally distributed content delivery.
- Amazon S3 provides resilient object storage across Availability Zones.
- API Gateway and Lambda use AWS-managed regional infrastructure.
- DynamoDB replicates data across multiple Availability Zones within the Region.

### Resilience Limitations

- Backend services operate within a single AWS Region.
- Regional outages may affect dynamic application functionality.
- No cross-Region database replication is configured.
- No application-level disaster recovery mechanism is implemented.
- Recovery Time Objective (RTO) and Recovery Point Objective (RPO) have not been established.

Global content delivery does not make the application a Multi-Region backend deployment.

## 9. Performance Considerations

The architecture provides several opportunities to improve application performance.

| Area | Design Consideration |
|---|---|
| Static content | CloudFront caching |
| API processing | Lightweight Lambda functions |
| Database access | Efficient DynamoDB access patterns |
| Compute resources | Appropriate Lambda memory and timeout settings |
| Geographic latency | CloudFront and edge-optimized API endpoints |

Potential performance limitations include:

- Lambda cold starts.
- Inefficient DynamoDB scan operations, if used.
- API Gateway throttling.
- Lambda concurrency limits.
- Cache misses.
- Network latency between users and the backend Region.

Performance improvements are design expectations and have not been validated through load testing.

## 10. Cost-Efficiency Design

The architecture reduces dependence on continuously provisioned infrastructure.

| Previous Architecture Component | Serverless Alternative |
|---|---|
| EC2 instances or ECS Fargate tasks | AWS Lambda |
| Application Load Balancer | Amazon API Gateway for backend API access |
| Amazon RDS | Amazon DynamoDB |
| NAT Gateway | Not required for this design |
| Frontend compute infrastructure | Amazon S3 and CloudFront |

Costs are primarily driven by application usage, storage, requests, data transfer, and logging.

Serverless architecture does not guarantee lower costs for every workload. Cost efficiency depends on traffic patterns, execution duration, data access patterns, and service configuration.

See [Cost Considerations](07-cost-considerations.md) for further analysis.

## 11. Design Tradeoffs

| Benefit | Tradeoff |
|---|---|
| Reduced infrastructure management | Reduced control over underlying infrastructure |
| Automatic scaling | Service quotas and throttling limits |
| Consumption-based pricing | Potential cost variability under heavy usage |
| Stateless compute | External persistent storage required |
| NoSQL database | Access-pattern-driven data modelling |
| Global frontend delivery | Backend remains dependent on one Region |
| Independent Lambda functions | Distributed application troubleshooting |

## 12. Production Considerations

The following enhancements should be evaluated before deploying the application into a production environment:

- Least-privilege IAM execution roles.
- API authentication and authorization.
- AWS WAF and API throttling controls.
- Application input validation and error handling.
- DynamoDB point-in-time recovery.
- CloudWatch alarms and operational dashboards.
- Distributed tracing.
- Infrastructure as Code.
- Automated CI/CD pipelines.
- Performance and resilience testing.
- Disaster recovery planning.

These enhancements are recommendations and are not part of the initial lab implementation.

## 13. Related Documentation

- [Architecture Overview](../architecture/README.md)
- [Architecture Decision Records](../architecture/decisions/)
- [Technical Overview](../TECHNICAL_OVERVIEW.md)
- [Security Design](03-security-design.md)
- [Cost Considerations](07-cost-considerations.md)
