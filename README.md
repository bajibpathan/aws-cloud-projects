# ☁️ AWS Cloud Engineering Portfolio

<p align="center">
  <img src="assets/banner.png" alt="AWS Cloud Engineering Portfolio Banner" width="100%">
</p>

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Containers](https://img.shields.io/badge/Architecture-Containers-blue)
![Serverless](https://img.shields.io/badge/Architecture-Serverless-success)
![Generative AI](https://img.shields.io/badge/Generative-AI-purple)
![Projects](https://img.shields.io/badge/Projects-9-brightgreen)
![Capstone Projects](https://img.shields.io/badge/Capstone%20Projects-3%2F3-success)
![Portfolio](https://img.shields.io/badge/Portfolio-Cloud%20Engineering-blueviolet)
![License](https://img.shields.io/badge/License-MIT-green)

> A curated collection of production-inspired AWS projects demonstrating cloud architecture, infrastructure modernization, containers, serverless computing, Generative AI, security, observability, reliability, and cost optimization.

---

# 🌟 About This Portfolio

Welcome to my AWS Cloud Engineering Portfolio.

This repository showcases production-inspired AWS projects that I built to strengthen my cloud engineering skills through hands-on implementation.

Rather than focusing solely on individual AWS services, these projects emphasize end-to-end implementation, architectural decisions, trade-offs, security considerations, monitoring strategies, troubleshooting, and AWS best practices.

The goal is to build practical, well-documented cloud solutions that reflect how modern applications are designed, deployed, and operated.

---

# 🚀 Quick Navigation

| Explore | Description |
|----------|-------------|
| [🚀 Featured Projects](#-featured-projects) | Explore production-inspired AWS projects covering traditional infrastructure, containers, serverless, AI, and event-driven architectures. |
| [🏆 AWS Architecture Capstone Series](#-aws-architecture-capstone-series) | Explore three different architecture implementations of the Ritual Roast application. |
| [🏗️ Architecture Gallery](#️-architecture-gallery) | Browse architecture diagrams for each project. |
| [📊 Portfolio Snapshot](#-portfolio-snapshot) | View portfolio metrics and documentation statistics. |
| [📈 Cloud Engineering Progress](#-cloud-engineering-progress) | Track completed and upcoming cloud engineering domains. |
| [🛠️ Cloud Engineering Skills](#️-cloud-engineering-skills) | Review AWS services, tools, and technologies demonstrated across the portfolio. |
| [🗺️ Learning Journey](#️-cloud-engineering-learning-journey) | Follow the roadmap of completed and planned projects. |
| [📚 Documentation & Repository Guide](#-documentation--repository-guide) | Explore repository documentation and standards. |
| [🎯 Engineering Approach](#-engineering-approach) | Learn the engineering principles applied throughout the portfolio. |

---

# 👋 New to This Portfolio?

If you're visiting this repository for the first time, the following projects provide a broad overview of the cloud engineering concepts demonstrated throughout this portfolio.

| Recommended Order | Project | What You'll Learn |
|------------------:|---------|-------------------|
| 1️⃣ | 🤖 **[AWS AI Resume Builder](aws-ai-resume-builder/)** | End-to-end serverless AI application with authentication, document processing, Generative AI, and static website generation. |
| 2️⃣ | 🍲 **[Ritual Roast — Three-Tier Web Application](aws-three-tier-web-application/)** | Private EC2 application hosting, Auto Scaling, ALB, and RDS networking. |
| 3️⃣ | 🐳 **[Ritual Roast — Containerized Web Application](aws-containerized-web-application/)** | Application modernization using Docker, ECR, ECS Fargate, ALB path routing, and rolling deployments. |
| 4️⃣ | ⚡ **[Ritual Roast — Serverless Web Application](aws-serverless-web-application/)** | End-to-end serverless architecture using CloudFront, private S3, API Gateway, Lambda, and DynamoDB. |
| 5️⃣ | ✨ **[Serverless AI CV Enhancer](aws-serverless-ai-cv-enhancer/)** | Building secure serverless REST APIs powered by Amazon Bedrock. |
| 6️⃣ | 📸 **[AWS Event-Driven Image Processing](aws-event-driven-image-processing/)** | Event-driven architecture using Amazon S3 event notifications and AWS Lambda. |
| 7️⃣ | 🔄 **[Serverless DynamoDB CRUD API](serverless-dynamodb-crud-api/)** | Serverless API development with Amazon API Gateway, AWS Lambda, and DynamoDB. |
| 8️⃣ | 📊 **[AWS Lambda Execution Profiler](aws-lambda-execution-profiler/)** | Monitoring and performance analysis for AWS Lambda functions. |
| 9️⃣ | 🌐 **[Static Website Hosting on Amazon S3](static-website-hosting-on-aws-s3/)** | Static website hosting fundamentals using Amazon S3. |

---

# 🚀 Featured Projects

| Project | Category | Key Learning Outcomes | AWS Services | Difficulty | Status |
|---------|----------|-----------------------|--------------|:----------:|:------:|
| 🤖 **[AWS AI Resume Builder](aws-ai-resume-builder/)** | AI / Serverless | Build an end-to-end serverless AI application with secure authentication, document processing, and Generative AI | Amazon Cognito, API Gateway, Lambda, S3, Textract, Bedrock, CloudFront, IAM, CloudWatch | ⭐⭐⭐⭐⭐ | ✅ |
| ✨ **[Serverless AI CV Enhancer](aws-serverless-ai-cv-enhancer/)** | AI / Serverless | Build a secure serverless REST API powered by Amazon Bedrock for AI-driven CV enhancement | API Gateway, Lambda, Bedrock, DynamoDB, S3, CloudWatch, X-Ray, IAM | ⭐⭐⭐⭐ | ✅ |
| 📸 **[AWS Event-Driven Image Processing](aws-event-driven-image-processing/)** | Event-Driven | Implement an event-driven architecture using Amazon S3 event notifications and AWS Lambda for automated image processing | Amazon S3, Lambda, DynamoDB, CloudWatch | ⭐⭐⭐⭐ | ✅ |
| 🔄 **[Serverless DynamoDB CRUD API](serverless-dynamodb-crud-api/)** | API Development | Design and deploy a scalable RESTful API using AWS Lambda and Amazon DynamoDB | API Gateway, Lambda, DynamoDB | ⭐⭐⭐ | ✅ |
| 📊 **[AWS Lambda Execution Profiler](aws-lambda-execution-profiler/)** | Observability | Analyze AWS Lambda execution performance using Amazon CloudWatch metrics, logs, and profiling techniques | Lambda, CloudWatch | ⭐⭐⭐ | ✅ |
| 🌐 **[Static Website Hosting on Amazon S3](static-website-hosting-on-aws-s3/)** | Static Hosting | Host and manage a static website using Amazon S3 following AWS best practices | Amazon S3 | ⭐⭐ | ✅ |
| 🍲 **[Ritual Roast — Three-Tier Web Application](aws-three-tier-web-application/)** | Compute & Networking | Deploy and troubleshoot a segmented three-tier application with private EC2, load balancing, Auto Scaling, RDS, secrets, and S3 artifacts | VPC, EC2, ALB, Auto Scaling, RDS, S3, Secrets Manager, Systems Manager, IAM | ⭐⭐⭐⭐⭐ | ✅ |
| 🐳 **[Ritual Roast — Containerized Web Application](aws-containerized-web-application/)** | Containers & Modernization | Deploy separate Next.js and Flask services, validate recipe workflows, and release a frontend update through an ECS rolling deployment | ECS, Fargate, ECR, ALB, VPC, RDS, Secrets Manager, IAM, CloudWatch, EC2, Systems Manager | ⭐⭐⭐⭐⭐ | ✅ |
| ⚡ **[Ritual Roast — Serverless Web Application](aws-serverless-web-application/)** | Serverless & Modernization | Implement secure frontend delivery, REST API integration, Lambda processing, NoSQL persistence, and CORS troubleshooting using AWS CLI | CloudFront, S3, API Gateway, Lambda, DynamoDB, IAM, CloudWatch | ⭐⭐⭐⭐ | ✅ |

---

# 🏆 AWS Architecture Capstone Series

The Ritual Roast capstone series explores three different approaches to implementing a web application on AWS, progressing from traditional infrastructure to containers and serverless architecture.

All three capstone implementations have been completed.

| Capstone | Architecture | Key Technologies | Status |
|----------|--------------|------------------|:------:|
| [Capstone 1](aws-three-tier-web-application/) | Three-Tier Web Application | EC2, VPC, ALB, Auto Scaling, RDS | ✅ |
| [Capstone 2](aws-containerized-web-application/) | Containerized Web Application | Docker, ECR, ECS Fargate, ALB, RDS | ✅ |
| [Capstone 3](aws-serverless-web-application/) | Serverless Web Application | CloudFront, S3, API Gateway, Lambda, DynamoDB | ✅ |

## Architecture Comparison

| Design Area | Three-Tier | Containerized | Serverless |
|-------------|------------|---------------|------------|
| Compute | Amazon EC2 | ECS Fargate | AWS Lambda |
| Frontend Delivery | Application Load Balancer | Application Load Balancer | CloudFront and S3 |
| Backend Access | Load-balanced application tier | ALB path-based routing | API Gateway |
| Database | Amazon RDS | Amazon RDS | Amazon DynamoDB |
| Networking | Customer-managed VPC | Customer-managed VPC | No customer-managed VPC required |
| Scaling Approach | EC2 Auto Scaling | ECS Service Auto Scaling capability | Managed service scaling |
| Deployment | EC2 application deployment | Container images and rolling deployment | Static assets and Lambda code |
| Operational Responsibility | Server and application management | Container and application management | Function and service configuration |
| Cost Model | Provisioned infrastructure | Container resource consumption | Request and usage-based pricing |

The series demonstrates how different architectural approaches introduce different trade-offs in infrastructure management, deployment, security, scalability, operational complexity, and cost.

These capstone projects were completed as part of the AWS Solutions Architect Associate training program from [IaaS Academy](https://iaasacademy.com/).

Special thanks to Rajesh and the IaaS Academy team for their training materials and hands-on project guidance.

---

# 🏗️ Architecture Gallery

Explore the high-level architecture behind each production-inspired project.

| Project | Architecture |
|---------|--------------|
| 🤖 **AWS AI Resume Builder** | 📖 [View Architecture](aws-ai-resume-builder/#-solution-architecture) |
| ✨ **Serverless AI CV Enhancer** | 📖 [View Architecture](aws-serverless-ai-cv-enhancer/#-solution-architecture) |
| 📸 **AWS Event-Driven Image Processing** | 📖 [View Architecture](aws-event-driven-image-processing/#-solution-architecture) |
| 🔄 **Serverless DynamoDB CRUD API** | 📖 [View Architecture](serverless-dynamodb-crud-api/#-solution-architecture) |
| 📊 **AWS Lambda Execution Profiler** | 📖 [View Architecture](aws-lambda-execution-profiler/#-solution-architecture) |
| 🌐 **Static Website Hosting on Amazon S3** | 📖 [View Architecture](static-website-hosting-on-aws-s3/#-solution-architecture) |
| 🍲 **Ritual Roast — Three-Tier Web Application** | 📖 [View Architecture](aws-three-tier-web-application/architecture/) |
| 🐳 **Ritual Roast — Containerized Web Application** | 📖 [View Architecture](aws-containerized-web-application/architecture/) |
| ⚡ **Ritual Roast — Serverless Web Application** | 📖 [View Architecture](aws-serverless-web-application/architecture/) |

---

# 📊 Portfolio Snapshot

| Portfolio | Count |
|-----------|------:|
| Production-Inspired AWS Projects | **9** |
| Completed Architecture Capstone Projects | **3** |
| AWS Services Used | **15+** |
| Architecture Patterns | **5+** |
| Technical Documents | **50+** |
| Architecture Decision Records (ADRs) | **19+** |
| Architecture Diagrams | **30+** |
| Interview Guides | **7** |

> *The portfolio continues to grow with each new project.*

---

# 📈 Cloud Engineering Progress

| Domain | Status |
|--------|:------:|
| ☁️ Serverless Computing | ✅ |
| 🤖 Generative AI | ✅ |
| 📦 Storage & Databases | ✅ |
| 🔐 Security & IAM | ✅ |
| 📊 Observability | ✅ |
| 🌐 Networking | ✅ |
| 🖥️ Compute (EC2) | ✅ |
| ⚖️ Load Balancing | ✅ |
| 🐳 Containers (ECS Fargate) | ✅ |
| 🌍 Content Delivery (CloudFront) | ✅ |
| 🔌 API Development & Integration | ✅ |
| 🏗️ Infrastructure as Code | 🚧 |
| ☸️ Kubernetes (EKS) | ⏳ |
| 🔄 CI/CD | ⏳ |

**Legend:** ✅ Hands-on implementation completed | 🚧 Learning in progress | ⏳ Planned

---

# 🛠️ Cloud Engineering Skills

| Domain | Technologies |
|--------|--------------|
| Cloud Architecture | Three-Tier, Containerized Applications, Serverless, Event-Driven, REST APIs |
| Compute | Amazon EC2, Auto Scaling, AWS Lambda, Amazon ECS, AWS Fargate |
| Containers | Docker, Amazon ECS, AWS Fargate, Amazon ECR |
| Networking | Amazon VPC, Subnets, Route Tables, NAT Gateway, ALB |
| Content Delivery | Amazon CloudFront, Origin Access Control, Private S3 Origins |
| Storage | Amazon S3 |
| Database | Amazon RDS for MySQL, Amazon DynamoDB |
| API Development | Amazon API Gateway, REST APIs, Lambda Integrations, CORS |
| AI / ML | Amazon Bedrock, Amazon Textract, Prompt Engineering |
| Monitoring | Amazon CloudWatch, AWS X-Ray |
| Security | IAM, Secrets Manager, Security Groups, S3 Bucket Policies, OAC |
| Authentication | Amazon Cognito |
| Cloud Operations | AWS CLI, AWS Management Console, AWS Systems Manager |
| Programming | Python |
| Infrastructure as Code | Terraform *(Learning)*, CloudFormation *(Learning)* |

📖 Additional technology notes and service summaries are available in the **docs/** directory.

---

# 🗺️ Cloud Engineering Learning Journey

## ✅ Completed

* [Static Website Hosting on Amazon S3](static-website-hosting-on-aws-s3/)
* [Serverless DynamoDB CRUD API](serverless-dynamodb-crud-api/)
* [AWS Lambda Execution Profiler](aws-lambda-execution-profiler/)
* [Event-Driven Image Processing](aws-event-driven-image-processing/)
* [Serverless AI CV Enhancer](aws-serverless-ai-cv-enhancer/)
* [AWS AI Resume Builder](aws-ai-resume-builder/)
* [Ritual Roast — Three-Tier Web Application](aws-three-tier-web-application/)
* [Ritual Roast — Containerized Web Application](aws-containerized-web-application/)
* [Ritual Roast — Serverless Web Application](aws-serverless-web-application/)

## 🚧 Currently Building

* All three AWS architecture capstone implementations completed.
* Next hands-on project to be selected.
* Infrastructure automation and CI/CD remain upcoming learning areas.

## 📌 Planned

* Infrastructure as Code with Terraform
* AWS CloudFormation
* CI/CD with GitHub Actions
* Amazon EKS
* Advanced Amazon VPC Networking
* Amazon EventBridge
* Amazon SNS & Amazon SQS
* Multi-Account AWS Architecture
* Disaster Recovery & High Availability
* Amazon Bedrock Agents
* Amazon Bedrock Knowledge Bases

---

# 📚 Documentation & Repository Guide

Every project follows a consistent documentation standard and includes, where applicable:

- Project Overview
- Project Summary
- Technical Overview
- Architecture Diagrams
- Architecture Decision Records (ADRs)
- Security Design
- Phase-by-Phase Implementation Guide
- Application Validation
- Troubleshooting
- Cost Considerations
- Interview Guide
- Cleanup Guide
- Lessons Learned
- Screenshots
- Source Code

The portfolio also includes a collection of reference guides that document the engineering principles, AWS services, cloud engineering skills, learning roadmap, and repository standards followed throughout this portfolio.

## 📖 Portfolio Reference Documentation

| Document | Description |
|----------|-------------|
| 📖 **[AWS Services Reference](docs/AWS_SERVICES.md)** | Overview of the AWS services covered throughout the portfolio. |
| ☁️ **[Cloud Engineering Skills](docs/CLOUD_SKILLS.md)** | Summary of cloud engineering competencies demonstrated across projects. |
| 🏗️ **[Engineering Principles](docs/ENGINEERING_PRINCIPLES.md)** | Engineering standards and architectural practices followed throughout the portfolio. |
| 🗺️ **[Learning Roadmap](docs/LEARNING_ROADMAP.md)** | Current progress and future learning objectives. |
| 📂 **[Repository Structure](docs/REPOSITORY_STRUCTURE.md)** | Repository organization, documentation standards, and project layout. |

---

# 🎯 Engineering Approach

Every project in this portfolio is designed around production-inspired cloud engineering principles.

These include:

* Security by Design
* AWS Well-Architected Framework
* Reliability & High Availability
* Observability & Monitoring
* Cost-Aware Architecture
* Operational Excellence
* Infrastructure as Code
* Application Validation & Troubleshooting
* Comprehensive Technical Documentation
* Architecture Decision Records (ADRs)

The objective is not simply to demonstrate AWS services, but to explain **why** they were selected and **how** they contribute to a well-architected solution.

Each project distinguishes implemented configurations and verified results from architectural recommendations and future production enhancements.

---

# 🎯 Mission

My goal is to build a comprehensive collection of production-inspired AWS projects that demonstrate modern cloud engineering practices across traditional infrastructure, containers, serverless architectures, Infrastructure as Code, security, observability, and Generative AI.

By combining my professional experience in Performance Engineering and Observability with hands-on AWS implementation, I aim to develop the skills required to design, deploy, monitor, and operate reliable cloud solutions.

Every completed project represents another step toward becoming a well-rounded Cloud Engineer and Solutions Architect.

---

# 📌 Portfolio Status

This portfolio is actively maintained and continuously expanded with new production-inspired AWS projects.

## Recent Milestone

Successfully completed all three Ritual Roast AWS architecture capstone projects:

- 🍲 Three-Tier Web Application
- 🐳 Containerized Web Application
- ⚡ Serverless Web Application

## Upcoming Focus Areas

- 🏗️ Infrastructure as Code with Terraform
- 🔄 CI/CD using GitHub Actions
- 📊 Cloud Observability and Reliability Engineering
- 🌐 Advanced Amazon VPC Networking
- ☸️ Amazon EKS
- 🤖 Advanced Generative AI with Amazon Bedrock

_Last Updated: December 2026_

---

# 🤝 Let's Connect

Thank you for visiting my AWS Cloud Engineering Portfolio.

I'm continuously learning, building, and documenting cloud solutions while sharing my cloud engineering journey with the community.

Feedback, suggestions, and discussions are always welcome.

If you find this repository useful, please consider giving it a ⭐ to support the project.

Happy Learning! 🚀
