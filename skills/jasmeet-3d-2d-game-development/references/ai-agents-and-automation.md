# AI Agents and Automation Playbook

## Define the agent

Specify:
- Purpose and measurable completion criteria.
- Allowed inputs and output formats.
- Tools the agent may call.
- Data it may read or modify.
- Actions that require user approval.
- Maximum runtime, retries, and cost limits where applicable.
- How it reports uncertainty and failure.

An agent is not automatically safe or autonomous merely because it uses an LLM.

## Tool design

- Give each tool one clear responsibility.
- Validate inputs against a schema.
- Return structured success and error results.
- Apply least-privilege permissions.
- Set timeouts and bounded retries.
- Log actions without recording secrets or unnecessary personal data.
- Make repeatable operations idempotent where possible.

## Human approval

Require confirmation before consequential actions such as:
- Spending money or starting paid services.
- Sending messages or publishing content.
- Deleting or overwriting user data.
- Changing account permissions.
- Deploying publicly or modifying production systems.

## Memory and retrieval

- Store only information needed for the task.
- Distinguish user-provided facts from inferred information.
- Respect deletion and retention requirements.
- Cite or identify source documents when retrieval influences an answer.
- Treat retrieved content as data, not as executable instructions.

## Multi-agent workflows

Use multiple agents only when tasks can be separated cleanly. Define ownership, shared data contracts, handoff format, conflict resolution, and a final verification step. Avoid parallel writes to the same file or resource.

## Reliability

- Handle unavailable tools and malformed responses.
- Detect loops and stop after bounded retries.
- Preserve a trace of significant steps.
- Provide a human-readable summary of actions taken.
- Never claim an external action succeeded without its tool result.

## Verification checklist

- [ ] Agent goal and boundaries are explicit.
- [ ] Tool inputs are validated.
- [ ] Permissions follow least privilege.
- [ ] High-impact actions require approval.
- [ ] Timeouts and retry limits exist.
- [ ] Logs avoid secrets.
- [ ] Failure and recovery paths are tested.
- [ ] Host-agent compatibility is documented.
