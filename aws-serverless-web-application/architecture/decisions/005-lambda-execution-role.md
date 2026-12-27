# ADR-005 — Use IAM Execution Roles for Lambda Permissions

## Status

Accepted and Implemented

## Context

Lambda functions require permissions to access DynamoDB and publish application logs to CloudWatch.

These permissions must be provided without storing long-term AWS credentials in application code.

## Alternatives Considered

| Option | Considerations |
|---|---|
| IAM user access keys | Long-term credentials requiring secure storage and rotation |
| Shared Lambda execution role | Simplified permission management for the lab |
| Dedicated least-privilege execution roles | Granular permissions and improved security isolation |

## Decision

Configure a shared IAM execution role named `ritual-roast-lambda-dynamodb-access` for both Lambda functions.

The following AWS-managed policies were attached:

- `AmazonDynamoDBFullAccess`
- `AWSLambdaBasicExecutionRole`

Lambda obtains temporary AWS credentials through its execution role.

## Consequences

### Benefits

- No hardcoded AWS credentials.
- Automatic temporary credential management.
- Simplified permission configuration.
- Support for DynamoDB operations and CloudWatch logging.

### Trade-offs

- DynamoDB permissions are broader than required.
- Both Lambda functions share the same permission boundary.
- Limited separation between read and write permissions.

## Production Considerations

- Create dedicated execution roles for each Lambda function.
- Replace broad DynamoDB permissions with customer-managed least-privilege policies.
- Restrict permissions to the `recipes` table.
- Grant only the DynamoDB actions required by each function.
- Periodically review permissions using IAM Access Analyzer.
