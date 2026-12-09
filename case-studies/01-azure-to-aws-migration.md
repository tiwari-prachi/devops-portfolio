# Case study 1 — Azure → AWS platform migration

## Context
A product company running on Azure needed its full stack moved to AWS (ap-south-1): Kubernetes workloads, PostgreSQL databases, blob storage, a real-time media server, and CI/CD.

## What I did
- **Databases:** migrated 4 PostgreSQL databases with AWS DMS in homogeneous mode (logical replication), then reset sequences after cutover so new inserts did not collide.
- **Storage:** moved Azure Blob data to Amazon S3 using AWS DataSync.
- **Servers:** migrated a media/telephony server with AWS MGN using a *clone-first* approach so production was never touched during testing. Fixed replication-agent connectivity (TCP 1500 security-group rule).
- **Infrastructure as Code:** provisioned EC2 with Terraform modules; used targeted applies carefully to avoid destroying resources that had drifted from state.
- **CI/CD:** set up Jenkins on a private EC2 behind an ALB with HTTPS (shared libraries, Teams notifications) and a GitHub Actions pipeline deploying Helm charts to EKS.
- **Edge & security:** CloudFront in front of NGINX Ingress; Secrets Store CSI driver for Kubernetes secrets; VPC peering between dev and prod.
- **Cost:** Lambda + EventBridge Scheduler to stop/start dev RDS and EKS node groups outside working hours.

## Outcome
- Workloads, data and pipelines running on AWS with a documented KT guide for the client team.
- Dev environment costs reduced by scheduling non-production resources.

## Key lessons
- Clone-first migration keeps production safe while you test.
- Always plan sequence resets after logical-replication cutovers.
