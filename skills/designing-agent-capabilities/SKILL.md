---
name: designing-agent-capabilities
description: Use when Codex designs, reviews, or implements Agent-facing tools, harnesses, Skill.md files, permission or approval modes, runtime adapters, or supporting data models for AI agents.
---

# Designing Agent Capabilities

## Overview

Treat an Agent as a real user. Designing a tool, Skill.md, harness, approval flow, runtime adapter, or supporting table is product design for that Agent, not just API design.

A good Agent capability lets the Agent express a natural job and get useful feedback. Runtime and domain services absorb identity, routing, permissions, derived fields, idempotency, storage, audit, provider details, multimodal adaptation, and other implementation burden.

This skill is project-agnostic. Domain nouns such as customer message, brief, asset, order, delivery, ticket, issue, patient, or incident are examples only. Replace them with the current project's contracts, owners, and user-facing jobs before deciding.

Read extra files only when needed:

- `references/examples.md`: before/after examples for common Agent-capability design mistakes.
- `references/full-output-template.md`: use only for detailed architecture plans, implementation checklists, or full design reviews.
- `references/research-basis.md`: use only when revising this skill or defending its design rationale.

## Quick Path

Use this path first. Keep the output as small as the user's request allows.

1. Choose the smallest mode from the table below.
2. State the Agent-user and job in one sentence.
3. Describe the Agent's moment of use: what it can see, what it naturally knows, and what it should not need to know.
4. Sketch the Agent-facing surface: tool name, minimal inputs, runtime-injected fields, service-derived fields, and result states.
5. Run burden accounting on every model-visible field and durable field.
6. Check control and recovery: approval, blocked, denied, partial, retry, undo, or human escalation.
7. Name the evidence: harness, fixture, trace, test, contract, or review check that proves the design reduces Agent burden.

If the design forces the Agent to know hidden IDs, routes, provider names, permission modes, schema mechanics, or backend status codes, redesign before going deeper.

## Choose The Smallest Mode

| User intent | Do this | Avoid |
| --- | --- | --- |
| Review an existing tool or plan | Use `Review Checklist` and cite concrete burden leaks | Rewriting the whole architecture |
| Design a new Agent tool | Use `Quick Path`, `Tool Surface Rules`, and the short output shape | Starting from API routes or tables |
| Edit a Skill.md | Use `Skill.md Rules`; add examples only when they reduce ambiguity | Turning the skill into a role prompt |
| Design permissions or approvals | Keep one natural tool; let policy decide manual, supervised, or auto behavior | Creating separate tools for permission modes |
| Check data fields | Use `Burden Accounting`; delete fields without a concrete producer and consumer | Keeping future-only analysis fields |
| Build or review harnesses | Use `Harness Rules`; test realistic Agent context and bad calls | Endpoint-only tests with perfect JSON |
| Produce a full plan/checklist | Load `references/full-output-template.md` | Forcing the full template into small answers |

## Product Bar

Use this as the taste check. The standard is Jobs-style product thinking applied to Agent capabilities.

- Design how it works, not just how it is named. Include discovery, inputs, hidden complexity, result, waiting, approval, failure, and next step.
- Empathize with the Agent's actual situation. Do not design for an imaginary Agent with perfect memory, database knowledge, and patience.
- Focus by rejecting good ideas that weaken the main job. Extra tools, parameters, statuses, and branches all consume attention.
- Earn simplicity by absorbing complexity in runtime, service, policy, adapter, or harness code.
- Impute quality through every touchpoint: tool names, parameter descriptions, result summaries, errors, approvals, examples, and Skill.md wording.
- Make the experience feel inevitable: the Agent should think "of course this is the tool, these are the inputs, the system knows the rest, and this result tells me the next step."

If a capable human operator with the same visible context would be annoyed, confused, or error-trapped, the Agent-facing design is not good enough.

## Burden Accounting

Every field, parameter, status, and tool creates work for someone. Before keeping it, answer:

- Who produces it?
- Who consumes it, and for which decision?
- When does it become known?
- Can the producer know it naturally at that moment?
- Can runtime, service code, stored facts, or policy derive or inject it instead?
- What fails if it is missing, stale, wrong, or ambiguous?

Rules:

- If the producer is `Agent`, the value must be natural for the role and visible in current context.
- If the producer is `system`, `runtime`, `policy`, or `derived`, do not expose it as an Agent input.
- If the producer is `human`, name the workflow. Humans approve cards, resolve manual takeovers, or provide evidence; they do not fill random hidden fields.
- If there is no concrete consumer, delete the field.
- If the field is only for future speculation, do not add it.
- If the field duplicates another fact owner, delete it or make it a projection.
- If the field stores model analysis, name the durable business decision that consumes it; otherwise delete it.

## Design Layers

Keep the layers separate.

| Layer | Put Here | Keep Out |
| --- | --- | --- |
| Agent-facing tool | Natural job intent, minimal business inputs, clear result states | Raw IDs, routes, internal enums, permission modes |
| Agent Skill.md | When to call, what to provide, what never to provide, examples, result meaning | Full role prompt, database schema, long workflows |
| Runtime / CLI / adapter | Current scope, caller role, hidden headers, session facts, multimodal adaptation | Business policy decisions |
| Domain service | Facts, gates, policy, idempotency, durable state, derived fields | Channel raw details and prompt behavior |
| External bridge/provider | Platform execution, ACK proof, media conversion, callbacks | Domain state decisions |
| Harness/eval | Evidence that a realistic Agent can use the capability | Endpoint-only tests with perfect hand-written JSON |

## Tool Surface Rules

Name tools after jobs the Agent can recognize:

- Send/update/submit/classify/generate/search/resolve a domain object.
- Refresh current context.
- Ask for approval or submit candidates only when that is a natural job.

Avoid tools that mirror implementation:

- Patch field.
- Set enum.
- Create internal status.
- Append draft row.
- Pick permission mode.
- Use provider-specific route.

Split tools only when the Agent's decision, owner, required visible inputs, safety policy, or next action is genuinely different. Do not split ordinary variants of the same communication job, permission modes, internal message categories, document mechanics, or provider choices.

Agents should not provide raw identifiers when the current session already implies them:

- customer/contact/user/account IDs
- chat/thread/channel IDs
- provider route IDs
- order/task/asset raw database IDs
- reply slot keys or idempotency keys
- auth/session tokens

Prefer recognition-based inputs:

- free-text business labels when labels evolve
- public references already shown in context
- short natural content fields
- small choices the Agent can judge

Use suggested values as suggestions, not hard enums, unless strict branching is truly required and the Agent can choose reliably.

Return high-signal context:

```json
{
  "status": "pending_approval",
  "summary": "The action is waiting for operator approval.",
  "next_step": "Do not claim it has completed yet.",
  "approval_ref": "approval_xxx"
}
```

Avoid raw execution leakage:

```json
{
  "reply_slot_key": "...",
  "provider_chat_id": "...",
  "internal_status": 17,
  "bridge_command_id": null
}
```

Tool metadata is product copy for the model. Use clear names, parameter descriptions, result descriptions, examples for complex inputs, structured output schemas, and read-only/destructive/idempotent/open-world annotations where the host supports them.

## Skill.md Rules

An Agent-facing Skill.md is an onboarding guide for a capability.

It should answer:

- When should the Agent call this tool?
- When should it not call this tool?
- What minimal business inputs should it provide?
- What must it never provide?
- What statuses can come back and what do they mean?
- What is one good call?
- What is one bad call?
- What should the Agent do next after each important result?

Keep out:

- full role identity
- database schema
- raw IDs
- long workflow scripts
- stale time-sensitive facts
- implementation history
- permission mode selection
- provider route names unless they are the canonical Agent concept

Use progressive disclosure. Keep the main Skill.md lean, move bulky references and examples to directly linked files, and load those files only when the task requires them.

## Approval, Control, And Recovery

Permission policy should not multiply tools.

Expected pattern:

1. Agent calls the same natural tool.
2. Policy decides manual, supervised, or auto behavior.
3. Supervised mode creates a pending approval.
4. A human reviews or edits through a structured workflow.
5. Service rechecks gates before executing.
6. Agent receives `sent`, `pending_approval`, `queued`, `blocked`, `denied`, or `needs_human`.

Design for user control:

- Provide clear status feedback.
- Prevent high-cost errors before execution.
- Support cancel, undo, edit, or retry where possible.
- Explain blocked or denied outcomes in role language.
- Let the Agent escalate to human resolution when context is insufficient.

## Harness Rules

A harness must prove a realistic Agent can use the capability, not just that an endpoint accepts JSON.

Test:

- The model-visible schema is small.
- Raw IDs, route fields, technical message kinds, and permission modes are not required.
- Current scope is injected by runtime or adapter.
- Good examples use values the Agent naturally knows.
- Bad examples fail closed.
- Result shapes are understandable to the Agent.
- Permission policy changes behavior without changing tool shape.
- Multimodal inputs/outputs are adapted by runtime when applicable.
- At least one fixture resembles actual context the Agent will see.
- The Agent can recover from blocked, denied, uncertain, and partial results.

Use realistic traces or eval cases:

- user/context input
- tool list visible to the Agent
- expected tool choice
- expected arguments
- expected result interpretation
- negative burden checks

## Review Checklist

Before accepting a capability design, confirm:

- The design starts from the Agent-as-user job, not from tables, routes, or backend implementation.
- The capability passes the product bar: focused, obvious from visible context, and internally absorbs complexity.
- The current Agent mental model is explicit.
- The tool is named after a natural Agent job.
- The Agent can call it without raw IDs or route fields.
- Same-job variants are hidden behind one tool when the Agent sees them as the same job.
- Every model-visible field has a natural Agent-side producer.
- System-owned fields are injected or derived.
- Every durable field has a real producer and consumer.
- Broad analysis JSON and future-only fields are avoided.
- Existing requirement or context carriers are reused instead of adding parallel entities.
- Permission policy changes behavior without changing tool shape.
- Results tell the Agent what happened without leaking raw execution facts.
- Skill.md teaches when and how to use the capability without becoming a role prompt.
- Harness tests catch burden leaks.
- Project-specific nouns in examples were replaced with current project concepts or explicitly marked as examples.

## Default Output

For normal answers, use this compact shape:

```text
Decision:
Agent-user/job:
Recommended surface:
What the Agent provides:
What runtime/service handles:
Control and recovery:
Evidence or next check:
```

For detailed architecture plans, implementation checklists, or full design reviews, load `references/full-output-template.md`.
