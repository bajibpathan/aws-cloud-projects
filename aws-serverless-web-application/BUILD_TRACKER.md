# Build Tracker — Ritual Roast Serverless Web Application

**Region:** eu-west-2 (London)

**Status:** In progress

## Phase 1 — Planning and Preparation

- [x] Create project directory structure
- [x] Create initial project README
- [x] Create build tracker
- [x] Document project requirements
- [x] Document architecture overview
- [x] Document initial technical configuration
- [x] Download and extract application source code

## Phase 2 — IAM Configuration

- [x] Create Lambda execution role
- [x] Attach AmazonDynamoDBFullAccess policy
- [x] Attach AWSLambdaBasicExecutionRole policy
- [x] Verify Lambda trust relationship
- [x] Capture IAM screenshots
- [x] Document IAM configuration

## Phase 3 — DynamoDB Configuration

- [x] Create Recipes table
- [x] Configure partition key
- [x] Configure on-demand capacity
- [x] Verify table status
- [x] Capture screenshots
- [x] Document DynamoDB configuration

## Phase 4 — Lambda Configuration

- [x] Create Add Recipe Lambda function
- [x] Create Get Recipe Lambda function
- [x] Configure execution roles
- [x] Deploy application code
- [x] Test Add Recipe function
- [x] Test Get Recipe function
- [x] Verify CloudWatch logs
- [x] Capture screenshots
- [x] Document Lambda configuration

## Phase 5 — API Gateway Configuration

- [x] Create edge-optimized REST API
- [x] Configure POST method
- [x] Configure GET method
- [x] Integrate Lambda functions
- [x] Configure CORS
- [x] Deploy API to prod stage
- [x] Validate API endpoints
- [x] Capture screenshots
- [x] Document API Gateway configuration

## Phase 6 — S3 Configuration

- [x] Create general purpose S3 bucket
- [x] Verify Block Public Access settings
- [x] Configure frontend API endpoint
- [x] Upload frontend application files
- [x] Capture screenshots
- [x] Document S3 configuration

## Phase 7 — CloudFront Configuration

- [x] Create CloudFront distribution
- [x] Configure S3 origin
- [x] Configure Origin Access Control
- [x] Configure S3 bucket policy
- [x] Configure default root object
- [x] Verify distribution deployment
- [x] Validate frontend access
- [x] Verify direct public S3 access is blocked
- [x] Capture screenshots
- [x] Document CloudFront configuration

## Phase 8 — Application Validation

- [x] Verify application homepage
- [x] Validate recipe submission
- [x] Validate recipe retrieval
- [x] Verify recipe data in DynamoDB
- [x] Verify data persistence after page refresh
- [x] Verify Lambda execution logs
- [x] Capture application screenshots
- [x] Document validation results
- [x] Document troubleshooting issues, if encountered

## Phase 9 — Resource Cleanup

- [x] Review AWS resource dependencies
- [x] Remove CloudFront distribution and OAC
- [x] Remove S3 bucket and objects
- [x] Remove API Gateway REST API
- [x] Remove Lambda functions
- [x] Remove DynamoDB table
- [x] Remove project-specific IAM role
- [x] Remove project-specific CloudWatch log groups
- [x] Verify resource cleanup
- [x] Document cleanup and cost considerations

## Phase 10 — Final Documentation and Publication

- [x] Finalize architecture README
- [x] Complete architecture diagram
- [x] Complete Architecture Decision Records
- [x] Finalize technical overview
- [x] Finalize serverless design
- [x] Finalize security design
- [x] Finalize deployment process
- [x] Finalize validation documentation
- [x] Finalize troubleshooting documentation
- [x] Finalize cost considerations
- [x] Finalize cleanup guide
- [x] Document lessons learned
- [x] Complete screenshot index
- [x] Prepare project summary
- [x] Prepare interview guide
- [x] Finalize main project README
- [x] Update AWS Cloud Projects portfolio README
- [x] Publish project to GitHub
