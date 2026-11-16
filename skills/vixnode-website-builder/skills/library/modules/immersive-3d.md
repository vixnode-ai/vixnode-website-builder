# Immersive 3D Implementation Module

Use when a coordinated spatial design improves the requested site. 3D includes lines, geometry, planes, depth, typography and layout rhythm, not only object displays. Read [spatial-composition.md](spatial-composition.md) before selecting a scene. This module supplies design and implementation requirements; this Claude package does not bundle executable scene assets. It does not require 3D for every industry or supersede actual page/layout contracts.

## Resource Routing

1. Read [scene-contract.md](scene-contract.md) to choose camera, chapters and interaction states.
2. Read [asset-performance.md](asset-performance.md) for asset ownership, loading limits and quality tiers.
3. Read [immersive-integration.md](immersive-integration.md) before embedding in a VIXNODE page or component.
4. Select [spatial-weave](../recipes/spatial-weave.md) for lines/geometry/page composition, [spatial-passage](../recipes/spatial-passage.md) for thresholds, or the object/assembly recipes only when actual form or parts are the subject. Combine with the relevant industry/need/style/locale modules.

## Implementation Scope

Implement the selected scene in the target website project using its supported tooling. This plugin supplies Markdown specifications only: it includes no scene runtime, model loader, stylesheet or HTML demonstration. Do not assume helper functions or a local preview tool exist. Use the target project's actual APIs and verify the resulting implementation.

## Technical Baseline

Reference engine: Three.js `0.180.0` / r180, deliberately pinned for reproducibility, not a claim of latest version. Engine and addons must use the same version. The renderer requires WebGL 2; unsupported/CSP-blocked/dependency-failed environments keep the complete text/poster version.

Load dependencies explicitly through the target project's approved mechanism. Verify production hosting, dependency versions and CSP for the selected delivery mechanism.

## Proposed Scene Variants

- `weave` (default): continuous line paths, ruled geometry and depth planes spanning the whole viewport, coordinated with varied HTML text alignment. No central object or particle field.
- `journey`: three portal groups along the Z axis without a central artifact; normal page progress moves a perspective camera between chapter poses.
- `product`: a procedural object with multi-angle camera keys and bounded rotation. An optional actual GLB requires an implemented and verified loader. Procedural objects are illustrative, never actual product claims.
- `exploded`: five procedural layers separate by normalized progress. A real exploded product needs an authored named-part transform adapter; arbitrary GLB geometry is not automatically interpreted as an assembly.

Do not add fake transaction flows or assume external asset permissions. All essential meaning remains in ordinary HTML. Direct anchors, back navigation and ordinary scroll keep working; do not intercept the wheel or force pointer gestures.

## Lifecycle Contract

`static -> loading -> ready -> static | fallback -> loading` on an explicit retry. Reduced-motion preference prevents engine loading and selects static content. Compact screens start static and may opt into low-tier 3D. A context-loss event, failed render, engine/model failure or loading timeout releases resources and restores the poster/text version.

The implementation must ensure mounting the same root destroys the previous instance. Its teardown operation must cancel scheduled frames, abort fetches, remove listeners/observers, dispose geometries/materials/textures/bitmaps/skeletons and renderer, and remove its canvas. Late asset results are discarded and disposed. Call destroy from the actual page/component unmount hook.

Require demand-driven rendering: scroll or resize schedules work until camera interpolation settles. Hidden documents and offscreen roots pause frames; there is no permanent idle particle loop. The procedural particles are static geometry. New ambient motion must have its own opt-out, visibility pause and measured budget.

## Evidence and Status

Each generated site records engine/source, device sizes, selected tier, asset weights, actual draw calls/triangles, state tests and screenshot evidence. Where useful, implement `data-scene-state`, `data-scene-reason`, `data-scene-active-chapter`, `data-scene-frames`, `data-scene-draw-calls` and `data-scene-triangles` as diagnostic attributes for local QA. Do not display raw diagnostics in a production marketing flow.

Specification review does not certify every browser, mobile GPU, remote preview sandbox or arbitrary model. Record actual observed coverage and mark unperformed checks `not-run`.

## Primary API Sources

- [Pinned r180 WebGLRenderer source](https://github.com/mrdoob/three.js/blob/r180/src/renderers/WebGLRenderer.js)
- [Pinned r180 GLTFLoader source](https://github.com/mrdoob/three.js/blob/r180/examples/jsm/loaders/GLTFLoader.js)
- [Pinned resource disposal guide](https://github.com/mrdoob/three.js/blob/r180/manual/en/how-to-dispose-of-objects.html)
