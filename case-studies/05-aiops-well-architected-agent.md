# Case study 5 — AIOps: Well-Architected review agent

## Goal
Automate AWS Well-Architected reviews instead of running them by hand.

## What I did
- Ran a proof of concept of the **AWS Well-Architected Agent (preview)** across a profile account and a monitored test account.
- Set up the cross-account access role and a test workload (EC2 running Flask behind nginx + gunicorn) with application context.
- Received **30 prioritised recommendations** from the first review.
- Debugged an IAM gap: the SSO permission set was missing `wellarchitected:CreateAgentGoal`, which blocked goal creation.
- Wrote a knowledge-transfer document with screenshots for the team.

## Outcome
- Demonstrated how architecture and risk reviews can run continuously instead of once a year.

## Key lesson
- Preview services often need permissions not yet in managed policies — check the action list.
