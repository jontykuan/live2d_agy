# Facial Micro-Layers, 47-Part Map & Positive-Target Prompts

Use when generating missing mouth kits, closed eyes, facial micro-layers, expression overlays, or verifying part IDs and Z-order.

## 1. Canonical 47-Part Map (`zIndex 0..46`, `_R` = Character Right = Viewer Left)

| zIndex | Part ID(s) | Group | Role & Rigging Notes |
|---:|---|---|---|
| 0 | `back_hair` | `hair` | Rear hair silhouette; articulated animal tails behind it declare `"role": "tail"` (only `whale_tail*` auto-routes) |
| 1 | `ribbon_R` | `accessory` | Rear dangling ribbon |
| 2–3 | `arm_R`, `arm_L` | `body` | Shoulder-pivoted arms/sleeves tucked behind torso (`collar_back` sits behind `body_inner`) |
| 4 | `body_inner` | `body` | High-density (`16×36`) torso, legs, and neck extended to mouth/jaw height (`bleed`) |
| 5 | `neck_shadow` | `body` | Jaw cast shadow clipped to `body_inner` (`clipBy: "body_inner"`) |
| 6–7 | `skirt_pleated`, `jacket_torso` | `body` | Independent skirt sway + outer torso garment |
| 8–10 | `strap_R/L`, `hip_pouch_ribbon_L` | `accessory` | Dangling straps, bags, tags |
| 11–12 | `head_fin_R/L` (or `cat_ear_R/L`) | `accessory` | Organic animal ears use `head_fin_R/L` (or `ledGlow: false`); see `hair-and-ear-sandwich.md` for 3-layer animal ear `sandwich` |
| 13–14 | `ear_R`, `ear_L` | `head` | Human ears with negative X parallax (sandwiched behind `hair_side_*`) |
| 15 | `face_base` (+ optional `face_line`) | `head` | Clean, earless full head silhouette; separate `face_line` above `hair_shadow_face` when clipping hair cast shadows |
| 16 | `nose` | `face` | Independent nose tip (high positive X parallax) |
| 17–18 | `eye_R_sclera`, `eye_L_sclera` | `face` | Stencil mask for iris/highlights (optional sclera shadow clipped inside) |
| 19–20 | `eye_R_iris`, `eye_L_iris` | `face` | Full iris disc filled solidly behind highlights so Eye Jelly bounce leaves zero holes |
| 21–24 | `eye_*_highlight_sub`, `eye_*_highlight_main` | `face` | Dual specular highlights aligned to **one shared global light side** across both eyes |
| 25–26 | `eye_R_starry`, `eye_L_starry` | `face` | Toggleable new-geometry expression overlay |
| 27–30 | `eye_*_lashes_lower`, `eye_*_lashes_upper` | `face` | Eye makeup and lid shadows merged onto corresponding lids/lashes; optional upper lash tufts split for extra bounce |
| 31–34 | `eye_*_crease`, `eye_*_closed` | `face` | Double eyelid crease + curved closed/smile eye lineart |
| 35–37 | `mouth_cavity`, `mouth_tongue`, `mouth_teeth` | `face` | `mouth_cavity` stencil mask clipping `mouth_tongue` and `mouth_teeth` (leave protruding fangs unclipped above `mouth_cavity`; add visible `mouth_tongue_out` for closed-mouth blep) |
| 38–40 | `mouth_lip_open`, `mouth_pout`, `mouth_closed` | `face` | Open A/I/E outline, O/U pout, and closed smile line |
| 41–42 | `brow_R`, `brow_L` | `face` | 3-control-point Bézier brows (rendered with translucent over-bangs pass) |
| 43–46 | `hair_side_R/L`, `hair_bangs`, `ahoge` | `hair` | Framing side locks, bangs + forehead cast shadow, independent ahoge |

## 2. Facial Rules, Art-Fidelity Gate & Expression Triage

- **Art-Fidelity Gate**: Generate open-mouth parts, closed eyes, `neck_shadow`, and de-pinned `hair_bangs` with generative painting/inpainting at native or `>= 1024×1024` head-crop resolution. Never synthesize lineart, teeth, tongue, pout, or `face_line` using PIL/OpenCV geometric primitives, radial gradients, flat rectangles, or edge-detection filters.
- **Full head silhouette & conditional `face_line`**: Paint `face_base` cleanly across forehead, brows, eyes, mouth, and top of head; remove ears if `ear_R/L` are separate. Split `face_line` **only** when `face_base` genuinely has zero dark contour baked in; otherwise keep contour on `face_base` and clip `hair_shadow_face` with `clipBy: "face_base"`.
- **Feathered `neck_shadow` & Independent Ball-Joint `neck`**: Keep `body_base`/`body_inner` 100% free of any baked chin outline, jaw contour, or crosshatched chin shadow on the neck. For outfits with a separate shirt/vest/apron collar (`z > body_inner`), split an independent cylindrical `neck` layer (bottom feathered inside the collar seam, top extended cleanly behind `face_base`) and clip softly feathered `neck_shadow` to `neck` (`clipBy: "neck"`). Pin the neck bottom row to `(0, 0)` inside the collar while the top follows the head — giving natural neck lean with zero shoulder/collar shift and zero baked-chin peek-out.
- **Eye makeup ownership**: Merge eyeshadow, eyeliner, and lid-edge shading directly into `eye_*_lashes_upper` / `eye_*_lashes_lower` / lids so `face_base` stays clean skin.
- **Symmetry highlight rule**: Mirror geometry only when constructing symmetrical eyes; keep specular highlights on the same light-source side in both eyes so gaze stays focused.
- **Expression triage**:
  - Deform-driven (happy/angry/sad brows, standard open/closed mouth) → drive via rig parameters, zero extra layers.
  - New geometry (`eye_*_starry`, heart eyes, `><` eyes, blush overlays, `mouth_tongue_out`) → draw on dedicated layers aligned to base feature coordinates.
- **Iris extraction**: Match the character's actual dominant iris hue (never hardcode blue-channel heuristics) and clamp sclera top edge strictly below the upper lash arch with 3-tap median smoothing.

## 3. Copyable Positive-Target Prompts

### 3.1 Canvas Lock & Native RGBA Blocks

Prepend **Canvas lock** and append **Native RGBA** on every isolated full-canvas layer prompt (substitute actual master dimensions):

```text
Canvas lock: preserve 100% of the exact full-canvas 3:4 framing of the reference image
(864x1152), with identical pixel coordinates, scale, and empty margins. Keep the part at
its exact reference position so it stacks directly onto the master without alignment shifts.
```

```text
Output: a lossless RGBA PNG with true alpha transparency (alpha 0 everywhere outside the
requested part) and solid full-opacity paint inside the part. Keep the exterior completely
empty and transparent.
```

### 3.2 Head-Crop Mouth Kit & Closed Eyes

On `864×1152`, a mouth is ~35 px wide. Crop a square head-and-collar box from the master, upscale to `>= 1024×1024`, record the crop box, generate all layers below against that crop, then scale back and paste at the recorded box on an empty full-size canvas. Prepend this square canvas lock and append the Native RGBA block from §3.1:

```text
Canvas lock: preserve 100% of the exact square framing, pixel coordinates, scale, and empty
margins of the attached head crop.
```

1. **Closed-mouth baseline** (only if master mouth is open; omit RGBA block):
   `Using the attached head crop as the exact reference, close ONLY the mouth into one relaxed smile line at the same position with clean matching skin around it, keeping all other features identical.`
2. **Open-mouth opaque reference** (omit RGBA block; use this output as the reference for the 4 open-mouth parts below):
   `Using the attached head crop as the exact reference, open ONLY the mouth into a relaxed "ah" shape (height ~3/4 of width, upper edge aligned to the closed mouth line) showing the dark mouth interior, a clean white upper teeth band, and the tongue, keeping all other features identical.`
3. **Open-mouth 4-layer split** (1 call per layer, referencing step 2):
   - `mouth_cavity`: `Draw ONLY the dark mouth interior as one solid edge-to-edge filled shape painted completely through where the teeth and tongue sit.`
   - `mouth_teeth`: `Draw ONLY the upper teeth as one clean solid white band extending slightly above and past both sides of the mouth opening.`
   - `mouth_tongue`: `Draw ONLY the tongue as a complete rounded shaded shape extending slightly below the lower mouth edge.`
   - `mouth_lip_open`: `Draw ONLY the open-mouth lip lineart at matching thickness and color, leaving the mouth interior fully transparent.`
4. **Other mouths & closed eyes** (referencing original closed-mouth head crop):
   - `mouth_pout`: `Draw ONLY a small rounded "oo" mouth (~half the width of the original mouth, centered at the same point) including its outline and dark interior.`
   - `mouth_closed`: `Draw ONLY the closed mouth line exactly as in the reference.` (Skip if `05_nose_mouth` already has a clean closed mouth—separate nose and mouth locally.)
   - `eye_R_closed` / `eye_L_closed`: `Draw ONLY the closed eye on the viewer's left [right for _L]: the upper lashes lowered into one gentle curve at mid-eye height, slightly wider than the sclera, matching the open eye's lash color, thickness, and outer tips.`
5. **Optional parts**:
   - `ear_R` / `ear_L`: `Draw ONLY the human ear on the viewer's left [right for _L], completed smoothly behind the hair and cheek.`
   - `neck_shadow`: `Draw ONLY the soft jaw cast shadow on the neck in the skin's shadow hue.` (Set `clipBy: "body_inner"`.)

**Self-check before moving to Step 4:**
- Restacking `mouth_cavity` + clipped `mouth_tongue`/`mouth_teeth` + `mouth_lip_open` over `face_base` reproduces the step 2 open-mouth reference with zero outline-to-fill gap.
- Hiding all eye and mouth layers reveals completely clean skin on `face_base`.
- Overlaying `eye_*_closed` over `face_base` aligns to mid-eye height with zero sclera or skin residue.
