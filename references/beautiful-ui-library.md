# Beautiful UI Library

Use this catalog only when external precedents help resolve the current design question. A reference is evidence or inspiration, not permission to copy its implementation or impose its style.

## Evidence Status

- **Verified:** only the explicitly recorded evidence dimension was checked by the stated method on the stated date. This is not a whole-entry or production-readiness endorsement.
- **Candidate:** promising and relevant, but important visual, interaction, accessibility, performance, or provenance claims remain unverified.
- **Historical:** retained for provenance even though the live surface is unavailable or has materially changed.

Recheck a source before presenting availability, behavior, component counts, licensing, or implementation details as current. Preserve older findings as dated observations rather than silently upgrading them.

For each entry, record evidence separately for availability/content, rendered visuals, interactions, accessibility, responsive layout, performance, and licensing. Include the method, date, and limits for each checked dimension. Mark missing checks **Unverified**; a successful fetch does not verify rendered appearance or behavior. Keep an entry **Candidate** while material checks remain open, even when individual dimensions are verified.

## Catalog

### Beautiful UI

- **Canonical site:** https://www.beautifului.dev/
- **Legacy URL:** https://beautiful-ui-five.vercel.app/; previously recorded as redirecting to the canonical site, not rechecked on 2026-09-05.
- **Status:** Candidate for adaptation; availability and page content verified, with material runtime checks open.
- **Evidence:**
  - **Availability/content — Verified, 2026-09-05:** direct web fetch of the canonical page returned showcase content. The earlier 2026-08-29 direct page inspection remains a dated observation, not proof of runtime behavior.
  - **Rendered visuals — Unverified in this assessment:** no rendered visual inspection on 2026-09-05.
  - **Interactions — Historical observation, 2026-08-11:** browser inspection found that the Filter Table's pressed state changed while all rows remained visible. Not retested on 2026-08-29 or 2026-09-05; current behavior is unverified.
  - **Accessibility, responsive layout, and performance — Unverified:** no corresponding checks recorded in this assessment.
  - **Licensing — Verified page content, 2026-09-05:** direct fetch of https://www.beautifului.dev/license returned an MIT license notice. Coverage of any particular reused asset or code item has not been checked.
- **Useful for:** AI-native product states and interaction primitives.
- **Patterns:** loading and thinking states, streaming text, approval cards, tool activity, task progress, chat and prompt composition, recommendations, retrieved context, proposed diffs, records and filtering, search, flowcharts, insight cards, code display, property tuning, and selection actions.
- **Adaptation rule:** start with the product state the user must understand or control. Reuse the interaction idea only when it improves clarity, trust, feedback, or recovery; do not force AI-specific treatments onto ordinary UI.
- **Caveats:** treat the site as a showcase rather than a production dependency. Validate semantics, keyboard behavior, responsive layout, reduced motion, real data states, and error recovery in the target project.

### ThreeUI

- **Site:** https://threeui.com/
- **Source catalog:** https://github.com/MengTo/threeui
- **Discovery provenance:** https://x.com/MengTo/status/2090817187900780961
- **Status:** Candidate; substantive visual and runtime checks remain open.
- **Evidence:**
  - **Availability/content — Partial, 2026-09-05:** direct web fetch returned the site title but no readable body content. An initial GitHub catalog fetch returned a page, but a follow-up failed with a cache miss; substantive catalog content was not verified. On 2026-08-29, the site and public source catalog were recorded as reachable by direct fetch.
  - **Rendered visuals and interactions — Unverified:** no rendered visual or interaction checks recorded in this assessment.
  - **Accessibility, responsive layout, and performance — Unverified:** no corresponding checks recorded in this assessment.
  - **Licensing — Unverified:** source-item license terms have not been checked in this assessment.
  - **Discovery provenance — Unverified:** the X post was not retrievable through the 2026-08-29 fetch path and was not rechecked on 2026-09-05.
- **Useful for:** expressive 3D product moments, interactive shaders, spatial storytelling, and WebGL component precedents.
- **Patterns:** interactive Three.js scenes, shader-led surfaces, depth, lighting, camera movement, and pointer-responsive presentation.
- **Adaptation rule:** use 3D only when it strengthens hierarchy, explanation, product identity, or interaction—not as ambient decoration by default.
- **Caveats:** verify licensing at the source item level before reuse. Test loading cost, GPU and mobile behavior, reduced-motion handling, keyboard alternatives, fallback rendering, text legibility, and interaction without precision pointing.

## Special Reference Notes

### Josh Puckett — UI Numbers

- **Source:** https://x.com/joshpuckett/status/2095983268080636274
- **Dedicated content:** [UI Numbers — Timing, Targets, Contrast, and Typography](ui-numbers-josh-puckett.md).
- **Status:** Candidate for product adaptation; source text verified, heuristics require contextual validation.
- **Evidence, 2026-09-05:** direct web fetch failed with HTTP 403; the Codex in-app browser exposed the post text, author handle, and September 5, 2026 date. W3C explanations for contrast, target size, and text spacing were read separately. No product visuals, interactions, accessibility conformance, responsive layout, or performance were tested. Reproduction licensing is unverified; the dedicated note uses an attributed summary.
- **Useful for:** reviewing interaction timing, feedback during waits, pointer targets, text contrast, and reading density.
- **Patterns and adaptation:** distinguish frame arithmetic, perception heuristics, and accessibility criteria. Use the dedicated note's qualifications before turning a number into a design constraint or acceptance check.
- **Caveats:** this is a special reference note, not a component showcase or a universal token set. Source attribution does not establish scientific validation or product compliance.

## Choosing a Pattern

The following guidance is this catalog's adaptation advice for patterns listed under Beautiful UI. It is not a claim that the showcase implements these states or passes these checks. Select only the guidance relevant to the target product; it does not change the user's authorization or the project's approval rules.

### Approval

- **User need:** understand and authorize a concrete proposed action before it runs.
- **Use when:** an action requires a user decision under the product's existing authorization rules. Show the exact action, target, scope, and material consequences beside the decision controls.
- **Avoid when:** the action is already authorized within the same scope, or the UI only needs a preference or missing information. Present those as questions without implying that answering authorizes execution.
- **Example:** a proposed record update shows the affected record and before/after values, with explicit approve and reject actions.
- **States and recovery:** distinguish awaiting decision, approved, rejected, expired or superseded, executing, succeeded, and failed. An absent choice or empty proposal never counts as approval. Preserve the proposal after failure; if execution outcome is unknown, reconcile it before allowing a retry. Require a new decision when the approved action or target materially changes.
- **Adaptation checks:** verify keyboard access, visible focus, unambiguous button labels, and a reviewable summary at narrow widths. Test rejection, duplicate submission, a proposal changing while open, and execution failure. Approval must not be displayed as successful execution.

### Task Progress

- **User need:** know what background work is doing, whether attention is required, and what outcome is available.
- **Use when:** work has meaningful duration or independent steps. Show the current state and useful completed output; expose detailed activity only when it helps explain progress or a problem.
- **Avoid when:** an immediate action needs only brief feedback, or the system cannot observe the proposed steps. Do not invent phases, percentages, or completion estimates for visual effect.
- **Example:** an import reports 12 of 20 records processed only when both counts are known; otherwise it reports the observed activity without a percentage.
- **States and recovery:** distinguish no tasks, queued, running, waiting for input, partially completed, succeeded, failed, and cancelled where supported. A stale or disconnected status is unknown, not proof of failure or completion. Preserve completed results, explain what remains, and offer retry or cancellation only when supported. Reconcile uncertain execution before retrying work that may already have taken effect.
- **Adaptation checks:** verify partial failure, reconnect, cancellation during work, and retry without duplicate effects. Keep status understandable without color or animation, avoid excessive screen-reader announcements, and never let animation imply progress unsupported by system events.

### Retrieved Context

- **User need:** inspect the material supporting an answer and understand its source and limits.
- **Use when:** retrieved documents or records materially affect an answer or decision. Show source identity, a relevant excerpt, and available date or version information; keep generated summaries visibly distinct from source text.
- **Avoid when:** decorative source cards add no useful evidence, or the source cannot be identified. Do not imply a generated explanation is a quotation or that retrieval ranking establishes factual confidence.
- **Example:** an answer links to the relevant policy excerpt and its document version; a generated explanation is separately labeled.
- **States and recovery:** distinguish loading, retrieved results, no matches, partial retrieval, unavailable or access-restricted sources, and conflicting or stale evidence when known. No matches does not mean no underlying evidence exists. Retain useful results after partial failure, identify coverage limits, and offer an authorized retry or query refinement. Do not expose restricted excerpts or metadata through fallback states.
- **Adaptation checks:** verify that links resolve to the cited material, excerpts support the associated claim, and truncation can be expanded accessibly. Check keyboard access, long titles on narrow screens, unavailable sources, and conflicting versions. Keep source counts distinct from document counts when multiple excerpts come from one document.

## Adding an Entry

Add a reference only when it contributes a distinct, reusable design lesson. Record:

1. name and canonical URLs;
2. entry status and per-dimension evidence, including check method, date, limits, and explicit unverified dimensions;
3. product situations it helps;
4. patterns worth studying;
5. adaptation guidance;
6. accessibility, performance, licensing, and implementation caveats;
7. provenance when the source was discovered through a post or secondary link.

Do not add a site solely because it looks polished. Prefer references that improve a concrete decision about hierarchy, interaction, state communication, motion, content, or product identity.
