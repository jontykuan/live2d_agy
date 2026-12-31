# Hair & Animal Ear Sandwich Topology

Use when splitting multi-layer hairstyles (long hair, twin-tails, ponytails, braids, headwear) or animal ears.

## 1. Ear-Sandwich Depth Order (Front → Back)

Enclose ears between front framing locks and rear hair so head yaw produces real 3D parallax:

| Depth Band | Layer(s) | `bleed`, `shared anchor` & `clean ownership` Rules |
|---|---|---|
| **Top** | `ahoge`, `hair_pin_*`, `headwear_front` | Keep `ahoge` exclusively on its own layer (absent from `back_hair` and `hair_bangs`). Bind hairpins via `shared anchor` to `hair_bangs` or `hair_side_*` (never `torso`), and erase the pins from `hair_bangs`. |
| **Front** | `hair_bangs` (optional split: `center`, `L`, `R`) | Extend roots upward past the hairline (`bleed`) so pitch/yaw never exposes a bald seam. Repaint forehead skin and brows 100% on `face_base`. |
| **Cast Shadow** | `hair_shadow_face` (split 1:1 with bangs: `center`, `L`, `R`) | `paired cast shadow` with soft feathered edges clipped to `face_base` (sandwiched under `face_line` only when `face_base` has zero baked contour). |
| **Inner Side** | `hair_side_R`, `hair_side_L` | Cheek-framing locks in front of ears; extend roots smoothly under `hair_bangs` so sway never reveals floating tips. |
| **Human Ear `sandwich`** | `ear_R`, `ear_L` | Placed behind `hair_side_*` and in front of `back_hair` / outer rear locks; erase ears from `face_base`. |
| **Animal Ear `sandwich`** | `ear_animal_outer_R/L` → `ear_animal_fur_R/L` → `ear_animal_inner_R/L` | Split articulated/fluffy animal ears into 3 layers: outer ear back + accessories (front), inner ear fluff (mid), and ear contour/cavity (back). Map organic white/light fur ears to `head_fin_R/L` (or set `ledGlow: false`) to avoid cyan LED tinting. |
| **Tails, Ties & Braids** | `hair_tie_*` + `twin_tail_R/L`, `ponytail`, `braid_R/L` | Generate tails as standalone 3D objects (head/ear lifted off) with continuous inner volume behind ear/cheek—zero 2D cutout ear notches. **Lock `hair_tie_*` and the tail root (`pivot`) to the exact same `shared anchor` and 3D parallax plane** so the tie never drifts off the ponytail root during head turns; apply pendulum sway only below the tie. |
| **Back** | `back_hair` (short: 1 layer; long past shoulder: split upper nape + lower length / inner + outer strands) | Paint continuous shadowed nape hair across the entire face + cheek movement margin (`check_rear_hair.py`: `missing_pixels = 0`). Extend cranium silhouette wider than the front face (`~1.10–1.12×` horizontal rear-skull bleed behind cheeks/neck) so short-hair and single-ponytail 3/4 side turns reveal a full rounded rear cranium instead of a flat edge. |

## 2. Hairstyle Archetype Matrix

| Hairstyle | Required Layers | Key Structural Rule |
|---|---|---|
| **Short / Bob** | `back_hair` (single layer), `hair_side_R/L`, `hair_bangs`, `ahoge` | Keep nape shadow continuous on `back_hair`; split bangs into `center`/`L`/`R` only if strands sway independently. |
| **Long Flowing (Past Shoulder)** | `back_hair_upper` (nape) + `back_hair_lower` (behind torso, split by strand flow into front/mid/back or inner/outer) + chest-front `hair_side_R/L` | Keep chest-front locks at `z > torso/jacket` and rear length at `z < body_base`. |
| **Twin-Tails / Ponytail** | Base hair + standalone `twin_tail_R/L` or `ponytail` + `hair_tie_*` | Lock `hair_tie_*` and tail root to one `shared anchor`. If `ponytail ↔ hair_side` overlap stays `> 30%` after 1 prompt regeneration, escalate to **brush/mask separation** (erase the `hair_side` region with a soft brush/mask and inpaint only the occluded tail root). Declare `conflicts_with` against overlapping headwear. |
| **Braids / Side-Tail** | `back_hair` + independent `braid_front` (`z > outfit`) or `braid_back` (`z < body_base`) | Keep front-draped braids on their own foreground layer, separate from `back_hair`. |
| **Hat / Wrap Headwear** | `headwear_front` (`z > hair_bangs`) + `headwear_back` (`z < back_hair`) | Split any brim or hood wrapping behind the head into front and back layers. |

## 3. Positive-Target `back_hair` `bleed` Prompt

Use for first split, manual prompts, and every `back_hair` repair:

> Imagine the face lifted off. Paint a solid, continuous, opaque shadowed nape hair surface behind the entire face and a movement margin around both cheeks down to the nape. Match the neighboring nape hair's shadow value, hue, and strand direction throughout the hidden interior (use local lavender or cool gray shadow on white/silver hair). Keep exposed highlights strictly on the outer silhouette and preserve original hair length and outer openings.
