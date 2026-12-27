# 🍲 Ritual Roast — Serverless Web Application on AWS

An end-to-end serverless web application on AWS using CloudFront, private S3 storage, API Gateway, Lambda and DynamoDB, with secure content delivery, IAM role-based permissions and usage-based infrastructure.

![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonwebservices&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Serverless-orange)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Region](https://img.shields.io/badge/Region-eu--west--2-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Validation](https://img.shields.io/badge/Validation-8%2F8%20Passed-brightgreen)
![Cleanup](https://img.shields.io/badge/Resources-Cleaned%20Up-brightgreen)

## 📖 Project Overview

Ritual Roast is a recipe-sharing web application that allows users to submit and retrieve recipe information through a browser-based interface.

This project demonstrates the implementation of a fully serverless architecture on AWS without provisioning dedicated servers, containers or customer-managed VPC infrastructure.

The implementation focuses on:

- Secure static content delivery using CloudFront and private S3.
- REST API integration with AWS Lambda.
- NoSQL data persistence using DynamoDB.
- IAM role-based access management.
- API Gateway CORS configuration and troubleshooting.
- End-to-end application validation.
- Cost-conscious cloud resource lifecycle management.

| Attribute | Details |
|---|---|
| Cloud Provider | AWS |
| Architecture | Serverless |
| AWS Region | eu-west-2 (London) |
| Deployment | AWS Management Console and AWS CLI |
| Project Status | Completed |
| Resource Cleanup | Completed |

## 🏗️ Architecture

![Ritual Roast Serverless Architecture](architecture/images/ritual-roast-serverless-architecture.png)

### Application Request Flow

**Frontend Delivery**

Browser → CloudFront → Private S3 Bucket

**Recipe Submission**

Browser → API Gateway (POST) → AddRecipe Lambda → DynamoDB

**Recipe Retrieval**

Browser → API Gateway (GET) → GetRecipe Lambda → DynamoDB

CloudFront accesses the private S3 origin using Origin Access Control (OAC). Frontend JavaScript communicates directly with the API Gateway endpoint for backend operations.

For additional architecture details, see [Solution Architecture](architecture/README.md).

## 🛠️ Technologies Used

| AWS Service / Technology | Purpose |
|---|---|
| Amazon CloudFront | Global frontend content delivery |
| Amazon S3 | Private static application hosting |
| Amazon API Gateway | REST API management |
| AWS Lambda | Serverless backend processing |
| Amazon DynamoDB | Recipe data persistence |
| AWS IAM | Role-based access and permissions |
| Amazon CloudWatch | Lambda logging capability |
| AWS CLI | Configuration and troubleshooting |
| Python | Backend application logic |
| HTML and JavaScript | Frontend application |

## 🚀 Implementation Highlights

### Secure Frontend Delivery

- Hosted static application assets in a private S3 bucket.
- Enabled S3 Block Public Access.
- Configured CloudFront with Origin Access Control.
- Restricted S3 origin access to the associated CloudFront distribution.

### Serverless Backend

- Configured API Gateway REST API with GET, POST and OPTIONS methods.
- Deployed the REST API to the `prod` stage.
- Configured separate Lambda functions for recipe submission and retrieval.
- Integrated Lambda functions with the DynamoDB `recipes` table.

### Identity and Access Management

- Configured a shared Lambda execution role.
- Enabled DynamoDB access and CloudWatch logging permissions.
- Used temporary IAM role credentials instead of hardcoded AWS access keys.

### Troubleshooting

- Investigated API Gateway CORS configuration errors.
- Inspected existing method responses using AWS CLI.
- Configured method response parameters and integration response mappings.
- Redeployed the REST API and validated application functionality.

See [Troubleshooting Documentation](docs/06-troubleshooting.md) for additional details.

## 📸 Application Preview

### Application Homepage

![Application Homepage](screenshots/07-application-validation/01-application-homepage.png)

### Recipe Submission

![Recipe Submission](screenshots/07-application-validation/02-recipe-submission.png)

### Recipe Retrieval

![Recipe Retrieval](screenshots/07-application-validation/03-recipe-retrieval.png)

Additional implementation screenshots are available in the [Screenshots Directory](screenshots/README.md).

## ✅ Verified Results

| Validation Scenario | Result |
|---|---|
| CloudFront accessibility | Passed |
| Frontend asset loading | Passed |
| Countdown timer functionality | Passed |
| Recipe submission | Passed |
| Recipe retrieval | Passed |
| DynamoDB record verification | Passed |
| Browser CORS validation | Passed |
| Direct anonymous S3 access restriction | Passed |

**Overall Result: 8 out of 8 validation scenarios passed.**

See [Application Validation](docs/05-validation.md) for detailed validation results.

Performance testing, scalability testing and failure recovery testing were outside the scope of this implementation.

## 📂 Repository Structure

```text
aws-serverless-web-application/
├── README.md
├── BUILD_TRACKER.md
├── PROJECT_SUMMARY.md
├── TECHNICAL_OVERVIEW.md
├── INTERVIEW_GUIDE.md
├── architecture/
│   ├── README.md
│   ├── decisions/
│   └── images/
├── docs/
│   ├── 01-project-requirements.md
│   ├── 02-serverless-design.md
│   ├── 03-security-design.md
│   ├── 04-deployment-process.md
│   ├── 05-validation.md
│   ├── 06-troubleshooting.md
│   ├── 07-cost-considerations.md
│   ├── 08-cleanup.md
│   └── 09-lessons-learned.md
└── screenshots/
    ├── README.md
    ├── 01-iam/
    ├── 02-dynamodb/
    ├── 03-lambda/
    ├── 04-api-gateway/
    ├── 05-s3/
    ├── 06-cloudfront/
    └── 07-application-validation/
```

## 📚 Project Documentation

| Document | Description |
|---|---|
| [Project Summary](PROJECT_SUMMARY.md) | Project objectives, implementation and outcomes |
| [Technical Overview](TECHNICAL_OVERVIEW.md) | AWS service configurations and technical details |
| [Solution Architecture](architecture/README.md) | Architecture components and request flows |
| [Architecture Decisions](architecture/decisions/) | Architectural choices and trade-offs |
| [Project Requirements](docs/01-project-requirements.md) | Functional and technical requirements |
| [Serverless Design](docs/02-serverless-design.md) | Serverless application design |
| [Security Design](docs/03-security-design.md) | IAM permissions and security controls |
| [Deployment Process](docs/04-deployment-process.md) | Infrastructure deployment and configuration |
| [Application Validation](docs/05-validation.md) | Functional and security validation results |
| [Troubleshooting](docs/06-troubleshooting.md) | Issues encountered and resolutions |
| [Cost Considerations](docs/07-cost-considerations.md) | Cost drivers and optimization opportunities |
| [Resource Cleanup](docs/08-cleanup.md) | Resource decommissioning |
| [Lessons Learned](docs/09-lessons-learned.md) | Technical learnings and future improvements |
| [Interview Guide](INTERVIEW_GUIDE.md) | Project-specific technical interview preparation |
| [Build Tracker](BUILD_TRACKER.md) | Implementation progress and milestones |
| [Screenshots](screenshots/README.md) | Implementation and validation evidence |

## ⚖️ Architecture Decisions and Trade-offs

| Design Decision | Rationale | Trade-off |
|---|---|---|
| Serverless architecture | Minimize infrastructure management | Service quotas and cold-start latency |
| DynamoDB over RDS | Simple NoSQL data persistence | Access-pattern-driven data modeling |
| REST API over HTTP API | Advanced API configuration capabilities | Additional complexity and request costs |
| Private S3 with CloudFront OAC | Secure global content delivery | Additional origin configuration |
| Shared Lambda execution role | Simplified lab implementation | Broader permissions than necessary |
| Single-region backend | Reduced implementation complexity | No multi-region disaster recovery |
| WAF not enabled | Cost-conscious learning environment | No additional WAF protection |

Detailed architecture decisions are available in the [Architecture Decision Records](architecture/decisions/) directory.

## 🔮 Future Enhancements

- Automate infrastructure provisioning using Terraform.
- Implement CI/CD pipelines using GitHub Actions.
- Configure dedicated least-privilege Lambda execution roles.
- Implement API authentication and authorization using Amazon Cognito.
- Restrict CORS to trusted application origins.
- Integrate AWS WAF for application protection.
- Implement CloudWatch dashboards, alarms and distributed tracing.
- Define application SLIs and SLOs.
- Perform performance, scalability and resilience testing.

## 💰 Cost Management and Resource Cleanup

The application uses AWS managed services with usage-based pricing options, avoiding continuously running compute resources and dedicated network infrastructure.

All AWS resources provisioned for this project were deleted after successful application validation.

Actual deployment costs were not measured as part of this implementation.

See [Cost Considerations](docs/07-cost-considerations.md) and [Resource Cleanup](docs/08-cleanup.md).

## 🎯 Skills Demonstrated

- AWS serverless architecture
- AWS managed service integration
- REST API design and configuration
- Event-driven application processing
- NoSQL database integration
- Secure static content delivery
- Identity and access management
- AWS CLI troubleshooting
- Functional and security validation
- Architecture decision documentation
- Cloud cost awareness
- Resource lifecycle management

## 🙏 Acknowledgments

This project was completed as part of the AWS Solutions Architect Associate training program from [IaaS Academy](https://iaasacademy.com/).

Special thanks to Rajesh and the IaaS Academy team for providing the training materials and hands-on project guidance.

The original application source code was provided through the training program.

My hands-on contribution includes AWS infrastructure deployment, service integration, security configuration, troubleshooting, application validation, architecture documentation and resource cleanup.

**Original Source:** [IaaS Academy — AWS Solutions Architect Associate](https://github.com/iaasacademy/aws-solutions-architect-associate)

---

Part of my [AWS Cloud Projects Portfolio](https://github.com/bajibpathan/aws-cloud-projects).
