# UI Audit Lenses

Use only the lenses that help resolve the current design question. Do not turn this reference into a mandatory checklist or present every lens to the user.

## Evidence Labels

- **Visual observation:** directly visible in a rendered UI, screenshot, image, or video.
- **Source evidence:** directly established by code, styles, component structure, or state logic.
- **Visual inference:** a likely rendered outcome inferred from source but not yet visually verified.

State the evidence level when it affects confidence or when a recommendation depends on an unverified visual inference.

## Product Intent and User Task

Determine what the surface helps the user understand, decide, or complete. Check whether the primary action, supporting information, and next step are obvious. A visually attractive screen can still fail when hierarchy does not match user intent.

Identify the surface's responsibility boundary: what it owns, what it merely projects from another process, and which actions it can trigger. Do not move domain or background-process responsibility into the presentation layer merely because the UI displays or controls it.

## Hierarchy and Composition

Inspect focal point, reading order, grouping, whitespace, alignment, density, and responsive structure. Look for generic repeated card grids, unnecessary containers, accidental symmetry, dead space, and visual competition. Preserve composition that already supports the task well.

## Typography and Content

Inspect type roles, scale, line length, wrapping, rhythm, contrast, data formatting, and the specificity of copy. Flag generic filler, vague labels, placeholder language, or hierarchy created only through font size. Do not replace typography merely for novelty.

When relevant, keep authored or source content, derived summaries, AI-generated output, and system status or provenance visually and semantically distinct.

## Color, Surfaces, and Identity

Inspect palette coherence, accent discipline, contrast, depth, borders, shadows, textures, and consistency with brand intent. Distinguish a deliberately restrained interface from one that is simply unfinished. Avoid treating fashionable effects as automatic improvements.

## Interaction and State Coverage

Inspect affordances, hover, pressed, focus, disabled, loading, empty, success, error, cancellation, and recovery states relevant to the flow. For AI interfaces, additionally consider streaming, thinking, tool activity, approval, progress, confidence, provenance, and proposed changes.

For asynchronous or background work, inspect the material transitions among states such as pending, deferred, unavailable, failed, retrying, and ready. Do not infer the complete experience from a single happy-path render, and do not require states that the product does not actually have.

## Accessibility and Input

Check semantic structure, keyboard access, focus visibility, labels, readable contrast, reduced-motion behavior, zoom resilience, touch targets, and alternatives for information conveyed only by color or motion. Report only what the available evidence supports.

## Responsiveness and Environment

Inspect or infer how hierarchy, navigation, tables, overlays, and interactive regions adapt across likely viewport sizes. Do not claim responsive verification from desktop-only evidence. Consider real content length, localization, and dynamic data where relevant.

## Distinctiveness and Generic Patterns

Look for repeated AI-generated defaults: generic three-card rows, purple-blue gradients, interchangeable SaaS copy, excessive pills, decorative metrics, identical radii, default icon metaphors, and motion without purpose. Recommend change only when the pattern weakens product identity or usability.

## Feasibility and Preservation

When source is available, identify the framework, design system, styling approach, component boundaries, dependencies, and behavior that must remain intact. Separate visual recommendations from implementation complexity. Avoid recommending a framework or styling migration merely to achieve a new direction.
