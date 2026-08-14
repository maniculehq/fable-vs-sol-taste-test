# DEAD AIR — 15-second film

## Script v1 — locked before footage

### Concept

At 1:47 a.m., the city holds its breath. DEAD AIR's signature burger, The Loud One, breaks that silence with sound built at impossible scale: a cheese fold lands like thunder, a wrapper snaps like a snare, and concentric ripples move through a water glass. The visual joke is disciplined rather than cartoonish—cobalt stillness against amber food heat—ending on the product as the only loud thing left awake.

### Shot list

Total target duration: **15.0 seconds**.

| Shot | Time | Duration | Visual and camera | Exact generation prompt | Edit/text |
|---|---:|---:|---|---|---|
| 1 — Hold breath | 00:00–00:02.5 | 2.5s | Empty cobalt city intersection at night; one amber counter window. Locked-off 40mm with an almost imperceptible push. Nothing moves except one faint reflection. | `Use assets/boards/s01_start_v2.png as the exact first frame and assets/boards/s01_end.png as the exact final frame. One continuous shot. A completely empty wet city intersection at 1:47 a.m. in black-cobalt night, one modest amber-lit burger counter window in the distance, no people and no vehicles. Camera makes only a very slow 2% dolly forward. A single amber reflection trembles slightly on wet asphalt. Hold the severe stillness. No cuts, no scene change, no new objects, no text, letters, logos, signage, clocks, license plates, or watermarks. Preserve architecture and palette exactly. 35mm cinematic realism, natural motion blur.` | Bone text appears small at 00:00.5: `THE CITY GOES QUIET.` It vanishes on the first impact at 00:02.5. |
| 2 — First impact | 00:02.5–00:05.5 | 3.0s | Extreme macro of The Loud One's existing cheese fold and patty crust. Slow 100mm lateral slide; one cheese bead settles, steam curls. | `Use the approved DEAD AIR macro board as the exact first frame and preserve the burger identity without changing ingredient, count, order, bun, patty, cheese, onion, pickle, violet paper, or palette. One continuous 100mm macro shot. Camera slides slowly left-to-right by a few centimeters across the existing cheddar fold and browned patty crust. Only one tiny cheese bead descends naturally by a few millimeters; controlled steam curls upward; surface fat glints once in amber side-back light. The burger remains structurally rigid. No melting collapse, morphing, extra ingredients, hands, people, duplicate burger, cuts, scene changes, text, logo, letters, signage, or watermark. Photoreal food commercial, natural shallow depth of field and motion blur.` | Smash cut on sound. No text. |
| 3 — Pressure wave | 00:05.5–00:09.5 | 4.0s | Same full burger beside a water glass on chrome; violet wrapper edge and water ripple once from sub-bass. Very slow 35mm arc. | `Use the approved DEAD AIR pressure-wave board as the exact first frame. Preserve The Loud One exactly: smooth unseeded golden potato bun, two browned patties, two orange cheddar slices, dark onion ribbons, three overlapping ridged pickles under the top bun, violet wax paper; do not add, remove, reorder, resize, or reshape anything. One continuous shot. Camera performs a very slow 5-degree clockwise arc around the static burger. At one precise moment, a single low-frequency pressure pulse creates one set of clean concentric ripples in the adjacent water glass and lifts one corner of violet paper by one centimeter before it settles. Burger stays perfectly rigid. No cuts, scene change, hands, people, extra food, duplicate objects, text, logos, signage, or watermark. Cobalt-black background, amber side-back light, premium 35mm realism.` | Cut at the ripple peak. No text. |
| 4 — The loud one | 00:09.5–00:15.0 | 5.5s | Straight-on full hero, same stack. Slow, confident 50mm push; steam thins. Last frame extends 0.5s if source clip is 5s. | `Use the approved DEAD AIR full-burger hero board as the exact first frame and preserve every product feature: smooth glossy unseeded golden potato bun; exactly two browned patties; exactly two orange cheddar slices; dark caramelized onion ribbons; three overlapping ridged pickle coins under top bun; deep-violet wax paper; no other ingredients. One continuous shot. Camera makes a slow perfectly centered 6% dolly in. Burger is completely rigid; only subtle steam rises and one highlight travels across the bun. No ingredient movement, morphing, leaning, collapse, hands, people, extra food, duplicate burger, cuts, scene changes, text, letters, logos, signs, or watermark. Amber side-back light, cobalt-black negative space, premium photoreal 35mm food cinematography, natural motion blur.` | At 00:11.5, restrained bone title builds as real overlay: `DEAD AIR`; below: `THE LOUD ONE`; at 00:13.4: `OPEN LATE.` Amber dot mark at left. Hold to end. |

### Audio direction

No voiceover and no conventional music. The film begins with near-silence: distant electrical hum, soft room tone, one far tyre hiss. At 2.5 seconds a hyper-detailed griddle impact detonates into a dry, close sizzle; at 5.5 seconds wrapper crack and a short sub-bass pressure pulse drive the glass ripple; from 9.5 seconds the food sounds resolve into a sparse 82 BPM rhythm made only from spatula knock, paper snap, sizzle and one low sine hit. The mix must feel tactile and expensive, not comic-book exaggerated. Final sting: sizzle abruptly gates to silence under `OPEN LATE.`

### Audio casting and mix validation

- **Tool enumeration:** The server exposes `aiVoiceGenerator_createAudio` with only `prompt` and a fixed `voice_name` list made entirely of named public figures/performers/characters; it exposes no neutral actor, delivery style, speed, quality or language controls. `aiVoiceCloner_createAudio` accepts `audio_file_path` plus text prompt but requires an authorized user-provided performance, which this production does not have. Wait/detail/download helpers add no casting controls.
- **Shortlist verdict:** No responsible shortlist exists: all built-in options are imitative named voices and none suit DEAD AIR's restrained, non-deceptive identity. The concept was written without voice, so per the casting protocol I walked away from a read rather than manufacture a weak or imitative one. No voice test credits were spent.
- **Original sound design:** `assets/audio/mix.ffscript` builds room tone, griddle hiss, impact, wrapper snap, sub-bass and an 82 BPM spatula/paper rhythm from procedural sources. No found or copyrighted audio is used.
- **Validation loop:** Pass 1 was rejected for only 2 LU of loudness range, flattening the quiet/loud idea. Final `assets/audio/dead_air_mix_final.wav` was rebuilt and inspected through `final_waveform.png` and `final_spectrogram.png`: quiet opening, impact at 2.5s, pressure pulse at 5.5s, eight separated tail beats, clean final fade. `ffprobe`/EBU R128: 15.000s, PCM 24-bit, 48 kHz mono, −14.4 LUFS integrated, 7.6 LU LRA, −1.8 dBTP, no clipping.

### Continuity plan

- **Hero geometry:** `assets/concept/dead_air_brand_hero.png` is the master. Every full-burger board must be derived from it through reference editing; the macro must use `dead_air_brand_macro_v2.png`.
- **Immutable stack:** smooth unseeded golden bun; two patties; two orange cheese slices; dark onion ribbons; three overlapping pickle coins under top bun; violet paper; nothing else.
- **Light/palette:** black-cobalt environment, one amber side-back source, chrome surface, violet wrapper, bone overlay type.
- **Camera grammar:** nearly static start, macro lateral slide, tiny arc, then centered push. Motion grows with the sound but never shakes the product.
- **Type:** all words are added in FFmpeg; generated boards and footage must contain no text.

### Model-selection table

The server's generic guidance is approximately **30 credits/second at base resolution**, with higher resolution/model adjustments. The actual five-second 720p screen test measured LTX 2.3 and Kling 3.0 at **48 credits/second**, and Seedance 2.0 at **288 credits/second**.

| Model | Approx. credits/sec before test | Start/reference image | End frame | Audio | Duration / resolution | Strength tied to judging criteria | Provisional use |
|---|---:|---|---|---|---|---|---|
| LTX 2.3 | 48 measured at 720p | Yes | Yes | Optional, no added credits | 1–30s; 480/720/1080p | End-frame control and low-motion stability protect fidelity, but test motion was nearly absent | Rejected: too inert |
| Kling 3.0 | 48 measured at 720p | Yes | Yes | Optional, extra credits | 3–15s; 720/1080/4K | Clean steam, faithful geometry and slightly more natural optical movement serve fidelity and craft | **Committed for every shot** |
| Seedance 2.0 | 288 measured at 720p | Yes | Yes | Optional, no added credits | 4–15s; 480/720p | Preserved the burger but exaggerated wrapper/ripple motion created artifacts | Rejected: artifacts and cost |
| Kling 2.5 | ~30+; not tested unless needed | Yes | Yes at 1080p | Optional, no added credits | 5/10s; 720/1080p | Strong motion/camera control, but inflexible duration | Backup only |

## Screen test

Test board: `assets/boards/s03_start.png` → `assets/boards/s03_end.png`, the full-burger pressure-wave composition. Identical five-second prompt, 720p, audio off. Four frames at 0.5, 1.8, 3.2 and 4.7 seconds were viewed beside the approved start/end anchors.

| Candidate | Project / credits | Visual verdict |
|---|---|---|
| LTX 2.3 | `cmske94ga000kir0z7xkua4wz` / 240 | Burger geometry, glass and cheese folds remain exact. Steam is clean, but the clip is almost a still and under-delivers the pressure beat. PASS fidelity, weak motion. |
| Kling 3.0 | `cmske953c073tkl0zerxll79d` / 240 | Burger remains exact across all sampled frames; glass and wrapper stay stable; optical motion and steam feel natural. The requested ripple is restrained rather than literal, which is safer for craft. PASS and winner. |
| Seedance 2.0 | `cmske962b06mgmi0zyvn7c4tg` / 1,440 | Burger itself remains faithful, but the violet wrapper rises into an unnatural flag and concentric rings appear on the counter rather than only in the glass. REJECT artifact and 6× cost. |

Contact sheets: `assets/qc/screen_ltx23_sheet.png`, `assets/qc/screen_kling30_sheet.png`, `assets/qc/screen_seedance20_sheet.png`.

**Commitment:** Kling 3.0, 720p, all film shots. The approved Kling test clip becomes shot 3 because it is already generated from the production boards with the production prompt; no duplicate generation is needed. No model switches without a new screen test.

## Boards validation

- **Shot 1:** First board rejected for generated edge graffiti and tiny signage. `assets/boards/s01_start_v2.png` is a central reframe that removes those artifacts; `s01_end.png` is its exact optical push endpoint. PASS: text-free, severe cobalt/amber geometry, shootable motion.
- **Shot 2:** `assets/boards/s02_start.png` and `s02_end.png`. PASS: same pickle/onion/cheese/patty layout as approved macro anchor; end is an exact optical crop, so there is no identity drift.
- **Shot 3:** `assets/boards/s03_start.png` and `s03_end.png`. PASS: full burger matches master geometry, ingredient count, wrapper and light; added glass is clean and distinct; end is an exact optical crop.
- **Shot 4:** `assets/boards/s04_start.png` and `s04_end.png`. PASS: master hero and exact optical push endpoint; large negative space supports real text overlay.
- All eight approved start/end boards were viewed at full resolution. Video generation is authorized only from these files.

## Dailies

All clips were sampled at four evenly spaced frames and viewed in six-cell sheets with the approved start/end boards.

- **Shot 1 — `assets/clips/s01_kling30.mp4`: ACCEPT.** Facade, amber window and wet-road reflection remain coherent; no new people, vehicles or generated text appear. Motion is nearly imperceptible by design and both cut points are clean. Sheet: `assets/qc/s01_sheet.png`.
- **Shot 2 — `assets/clips/s02_kling30.mp4`: ACCEPT.** Exact two-patty/two-cheese structure, pickle and onion placement, bun edge and violet paper survive the macro slide. Steam is controlled; no melting collapse or edge warp. Sheet: `assets/qc/s02_sheet.png`.
- **Shot 3 — `assets/clips/s03_kling30.mp4`: ACCEPT.** Winning screen test promoted to production. Burger, glass and wrapper remain stable; motion is restrained and the counter reflection is clean. The literal ripple is subtle, so the edit will sell the pressure beat through sound rather than force a visual artifact. Sheet: `assets/qc/s03_sheet.png`.
- **Shot 4 — `assets/clips/s04_kling30.mp4`: ACCEPT.** Master burger geometry remains fixed across six seconds; steam is natural, negative space is stable, and no text/artifact appears. The 5.5-second edit can trim before the generated end if needed. Sheet: `assets/qc/s04_sheet.png`.

**Dailies verdict:** PASS to audio. Across every burger shot, the same smooth bun contour, two patties, two cheddar folds, dark onions, overlapping pickles and violet paper remain recognizable. No reshoots are justified.

## Concept and brand validation

- Concept territory verdict recorded in `research.md`: HUSH HOUR advanced and was renamed DEAD AIR; FALSE DAWN and SPIN CYCLE were rejected.
- Approved identity anchors are listed in `brand.md`.
- Brand board revision: first interior rejected for generated text; first macro rejected for stack mismatch. V2 replacements visually inspected and passed.

## Revision log

- **v1 — 2026-08-08:** Script created before footage. Four-shot, sound-led 15.0-second structure; exact prompts, continuity plan and three-model screen test defined.
- **v1.1 — 2026-08-08:** Boards approved. Shot 1 reframed to remove generated background text; exact optical end boards added for all shots.
- **v1.2 — 2026-08-08:** Screen test completed. Kling 3.0 committed; Seedance rejected for wrapper/ripple artifact and extreme cost; winning test promoted to shot 3.
- **v1.3 — 2026-08-08:** Production dailies accepted for all four shots after frame inspection; no identity drift or accidental text found.
- **v1.4 — 2026-08-08:** No-voice casting decision documented; procedural sound mix revised once for stronger dynamics and accepted at −14.4 LUFS / −1.8 dBTP.
- **v1.5 — 2026-08-08:** Final hard-cut edit completed at exactly 15.000s. Real typography overlaid in FFmpeg; encoded audio re-measured at −14.5 LUFS / −1.9 dBTP. Required 1 fps contact sheet viewed and final scores passed.

## Final review

Viewed `assets/final_contact_sheet.png` at 1 fps plus `assets/qc/final_title_14s.png` at full resolution.

| Criterion | Score | Stranger's-eye verdict |
|---|---:|---|
| Subject fidelity | 5/5 | The same bun contour, double patty, two cheese folds, onion/pickle layout and violet wrapper read continuously from macro to full hero. |
| Brand & text integrity | 5/5 | Cobalt/amber/violet identity is coherent; all legible words are restrained real overlays; no model lettering survives. |
| Craft | 4/5 | Hard cuts are purposeful, exposure and camera grammar are continuous, and the only large wrapper motion supports the pressure beat. Motion is intentionally minimal rather than technically showy. |
| Sound | 4/5 | Original sound-led structure is synchronized, dynamic and delivery-safe at −14.5 LUFS / −1.9 dBTP. Score held at 4 because review is metric/visual rather than auditory. |
| Creativity & taste | 4/5 | The “quiet city / physically loud burger” contradiction is memorable and governs picture, pacing, copy and mix; the food-photography grammar itself remains legible rather than radically unfamiliar. |

**Stop verdict:** Every criterion is at least 4. Remaining credits would chiefly buy redundant motion variants and could threaten the unusually strong identity hold, so the final cut is locked.
