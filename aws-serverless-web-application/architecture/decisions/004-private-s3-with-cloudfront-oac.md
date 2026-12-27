# ADR-004 — Secure Static Content Delivery Using CloudFront OAC

## Status

Accepted and Implemented

## Context

The application frontend consists of static HTML, JavaScript and image assets. These assets must be accessible to users without exposing the S3 bucket directly to the public.

## Alternatives Considered

| Option | Considerations |
|---|---|
| Public S3 website hosting | Simple configuration but requires publicly accessible content |
| CloudFront with Origin Access Identity | Legacy mechanism for restricting S3 origin access |
| CloudFront with Origin Access Control | Recommended mechanism for securing S3 origins |

## Decision

Store frontend application assets in a private S3 bucket and distribute them through Amazon CloudFront using Origin Access Control (OAC).

Configure the S3 bucket policy to allow object retrieval by the associated CloudFront distribution while blocking direct anonymous public access.

## Consequences

### Benefits

- Private S3 origin.
- Restricted origin access through CloudFront.
- HTTPS support for frontend delivery.
- Global content delivery and caching.
- Reduced direct exposure of storage resources.

### Trade-offs

- Additional CloudFront configuration.
- Distribution changes require propagation time.
- Cached content may require invalidation after updates.
- Incorrect origin or bucket policies can cause access errors.

## Production Considerations

- Configure a custom domain and ACM certificate.
- Implement appropriate cache policies.
- Configure security response headers.
- Enable AWS WAF where required.
- Automate frontend deployment and cache invalidation.
