# Case study 3 — EKS reliability: DiskPressure & CrashLoopBackOff incidents

## Incident A — Node DiskPressure evicting pods
- **Symptom:** pods evicted, node marked `DiskPressure`.
- **Constraint:** could not add nodes because the account hit its vCPU quota.
- **Fix:** rebuilt the node with a larger (150 GiB) disk so workloads could run again within the existing quota.

## Incident B — CrashLoopBackOff across a production namespace
- **Root causes found:** wrong service endpoints in ConfigMaps, mis-configured liveness/readiness probes, and secrets not syncing (External Secrets / Secrets Store CSI provider pods).
- **Fix:** corrected ConfigMaps and probe thresholds, repaired the SecretProviderClass and ExternalSecret sync, then verified rollout health.

## Also built
- Production CloudFormation templates for VPC, EKS, ElastiCache and bastion (debugged OIDC trust-policy and quota errors).
- Kubernetes monitoring stack on EKS (Prometheus, Grafana).

## Key lessons
- Check service quotas before relying on "just add a node".
- Most CrashLoopBackOffs are config, probes or secrets — check those first.
