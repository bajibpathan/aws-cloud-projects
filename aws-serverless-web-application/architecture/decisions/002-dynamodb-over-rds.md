# ADR-002 — Select DynamoDB for Data Persistence

## Status

Accepted and Implemented

## Context

The application requires persistent storage for recipe submission and retrieval. The workload does not require complex relational queries or joins.

## Alternatives Considered

| Option | Considerations |
|---|---|
| Amazon RDS | Relational database capabilities with database infrastructure considerations |
| Amazon Aurora Serverless | Relational capabilities with dynamic capacity management |
| Amazon DynamoDB | Fully managed NoSQL database with serverless integration |

## Decision

Use Amazon DynamoDB with a table named `recipes` for application data persistence.

Lambda functions interact directly with DynamoDB using the AWS SDK.

## Consequences

### Benefits

- No database server management.
- Native integration with AWS Lambda.
- Flexible data model.
- No traditional database connection management.
- Support for automatic scaling.

### Trade-offs

- Data modeling depends on application access patterns.
- Limited relational query capabilities.
- Inefficient scan operations can increase costs.
- Partition key design affects scalability.

## Production Considerations

- Design partition keys based on access patterns.
- Evaluate secondary indexes where required.
- Enable point-in-time recovery where appropriate.
- Monitor throttling and consumed capacity.
- Implement table-specific IAM permissions.
