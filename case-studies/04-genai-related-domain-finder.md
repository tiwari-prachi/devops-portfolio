# Case study 4 — Serverless GenAI: Related Domain Finder

## Goal
Given a domain, find and rank related domains using an LLM, exposed as an API.

## Architecture
```
Client ──► API Gateway ──► Step Functions state machine
                              ├─ Lambda 1
                              ├─ Lambda 2 ──► Amazon Bedrock (LLM)
                              └─ Lambda 3 ──► DynamoDB
```

## What I did
- Designed the architecture and built the Step Functions state machine with 3 Lambdas.
- Exposed it through API Gateway and tested end-to-end with Postman.
- Used Amazon Bedrock for the LLM step and DynamoDB for results.

## Why this design
- Step Functions gives retries, visibility and easy extension per step.
- Fully serverless: no servers to patch, pay per request.

## Related work
- Built a RAG pipeline on Amazon Bedrock.
