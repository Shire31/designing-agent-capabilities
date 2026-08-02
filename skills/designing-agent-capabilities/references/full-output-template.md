# Full Agent Capability Output Template

Use this only for detailed architecture plans, implementation checklists, or full design reviews. For normal answers, use the compact `Default Output` shape in `SKILL.md`.

## Full Proposal

```text
Capability:
Agent-user:
Agent-facing job:
Current pain/workaround:
Desired outcome:
Moment of use:
Visible context:
Hidden context the Agent must not provide:
Product bar judgment:
Owning service:
Canonical command or API:
Tool inputs:
Runtime-injected fields:
Service-derived fields:
Durable facts touched:
Fields added or changed:
Producer/consumer review:
Permission behavior:
Approval/control/recovery behavior:
Failure behavior:
Harness/eval evidence:
Negative burden tests:
Skill.md changes:
Out of scope:
Open risks:
```

## Field Burden Grid

Use this grid when a design adds or changes fields.

| Question | Required Answer |
| --- | --- |
| Field or parameter | Exact name |
| Producer | system, runtime, Agent, operator, external platform, derived |
| Consumer | Who reads it and for which decision |
| Moment produced | When it becomes known |
| Model-visible | yes/no |
| Required | yes/no and why |
| Derivable | yes/no and from which facts |
| Failure if missing | fail closed, default, pending approval, manual resolution |
| Audit need | whether the original value must be preserved |

## Detailed Review Shape

```text
Findings:
Open questions:
Recommended changes:
What to keep:
What to remove:
What to move behind runtime/service/policy:
Harness or test changes:
Residual risk:
```

## Checklist Shape

```text
Preparation:
Contracts to read:
Implementation steps:
Skill.md changes:
Runtime/adapter changes:
Service changes:
Data migration or schema changes:
Harness/eval fixtures:
Negative burden tests:
Manual verification:
Rollback or recovery:
Out of scope:
```
