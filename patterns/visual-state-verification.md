# Pattern: Visual verification with forced-state screenshots

## Problem

When coding agents build Canvas, WebGL, or dense DOM interfaces, passing `lint`, strict `typecheck`, unit tests, and Playwright E2E assertions is not enough to catch visual and layout regressions. Functional assertions check DOM state and network payloads, while silently missing overlapping badges, clipped panels at target viewports, invisible indicators, or graphics-library runtime crashes on edge-case layers.

## Mechanism

Add a deterministic **forced-state screenshot check** to UI PRs before opening them for review:

1. **Intercept state responses in Playwright (`page.route`):** instead of playing a full game to reach rare visual states (overlapping statuses, multi-tile entities behind walls, empty layers, overflowed action panels, end-of-game dialogs), serve hand-crafted or patched JSON snapshots to the real client.
2. **Capture at the target viewport(s):** take screenshots at the project's practical floor resolution (e.g. `1280×800`) and across every supported renderer (e.g. WebGL and Canvas 2D fallback).
3. **Inspect screenshots before pushing (do not commit binaries):** verify layout, overlap, legibility, and clipping visually; delete temporary screenshot files before merging (or remove them in a follow-up commit before squash-merging so `main` stays binary-free).
4. **Report what was and was not seen:** list the verified visual states—and any edge case not captured—in the PR's *Verification* section.

## Observed results

- **M4 (web client with PixiJS v8 + DOM HUD):** across 4 UI PRs, forced-state screenshots caught **4 severe visual/runtime bugs** that passed lint, strict TypeScript, 117 Vitest tests, and 44 Playwright E2E tests:
  - A concentration indicator not painted and status badges covering HP bars.
  - The combat log pushed below the fold at `1280×800`.
  - The aiming preview panel overflowing and clipping below the viewport.
  - A PixiJS v8 `Container.addChild()` runtime crash when a layer had zero children.
- All 4 were fixed before merge with zero post-merge visual rework.

## Trade-offs

- **Not automated pixel-diffing:** manual/agent visual inspection of forced states avoids brittle pixel-snapshot maintenance across OS font renderers, at the cost of a 2–3 minute check per UI PR.
- **Requires a clean state contract:** works best when the UI is a pure view over a serializable snapshot rather than holding hidden client-side rules state.
