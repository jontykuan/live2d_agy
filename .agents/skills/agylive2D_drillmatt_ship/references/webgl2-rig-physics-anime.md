# Zero-SDK WebGL2 2.5D Rigging, Physics3 & Anime Conventions

## 1. Core Math (`banana-live2d-player/src/engine/bezierWarp.ts`)
Avoid closed-source Live2D Cubism SDK lock-in by implementing pure TypeScript + WebGL2 ArtMesh deformation:
- **4×4 Cubic Bézier Surface FFD**: Evaluates Bernstein polynomials `B_i(u) * B_j(v)` over a 16-control-point lattice for organic cheek puff (`ParamCheek`), jaw expansion, and back-hair S-waves.
- **1D Cubic Bézier Path Deformer**: Shapes `lashes_upper`, `brow_L/R`, and `mouth_lip_open` smoothly along 4 control points (`Y`, `Angle`, `Form`).
- **MultiPendulumChain**: Coupled damped spring-pendulum ODE chain where each child link inherits parent angular velocity/acceleration with configurable `{ length, reaction, damping, stiffness, scale }`.

## 2. Hardware Stencil Masking & Declarative `rig.json` (`banana-live2d-player` — `src/engine/webglRenderer.ts`)
Initialize WebGL2 with `{ alpha: true, antialias: true, stencil: true, premultipliedAlpha: true }`. Each masked draw caches the active stencil mask across consecutive parts sharing the same `clipBy` target (invalidated on cast-shadow passes), writes the mask alpha (`u_alphaCutoff = 0.32`, `ref = 1`), and clips under `STENCIL_TEST` (`gl.EQUAL`, `1`; inverted with `clipInvert: true`, invisible masks with `maskOnly: true`). When `faceTurn` (`skull.active`) is active, clipped draws switch to an anti-aliased FBO clip mask (`u_mode == 4`):
1. **Eye Masking**: Clip `iris`, `highlight_sub`, `highlight_main`, and `starry` to `eye_L_sclera` / `eye_R_sclera`.
2. **Mouth Masking**: Clip `mouth_tongue` and `mouth_teeth` inside `mouth_cavity`. Keep overhanging fangs/upper teeth unclipped and z-ordered above `mouth_cavity`. Add a visible `mouth_tongue_out` layer for closed-mouth blep (automatic, 0 extra flags).
3. **Neck Shadow Masking**: Clip `neck_shadow` onto `body_inner` so the jaw shadow never spills outside the neck silhouette.

### Key Declarative `rig.json` Controls
- **Head & long hair**: `hairHang` (`0..1`, auto-derived for hair `V > 1.6`), `faceTurn: { chinHeight, hairModel: "analytic" }` (fold-free unified `HeadSolid` + `RearHair` space), `headRange: { x, y, z }` (scaled identically in renderer and `Live2DPhysicsEngine.setHeadRange`).
- **Hair appendages**: `hairMode: "tuft" | "hang"` (restricted to `hair_bangs`/`hair_side`; upward tufts with `pivotRelY > 0.70` auto-cantilever), `swing: { amp, follow?, bend? }` on `twintail`, `strand` for chained back-hair locks.
- **Body, cloth & props**: `role: "tail"` (maps to `whale_tail` 3-stage spine/radial physics without species names), `drape` (loose hanging sleeves; `arm_limb` back layers auto-synthesize drape weights), `followBody` (`0..1` torso coupling), `grip: { part, at, mode?, at2?, part2? }` (1-pt or 2-pt SE(2) tracking), `maskOnly`, `clipInvert`, `ledGlow`.
- **Offline hygiene**: `scripts/rigkit/index.mjs` (`healScleraPinholes` + live `banana-live2d-player` part fields), `scripts/rigkit/anatomy.mjs` (pure numeric patch + array `physics.chains`), and `node scripts/rigkit/audit-layers.mjs <rigDir> --json [--anatomy <path>]`.

## 3. Battle-Tested Distortion Pitfalls & Fixes

### Pitfall A: Head-Neck Detachment on Large `BodyAngleZ` / `AngleX`
**Symptom**: Rotating the body or leaning the head causes the chin/head to slide sideways off the neck cylinder.
**Root Cause**: Transforming `body_inner` and `head` with separate pivot equations so the head pivot no longer lands on the deformed neck top.
**Fix (Unified `Body → Neck → Head` Forward Kinematics)**:
1. Give `body_inner` a high vertical mesh density (`16×36`) so the neck band has 8–10 vertical subdivisions.
2. Compute torso deformation via a shared helper `evalBodyPoint(x, y, params)` used by **both** `body_inner` vertices and the neck base origin.
3. Compute a 3-tier smooth neck bend (`applyNeckDeform`) from `neckPivot` up to `headPivot`, blending `0% → 45% → 100%` of head `AngleX / AngleY / AngleZ`.
4. Evaluate `liveHeadPivot = applyNeckDeform(evalBodyPoint(headPivot))` every frame, and anchor **all** head/face/hair parts strictly to `liveHeadPivot`.
5. Offset `neck_shadow` dynamically with `AngleX` and `AngleY` (clipped to `body_inner` Stencil).

### Pitfall B: Uncanny Diagonal Eye Warping on Combined `AngleX + AngleY`
**Symptom**: Looking sideways and up/down simultaneously shears the eyes into slanted parallelograms.
**Root Cause**: Applying a linear vertical shear term (`tiltShearY`) proportional to `AngleX * AngleY` across eye vertices, combined with asymmetric lower-lid smile lift.
**Fix**:
1. **Remove linear `tiltShearY`** from `applyHeadTransform` — keep eye plane rotation strictly tied to `AngleZ` roll plus symmetric 2.5D horizontal foreshortening (`cos(yaw)` scale) and gentle vertical perspective arc.
2. Synchronize lower-lid smile lift (`-4.2px` upward curve on `lashes_lower` and `sclera` bottom edge) so happy expressions look natural at all angles.
3. Clamp demo/showcase head poses to natural human ranges (`|AngleX| <= 20°`, `|AngleY| <= 15°`, `|AngleZ| <= 12°`).

### Pitfall C: Cyan LED Wash on White/Light Organic Animal Ears
**Symptom**: White or pastel fluffy ears named `cat_ear_L` / `cat_ear_R` pick up a cyan tint and expose a mismatched "LED Glow" toggle in the UI.
**Root Cause**: `Role.CAT_EAR` (from `banana-live2d-player/src/engine/rigRoles.ts`) sets `u_ledGlow` in `Live2DWebGLRenderer`, whose `cyanMask` activates on any high-green/high-blue pixel (including pure white fur), and `deriveRigCapabilities` sets `capabilities.ledGlow = true`.
**Fix**: Name non-cyber organic animal ears `head_fin_L` / `head_fin_R` (`Role.HEAD_FIN`) — they share the exact same `ParamCatEarBounce` spring & smile-perk math with zero LED tinting.

### Pitfall D: Unintended Bust Warp & V-Neck / Sailor Back-Collar Occlusion
1. **Bust auto-estimation**: `parseRigManifest()` in `banana-live2d-player` estimates a default chest deform field whenever `bust` is omitted from `rig.json`. Set `"bust": false` explicitly for petite, flat-chested, male, or loose-uniform characters.
2. **Back-collar neck seam**: For V-neck or sailor uniforms with a visible back-collar lining, keeping the lining on `jacket_torso` (`zIndex 7`) draws it in front of the bare neck (`body_inner`, `zIndex 4`). Split that inner back-collar region into `collar_back` placed behind `body_inner` so the extended neck sits naturally inside the collar.

### Pitfall E: Fisheye Eye Stretching & Flat 2D Paper Turn on 9-Axis Head Yaw
**Symptom**: Driving all head/face/eye/mouth layers with a single global warp lattice (or flat affine parallax without depth separation) stretches the near eye horizontally (`+15%` fisheye distortion from the near-cheek expansion gradient), causes chin-up protrusion on pure yaw, or looks like a flat sticker sliding on a neck cylinder.
**Fix (Depth-Layered 12-Deformer 9-Axis Pro Architecture)**:
Use top-level `deformers` with `head9Axis: { version: 1, parallaxScale: 0 }` (`axes: ["ParamAngleX", "ParamAngleY"]`, `keys: [[-30, 0, 30], [-30, 0, 30]]`) separated by true 3D Z-depth:
1. **`face_base_9dir` (`4×4` sculpted lattice)**: Forehead leads into the turn (`~25 px`), far cheek/temple compresses with a subtle cheekbone wave, near cheek opens smoothly, and chin tip tucks back (`~14 px`, less than forehead) and slightly down (`+3.5 px`) so pure yaw never looks chin-up.
2. **`eye_R_9dir` / `eye_L_9dir` (independent `1×1` affine deformers — Zero Fisheye)**: Bind each eye's 7 micro-layers + brow to its own `1×1` deformer. Lock the **near eye strictly to `scaleX = 1.00`** (never stretched wider!) and foreshorten only the **far eye to `scaleX = 0.84`**.
3. **`nose_9dir` & `mouth_9dir` (independent `1×1` deformers)**: Nose leads at highest `+Z` (`~34 px`, rigid `1.00×`); mouth kit tracks lower face (`~25 px`, `scaleX = 0.90`, tucked below forehead lead) — preserving 100% live blink, gaze tracking, starry eyes, and 5-part lip-sync at every continuous angle.
4. **`hair_bangs_9dir` (`+Z` lead), `hair_sideR/L_9dir`, `ear_R/L_9dir` (`0.68×` far / `1.06×` near), `back_hair_9dir` (`2×2` rounded-occiput cranium), & independent tail deformers (`twin_tail_R/L_9dir`, `ponytail_9dir`)**: Lock `hair_pin_R/L`, `ahoge`, and `hat_front` onto `hair_bangs_9dir`. Keep `back_hair.png` with an intact rounded crown top (never a flat horizontal crop under bangs). Give `back_hair_9dir` a tight **`2×2` lattice** around the cranium so the turned-away occiput projects outward (`±32–36 px` mid-skull, `-5.5 px` crown lift) — eliminating the flat back-of-head silhouette on single-ponytail turns. Split `twin_tail_R`, `twin_tail_L`, and `ponytail`+`hair_tie_high` into separate `-Z` `1×1` deformers (far tail tucks inward `0.86–0.90×`, exposed back tail expands `1.05–1.06×`).
*(Note: Full-head 9-anchor `angleOpacity` image swapping gives crisp static 3/4 art but disables live blinking and lip-sync beyond the swap threshold unless all 8 directional heads are fully micro-split; prefer depth-layered deformers for `±20–30°` live VTuber/Studio rigs.)*

### Pitfall F: Collar / Shoulder Peek-Out from `faceTurn.neckJoin`
**Symptom**: Setting `faceTurn.neckJoin` on an outfit with a separate shirt/vest/apron collar (`z > body_inner`) pulls the bare shoulders of `body_base` sideways out from behind the stationary collar because `neckJoin`'s influence radius (`1.22 × poseSpan`) reaches into the collarbone.
**Fix (Independent Ball-Joint `neck` Layer)**: Omit `faceTurn.neckJoin`. Split an independent `neck` layer (`rideHead: true`, `clipBy: "neck"` on `neck_shadow`) and drive it with a `1×2` `neck_9dir` lattice whose bottom row inside the collar is pinned strictly to `(0, 0)`, mid row `45%`, and top row behind `face_base` `100%` following the head. Keep `body_base`/`body_inner` completely stationary below the collar.

### Pitfall G: Hollow Sleeve Roots, Underarm Compression & Misplaced Armpit Pivots (Two-Zone Clavicle Standard)
**Symptom**: Carving raised arms from an A-pose torso hollows the sleeve root (or exposes flat semicircle patch caps), warping `arm_90` below `25°` compresses/balloons the armpit with hiked shoulders, and placing `arm_R/L` pivot at the armpit crease (`~43–48 px` below the humeral head) swings the shoulder cap into the torso on raise.
**Fix (Two-Zone Clavicle-Coupled Shoulder)**:
1. **Zone A (`90° → 35°`)**: Drive from `arm_raised_90_R/L` (`20–30 px` medial tuck) via radial `smoothstep(12, 145 px)` around the anatomical humeral-head pivot (`y ≈ 0.298–0.300 H`) plus clavicle shoulder drop (`+10 px` down, `+5 px` inward as `elev` drops `90° → 25°`).
2. **Narrow Handoff (`35° ↔ 25°`) & Zone B (`<= 25°`)**: Crossfade premultiplied alpha across `25°–35°` into clean native `arm_rest_R/L` (no semicircle root cap) for natural `0°–25°` rib-tucked folds (`+2 px` relaxed shoulder drop).
3. **Torso Shoulder-Anchor Coupling**: Lift torso/garment shoulder vertices smoothly (`-10 px` up, `+4.5 px` outward, Gaussian `sigma=[105, 95] px`, neck centerline `±52 px` pinned) as arms raise `25° → 90°`.
4. **Pose Caps & Eye Mutex**: Declare `recommended_max_deg: 45` on thick hoodies without bent-elbow gesture sheets, and enforce strict eye open/closed mutual exclusion (`eyeOpen <= 0.15` hides all open-eye micro-layers AND shows `eye_*_closed`).

## 4. Authentic Anime Rendering Conventions (anime visual harmony)
Real anime & commercial VTuber models intentionally break strict 3D occlusion to keep expressions readable through bangs:
1. **Translucent Brows Over Bangs**: After drawing `hair_bangs`, draw a second pass of `brow_L` and `brow_R` on top of bangs at **`alpha = 0.68`** so raised/furrowed brows always read cleanly.
2. **Translucent Upper Lashes Over Bangs**: Draw a subtle second pass of `eye_L_lashes_upper` and `eye_R_lashes_upper` over `hair_bangs` at **`alpha = 0.28`** so eye contours stay crisp behind hair strands.
3. **Dynamic Bangs Cast Shadow (`u_mode == 3`)**: Immediately after `face_base` (and before eyes/brows), render `hair_bangs` in a tinted multiply/shadow shader mode (`u_mode == 3`, soft cool-indigo tint, low opacity, offset horizontally by `AngleX` and vertically by `offsetY * (1 + body6Dof.posZ * 0.13)`) clipped onto `face_base` to cast realistic forehead shadows.

## 5. Physics3 Coupled Pendulum Tuning (`banana-live2d-player` — `src/engine/physics.ts` & `physicsChains.ts`)
Run 12 independent `MultiPendulumChain` instances (`DEFAULT_PHYSICS_CHAINS`) plus a 2D under-damped bust spring (`stepBust` → `ParamBustX` / `ParamBustY`) updated with clamped `dt = clamp(dtRaw, 0.001, 0.05)`:
- `hairFrontChain` (1-stage bangs), `hairSideChain` (2-stage mid+tip cascade), `hairBackChain` (2-stage S-wave)
- `ahogeChain` (1-stage, low damping `3.6`, high reaction `1.45` for springy bounce)
- `catEarChain` (1-stage stiff spring `stiffness: 88` for articulated ears/headgear)
- `eyeJellyXChain` / `eyeJellyYChain` (two 1-stage chains driven by gaze velocity + head acceleration; drives glossy iris highlights)
- `lashWiggleChain` (1-stage high-frequency `stiffness: 120` outer lash micro-wiggle on blink)
- `skirt` (2-stage heavy cloth `ParamSkirtSway` + `ParamSkirtSway2` for S-wave overskirt sway with $C^1$ `sv > 1` continuation), `ribbon` (2-stage whip `damping: 3.1`), and `tail` (3-stage spine/radial S-wave chain along `pivot → bounds center`; set explicit `"role": "tail"` on non-`whale_tail*` animal tails)
- `head_pendant` (1-stage hair-tuned spring `stiffness: 52`, `damping: 4.6`, outputting `ParamHeadPendant`)
- `stepBust` (2D under-damped chest spring outputting `ParamBustX` / `ParamBustY` for local torso mesh deformation)
- Plus organic auto-blink timer (`2.2–5.0s` randomized interval) and chest breathing (`sin(t)`).
