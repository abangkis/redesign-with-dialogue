# Beautiful UI Library

Use this catalog only when external precedents help resolve the current design question. A reference is evidence or inspiration, not permission to copy its implementation or impose its style.

## Evidence Status

- **Verified:** the live source was inspected recently enough to support the stated observations.
- **Candidate:** promising and relevant, but important visual, interaction, accessibility, performance, or provenance claims remain unverified.
- **Historical:** retained for provenance even though the live surface is unavailable or has materially changed.

Recheck a source before presenting availability, behavior, component counts, licensing, or implementation details as current. Preserve older findings as dated observations rather than silently upgrading them.

## Catalog

### Beautiful UI

- **Canonical site:** https://www.beautifului.dev/
- **Legacy URL:** https://beautiful-ui-five.vercel.app/ redirects to the canonical site.
- **Status:** Verified by direct page inspection on 2026-08-29.
- **Useful for:** AI-native product states and interaction primitives.
- **Patterns:** loading and thinking states, streaming text, approval cards, tool activity, task progress, chat and prompt composition, recommendations, retrieved context, proposed diffs, records and filtering, search, flowcharts, insight cards, code display, property tuning, and selection actions.
- **Adaptation rule:** start with the product state the user must understand or control. Reuse the interaction idea only when it improves clarity, trust, feedback, or recovery; do not force AI-specific treatments onto ordinary UI.
- **Caveats:** treat the site as a showcase rather than a production dependency. Validate semantics, keyboard behavior, responsive layout, reduced motion, real data states, and error recovery in the target project. A 2026-08-11 browser inspection found that the Filter Table's pressed state changed while all rows remained visible; this historical observation was not interaction-tested again on 2026-08-29.

### ThreeUI

- **Site:** https://threeui.com/
- **Source catalog:** https://github.com/MengTo/threeui
- **Discovery provenance:** https://x.com/MengTo/status/2090817187900780961
- **Status:** Candidate. The site and public source catalog were reachable by direct fetch on 2026-08-29; the X post was not retrievable through the same fetch path.
- **Useful for:** expressive 3D product moments, interactive shaders, spatial storytelling, and WebGL component precedents.
- **Patterns:** interactive Three.js scenes, shader-led surfaces, depth, lighting, camera movement, and pointer-responsive presentation.
- **Adaptation rule:** use 3D only when it strengthens hierarchy, explanation, product identity, or interaction—not as ambient decoration by default.
- **Caveats:** verify licensing at the source item level before reuse. Test loading cost, GPU and mobile behavior, reduced-motion handling, keyboard alternatives, fallback rendering, text legibility, and interaction without precision pointing.

## Adding an Entry

Add a reference only when it contributes a distinct, reusable design lesson. Record:

1. name and canonical URLs;
2. evidence status and verification date;
3. product situations it helps;
4. patterns worth studying;
5. adaptation guidance;
6. accessibility, performance, licensing, and implementation caveats;
7. provenance when the source was discovered through a post or secondary link.

Do not add a site solely because it looks polished. Prefer references that improve a concrete decision about hierarchy, interaction, state communication, motion, content, or product identity.
