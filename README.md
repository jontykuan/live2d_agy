# live2d_agy — Zero-SDK WebGL2 Live2D Agent Skills (`agylive2D_drillmatt`)

Two-stage agent skill suite for end-to-end **zero-Cubism-SDK WebGL2 Live2D** character decomposition, fail-closed QA, deterministic `rigkit` Schema 2 packing, and depth-layered 9-axis head rigging.

## Skills Included (`.agents/skills/`)

| Skill | Role |
|---|---|
| `agylive2D_drillmatt` | **Router** — enforces the strict Stage 1 → Human Sign-Off → Stage 2 sequence. |
| `agylive2D_drillmatt_decompose` | **Stage 1** — zero-downscale native RGBA decomposition, Web-first (`$0`) generation + NB3 repair, ear/hair sandwich & garment topology, **Arm-90-First** progressive radial arm meshes, and three-view adversarial QA. |
| `agylive2D_drillmatt_ship` | **Stage 2** — deterministic `rigkit` Schema 2 packing, depth-layered 9-axis head rig (`2×2` rounded occiput + independent hair-tail `-Z` deformers + independent ball-joint `neck`), **Arm-90-First** anatomical shoulder pivots, zero-SDK WebGL2 physics, headless Chrome/Playwright visual QA, and packaging/deploy. |

## Release Bundle (MUSE)

- [`releases/nemu_muse_v8.zip`](./releases/nemu_muse_v8.zip) — Nemu `v8.3` (`8.3-muse-wardrobe-pro9axis-twozone-clavicle`, `12.10 MB`, 83 deduplicated `2048×2048` RGBA parts, 3 outfits, Two-Zone Clavicle-Coupled shoulder rig + `soft_arm_deform.ts`, rounded `back_hair` crown + `2×2` occiput, Studio Schema 2 rigs).

## Supplemental Reference

- [`HANDOFF.md`](./HANDOFF.md) — Condensed engineering handoff from the Nemu 3-outfit production run (Stage 1 decomposition + v6.0 → v8.0 live WebGL2 9-axis head-turn iteration, pitfalls, and verified fixes).

## Scripts Included (`scripts/`)

- `scripts/rigkit/{index.mjs,audit-layers.mjs,anatomy.mjs}` (+ `scripts/packPaths.mjs`, `scripts/perf-budget-config.mjs`) — Schema 2 pack writer, geometry/anatomy derivation, and fail-closed layer auditor (`node scripts/rigkit/audit-layers.mjs <rigDir> --json`).
- `scripts/nb3-batch-split/{batch_split.py,check_rear_hair.py,prompts/}` — 4-pass batch split & rear-hair occlusion verifier (`uv run scripts/nb3-batch-split/check_rear_hair.py <back> <face> <out>`).

## Quick Install

1. Copy `.agents/skills/agylive2D_drillmatt*` into your workspace's `.agents/skills/` directory (or global `~/.gemini/config/skills/`).
2. Run `npm install` (or `pnpm install`) at repo root to install `banana-live2d-player` and `pngjs` for `scripts/rigkit/`.
