# Project Requirements

## 1. Business Context

Ritual Roast is a recipe contest web application that allows users to submit recipes and view previously submitted recipes.

The application has evolved through multiple AWS architectural patterns:

| Project | Architecture | Primary Technologies |
|---|---|---|
| Capstone 1 | Three-tier architecture | EC2, ALB, Auto Scaling, RDS |
| Capstone 2 | Containerized architecture | Docker, ECS Fargate, ECR, RDS |
| Capstone 3 | Serverless architecture | Lambda, API Gateway, DynamoDB, S3, CloudFront |

The objective of this project is to modernize the application using AWS-managed serverless services, reducing infrastructure administration and improving operational efficiency.

## 2. Business Requirements

- Reduce server and container infrastructure management.
- Support globally distributed application users.
- Accommodate varying application demand.
- Minimize infrastructure and operational costs.
- Maintain persistent storage for submitted recipes.
- Protect application resources from unauthorized access.

## 3. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Users must be able to access the application through a web browser. |
| FR-02 | Users must be able to submit new recipes. |
| FR-03 | Users must be able to retrieve and view submitted recipes. |
| FR-04 | Recipe information must persist in the database. |
| FR-05 | The frontend must communicate with backend services through REST API endpoints. |

## 4. Non-Functional Requirements

| ID | Requirement | Design Approach |
|---|---|---|
| NFR-01 | Scalability | Lambda and DynamoDB on-demand capacity |
| NFR-02 | Availability | AWS-managed services with regional resilience |
| NFR-03 | Performance | CloudFront global content delivery |
| NFR-04 | Security | IAM execution roles, private S3 bucket, and OAC |
| NFR-05 | Cost efficiency | Consumption-based serverless services |
| NFR-06 | Observability | Amazon CloudWatch logs and service metrics |
| NFR-07 | Maintainability | Separate frontend and backend components |

## 5. Technical Requirements

| Component | AWS Service | Requirement |
|---|---|---|
| Frontend hosting | Amazon S3 | Store HTML, JavaScript, and image files |
| Content delivery | Amazon CloudFront | Deliver frontend content globally |
| Origin security | CloudFront OAC | Restrict S3 access to the authorized CloudFront distribution |
| API layer | Amazon API Gateway | Expose GET and POST REST API methods |
| Backend compute | AWS Lambda | Execute recipe submission and retrieval logic |
| Database | Amazon DynamoDB | Store recipe information using on-demand capacity |
| Access management | AWS IAM | Provide Lambda execution permissions |
| Monitoring | Amazon CloudWatch | Collect Lambda execution logs |

## 6. Project Constraints

- Regional resources will be deployed in eu-west-2 (London).
- The application will use course-provided source code.
- The initial deployment will be performed manually using the AWS Management Console.
- The architecture will not require customer-managed VPCs, EC2 instances, container services, or relational databases.
- AWS WAF will not be enabled during the lab to avoid additional costs.
- The backend will be deployed in a single AWS Region.
- AWS resources will be removed after completing the hands-on exercise.

## 7. Project Scope

### In Scope

- Serverless architecture design.
- IAM execution role configuration.
- DynamoDB table creation.
- Lambda function deployment.
- API Gateway REST API configuration.
- Cross-Origin Resource Sharing (CORS).
- Private S3 frontend hosting.
- CloudFront distribution and Origin Access Control.
- Application integration and validation.
- CloudWatch log verification.
- Resource cleanup.

### Out of Scope

- Infrastructure as Code.
- Automated CI/CD pipelines.
- User authentication and authorization.
- Multi-Region backend deployment.
- AWS WAF implementation.
- Custom domain configuration.
- Performance and load testing.
- Disaster recovery testing.

These capabilities may be considered as future production enhancements.

## 8. Success Criteria

The project will be considered successfully completed when:

- The application is accessible through CloudFront.
- Direct public access to S3 objects is blocked.
- API Gateway successfully invokes both Lambda functions.
- Users can submit and retrieve recipes.
- Recipe information is stored successfully in DynamoDB.
- Submitted recipes remain available after refreshing the application.
- Lambda execution logs are available in CloudWatch.
- Project resources are removed after validation.
- Architecture, implementation, and validation evidence are documented.
