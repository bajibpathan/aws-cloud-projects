# Project Summary — Ritual Roast Serverless Web Application

## 1. Project Overview

Designed, deployed and validated a serverless web application on AWS using managed services for frontend delivery, backend processing and data persistence.

The application allows users to submit and retrieve recipe information through a web interface without requiring dedicated server infrastructure.

| Attribute | Details |
|---|---|
| Project | Ritual Roast |
| Architecture | Serverless Web Application |
| Cloud Provider | AWS |
| Region | eu-west-2 (London) |
| Deployment Method | AWS Management Console and AWS CLI |
| Project Status | Completed |
| Resource Cleanup | Completed |

## 2. Project Objectives

- Implement an end-to-end serverless web application.
- Deliver static frontend content securely through CloudFront.
- Integrate API Gateway with Lambda functions.
- Store and retrieve application data using DynamoDB.
- Implement IAM role-based access.
- Validate application functionality and security controls.
- Decommission AWS resources after successful validation.

## 3. Architecture

![Ritual Roast Serverless Architecture](architecture/images/ritual-roast-serverless-architecture.png)

### Frontend Request Flow

Browser → CloudFront → Private S3 Bucket

### Backend Request Flow

Browser → API Gateway → Lambda → DynamoDB

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Amazon CloudFront | Global content delivery |
| Amazon S3 | Static frontend storage |
| Amazon API Gateway | REST API management |
| AWS Lambda | Serverless application processing |
| Amazon DynamoDB | NoSQL data persistence |
| AWS IAM | Access and permission management |
| Amazon CloudWatch | Lambda logging capability |
| AWS CLI | API Gateway CORS troubleshooting |
| Python | Backend application logic |
| HTML and JavaScript | Frontend application |

## 5. Implementation Highlights

- Configured private S3 storage with public access blocked.
- Implemented CloudFront Origin Access Control.
- Configured REST API GET, POST and OPTIONS methods.
- Deployed separate Lambda functions for recipe submission and retrieval.
- Integrated Lambda functions with DynamoDB.
- Configured IAM execution role-based permissions.
- Resolved API Gateway CORS configuration issues using AWS CLI.
- Validated end-to-end application functionality.

## 6. Validation Results

| Validation Scenario | Result |
|---|---|
| CloudFront accessibility | Passed |
| Frontend assets | Passed |
| Countdown timer | Passed |
| Recipe submission | Passed |
| Recipe retrieval | Passed |
| DynamoDB record verification | Passed |
| CORS validation | Passed |
| Direct anonymous S3 access restriction | Passed |

**Overall Result:** 8 out of 8 validation scenarios passed.

## 7. Technical Challenge

### API Gateway CORS Configuration

An issue was encountered while configuring CORS through the AWS Management Console.

AWS CLI was used to inspect the existing configuration, update method response parameters, configure integration response mappings and redeploy the REST API.

The issue was resolved, and end-to-end application functionality was successfully validated.

See [Troubleshooting Documentation](docs/06-troubleshooting.md).

## 8. Skills Demonstrated

- AWS serverless architecture
- AWS service integration
- REST API configuration
- Identity and access management
- Secure content delivery
- Cloud troubleshooting
- Application validation
- Architecture decision documentation
- Cloud resource lifecycle management

## 9. Future Enhancements

- Infrastructure automation using Terraform.
- CI/CD pipeline implementation.
- Least-privilege IAM execution roles.
- API authentication using Amazon Cognito.
- AWS WAF integration.
- CloudWatch dashboards and alarms.
- Performance, scalability and resilience testing.

## 10. Project Outcome

Successfully deployed, validated and decommissioned an end-to-end serverless web application on AWS.

The project demonstrates practical knowledge of serverless architecture, managed service integration, security configuration, troubleshooting and cloud resource lifecycle management.

## 11. Acknowledgments

This project was completed as part of the AWS Solutions Architect Associate training program from IaaS Academy.

The application source code was provided as part of the training program. The AWS infrastructure deployment, configuration, troubleshooting, validation and technical documentation were completed as hands-on learning activities.
