# WS8: QA, Observability, and Rollout

## Goal
Release Embedly safely with measurable reliability.

## Scope
- Automated and manual testing
- Operational metrics, logs, alerts
- Progressive rollout and rollback controls

## Tasks
1. Add unit and integration tests for mapping, signatures, and status transitions.
2. Create staging smoke test suite for payout + checkout + webhook scenarios.
3. Add structured logging and metrics dashboards for Embedly operations.
4. Define pilot rollout plan (internal -> pilot merchants -> broader release).
5. Prepare rollback and incident response steps.

## Deliverables
- Test suite updates
- Monitoring and alert definitions
- Rollout runbook and release checklist

## Dependencies
- WS3, WS4, WS5 functional completion.

## Done Criteria
- Production rollout completed with stable success rates and no unresolved critical incidents.
