# Redesign With Dialogue

Redesign With Dialogue is an audit-first Codex skill for collaboratively improving websites and apps before implementation begins. It starts from the rendered interface when possible, falls back to source code when needed, and keeps observations, source evidence, and visual inference clearly separated.

The skill is intentionally general-purpose: it can guide product interfaces, dashboards, utilities, content sites, portfolios, marketing pages, and AI or agent experiences without assuming that every UI needs the same visual language.

## What It Does

- Audits the current UI before proposing implementation.
- Uses a visual-first workflow, with source-first fallback when no rendered surface is available.
- Explores one surface at a time through a focused design dialogue.
- Offers one to three distinct directions instead of silently choosing a style.
- Tracks confirmed, tentative, rejected, and unresolved design decisions.
- Retrieves relevant precedents from a maintained Beautiful UI Library without treating them as mandatory styles or dependencies.
- Stops at an explicit direction lock and produces an implementation-ready handoff.
- Routes approved implementation to compatible companion skills when appropriate.

## Beautiful UI Library

The skill includes a curated reference library for visual and interaction precedents. It is used selectively during the audit when the user asks for examples, inspiration, or comparable component patterns.

Each catalog entry records:

- what the reference is useful for;
- notable patterns worth studying;
- evidence status and last verification date;
- adaptation, accessibility, performance, and implementation caveats.

The initial catalog includes [Beautiful UI](https://www.beautifului.dev/) for AI-native interaction primitives and [ThreeUI](https://threeui.com/) for expressive Three.js/WebGL components. References guide the dialogue; they are not automatically installed or copied into a project.

## Design Boundary

Invoking this skill does not authorize source edits. The dialogue remains in audit and recommendation mode until the user explicitly approves implementation.

The implementation handoff can reuse:

- `$redesign-existing-projects` for upgrading an existing website or app while preserving functionality.
- `$gpt-taste` for expressive marketing, portfolio, editorial, or brand-led directions where its typography, layout, and motion rules fit the chosen concept.

These companion skills are optional during the audit itself.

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

## Use

Invoke the skill explicitly with a URL, screenshot, or project:

```text
$redesign-with-dialogue

Audit this interface with me. Stop after recommendations and do not edit code yet.
```

The discussion may be written in any language. The skill matches the user's language and conversational tone.

## Structure

```text
redesign-with-dialogue/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
|-- references/
|   |-- beautiful-ui-library.md
|   `-- ui-audit-lenses.md
|-- .gitattributes
|-- LICENSE
`-- README.md
```

## License

MIT
