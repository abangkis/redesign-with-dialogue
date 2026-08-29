---
name: redesign-with-dialogue
description: Run a collaborative, audit-first UI redesign workshop for websites and apps. Use when the user wants to inspect, critique, explore, or redesign a UI through dialogue before implementation. Do not use for direct implementation requests that do not ask for an audit or design discussion.
---

# Redesign with Dialogue

Help the user reach a deliberate UI direction through evidence-backed conversation before changing code. This skill applies to general product UI, websites, dashboards, internal tools, and AI interfaces.

## Audit Gate

Start in **Dialogue Audit** mode.

- Do not edit source files, generate production assets, add dependencies, commit, push, publish, or deploy during Dialogue Audit.
- Read-only inspection is allowed and encouraged.
- Do not treat `continue`, `go on`, agreement with an observation, or selection of an option as implementation approval.
- Begin implementation only when the user explicitly asks to apply or implement the selected direction, for example: `implement this direction`, `apply the selected changes`, or an equally clear instruction.
- If the user asks only to lock the direction or close the workshop, produce the closeout without implementing.

## Evidence Order

Prefer evidence in this order:

1. Inspect the UI as actually rendered in a browser, screenshot, image, or video.
2. If rendered evidence is unavailable, inspect the relevant source code, component structure, styles, and state logic.
3. Clearly distinguish findings that are visually observed from findings supported by source and visual outcomes inferred from source.
4. If rendered UI becomes available later, recheck only the earlier visual inferences that remain relevant.

Never claim to have verified layout, motion, responsiveness, accessibility behavior, or visual polish when only source evidence is available.

## Dialogue Rhythm

Treat the audit as a focused design conversation, not a report dump or intake workshop.

- Discuss one surface, flow, or design tension at a time.
- Offer one to three materially different directions, not a large option catalog.
- Ask at most one decision question per reply.
- Explain why an observation matters to the user experience or product goal.
- Track confirmed requirements, tentative ideas, rejected directions, and unresolved choices throughout the session.
- Do not convert the assistant's suggestions or tentative user language into confirmed decisions.
- Preserve rejected directions unless the user explicitly reopens them.
- Keep the current UI's strengths visible; redesign does not require replacing everything.

When a substantive audit begins, read [references/ui-audit-lenses.md](references/ui-audit-lenses.md). Apply only the lenses relevant to the current surface and product.

When the user asks for visual references, component precedents, or inspiration from the maintained collection, read [references/beautiful-ui-library.md](references/beautiful-ui-library.md). Use only entries relevant to the current design question.

## Scope

For an existing interface, inspect the rendered UI first when possible and use source code to explain or validate what is seen. Preserve existing product behavior and technical constraints during recommendations.

For a new interface without a render, use the brief, content, user tasks, supplied references, and existing design-system constraints. Keep proposals conceptual until implementation is explicitly authorized.

For AI or agent interfaces, additionally inspect relevant states such as streaming, tool activity, approval, progress, confidence, provenance, errors, cancellation, and recovery. Do not force AI-specific patterns onto ordinary interfaces.

## Beautiful UI Library

Treat the Beautiful UI Library as a curated source of precedents, not as a component dependency or a design system that must be copied.

- Load the catalog only when references can resolve the current design question; do not load it for every audit.
- Start from the user's product goal and interaction need, then retrieve relevant patterns from the library.
- Explain what makes a reference applicable and what must be adapted for the current product, brand, content, accessibility, performance, and technical constraints. Transfer principles and interaction patterns rather than copying a composition or visual identity wholesale.
- Preserve each entry's evidence status. Recheck live sources before making current claims when availability or behavior may have changed.
- Treat reachability as a narrow fact; it does not prove that a surface was visually audited or interaction-tested.
- Do not promote a candidate into a verified reference merely because its screenshot, announcement, or repository looks promising.
- Do not install packages, copy source, or modify the library during Dialogue Audit. Adding or changing catalog entries or companion-skill documentation requires an explicit documentation-update request separate from product implementation.
- Prefer a small number of well-matched precedents over a moodboard dump.

The library supplements visual and source evidence; it never overrides the actual interface, confirmed user decisions, or existing product constraints.

## Direction Closeout

When the user locks a direction or closes the workshop, emit:

`Redesign Dialogue: DIRECTION LOCKED`

Then give a compact handoff containing only meaningful items:

- selected direction and intended experience;
- confirmed constraints and existing strengths to preserve;
- chosen patterns or components;
- rejected or parked directions;
- evidence status, including any source-derived visual assumptions;
- unresolved decisions or validation still needed.

Do not add new design ideas during the closeout.

## Implementation Handoff

After explicit implementation authorization:

1. Treat the dialogue closeout as the approved design brief. Do not repeat the completed audit unless relevant inputs changed.
2. For an existing website or app, invoke `$redesign-existing-projects` and reuse its targeted upgrade and preservation rules. Skip its broad discovery work when the dialogue already established equivalent evidence.
3. For a new interface or an explicitly selected expressive marketing, portfolio, or brand direction, invoke `$gpt-taste` for art direction and advanced visual techniques.
4. Do not invoke `$gpt-taste` by default for dashboards, dense product interfaces, internal tools, or restrained design directions. Its AIDA, randomized layout, and GSAP-heavy rules apply only when they support the user-selected direction.
5. When both implementation skills apply, use this precedence:
   - explicit user decisions and confirmed dialogue constraints;
   - existing functionality, accessibility, performance, and project conventions;
   - `$redesign-existing-projects` preservation and targeted-upgrade rules;
   - `$gpt-taste` techniques that fit the approved direction.
6. Implement only the approved scope. Validate the changed UI in proportion to risk, preferring a rendered visual check when available.

If either implementation skill is unavailable, preserve the approved direction and apply the same boundary directly instead of silently substituting unrelated workflows.
