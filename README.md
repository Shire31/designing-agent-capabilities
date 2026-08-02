# Designing Agent Capabilities

An open Agent Skill for designing tools, skills, harnesses, approvals, runtime adapters, and data models as products for agents.

The central idea is simple: treat the agent as a real user. Give it natural jobs, minimal visible inputs, clear outcomes, and recovery paths. Push identity, routing, permissions, derived fields, idempotency, provider details, and other implementation burden behind the agent-facing surface.

## Install

Install with the open [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add Shire31/designing-agent-capabilities
```

Non-interactive global installs for common agents:

```bash
# Codex
npx skills add Shire31/designing-agent-capabilities -g -a codex -y

# Claude Code
npx skills add Shire31/designing-agent-capabilities -g -a claude-code -y

# Cursor
npx skills add Shire31/designing-agent-capabilities -g -a cursor -y
```

Codex can also install the skill with its built-in `$skill-installer` from this URL:

```text
https://github.com/Shire31/designing-agent-capabilities/tree/main/skills/designing-agent-capabilities
```

Restart or begin a new agent session after installation if the skill is not discovered immediately.

## Use

Invoke it explicitly:

```text
Use $designing-agent-capabilities to review this tool surface from the agent's point of view.
```

It should also activate automatically when you ask an agent to design or review:

- Agent-facing tools and schemas
- Agent Skills and `SKILL.md` files
- Permission and approval flows
- Runtime adapters and harnesses
- Supporting data models

## What It Helps Catch

- Hidden IDs, routes, provider names, and permission modes leaking into model inputs
- Tools shaped like backend endpoints instead of recognizable user jobs
- Duplicate tools for variants that policy or runtime should handle
- Fields without a concrete producer, consumer, or failure behavior
- Results that expose internals without telling the agent what happened or what to do next
- Harnesses that test perfect JSON instead of realistic agent context and recovery

## Repository Layout

```text
skills/designing-agent-capabilities/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── examples.md
    ├── full-output-template.md
    └── research-basis.md
```

The main skill contains the fast operational path. Detailed examples, heavyweight output templates, and the research basis are loaded only when needed.

## Compatibility

The skill follows the filesystem-based [Agent Skills specification](https://agentskills.io/) and contains no runtime scripts or external tool dependencies. It is designed to work across agents that support `SKILL.md`, including Codex, Claude Code, Cursor, OpenCode, and others supported by the `skills` CLI.

## License

[MIT](LICENSE)
