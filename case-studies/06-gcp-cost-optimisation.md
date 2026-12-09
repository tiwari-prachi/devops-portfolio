# Case study 6 — GKE & Cloud SQL cost optimisation (GCP)

## Context
A client wanted lower GCP spend on its QA and production environments (GKE, Cloud SQL, networking) without risking stability.

## Approach
- **Read-only review:** collected utilisation for workloads, autoscaling, databases and networking using gcloud/kubectl — no changes made directly.
- **GKE:** compared requested vs. used CPU/memory per workload and proposed right-sizing and autoscaling changes as manifest diffs.
- **Cloud SQL:** reviewed machine size, storage, HA and backup settings against real usage.
- **Networking:** broke down network billing by SKU and reviewed IP inventory.
- **Realistic targets:** for QA, kept savings to about 20% after an earlier 40%+ plan was judged too aggressive.

## Deliverable
A structured workbook (Summary, Assumptions, Workloads, Autoscaling, Databases, Manifest changes, Networking, Pending checks) that the client could act on step by step.

## Key lesson
- Cost work is a reliability decision too; savings targets must match the environment's risk.
