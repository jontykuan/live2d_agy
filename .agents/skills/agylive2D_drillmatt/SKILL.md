---
name: agylive2D_drillmatt
description: >-
  End-to-end zero-SDK WebGL2 Live2D character and Studio workflow split by
  sequence into Stage 1 part decomposition + QA (agylive2D_drillmatt_decompose)
  and Stage 2 rigging, Studio UI, Playwright QA, and Cloudflare/zero-deploy
  shipping (agylive2D_drillmatt_ship). Use when building, decomposing, rigging,
  testing, packaging, or deploying a web Live2D character or Studio.
---

# Live2D Studio Production Router

Follow the two stages strictly in sequence across a human sign-off boundary so Stage 1 decomposition quality is never rushed by downstream rigging or deployment steps.

## Stage Routing

1. **Stage 1 — Part Decomposition, Progressive Meshes & Three-View QA**
   - Read and execute [`../agylive2D_drillmatt_decompose/SKILL.md`](../agylive2D_drillmatt_decompose/SKILL.md).
   - Default to **Gemini Web ($0)** for bulk raw asset packs (masters, poses, outfits, occluded parts) and reserve **paid NB3 API (`gemini-nano-banana-3`)** strictly for targeted part repairs or opt-in fallback.
   - **Hard Stop**: Halt at Stage 1 three-view QA and wait for explicit human sign-off before entering Stage 2.

2. **Stage 2 — Rig Packing, WebGL2 Engine, Studio UI, Playwright QA & Shipping**
   - Enter **only after** human sign-off on Stage 1 QA sheets (or when modifying an already-verified pack).
   - Read and execute [`../agylive2D_drillmatt_ship/SKILL.md`](../agylive2D_drillmatt_ship/SKILL.md).

## Deliverable & License Check

Agree on deliverable scope first: independent original PNGs and rig data keep the creator's chosen terms (`LICENSE.md`). For an official capsule, follow [`.github/ISSUE_TEMPLATE/05-capsule-slot.yml`](../../../.github/ISSUE_TEMPLATE/05-capsule-slot.yml). For exports bundling the player, verify [`docs/ASSETS_LICENSE.md`](../../../docs/ASSETS_LICENSE.md#original-characters).
