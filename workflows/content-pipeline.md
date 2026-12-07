# Workflow Pattern: Content Pipeline

## Goal
Move a brief through research, drafting, review, and human approval.

## Stages
1. Intake: validate the brief and classify sensitivity.
2. Analysis: gather evidence from approved sources.
3. Drafting: produce a versioned draft.
4. Editorial QA: check accuracy, clarity, and safety.
5. Revision: return issues to the writer where needed.
6. Human approval: an authorized person approves the exact version.
7. Handoff: prepare the approved output for a separate publishing action.

## Required records
Task ID, source references, draft version or hash, QA decision, reviewer identity, approval identity, timestamps, and final status.

## Failure paths
Missing input → request clarification. Unsupported claim → revise. Sensitive data → stop and escalate. Tool failure → record error and retry only under bounded policy.

This is a workflow specification, not an executable pipeline.
