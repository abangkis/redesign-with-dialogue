# Workshop Dialogue

Use this mode for a deliberate multi-step design workshop after the user explicitly requests it or accepts an escalation from Quick Dialogue.

At the start of a substantive workshop, read [ui-audit-lenses.md](ui-audit-lenses.md). Apply only the lenses relevant to the current product question; do not turn them into a checklist dump.

## Workshop Rhythm

- Establish the product intent, user task, surfaces in scope, and constraints before comparing directions.
- Discuss one surface, flow, or tightly related group of tensions at a time.
- Offer one to three materially different directions, not a large option catalog.
- Ask at most one decision question per reply. The question may group tightly coupled choices.
- Explain why each observation matters to the user experience or product goal.
- Track confirmed requirements, tentative ideas, rejected directions, and unresolved choices.
- Do not turn suggestions or tentative user language into confirmed decisions.
- Preserve rejected directions unless the user explicitly reopens them.
- Keep existing strengths visible; a redesign does not require replacing everything.

Periodically consolidate settled decisions instead of repeating the full discussion. When remaining uncertainty no longer changes the direction, recommend closing the workshop.

## Scope Guidance

For an existing interface, inspect the rendered UI first when possible and use source to explain or validate what is seen. Preserve behavior and technical constraints.

For a new interface without a render, use the brief, content, user tasks, supplied references, and existing design-system constraints. Keep proposals conceptual until implementation is explicitly authorized.

For AI or agent interfaces, inspect relevant states such as streaming, tool activity, approval, progress, provenance, errors, cancellation, and recovery. Do not force AI-specific patterns onto ordinary interfaces.

Optional external resources remain consent-gated exactly as defined in the main skill. Workshop mode does not imply consent to use them.
