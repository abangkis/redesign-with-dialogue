---
name: redesign-with-dialogue
description: Run a read-only, evidence-backed UI redesign conversation. Default to a compact Quick Dialogue for one surface or a small design decision; use Workshop Dialogue only when the user requests deeper exploration or explicitly accepts an escalation. Do not use for direct implementation requests that skip audit or design discussion.
---

# Redesign with Dialogue

Help the user choose a deliberate UI direction before changing code. Default to **Quick Dialogue**.

## Shared Boundaries

- Start read-only. Do not edit source files, generate production assets, add dependencies, commit, push, publish, or deploy during the dialogue.
- Begin implementation only after an explicit request such as `implement this direction` or `apply the selected changes`.
- `Continue`, agreement with an observation, or selection of a direction does not authorize implementation.
- Preserve confirmed product behavior, technical constraints, and strengths of the current UI.
- Do not invoke optional external resources automatically. Follow the consent rules below.

## Evidence

Prefer evidence in this order:

1. Inspect the rendered UI, screenshot, image, or video.
2. Use relevant source code, component structure, styles, and state logic to explain or supplement what is visible.
3. Distinguish **visual observation**, **source evidence**, and **visual inference** when the distinction affects confidence.

Never claim rendered layout, motion, responsiveness, accessibility behavior, or polish was verified from source alone.

When a surface represents asynchronous or background work, inspect the material states and transitions supported by the available evidence. Keep source content, derived or AI-generated output, and system status or provenance meaningfully distinct.

## Mode Routing

### Quick Dialogue — Default

Use Quick Dialogue for one surface, one flow, or a bounded design decision.

1. Inspect only the evidence needed for the current question.
2. Give one compact audit containing:
   - the surface's purpose and responsibility: what it owns, what it projects, and what it can trigger;
   - one or two strengths to preserve;
   - up to three material tensions;
   - one or two materially different directions;
   - relevant evidence limits.
3. Ask at most one grouped decision question.
4. Resolve the user's answer and close the direction. Use a second decision round only when a material choice remains.

Do not load the full audit lenses or any external resource by default. If more than two decision rounds, multiple connected surfaces, design-system consequences, or unresolved product intent appear necessary, explain why the scope has grown and offer Workshop Dialogue. Remain in Quick Dialogue until the user explicitly accepts.

### Workshop Dialogue — Opt-in

Use Workshop Dialogue only when the user explicitly requests a workshop, deep audit, exploration of several directions, multi-surface redesign, or accepts a Quick Dialogue escalation.

Before starting it, read [references/workshop-dialogue.md](references/workshop-dialogue.md). Do not require Workshop Dialogue merely because the project is large when the user's requested decision remains bounded.

## Optional External Resources and Consent

The following resources are outside both dialogue modes and require explicit, resource-specific user consent before they are read or invoked:

- **Beautiful UI Library reference:** use only when external precedents could resolve the current design question. After consent, read [references/beautiful-ui-library.md](references/beautiful-ui-library.md). Verify live sources before making current claims.
- **`$redesign-existing-projects`:** propose only for a broad existing-product upgrade whose scope benefits from its project-wide rules.
- **`$gpt-taste`:** propose only for an expressive marketing, portfolio, or brand direction that benefits from its prescriptive art direction and motion rules.

An explicit request to use or invoke one resource counts as consent for that resource. An affirmative answer to a concrete proposal also counts. Merely mentioning a resource while discussing or configuring the workflow does not count. Consent for one resource does not authorize another resource, implementation, external mutation, publishing, or deployment. If a resource is unnecessary, do not propose it.

## Direction Closeout

Emit the following marker only when the user explicitly confirms the selected direction as final, asks to lock it, or asks to close the dialogue:

`Redesign Dialogue: DIRECTION LOCKED`

Agreement with an observation, choosing a provisional preference, or saying `continue` does not lock the direction. If the user's intent is ambiguous, keep the direction tentative and ask one concise confirmation question.

Keep the closeout proportional:

- For a bounded decision, provide only the selected direction, constraints or strengths to preserve, and unresolved validation when relevant.
- For Workshop Dialogue or a multi-surface direction, additionally include relevant chosen patterns, rejected or parked directions, and evidence limits.

Omit categories that contain no meaningful information. Do not add new design ideas during closeout.

## Implementation Handoff

After explicit implementation authorization:

1. Treat the closeout as the approved design brief and implement only that scope.
2. Do not repeat the completed audit unless relevant inputs changed.
3. Implement directly with the existing stack unless the user separately consented to an optional external skill.
4. Validate the changed UI in proportion to risk. When feasible, check representative changed states and responsive variants in the actual rendered runtime, and distinguish source or build evidence from live-runtime verification.

Dialogue authorization, optional-resource consent, implementation authorization, and deployment authorization are separate decisions.
