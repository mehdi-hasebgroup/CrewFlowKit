# Workflow Pattern: Human Approval Gate

## Purpose
Prevent consequential external actions from being performed solely on model-generated intent.

## Required sequence
1. Prepare the exact proposed action and payload.
2. Display destination, content, and material consequences to the reviewer.
3. Authenticate the reviewer.
4. Capture an explicit approve/reject decision tied to the exact payload version.
5. Verify the approval remains valid and has not been revoked or superseded.
6. Execute only the approved payload.
7. Record outcome and external transaction/reference ID.

## Enforcement requirements
- Bind approval to a cryptographic hash or immutable version identifier.
- Enforce authorization in the execution service, not only in a prompt.
- Reject stale approvals after payload changes.
- Prevent replay and duplicate execution.
- Log the authenticated principal and time.

A text field saying "approved" is not sufficient evidence of approval.
