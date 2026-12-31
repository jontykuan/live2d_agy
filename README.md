# live2d_agy — Zero-SDK WebGL2 Live2D Agent Skills (`agylive2D_drillmatt`)

Two-stage agent skill suite for end-to-end **zero-Cubism-SDK WebGL2 Live2D** character decomposition, fail-closed QA, deterministic `rigkit` Schema 2 packing, and depth-layered 9-axis head rigging.

## Skills Included (`.agents/skills/`)

| Skill | Role |
|---|---|
| `agylive2D_drillmatt` | **Router** — enforces the strict Stage 1 → Human Sign-Off → Stage 2 sequence. |
| `agylive2D_drillmatt_decompose` | **Stage 1** — zero-downscale native RGBA decomposition, Web-first (`$0`) generation + NB3 repair, ear/hair sandwich & garment topology, progressive dual-pose arm meshes, and three-view adversarial QA. |
| `agylive2D_drillmatt_ship` | **Stage 2** — deterministic `rigkit` Schema 2 packing, depth-layered 12-deformer 9-axis head rig + independent ball-joint `neck`, zero-SDK WebGL2 physics, headless Chrome/Playwright visual QA, and packaging/deploy. |

## Supplemental Reference

- [`HANDOFF.md`](./HANDOFF.md) — Condensed engineering handoff from the Nemu 3-outfit production run (Stage 1 decomposition + v6.0 → v8.0 live WebGL2 9-axis head-turn iteration, pitfalls, and verified fixes).

## Quick Install

Copy `.agents/skills/agylive2D_drillmatt*` into your workspace's `.agents/skills/` directory (or global `~/.gemini/config/skills/`).
