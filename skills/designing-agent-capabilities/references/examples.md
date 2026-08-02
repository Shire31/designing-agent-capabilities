# Agent Capability Examples

Use these examples when a design feels API-shaped or when the right Agent-facing surface is unclear. Replace domain nouns with the current project's contracts.

## Contents

- Scope and identity
- Same communication job
- Permission modes
- Evolving business labels
- Requirement carrier
- Multimodal context
- Provider routing
- Result shape

## Scope And Identity

Bad:

```text
Tool: classify_asset
Inputs: customer_id, contact_id, asset_id, asset_type
```

Good:

```text
Tool: classify_current_asset
Inputs: asset_ref, asset_type
Runtime: injects current customer/contact/session scope
Service: resolves asset_ref to durable asset facts
```

Why: customer/contact/session identity is scope, not Agent work.

## Same Communication Job

Bad:

```text
send_reply
send_progress_update
send_reassurance_message
```

Good:

```text
send_message
Inputs: message
Policy: decides whether the message is auto-sent, supervised, or blocked
```

Why: the Agent experiences all three as one job: communicate outward.

## Permission Modes

Bad:

```text
send_message_auto
send_message_supervised
send_message_manual
```

Good:

```text
send_message
Result: sent | pending_approval | blocked | denied
```

Why: permission mode is policy. It should change behavior, not tool shape.

## Evolving Business Labels

Bad:

```text
asset_type: enum["floor_plan", "render", "inspiration", "other"]
```

Good:

```text
asset_type: string
Description: Free-text business label. Suggested values may be shown, but do not reject useful labels.
```

Why: evolving business language should not become a brittle Agent-facing enum unless strict branching truly depends on it.

## Requirement Carrier

Bad:

```text
create_requirement_draft
append_requirement_draft
freeze_requirement_draft
copy_to_brief
```

Good:

```text
organize_brief
Inputs: known_requirements, source_notes
Service: preserves versions and traceability
```

Why: do not create parallel demand entities or document mechanics unless the Agent has a distinct job for them.

## Multimodal Context

Bad:

```text
Tool requires image_base64, local_path, object_storage_url, provider_file_id
```

Good:

```text
Tool accepts image_ref or uses current visible image context.
Runtime/adapter maps model-visible multimodal data to the local path or stored asset reference.
```

Why: the Agent should reason about images as task evidence, not as transport formats.

## Provider Routing

Bad:

```text
design_generate_openclaw
design_generate_interior_canvas
design_generate_fallback_provider
```

Good:

```text
design_generate
Inputs: design_request, reference_assets
Service/adapter: chooses provider, handles auth/session, returns candidate references and next step
```

Why: provider choice is execution detail unless the Agent is explicitly comparing providers as part of its job.

## Result Shape

Bad:

```json
{
  "status": 17,
  "provider_job_id": "abc",
  "bridge_command_id": null,
  "raw_error": "..."
}
```

Good:

```json
{
  "status": "blocked",
  "summary": "Generation needs an authenticated design workspace.",
  "next_step": "Ask the operator to open the login link before retrying.",
  "login_url": "https://example.test/login"
}
```

Why: results should tell the Agent what happened and what to do next.
