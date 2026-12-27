# Solution Architecture

## 1. Architecture Overview

The Ritual Roast application implements a serverless web architecture on AWS using managed services for frontend delivery, API management, application processing and data persistence.

## 2. Architecture Diagram

![Ritual Roast Serverless Architecture](images/ritual-roast-serverless-architecture.png)

## 3. Architecture Components

| AWS Service | Responsibility |
|---|---|
| Amazon CloudFront | Global delivery of frontend application content |
| Amazon S3 | Private storage of HTML, JavaScript and image assets |
| Amazon API Gateway | REST API for recipe submission and retrieval |
| AWS Lambda | Serverless application logic |
| Amazon DynamoDB | Recipe data persistence |
| AWS IAM | Lambda execution permissions |
| Amazon CloudWatch | Lambda logging |

## 4. Application Request Flow

### Frontend Delivery

Browser → CloudFront → Private S3 Bucket

CloudFront accesses the private S3 bucket using Origin Access Control.

### Recipe Submission

Browser → API Gateway (POST) → AddRecipe Lambda → DynamoDB

### Recipe Retrieval

Browser → API Gateway (GET) → GetRecipe Lambda → DynamoDB

The frontend JavaScript communicates directly with API Gateway. Backend API requests do not pass through the application's CloudFront distribution.

## 5. Architecture Characteristics

- Serverless compute and managed database services.
- Separation of frontend delivery and backend processing.
- Private S3 origin protected using Origin Access Control.
- REST API integration with independent Lambda functions.
- Usage-based pricing model.
- No customer-managed VPC or server infrastructure.
- Global frontend delivery with regional backend services.

## 6. Architecture Decisions

The following Architecture Decision Records document the architectural choices, alternatives, benefits and trade-offs associated with this implementation.

| ADR | Architecture Decision | Status |
|---|---|---|
| ADR-001 | [Adopt Serverless Architecture](decisions/001-serverless-architecture.md) | Implemented |
| ADR-002 | [Select DynamoDB for Data Persistence](decisions/002-dynamodb-over-rds.md) | Implemented |
| ADR-003 | [Use API Gateway REST API](decisions/003-api-gateway-rest-api.md) | Implemented |
| ADR-004 | [Secure Static Content Delivery Using CloudFront OAC](decisions/004-private-s3-with-cloudfront-oac.md) | Implemented |
| ADR-005 | [Use IAM Execution Roles for Lambda Permissions](decisions/005-lambda-execution-role.md) | Implemented |


## 7. Related Documentation

- [Project Requirements](../docs/01-project-requirements.md)
- [Serverless Design](../docs/02-serverless-design.md)
- [Security Design](../docs/03-security-design.md)
- [Technical Overview](../TECHNICAL_OVERVIEW.md)
- [Application Validation](../docs/05-validation.md)
