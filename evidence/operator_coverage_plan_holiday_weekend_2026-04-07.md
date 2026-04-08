# WY Operator Coverage Plan — Holiday/Weekend Notice Spikes

## Objective
Maintain on-time notice triage and SLA adherence during holiday/weekend volume spikes.

## Coverage Model
- **Primary analyst rotation:** 1 on-call state compliance analyst (08:00–20:00 local).
- **Secondary backup rotation:** 1 backup analyst for overflow/incident escalation.
- **Manager escalation:** state ops manager paged when backlog exceeds threshold.

## Trigger Thresholds
- Open high-severity notices > 12 for more than 2 hours.
- SLA-at-risk notices (remaining SLA < 8 hours) > 20.
- Ingestion latency > 90 minutes on weekend batches.

## Response Actions
1. Activate backup analyst and split queue by severity.
2. Prioritize penalty and balance-due notices.
3. Issue incident update every 2 hours until queue normalizes.
4. Run end-of-shift handoff checklist and unresolved-notice summary.

## Success Criteria
- 95% of notices acknowledged within 4 business hours equivalent.
- 0 unresolved high-severity notices beyond SLA cutoff.
- Post-event retrospective completed within 2 business days.
