# WY rollback drill evidence — operator queue automation (2026-04-06)

## Objective
Validate that Wyoming queue automations can be safely disabled and restored without losing queue ownership or SLA tracking fidelity.

## Drill steps
1. Enable queue automations in staging.
2. Seed annual-report and notice-reconciliation queue items.
3. Disable automations and verify manual fallback routing.
4. Re-enable automations and validate queue ownership rehydration.
5. Confirm SLA timers resume from recorded event timeline.

## Outcome
- Drill result: **pass**
- Data loss incidents: 0
- Ownership mismatch incidents: 0
- SLA timer regressions: 0

## Follow-ups
- Keep rollback drill cadence at least once per quarter.
- Include one high-volume synthetic batch per drill cycle.
