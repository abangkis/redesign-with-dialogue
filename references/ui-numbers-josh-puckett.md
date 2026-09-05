# UI Numbers — Timing, Targets, Contrast, and Typography

Special content in the [Beautiful UI Library](beautiful-ui-library.md), based on [Josh Puckett's post](https://x.com/joshpuckett/status/2095983268080636274). This is an attributed summary with separate catalog guidance, not a verbatim reproduction or an implementation specification.

## Source and Evidence

- **Source content verified, 2026-09-05:** the Codex in-app browser exposed the full post text, @joshpuckett handle, and September 5, 2026 date. Direct web fetch had returned HTTP 403.
- **Standards cross-check, 2026-09-05:** W3C's explanations of WCAG 2.2 SC 1.4.3, SC 2.5.8, and SC 1.4.12 were read for the qualifications below. These explain individual criteria; they do not establish complete conformance.
- **Unverified:** empirical support for the post's perception and typography heuristics, any target product's visual or runtime behavior, and permission to reproduce the original post or assets. No assets are bundled here.

## Numbers in the Post — Paraphrased Reference

| Topic | Values cited | Suggested interpretation in the post |
| --- | --- | --- |
| Refresh interval | 120 Hz: about 8.3 ms; 60 Hz: about 16.7 ms | Time represented by each display refresh. |
| Immediate feedback | About 100 ms | A response at this scale can seem immediate. |
| Transition duration | 200–300 ms; 300–500 ms | The shorter range suggests brisk motion; the longer range gives a more considered pace. |
| Waiting | About 1 s; about 10 s | Delay can disrupt concentration, then risk losing engagement. |
| Touch area | 44 × 44 pt | A starting size for comfortable touch interaction. |
| Text contrast | 4.5:1; 3:1 for large text | Contrast reference values, with the qualifications below. |
| Body typography | 45–90 characters per line; line-height of 1.2–1.45 times font size | Proposed starting ranges for reading layout. |

## Catalog Guidance and Qualifications

### Timing and Feedback

The frame intervals follow `1000 / refresh rate` in milliseconds. They represent the entire refresh interval, not an exclusive JavaScript or animation budget. Measure the actual rendering workload on the target device before claiming smoothness.

Treat the other timing values as design hypotheses. Do not delay a fast result to meet a duration, or wait one second before acknowledging an action. Choose motion for the distance, purpose, and frequency of the interaction; provide a reduced-motion alternative. For longer work, use the library's [Task Progress guidance](beautiful-ui-library.md#task-progress): show observed activity and useful outcomes, preserve work, and offer supported recovery without inventing percentages.

### Target Size and Units

Do not convert the post's `pt` label directly into a web CSS token without identifying the intended platform and unit. For web assessment, [WCAG 2.2 SC 2.5.8, Level AA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) specifies 24 × 24 CSS pixels, with spacing and other exceptions. This is a minimum criterion, not a claim that every qualifying target is comfortable. Check the actual clickable area and nearby controls, not only the icon dimensions.

### Text Contrast

[WCAG SC 1.4.3, Level AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) uses 4.5:1 for ordinary text and 3:1 for large text, with stated exceptions. Large text is at least 18 pt regular or 14 pt bold (24 CSS px or about 18.67 CSS px bold). A heading label alone does not qualify. Measure the foreground/background combination for relevant states; these two ratios alone do not establish accessibility conformance.

### Reading Layout and Spacing

Use the post's typography ranges as candidates to compare with real content, font metrics, language, viewport, and reader needs. They are not mandatory defaults or maximums. A CSS `ch` width is not an exact count of rendered characters in proportional text.

[WCAG SC 1.4.12, Level AA](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) requires supported markup content to tolerate user spacing overrides without losing content or functionality: line-height at least 1.5 times font size, paragraph spacing 2 times, letter spacing 0.12 times, and word spacing 0.16 times, subject to applicability and language exceptions. It does not require those authored defaults. Do not cap user line-height at the post's 1.45 value.

## Use in a Design Review

Choose only the numbers relevant to the current decision. State whether each is arithmetic, a heuristic to test, or an applicable criterion. Record the platform, units, observed result, and remaining uncertainty. Test representative text, narrow layouts, spacing overrides, keyboard access, and reduced motion where relevant; do not turn this note into an automatic whole-product checklist.
