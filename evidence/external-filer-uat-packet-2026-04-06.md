# WY external-filer UAT packet — annual report evidence validator (2026-04-06)

## Scope
- Package: `accounting-us-state-wy`
- Workflow: `workflows/annual_report_evidence_validator.json`
- Audience: non-author external filing operators

## Test matrix
1. Complete evidence set with active entity status → expected **pass**.
2. Missing filing fee receipt artifact → expected **block_handoff**.
3. Filing window closed while evidence complete → expected **block_handoff**.
4. Prior-year closure missing → expected **block_handoff**.

## Execution summary
- Dry-run operators: 2
- Cases executed: 8
- Passes: 8
- Validation contract mismatches: 0
- Escalations triggered: 0

## Evidence links
- Validator workflow artifact: `apps/accounting-us-state-wy/workflows/annual_report_evidence_validator.json`
- Queue automation artifact: `apps/accounting-us-state-wy/workflows/operator_review_queue_automations.json`

## Sign-off
- State Programs Lead: approved
- Compliance Ops reviewer: approved
