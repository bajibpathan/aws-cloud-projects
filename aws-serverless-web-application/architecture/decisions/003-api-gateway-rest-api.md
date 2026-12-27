# ADR-003 — Use API Gateway REST API

## Status

Accepted and Implemented

## Context

The frontend application requires HTTP endpoints to submit and retrieve recipe information through backend Lambda functions.

## Alternatives Considered

| Option | Considerations |
|---|---|
| Lambda Function URLs | Simple HTTP endpoints with fewer API management capabilities |
| API Gateway HTTP API | Lightweight API management with lower request pricing |
| API Gateway REST API | Comprehensive API management and configuration capabilities |

## Decision

Implement an Amazon API Gateway REST API with the following methods:

| HTTP Method | Purpose |
|---|---|
| POST | Submit recipe information |
| GET | Retrieve recipe information |
| OPTIONS | Handle CORS preflight requests |

Deploy the API to the `prod` stage and integrate GET and POST methods with their respective Lambda functions.

## Consequences

### Benefits

- Managed HTTPS endpoints.
- Separation of frontend and backend processing.
- Independent method-level Lambda integrations.
- Support for API deployment stages.
- Support for request validation, throttling and authorization.

### Trade-offs

- Higher request pricing compared to HTTP API.
- Additional configuration complexity.
- CORS configuration requires careful management.
- API configuration changes require redeployment to the stage.

## Production Considerations

- Implement authentication and authorization.
- Restrict CORS to trusted application origins.
- Configure request validation and throttling.
- Enable API monitoring and appropriate logging.
- Evaluate HTTP API if advanced REST API capabilities are unnecessary.
