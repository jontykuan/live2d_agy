---
name: agylive2D_drillmatt_ship
description: Stage 2 Live2D rig packing, zero-SDK WebGL2 engine integration, MediaPipe ARKit 52 tracking, Studio UI, Playwright visual QA, and zero-deploy or Cloudflare Workers shipping.
disable-model-invocation: true
---

# Stage 2: Rig Packing, WebGL2 Integration, Visual QA & Shipping

Run **only after** human sign-off on Stage 1 QA (`agylive2D_drillmatt_decompose`). Choose scope before executing:
- **Adding a new character pack to this Studio repo**: Run Steps 1, 4, and 5 (skip core engine/UI rebuilds in Steps 2–3; keep `src/` character-agnostic).
- **Building a standalone Studio from scratch**: Run Steps 1–5 in order.

## Step 1: Deterministic `rigkit` Packing & Declarative `rig.json`

1. Write a deterministic Node + `pngjs` recipe using `scripts/rigkit/index.mjs` (reference `scripts/recipes/ai-girls.recipe.mjs`): validate native alpha (`extractLayerAlpha(..., { mode: 'native' })`), commit via `createAtomicPackWriter` (`schema: 2` pixel pivots, relative `./characters/<id>/parts/<id>.png`, automatic `healScleraPinholes` on `*_sclera`), and derive numeric `headRange`, `jawMesh`, `mouth`, `hairHang`, `faceTurn`, and `physics.chains` via `scripts/rigkit/anatomy.mjs`.
2. Write `public/characters/<id>/LICENSE.md` **after** `writer.commit()`, add `src/characters/<id>/pack.json` with 5-language `i18n` (`zh-CN`, `zh-TW`, `en`, `ja`, `ko`), and verify with `node scripts/rigkit/audit-layers.mjs public/characters/<id> --json` and `pnpm run check:packs`.
3. Configure character behavior declaratively in `rig.json` (never add character branches to `src/engine/` or `banana-live2d-player`; check [`docs/CHARACTER_COMPATIBILITY_CHECKLIST.en.md`](../../../docs/CHARACTER_COMPATIBILITY_CHECKLIST.en.md)):
   - Set explicit `"role": "tail"` on non-`whale_tail*` animal tails.
   - Use `head_fin_R/L` (or `ledGlow: false`) on organic/light animal ears to avoid cyan LED tinting.
   - Set `"bust": false` for petite, flat-chested, or loose-uniform designs.
   - Leave protruding fangs/upper teeth unclipped (`z > mouth_cavity`) and use visible `mouth_tongue_out` for closed-mouth blep.
   - For natural 9-axis head turns (`±20–30°`) with full blinking/lip-sync and zero fisheye/collar-shift, use the **Depth-Layered 9-Axis Architecture** (`2×2` rounded-occiput `back_hair_9dir` + independent `-Z` `twin_tail`/`ponytail` deformers + independent ball-joint `neck` layer) and **Arm-90-First** anatomical shoulder pivots (see [`references/webgl2-rig-physics-anime.md`](./references/webgl2-rig-physics-anime.md) Pitfalls E–G).

**Done when:** `audit-layers.mjs` reports zero errors/alpha-dust/duplicate-overlaps and `pnpm run check:packs` passes.

## Step 2: Zero-SDK WebGL2 Rig, Physics3 & Anime Rendering (Standalone Only)

Read [`references/webgl2-rig-physics-anime.md`](./references/webgl2-rig-physics-anime.md) when implementing or debugging WebGL2 rendering, Bézier FFD, Stencil masking, or Physics3 chains.
- Enforce unified `Body → Neck → Head` Forward Kinematics on a `16×36` torso/neck mesh.
- Keep eyes free of linear diagonal shear (`tiltShearY`); implement translucent brows over bangs (`~68%`), translucent upper lashes over bangs (`~28%`), and dynamic bangs forehead shadow (`u_mode == 3`).

## Step 3: Local ARKit 52 Tracking & Studio UI (Standalone Only)

Read [`references/studio-ui-tracking-mobile.md`](./references/studio-ui-tracking-mobile.md) when implementing or modifying MediaPipe tracking, Privacy Mode, or desktop/mobile Studio chrome.
- Bundle MediaPipe Vision WASM + `face_landmarker.task` locally under `public/mediapipe/` (zero runtime CDN calls), apply per-channel One-Euro Filter, and sync `faceDetected` boolean edges immediately.
- Follow MD3 + Apple HIG: zero redundant top-left logo, zero decorative button dots, `100dvh` + `viewport-fit=cover`, non-blocking `42dvh` mobile sheet, `0.08–0.10` auto-framing lift, and hidden idle PiP (`1×1 opacity: 0`).

## Step 4: Automated Playwright Visual QA

1. Build (`pnpm run build` with `base: './'`) and launch Playwright with WebGL enabled (`--use-gl=angle --use-angle=metal --enable-webgl --ignore-gpu-blocklist`).
2. Open `?char=<id>` (or `?pkg=owner/repo`) with onboarding `localStorage` keys pre-set (`live2d-studio-tour-done`, `live2d-studio-bgm-consent`), stub optional `/api/presence` & `/api/iphone/status` on bare static servers, and visually inspect screenshots across Desktop `1440×900` and Mobile `390×844` @ 2x.
3. Test each character separately: hold torso still and check yaw/pitch/roll limits (including single-ponytail occiput roundness and intact crown top); isolate both arm sliders at `24°–26°`, `45°`, and `90°` (verifying **Arm-90-First** progressive shoulder-root pinning with zero sleeve-root hollowing or armpit gaps); combine head, body lean, and arm motion. Inspect jaw, shoulder, and `shared anchor` (hair tie + ponytail) close-ups.

**Done when:** Zero console/page/network errors, zero eye shear, clean toolbar clearance, hidden idle PiP, and verified joint/garment/tail/anchor integrity across all tested poses.

## Step 5: Self-Contained Packaging & Deployment

Read [`references/packaging-qa-cloudflare.md`](./references/packaging-qa-cloudflare.md) for exact archive, demo recording, and Cloudflare deploy commands.
1. **Zero-deploy sharing (recommended for new characters)**: Publish a public GitHub repo via `Misakago/langcore-live2d-package-template` (`langcore.json` schema 1, `characters/<id>/pack.json` with `assetBase: "."`, `rig.json`, `avatar.png`, `LICENSE.md`) and share `?pkg=<owner>/<repo>` (pin `@v1.0.0` for immutable jsDelivr caching).
2. **Cloudflare Workers Static Assets** (if self-hosting Studio): Scrub `.DS_Store` from `dist/`, verify zero external CDN/font URLs, run `pnpm run deploy`, and smoke-test `/`, `rig.json`, one part PNG, and `mediapipe/face_landmarker.task` for `HTTP 200`.

## Optional Suggestion: Community Workshop

Only after the user likes the finished character, you may suggest a paste-ready reply for [Community Workshop](https://github.com/Misakago/langcore-live2d-studio/discussions) (post only if explicitly requested).
