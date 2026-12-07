# Getting Started

## Building blocks
- **Worker:** a named role with bounded responsibility.
- **Workflow:** ordered steps that move a task toward completion.
- **Knowledge:** approved reference material available to a worker.
- **Tool:** an external capability, such as reading a document or creating a draft.
- **Human checkpoint:** a point where an authorized person reviews or approves an action.

A role description is not an executable agent. A workflow document is not a running automation.

## Start with a low-risk use case
Choose a task with clear inputs and outputs that can be evaluated by a person and does not require sensitive data or autonomous external actions. For example, summarize public documentation or draft a checklist from synthetic source material.

## Define the workflow first
Document the trigger, input schema, steps, expected output, failure conditions, and human approval point before selecting models.

## Test with synthetic data
Include normal, incomplete-input, conflicting-source, out-of-scope, and tool-failure cases. Record expected behavior and compare actual results.

## Add integrations gradually
Connect one tool at a time. Begin with read-only permissions. Add write access only after access controls, approval, logging, and rollback behavior have been tested.

## Before real use
Review [Security](security.md) and [Installation](installation.md). Do not upload secrets or confidential data to public repositories, prompts, logs, or issue trackers.
