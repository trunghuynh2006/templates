# Template 01 — Azure Function → AWS API Gateway → Lambda (Microsoft Entra ID JWT)

## Why this pattern
This pattern uses standard OAuth2/OIDC and managed identity where possible, avoiding long-lived secrets and minimizing custom authentication logic. It is suitable for cross-cloud, serverless integrations where Azure workloads need to call AWS services securely.


## What this template solves
This template demonstrates a secure, production-friendly pattern for calling an AWS Lambda function from an Azure Function via AWS API Gateway, using an Azure AD-issued access token (JWT).

## Architecture
- Azure Function: initiates request
- Azure AD (App Registration): issues access token
- AWS API Gateway: receives request
- AWS Lambda: processes request

## Diagrams
- Architecture: ./diagrams/architecture.mmd
- Sequence: ./diagrams/sequence.mmd

## How authentication works (high level)
1. Azure Function requests an access token from Azure AD.
2. Azure Function calls AWS API Gateway and includes the token as a Bearer token.
3. AWS validates the token (details depend on authorizer approach).
4. API Gateway invokes Lambda if authorized.

## Assumptions
- Public endpoints (no private networking) for v1
- You have an AWS account and Azure tenant available for testing
- Regions are configurable

## What this template does NOT cover
- Private networking (VNET / VPC peering)
- Mutual TLS (mTLS)
- Advanced rate limiting or WAF configuration
- Multi-tenant Entra ID scenarios

## Next steps (Week 2)
- Add Azure Bicep template for Function + identity
- Add AWS CloudFormation/Terraform for API Gateway + Lambda
- Deploy and validate JWT authorizer
- Add smoke test script
- Add teardown instructions
