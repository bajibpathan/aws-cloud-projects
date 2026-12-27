# Troubleshooting

## Issue 01 — Unable to Enable CORS in API Gateway

### Problem

Unable to complete CORS configuration for the REST API through the AWS Management Console.

An alternative approach using AWS CLI resulted in the following errors:

**Error 1 — ConflictException**

```text
Response already exists for this resource
```

**Error 2 — BadRequestException**

```text
Invalid mapping expression parameter specified:
method.response.header.Access-Control-Allow-Methods
```

### Root Cause

The OPTIONS method already contained an HTTP 200 method response. Attempting to create another response resulted in a conflict.

Inspection of the existing method response confirmed that the required CORS response parameters were missing.

As a result, API Gateway could not map the CORS headers in the integration response.

### Resolution

The existing OPTIONS method was retained and updated using AWS CLI.

The following actions were performed:

1. Configured the OPTIONS mock integration.
2. Updated the existing HTTP 200 method response using `update-method-response`.
3. Added the required CORS response header declarations.
4. Configured the integration response header mappings.
5. Redeployed the API to the prod stage.

### CORS Configuration

| Header | Value |
|---|---|
| Access-Control-Allow-Origin | `*` |
| Access-Control-Allow-Methods | GET, POST, OPTIONS |
| Access-Control-Allow-Headers | Content-Type, X-Amz-Date, Authorization, X-Api-Key, X-Amz-Security-Token |

### Result

The AWS CLI configuration completed successfully.

End-to-end CORS validation will be performed after frontend integration.

### Lessons Learned

- Inspect existing resource configurations before creating new configurations.
- Use update operations when the resource already exists.
- Declare method response headers before configuring integration response mappings.
- Redeploy REST APIs after configuration changes.
- AWS CLI provides an alternative approach when console-based configuration fails.
- Successful preflight configuration alone does not guarantee end-to-end CORS functionality.
