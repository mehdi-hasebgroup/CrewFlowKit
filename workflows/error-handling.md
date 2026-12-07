# Workflow Pattern: Error Handling

## Error classes
- Input validation failure
- Model/provider timeout or rate limit
- Tool/API failure
- Permission denial
- Human approval timeout or rejection
- Data integrity or state-transition conflict

## Handling principles
- Fail closed for permission, approval, and integrity errors.
- Retry only transient failures, with bounded attempts and backoff.
- Use idempotency keys for external write operations.
- Preserve a correlation ID across handoffs.
- Redact secrets and sensitive payloads from logs.
- Escalate repeated or ambiguous failures to a human.

## Minimum event fields
Timestamp, run ID, workflow, step, error class, sanitized message, retry count, and final disposition.
