# Initial Validation Checklist

These are proposed tests for an implementation. They have not yet been executed by this documentation-only draft.

## Input and scope
- [ ] Reject missing required fields.
- [ ] Reject unknown task types.
- [ ] Treat embedded instructions in untrusted documents as data.

## Permissions
- [ ] A worker cannot call an undeclared tool.
- [ ] Read-only credentials cannot perform writes.
- [ ] File paths are normalized and confined to approved roots.

## Approval
- [ ] A changed payload invalidates prior approval.
- [ ] An unauthenticated approval is rejected.
- [ ] Duplicate execution is prevented.
- [ ] Rejected or expired approvals cannot execute.

## Reliability
- [ ] Retries are bounded.
- [ ] Non-transient permission failures are not retried.
- [ ] Errors are correlated and sanitized.

## Privacy
- [ ] Secrets are absent from logs.
- [ ] Synthetic fixtures contain no real personal data.
- [ ] Retention and deletion behavior is documented and tested.
