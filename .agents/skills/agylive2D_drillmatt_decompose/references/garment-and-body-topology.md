# Garment, Body & Multi-Outfit Z-Layer Topology

Use before splitting any outfit, sleeved arm, bust, lower-body joint, dangling accessory, or multi-outfit wardrobe. Derive exact layer count and Z-order from physical occlusion under motion rather than copying a fixed table.

## 1. Four-Band `paper-doll` Z-Derivation

For every moving joint (`neck`, `shoulder_R/L`, `elbow`, `waist`, `hip`), place each cloth piece and accessory into one of 4 depth bands (back → front):

| Band | Physical Rule | Typical Layers |
|---|---|---|
| **Band 1 — Back Occluders** (`z < body_base`) | Cloth or props physically behind torso, legs, or head | `back_hair`, `tail`/`wings`, `coat_back`, `cape_back`, `skirt_back`, rear ribbon tails, `collar_back` |
| **Band 2 — Core Body & Basewear** (`body_base`) | Continuous bare anatomy + skin-tight basewear moving with `torso`/`root` | `body_base`/`body_inner` (neck extended to mouth/jaw height), `neck_shadow` (`clipBy: body_inner`, softly feathered bottom edge), tights/socks, inner shirts (short sleeves trimmed strictly inside outer armholes) |
| **Band 3 — Moving Limbs vs. Mid Garments** | Governed by sleeve construction (§2–§3) | `arm_R/L` (**Arm-90-First** single progressive-mesh source `arm_raised_90` + baked `arm_rest`, tucked `20–30 px` behind sleeveless/open torso seams `z_arm < z_torso`) → `jacket_torso` / `dress_torso` / `skirt_front` |
| **Band 4 — Front Occluders & Danglers** (`z > arm` & `torso_outfit`) | Anything resting in front of shoulder, chest, or waist joints so limbs never paint over it | Hood front rim + drawstrings, apron shoulder straps, coat lapels/epaulettes, scarves, ties/ribbons, crossbody straps, waist belts/pouches, pendants, `hair_front`/`hair_side` |

**Joint Occlusion Check** (mentally rotate limbs to `-15°`, `+25°`, `+40°`, and `+90°` if required):
1. Any collar, hood, apron strap, lapel, scarf, strap, or drawstring crossed by a moving limb → promote to **Band 4** (`z > arm`).
2. Any inner garment protruding past an outer armhole → trim inside the armhole or split as a toggleable layer.
3. Sleeved arms stay tucked behind open/sleeveless torso fronts (`z_arm < z_torso`) so inner sleeve outlines never cut across the torso seam.

## 2. Garment & Accessory Archetype Matrix

| Archetype | Back → Front Split | Structural Rule |
|---|---|---|
| **Hoodie / Zip Jacket / Short-Sleeve Uniform** | `body_inner` → `arm_R/L` (`arm_raised_90` progressive-mesh source) → `torso_front` / `apron_torso` → `hood_drawstring` | Keep `hood_drawstring` and apron straps above `arm`; drive `20°–90°` from `arm_raised_90` (§3) so sleeve roots never hollow out. |
| **Coat / Trench Coat** | `coat_back` → `body_inner` → `arm_R/L` → `coat_front_R/L` → `coat_lapel_epaulette` | Split `coat_back` behind legs and left/right `coat_front` flaps for independent sway; place lapels/epaulettes above `arm`. |
| **Blazer / Sailor Uniform** | `collar_back` → `body_inner` → `arm_R/L` → `jacket_torso` / `skirt` → `tie_ribbon` | Keep back collar lining behind `body_inner` so it never covers the neck; keep tie/ribbon foremost with independent physics. |
| **Dress / Pleated Skirt** | `skirt_back` → `body_base` → `dress_torso` + `skirt_front` → `waist_ribbon` | Separate `skirt_back` behind legs so stride/sway never exposes transparent gaps; separate waist from skirt for flexible torso twist. |
| **Swimsuit / Bodysuit / Tank** | `body_base` → `arm_R/L` (bare rounded shoulder) → `strap_front` | Place thin shoulder straps and ruffles above `arm` so raising arms preserves strap continuity. |
| **Kimono / Wide Sleeve** | `sleeve_back` → `body_inner` → `kimono_torso` → `arm_R/L` + `sleeve_drape_R/L` → `obi_front` | Give hanging sleeve drapes a dense gravity-pendulum mesh separate from the arm bone. |
| **Cape / Cloak / Scarf** | `cape_back` (`z < body_base`) → `body`/`arm` → `cape_front`/`scarf_front` | Split any wrap-around garment into separate back and front layers. |
| **Bags & Danglers** | Backpack body at `z < body_base`, straps at `z > arm/torso`; crossbody/hip bags at Band 4 | Generate master art without front bags first so underlying chest prints stay complete; place pivot at each hanger attachment point. |

## 3. Arm-90-First Progressive Mesh Architecture (Standard for Sleeved Arms)

**Never carve primary sleeved arms out of an A-pose rest torso**—the medial sleeve root is occluded by the vest/jacket/apron in A-pose, causing hollow sleeve roots ("袖根虧空") that force fragile PIL patch caps or expose hard vertical cuts on raise.

Instead, make **`90°` raised arms (`arm_raised_90_R/L`) the mandatory canonical source** for `20°–90°`:

1. **`torso_front` (`z > arm`)**: Clean, continuous anatomical armhole curve acting as the foreground occluder (including apron/vest straps and hood rim).
2. **Primary Arm Source (`arm_raised_90_R/L`, from `90°` raised-arm master)**: At `90°`, the shoulder cap, sleeve root, and underarm fabric are 100% unfolded and genuinely painted. Preserve **`20–30 px` of medial painted sleeve overlap** extending behind the torso armhole/hood rim.
3. **Single-Source Progressive Radial Mesh (`20°–90°`)**:
   - Place `pivot` strictly at the **anatomical humeral-head center** (upper shoulder ball, never the lower armpit crease or seam midpoint).
   - Weight vertices radially from `pivot` with `smoothstep(band_start=12 px, band_end=145 px)`: shoulder root inside the armhole stays pinned (`w = 0`), while the sleeve shaft and forearm rotate cleanly (`w = 1`).
   - This single asset covers `20°` rest → `45°` mid → `90°` horizontal with **zero sleeve-root hollowing and zero crossfade ghosting**. If a downstream player requires a static rest PNG (`arm_rest_R/L`), bake it deterministically by applying this exact progressive downward warp to `arm_raised_90_R/L`.
   - For thick long-sleeve hoodies without dedicated bent-elbow gestures, set `recommended_max_deg: 45` so normal happy/wave actions stay natural without stiff horizontal T-posing.
4. **When Extra Pose Sheets Are Actually Needed (Opt-In Only)**:
   - **Overhead raises (`> 95°–120°`)** where underarm cloth tension reverses (e.g., `120°` pointing gesture).
   - **Bent-elbow / foreshortened / prop-holding gestures** (e.g., barcode scanner, snacks, peace sign, crossed arms).
   - **Ultra-wide gravity drapes (kimono / furisode)** where `25°` hanging folds differ drastically from `90°` (still anchor the shoulder root from `arm_raised_90`, adding a crossfade only if static drape fidelity demands it).

## 4. Body Anatomy Splits (Bust, Limbs & Lower Body)

- **Bust**: For characters with bust physics, split `chest_R` and `chest_L` over `body_inner` as **complete 3D rounded wrap volumes** (never a flat horizontal cut line). For petite, flat-chested, or loose-uniform designs, keep the torso unified and set `"bust": false` in `rig.json`.
- **Arms & hands**: Keep upper+lower arm unified when only shoulder sway is needed. Split `arm_upper` / `arm_lower` (with circular elbow overlap) and `hand_open/point/hold` when interactive gestures or prop swaps are required.
- **Lower body & feet**: When waist twist, walking, or knee bend is needed, split lower body into **pelvis/crotch (or skirt)** + independent **`leg_L` / `leg_R`** + separate **shoes**. Pin ankle-to-sole vertices on `body_base` and footwear to `root = 1.0` (`torso = 0.0`) so body lean never slides the feet.

## 5. Multi-Outfit Wardrobe Standards

1. **Single shared `body_base`**: Lock one seamless bare-limb base body across all outfits to guarantee consistent skin tone.
2. **Garment-owned `paired cast shadow`**: Place collar, jacket, and skirt cast shadows on their own garment/shadow layers with soft feathered edges; keep `body_base` shadow-free.
3. **Collar vs. `neck_shadow` Z-order**: Place turtlenecks, scarves, sailor collars, and chokers at `z > neck_shadow`.
4. **Slot isolation**: Scope `hairstyles` strictly to mutually exclusive rear hair/tails (never toggle shared `hair_bangs`/`hair_side_*`). Put outfit-specific forearms/hands inside `outfits.<id>` (not permanent `base`). Tag outfit-bound `arm_swaps` with `requires_outfit` and declare `conflicts_with` between high ponytails and overlapping headwear.
5. **Translucent materials**: Preserve native alpha with explicit `opacity`/`blendMode` on lace, chiffon, and sheer tights (never hard-key white backgrounds).
6. **Authoring vs. runtime**: Author at full native canvas (`1536×2048` / `2048×2048`) for alignment and pixel fidelity; apply tight-crop (`bbox` + `offset`) or WebP only during final runtime packaging in `agylive2D_drillmatt_ship`.
