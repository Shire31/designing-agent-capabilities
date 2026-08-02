# Research Basis

Use this file only when revising `designing-agent-capabilities` or defending its design choices. Keep the main `SKILL.md` operational and concise.

## Agent Tool And Skill Sources

- OpenAI function calling guidance: clear function names, parameter descriptions, instructions, usage guidance, examples for edge cases, and software engineering discipline.
  Source: https://developers.openai.com/api/docs/guides/function-calling
- OpenAI Agents orchestration guidance: keep routing legible, give specialists narrow jobs, split only when different instructions/tools/policy are needed, and avoid premature specialist splits.
  Source: https://developers.openai.com/api/docs/guides/agents/orchestration
- OpenAI Apps SDK reference: declare output schemas for structured results; use tool annotations such as read-only/destructive/idempotent/open-world hints; server authorization still matters.
  Source: https://developers.openai.com/apps-sdk/reference
- Anthropic tool definition guidance: detailed descriptions matter; describe when to use and not use tools; consolidate related operations; namespace meaningfully; return high-signal context.
  Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
- Anthropic writing tools for agents: prototype and evaluate tools with agents; good tools are clear, context-aware, composable, token-efficient, and help agents solve real tasks intuitively.
  Source: https://www.anthropic.com/engineering/writing-tools-for-agents
- Anthropic building effective agents: start simple; use workflows for predictable tasks and agents when flexible model-driven decisions are worth the complexity.
  Source: https://www.anthropic.com/engineering/building-effective-agents
- Agent Skills overview and Anthropic Skills guidance: skills are portable folders with `SKILL.md`; progressive disclosure lets agents load details only when needed; good skills are concise, structured, and tested with real use.
  Sources: https://agentskills.io/home and https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

## Product And UX Sources

- Steve Jobs Archive, Apple Marketing Philosophy: Apple's early product philosophy emphasized empathy, focus, and imputing quality through presentation. This maps directly to Agent capability design: understand the Agent-user, remove distractions, and make tool metadata/results feel as carefully designed as the backend.
  Source: https://stevejobsarchive.com/artifact/the-apple-marketing-philosophy
- Steve Jobs Archive, Objects of Our Life: Jobs aimed to bring computers to "the rest of us"; success meant interfaces becoming engaging, easy to understand, and eventually feeling inevitable. This maps to Agent tools that should feel natural from visible context rather than requiring hidden system knowledge.
  Source: https://stevejobsarchive.com/stories/objects-of-our-life
- Smithsonian on Jobs and simplicity: Jobs and Ive pursued true rather than surface simplicity; simplicity required digging through complexity and integrating design with engineering and manufacturing. This maps to pushing scope, routing, policy, and provider complexity behind the Agent-facing surface.
  Source: https://www.smithsonianmag.com/arts-culture/how-steve-jobs-love-of-simplicity-fueled-a-design-revolution-23868877/
- Jony Ive on lessons from Jobs: focus means refusing even strong ideas when they distract from the task; beautiful products that do not work well are ugly. This maps to rejecting extra tools/parameters/statuses that make Agent work less clear.
  Source: https://www.vanityfair.com/news/tech/2014/10/jony-ive-lessons-from-steve-jobs
- Amazon Working Backwards: start by defining the customer experience, then work backward until it is clear what to build; ask whether the product is meaningfully better, faster, easier, or cheaper.
  Source: https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes
- Google People + AI Guidebook: define user needs and success; build correct mental models; provide feedback, control, and explanations that help users calibrate trust.
  Sources: https://pair.withgoogle.com/chapter/user-needs/ https://pair.withgoogle.com/chapter/mental-models/ https://pair.withgoogle.com/chapter/feedback-controls/ https://pair.withgoogle.com/chapter/explainability-trust/
- Nielsen Norman Group usability heuristics: visibility of status, match with real-world language, control/freedom, consistency, error prevention, recognition over recall, efficient use, recovery help.
  Source: https://www.nngroup.com/articles/ten-usability-heuristics/
- SVPG four risks: strong product work de-risks value, usability, feasibility, and business viability early.
  Source: https://www.svpg.com/four-big-risks/
- Product Talk opportunity solution trees: map desired outcome to customer opportunities, solutions, and assumption tests; avoid making up opportunities without discovery inputs.
  Source: https://www.producttalk.org/opportunity-solution-trees/
- Jobs to Be Done and Job Stories: understand the circumstances, causality, anxieties, motivations, and progress the user is trying to make rather than designing from personas or implementation stories alone.
  Sources: https://www.christenseninstitute.org/theory/jobs-to-be-done/ and https://www.intercom.com/blog/using-job-stories-design-features-ui-ux/

## Distilled Rules

1. Agent tools are product affordances, not raw APIs.
2. Start with the Agent-user job and desired outcome, then work backward.
3. Prefer recognition over recall: inject scope and expose only context-visible choices.
4. Consolidate same-job variants; split only when the Agent's decision, ownership, policy, inputs, or next action truly differs.
5. Tool metadata is product copy for the model; write it with the same care as UI labels and helper text.
6. Tool results are part of the UX; return next-step context, not raw internals.
7. Skills should be concise onboarding guides with progressive disclosure.
8. Harnesses must test realistic Agent use, not just endpoint schema validity.
9. Approval and supervision are policy outcomes; they should not multiply Agent-facing tools.
10. Every field must have a producer, consumer, production moment, derivability answer, failure behavior, and audit reason.
11. Jobs-style quality means the Agent surface feels inevitable: obvious tool, obvious inputs, hidden complexity absorbed by the system, and next-step feedback at every touchpoint.
