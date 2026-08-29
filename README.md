# Redesign With Dialogue

Redesign With Dialogue is a read-only, evidence-backed Codex skill for choosing a UI direction before changing code. It defaults to a compact **Quick Dialogue** and expands into **Workshop Dialogue** only when the user asks for deeper exploration or accepts an escalation.

It works with websites, product interfaces, dashboards, internal tools, content sites, and AI or agent experiences. Rendered evidence is preferred; source evidence and visual inference remain clearly distinguished when a render is unavailable.

## Dialogue Modes

### Quick Dialogue — Default

Quick Dialogue is intended for daily use: one surface, one flow, or one bounded design decision.

It produces a compact audit with:

- the purpose and responsibility of the surface: what it owns, projects, and can trigger;
- one or two strengths to preserve;
- up to three material tensions;
- one or two distinct directions;
- relevant evidence limits;
- at most one grouped decision question per response.

Quick Dialogue normally closes the direction within one or two decision rounds. If the work grows into multiple connected surfaces, design-system consequences, or unresolved product intent, Codex may propose Workshop Dialogue. The mode does not change until the user explicitly accepts.

A direction is locked only after the user explicitly confirms it as final, asks to lock it, or asks to close the dialogue. A provisional preference, agreement with an observation, or `continue` does not count as confirmation. If the intent is ambiguous, the direction remains tentative until Codex asks one concise confirmation question.

When a surface represents asynchronous or background work, the audit considers material states and transitions rather than only the happy path. Source content, derived or AI-generated output, and system status or provenance remain distinct.

### Workshop Dialogue — Opt-in

Workshop Dialogue supports deep audits, multi-surface redesigns, and comparison of several design directions. It tracks confirmed, tentative, rejected, and unresolved decisions while applying only the audit lenses relevant to the current product question.

Invoke it directly or accept an escalation from Quick Dialogue:

```text
$redesign-with-dialogue

Run Workshop Dialogue for the onboarding and first-run experience. Do not change code.
```

## Read-only Boundary

Starting either dialogue mode does not authorize source edits, production assets, dependencies, commits, publishing, or deployment. Agreement, `continue`, or selecting a direction is not implementation approval.

Implementation begins only after a clear request such as:

```text
Implement the locked direction.
```

The approved closeout becomes the implementation brief. Codex implements that bounded scope directly with the existing stack unless the user separately consents to an optional external skill.

Validation is proportional to risk. When feasible, Codex checks representative changed states and responsive variants in the actual rendered runtime, while keeping source or build evidence separate from live-runtime verification.

Closeouts stay proportional to the decision. A bounded Quick Dialogue records only the selected direction, constraints or strengths to preserve, and any relevant unresolved validation. Workshop or multi-surface closeouts may also record chosen patterns, parked or rejected directions, and evidence limits. Empty categories are omitted.

## Optional External Resources

These resources are outside both dialogue modes and are never loaded automatically:

- **Beautiful UI Library** — a maintained reference catalog for UI and interaction precedents.
- **`$redesign-existing-projects`** — a companion skill for broad upgrades to an existing product.
- **`$gpt-taste`** — a companion skill for expressive marketing, portfolio, editorial, or brand-led directions.

Each resource requires explicit, resource-specific consent before it is read or invoked. Asking directly to use a resource counts as consent for that resource. Saying yes to a concrete proposal also counts. Merely mentioning a resource while discussing the workflow does not.

Consent for one resource does not authorize another resource, implementation, publishing, or deployment.

## Quick Start

```text
$redesign-with-dialogue

Run a Quick Dialogue audit of this interface. Stop after the direction is locked.
```

The skill follows the user's language and conversational tone.

## Install

Ask Codex to install the skill from this repository:

```text
Use $skill-installer to install redesign-with-dialogue from
https://github.com/abangkis/redesign-with-dialogue
```

Alternatively, copy this repository into:

```text
~/.codex/skills/redesign-with-dialogue/
```

Start a new Codex task after installation so the skill catalog refreshes.

## Structure

```text
redesign-with-dialogue/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
|-- references/
|   |-- beautiful-ui-library.md
|   |-- ui-audit-lenses.md
|   `-- workshop-dialogue.md
|-- .gitattributes
|-- LICENSE
`-- README.md
```

## License

MIT
