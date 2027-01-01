---
name: agylive2D_drillmatt_decompose
description: Stage 1 Live2D part decomposition, progressive mesh setup, and three-view QA using additive paper-doll topology, zero-downscale authoring, Web-first generation, and fail-closed verification.
disable-model-invocation: true
---

# Stage 1: Live2D Part Decomposition & Fail-Closed QA

Decompose a character master sheet into full-resolution, motion-ready RGBA layers, progressive deformation meshes, and verified Stage 1 QA sheets. Halt for human sign-off before packaging, rigging, or deployment.

## Vocabulary

- **`paper-doll`**: Build additively from bare base outward (`body_base` → basewear → mid garments → front occluders) instead of carving cutouts from a flat composite.
- **`bleed`**: Complete every occluded surface in 3D with motion margin (neck up to mouth/jaw height, full head silhouette on `face_base`, continuous shadowed nape hair behind face + cheeks, circular joint overlap).
- **`sandwich`**: Enclose a pivot or shadow between front and back layers (human ear between `hair_side` and `back_hair`; animal ear as outer back / inner fur / rear contour; hair shadow between `face_line` and `face_base`).
- **`paired cast shadow`**: Isolate every cast shadow on its own layer, split 1:1 with its caster, feathered cleanly, and clipped via `clipBy` rather than baked onto skin or cloth.
- **`shared anchor`**: Bind coupled attachments (e.g. `hair_tie_L` + `ponytail` root, hairpins + parent hair) to the exact same 3D parallax plane and rigid attachment point; animate pendulum sway only below the anchor.
- **`clean ownership`**: Each layer holds 100% of one physical entity at full opacity—zero foreign pixels, zero stray alpha specks, zero occlusion notches, zero baked shadows, and zero duplicate overlaps.

## Step 1: Lock Native-Resolution Master & Derive Topology

1. **Zero-Downscale Authoring**: Lock the canonical front A-pose master at its **native resolution** (e.g. `1536×2048` or `2048×2048`; never shrink a high-res master down to `864×1152` during authoring). If `eyeY / H < 0.24`, add top/side transparent headroom padding at native resolution (zero resampling) so `eyeY / H ≈ 0.24–0.28`.
2. **Generation Backend Split (Web-First `$0` + NB3 API Repair/Fallback)**:
   - **Gemini Web ($0) for bulk raw asset packs**: Generate the canonical front master, **`90°` raised-arm master (Arm-90-First primary arm source)**, outfit sheets, and bulk occluded-part sheets via Gemini Web copy-paste prompts (image-only prompts; run alignment, defringing, splitting, meshing, and QA locally). Do **not** carve main sleeved arms from an A-pose torso where the medial sleeve root is occluded.
   - **Paid NB3 API (`gemini-nano-banana-3`) for targeted part repairs or opt-in fallback**: Reserve paid API calls for targeted `--part` repairs, translucent native-alpha edge cases, or explicitly authorized fallback batches (run 1 pilot call and get explicit user PASS before scaling a new template).
3. Derive the exact layer list and Z-order from physical occlusion under motion before cutting a pixel:
   - Splitting multi-layer hair (long, twin-tail, ponytail, braid) or animal ears → read [`references/hair-and-ear-sandwich.md`](./references/hair-and-ear-sandwich.md).
   - Splitting outfits, sleeved arms (Arm-90-First progressive mesh + optional gesture swaps), bust, lower-body joints, dangling accessories, or multi-outfit wardrobes → read [`references/garment-and-body-topology.md`](./references/garment-and-body-topology.md).

**Done when:** Native master dimensions + headroom plan, backend split (Web `$0` bulk pack vs. authorized NB3 repair/fallback), and the complete `paper-doll` layer & Z-order plan (with every moving joint checked at extremes) are written down.

## Step 2: Run Base Split & Fail-Closed Registration

1. Reuse any already-aligned native RGBA layers and valid `batch_split.py` cache entries.
2. When running 4-pass batch split (`scripts/nb3-batch-split/batch_split.py`), read [`references/nb3-batch-split-template.md`](./references/nb3-batch-split-template.md) for pass structure and crop caps. If paid NB3 API is unavailable or exhausted, pause and ask the user to supply Web-generated sheets, configure `GEMINI_API_KEY` locally, or approve a fallback.
3. Verify every returned file is a true native RGBA PNG (`hasNativeAlpha` true, `detectFakeCheckerboard` false, matching master aspect ratio).
4. Register every pass with SIFT/ECC similarity alignment (`fail-closed`: raise and halt on failed registration; regenerate drifted parts instead of hand-stretching or falling back to direct resize).

**Done when:** Every base-split PNG passes native-alpha check, checkerboard check, and SIFT/ECC registration with recorded transforms.

## Step 3: Complete Facial Micro-Layers, Occluded Parts & Expressions

Read [`references/face-mouth-prompts.md`](./references/face-mouth-prompts.md) whenever generating missing mouth kits, closed eyes, facial micro-layers, `back_hair` repairs, or expression overlays.

Apply these non-negotiable invariants to every part:
- **Art-Fidelity Gate (Zero Programmatic Art Synthesis)**: Generate every artwork layer that requires lineart or anime shading (open-mouth kit, closed eyes, `back_hair`, `ponytail`, `arm_raised_90`, de-pinned `hair_bangs`) with generative painting/inpainting at native or upscaled crop resolution. Never fabricate artwork parts using PIL/OpenCV geometric primitives, radial gradients, flat color rectangles, or edge-detection filters.
- **Face, `face_line` & eyes**: Keep `face_base` as a clean full head silhouette with eye makeup merged onto lids. Split `face_line` **only** when `face_base` genuinely has zero dark contour baked in; otherwise keep contour on `face_base` and clip `hair_shadow_face` with `clipBy: "face_base"`. Mirror eye geometry only—keep specular highlights aligned to one shared global light direction across both eyes.
- **`shared anchor` binding**: Bind hair ties/scrunchies (`hair_tie_*`) and hairpins (`hair_pin_*`) to the exact same parallax plane and rigid attachment point as their parent hair root (`ponytail` root or `hair_bangs`).
- **Overlap Escalation Valve (Brush/Mask Separation)**: When tight same-color layers (such as `ponytail ↔ hair_side_L` or `hair_bangs ↔ hair_pin`) still exceed `30%` duplicate overlap after 1 prompt regeneration, stop blind prompt retries—export an overlap overlay and switch to **brush/mask separation** (inpaint brush or local region-mask erase + targeted root infill).
- **Expression triage**: Leave deform-driven expressions to rig parameters; draw extra layers only for new geometry (`starry`, `><`, blush, `mouth_tongue_out`) aligned to base feature coordinates.

**Done when:** Every planned part exists at native authoring resolution with `bleed` intact, `paired cast shadow` layers separated 1:1 with soft feathered edges, `check_rear_hair.py` reporting `missing_pixels = 0`, and zero unresolved `> 30%` duplicate overlaps.

## Step 4: Build Progressive Meshes & Derive Metadata

1. Build progressive deformation meshes for sleeved arms using the **Two-Zone Clavicle-Coupled Shoulder Architecture** (see [`references/garment-and-body-topology.md`](./references/garment-and-body-topology.md) §3): `arm_raised_90_R/L` (with `20–30 px` medial tuck under the torso) drives **`90° → 35°`** via radial smoothstep shoulder-root pinning (`band_start=12 px`, `band_end=145 px`, anchored at the anatomical humeral-head pivot—never the armpit crease) plus clavicle shoulder drop (`+10 px` down, `+5 px` inward as arm lowers); handoff across a narrow **`35° ↔ 25°`** premultiplied band into clean native `arm_rest_R/L` for **`<= 25°`** (down to `0°–10°` tucked flat against ribs with zero armpit compression); couple torso shoulder/armhole vertices (`-10 px` lift, `+4.5 px` outward on raise, neck centerline pinned). Pin ankle-to-sole vertices to `root = 1.0`.
2. Derive all geometric parameters (`pivot`, `rest_deg`, `recommended_max_deg`, `headRange`, `jawMesh`, `mouth`, `hairHang`) programmatically from the final saved `parts/*.png` pixels.
3. Run `node scripts/rigkit/audit-layers.mjs <rigDir> --json`. Treat **both** `errors > 0` AND any real `DUPLICATE_OVERLAP_PAIR` warning (`> 30%` overlap between distinct moving parts) or `ALPHA_DUST` warning as blocking defects—fix before proceeding.

**Done when:** Progressive meshes and seam-anchor crossfade bands are generated from native-res parts, every geometric parameter is derived from final PNG pixels, and `audit-layers.mjs` passes with zero errors, zero `ALPHA_DUST`, and zero unresolved duplicate-overlap pairs.

## Step 5: Stage 1 Adversarial Three-View QA & Halt for Sign-Off

Inspect every modified or generated layer across all three views at native detail (never approve from a 100% opaque restack alone):
1. **Isolated checkerboard view**: Verify every layer for `clean ownership` (zero stray alpha specks, zero foreign pixels/baked hairpins, zero cutout notches, zero baked shadows, zero PIL-synthesized lineart/primitives, full opacity fill).
2. **50% semi-transparent X-ray overlay**: Verify sub-pixel alignment, continuous `bleed` under overlaps (neck to mouth/jaw line, hair roots past hairline, full head silhouette, rear hair behind face+cheeks), and feathered `paired cast shadow` edges (no hard box seam cutting across neck/collar).
3. **400% progressive-mesh extreme deformation**: Test neutral, yaw/pitch/roll extremes (`shared anchor` check: hair tie stays locked to ponytail root, zero drift; `back_hair` crown intact with zero flat horizontal cut), open mouth + closed eyes (lineweight matches master), and arm extremes (`24°–26°` rest, `45°` mid, and `90°` raised with zero hollow sleeve roots, zero synthetic patch caps, and zero shoulder-seam gaps).

Fix every defect and re-run all three views until every check is green. **Stop here**: present the QA sheets to the user and wait for explicit human sign-off before handing off to `agylive2D_drillmatt_ship`.
