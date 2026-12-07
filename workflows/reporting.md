# Workflow Pattern: Operational Reporting

## Inputs
Run metadata, task outcomes, error events, approval records, and explicitly permitted aggregate metrics.

## Steps
1. Validate reporting period and data sources.
2. Exclude secrets and unnecessary personal data.
3. Calculate metrics with documented definitions.
4. Compare periods only when data is comparable.
5. Flag missing, delayed, or anomalous data.
6. Produce a report with limitations and source references.

## Suggested metrics
Run count, completion rate, human revision rate, approval/rejection rate, median duration, tool failure rate, and estimated model usage.

Do not invent values when telemetry is absent. This is a design pattern, not an implemented reporting service.
