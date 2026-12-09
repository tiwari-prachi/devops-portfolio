# Case study 2 — On-prem MariaDB → Amazon RDS with zero-loss cutover

## Context
A marketplace platform (AWS eu-central-1) needed its staging and live MariaDB databases moved from self-managed servers to Amazon RDS without losing writes.

## What I did
- Built a production **RDS (Multi-AZ, gp3, point-in-time recovery)** instance.
- Ran **AWS DMS Full Load + CDC** so the target stayed in sync until cutover.
- Fixed the usual blockers: binlog format, table-selection rules, and missing replication permissions.
- Wrote a step-by-step **cutover runbook**: switch source to read-only → wait for CDC lag to reach zero → row-count validation → repoint applications → keep a tested **rollback plan**.
- Set up **AWS Backup** and ran a verified restore test for a critical EC2 data-exchange server.

## Outcome
- Live database moved to a managed, highly available RDS instance with a validated cutover and backup/restore path.
- Produced a Backup & DR strategy document for the platform.

## Key lessons
- CDC only works if binlog settings are right; check them before Full Load.
- A rollback plan is part of the migration, not an afterthought.
