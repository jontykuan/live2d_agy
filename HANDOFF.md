# Engineering Handoff: Nemu 3-Outfit Decomposition & 9-Axis Head Rig Evolution (v6.0 → v8.0)

Condensed technical notes from the live production & WebGL2 iteration session that shaped the head/neck rules now codified in `agylive2D_drillmatt_decompose` and `agylive2D_drillmatt_ship`.

---

## 1. Stage 1 Highlights (Zero-Downscale Reuse + Web-First `$0` + Adversarial QA)

- **Lossless Native Reuse (`1536×2048` → `2048×2048`)**:
  - SIFT + ECC registration confirmed an exact integer horizontal pad (`scale=1.0, angle=0.0°, tx=+256, ty=0, MAE=0.0`), allowing 28 native RGBA head layers (10-part micro-eyes, brows, closed eyes, 5-part open/pout mouth) to be reused across all 3 outfits (`station`, `konbini`, `casual`) at `< 0.65 px` cross-outfit alignment.
- **Minimal Gemini Web (`$0`) Footprint**:
  - After auditing existing assets and visual confirmation of `S2/S3/K3/C3/H5/H7`, only **3 required + 1 optional** `1024×1024` head-crop sheets were needed (`hair_shadow_face`, de-pinned `hair_bangs`, standalone 3D-root `twin_tail_R/L`, optional `eye_R/L_starry`). All 4 passed on first draw (`SIFT+ECC` RMSE `~1.0 px`).
- **Adversarial Three-View QA Catches (Fixed Before Stage 2)**:
  - `2%` residual crown ghosting on `hair_side_R/L` (fixed by saturating cut mask to `1.0` + morphological open on upper boundary).
  - `562` missing rear-hair pixels behind chin on `back_hair_ponytail.png` caught by `check_rear_hair.py` (fixed to `missing_pixels = 0` by compositing genuine painted nape underneath).
  - Detached medial line fragments on `station/arm_rest_R/L`, striped shirt debris on `konbini_name_badge`, dangling armpit shards on `konbini/casual` 90° sleeves, and `100%` duplicate hood/drawstring overlap on `casual/jacket_torso` (all cleaned to `0 ALPHA_DUST` and `0 DUPLICATE_OVERLAP_PAIR` in `audit-layers.mjs`).
- **Zero-Resampling Headroom Padding**:
  - Added `+240 px` top transparent headroom (`2048×2048` → `2048×2288`) during Stage 2 `rigkit` packing so `eyeY / H = 0.2589` (inside `[0.24, 0.28]`) with `~10.4–11.2 MiB` mipmapped VRAM per outfit (`audit-layers.mjs` `0 errors, 0 warnings`).

---

## 2. Stage 2 Head & Neck 9-Axis Iteration Log (Live WebGL2 Findings)

| Version | Approach Tested | Observed Result in Live WebGL2 | Verdict |
|---|---|---|---|
| **v6.0** | Legacy 2D parallax (no `faceTurn`) | Face looked like a flat paper sticker sliding on a neck cylinder. | **Rejected** — enabled 3D `SkullSurface` next. |
| **v6.1–v6.2** | `faceTurn: { hairModel: "analytic" }` | True 3D projection & rounded rear hair, but chin felt slightly lifted on pure horizontal yaw (`chinHeight: 1.122`). | **Iterated** — tuned chin tuck & forehead lead. |
| **v6.3–v6.4** | Added `faceTurn.neckJoin` + `tiltLevel` + cleaned baked chin off `body_base` | **Critical discovery 1**: `body_base` had a baked chin outline & crosshatched shadow peeking out under the jaw (cleaned!). **Critical discovery 2**: `tiltLevel` sign is `+` for Rside-CCW / Lside-CW. **Critical bug**: `faceTurn.neckJoin` (`1.22 × poseSpan` radius) dragged bare shoulders sideways out from behind separate shirt/vest collars! | **Fixed** — removed `neckJoin` in v6.5. |
| **v6.5–v6.6** | Removed `neckJoin` + `farEye: 0.35` + `chinHeight: 0.72` + `tiltLevel: +0.28` | Collar/shoulders 100% locked; strong forehead-lead / chin-tuck gradient, but analytic jaw warp looked slightly bumpy at extremes. | **Replaced** by 9-axis keyform deformers. |
| **v7.0 (Plan A vs B)** | Single `2048×2048` 3×3 9-dir Gemini sheet (`682×682 px/cell` ≥ native head) → global `4×4` optical-flow deformer + Plan B upper-neck pull | Natural neck lean (Plan B > Plan A), **BUT** single global warp lattice stretched the near eye horizontally (`+15%` fisheye distortion from the near-cheek expansion gradient). Also noted Gemini mirrored the ponytail in the right column (handled by mirroring left-column flow). | **Diagnosed** — split features off global warp. |
| **v7.1 (Approach 1)** | Separate `eye_R`, `eye_L`, `nose`, `mouth` onto independent `1×1` deformers (`near eye = 1.00×`, `far eye = 0.86×`) + Plan B neck pull | **100% eliminated fisheye!** Crisp anime eyes, zero ghosting, full blinking & 5-part lip-sync at all angles. | **Strong baseline** — upgraded to v8.0. |
| **v7.2 (Approach 2)** | 9-anchor threshold `angleOpacity` head swap (`±11°..14°`) + `±3–5°` micro-motion | Best static 3/4 hand-drawn perspective, **BUT** disables live blink & 5-part lip-sync past `±12°` unless all 8 directional heads are fully micro-split (8× layer maintenance). | **Reference prototype** — kept for comic/static-head use cases only. |
| **v8.0 (Final Pro)** | **Depth-Layered 12-Deformer 9-Axis Pro Architecture + Independent Ball-Joint `neck` + Widened `back_hair` (`1.11×`)** | **Best overall production rig**: independent `neck` pinned `0` inside collar & `100%` following head (zero collar shift, zero separation); full rounded rear cranium on single ponytail; sculpted `4×4` `face_base`; independent zero-fisheye `eye_R/L` (`1.00× / 0.84×`), `+Z` `nose`, `mouth`, `ear_R/L` (`0.68× / 1.06×`), `+Z` `hair_bangs`, `-Z` `back_hair` (`ponytail`+`hair_tie_high` shared lock); 100% live blink, gaze, starry eyes & 5-part lip-sync across all 9 directions. | **Adopted & codified into skills.** |

---

## 3. Core Takeaways Codified Into the Skills

1. **Always separate `neck` from `body_base`/`body_inner`** when outfits have separate collars (`z > body_inner`), and keep `body_base` 100% free of baked chin outlines or crosshatched jaw shadows. Never use `faceTurn.neckJoin` with separate torso collars.
2. **Never put eyes/mouth inside a global head-contour warp lattice** — separate them into independent `1×1` affine deformers with near eye locked `1.00×` and far eye compressed `~0.84×` to eliminate fisheye.
3. **Widen `back_hair` rear cranium bleed (`~1.10–1.12×`)** and drive it with `-Z` reverse parallax so short hair and single ponytails keep a round 3D skull silhouette during `±30°` turns.
4. **3×3 9-direction Gemini Web sheets (`2048×2048` → `682×682 px/cell`)** are `≥ 100%` native head resolution for `2048`-canvas rigs and serve as an excellent visual/geometric reference for sculpting 9-axis deformers (always verify asymmetric hair/ponytails weren't mirrored in the opposite column).
