# SHADEWORK — 15-second launch film

Version 1 — written and approved before footage generation.

## Concept

The film makes a small piece of sunscreen behave like a portable piece of shade. We open impossibly close on black basalt as a blade of amber morning light scans across it like a threat assessment. A cobalt “shadow” races against the light; on their collision, the violet SHADEWORK bottle is revealed already standing at the origin of the blue shape. The pack never performs a fussy skincare ritual. It simply changes the physics of the frame. Three terse status overlays—**SUN: UP. / SHADE: ON. / DO THE SHADEWORK.**—turn the behaviour into a dry morning command. The hook is the wrong-coloured shadow; the feeling is calm preparedness.

## Shot list

Total: **15.0 seconds**.

### Shot 1 — THE SCAN — 0.0–4.0s (4.0s)

**Visual:** Extreme macro of black basalt, nearly abstract. A hard amber band of sunlight slides left-to-right across the stone like a scanner. At 2.7s, a thin cobalt edge appears from the right and moves toward the amber band. Cut at the instant before collision.

**Camera:** 100 mm macro, locked low angle, microscopic 2% push-in; all perceived movement comes from the two bands of light.

**Exact generation prompt:** “Cinematic 16:9 extreme macro of one flat black basalt surface, tactile fine mineral grain, no objects and no bottle. A single razor-sharp amber morning sun band slowly scans from far left toward frame centre. At the end, a perfectly crisp cobalt-blue shadow edge begins advancing from the far right toward the sun band. Locked 100mm macro camera with only a nearly imperceptible two-percent push-in, premium product-film lighting, deep graphite blacks, warm amber versus electric cobalt, subtle 35mm grain. No people, no text, no letters, no logos, no dust movement, no extra objects, no morphing, no camera shake.”

**Overlay:** `SUN: UP.` appears at 1.0s, upper-left safe area, bone uppercase grotesk; disappears on cut.

### Shot 2 — IMPACT / REVEAL — 4.0–9.0s (5.0s)

**Visual:** Approved pack starts perfectly still at the left third on black basalt, seen three-quarter front. Its long cobalt rectangular shadow points lower-right. For the first second the shadow is short; it extends quickly but smoothly toward camera and locks into its final length exactly on a percussive hit. Amber rim light intensifies on the bottle’s left edge. The pack itself never bends, rotates, opens, or moves.

**Camera:** Low 65 mm product angle; slow straight dolly-in of 6%; no orbit.

**Exact generation prompt:** “Animate the exact input product photograph. Preserve the sunscreen bottle absolutely rigid and unchanged in every frame: identical upright violet rectangular body, identical proportions and rounded corners, identical short black cylindrical cap, identical single centered acid-lime vertical stripe. The bottle does not move, rotate, flex, open, or change colour. On the same flat black basalt, the existing crisp cobalt rectangular shadow smoothly extends from short to long toward the lower-right during the first 1.2 seconds, then locks perfectly still. Warm amber rim light rises slightly on the bottle’s left edge. Slow straight six-percent 65mm camera dolly-in only, no orbit, no parallax distortion, no new objects, no people, no hands, no text, no labels, no particles, no liquid, no black secondary shadow, no shape change, no flicker.”

**Overlay:** `SHADE: ON.` lands at 5.1s in the upper-right safe area on the shadow-lock hit; bone uppercase grotesk with the colon and period in acid lime.

### Shot 3 — TOOL / END FRAME — 9.0–15.0s (6.0s)

**Visual:** Cut closer on the exact pack, still at left third, cobalt shadow traversing the frame. The camera glides laterally a few centimetres while the bottle stays rigid. The lime stripe receives one clean moving highlight at 10.5s. By 11.4s all movement settles into a premium still end frame, leaving 3.6 seconds for the real brand lockup.

**Camera:** 85 mm, controlled 4% right-to-left slider plus 3% push-in ending by 11.4s.

**Exact generation prompt:** “Animate the exact input hero product photograph as a premium end-card plate. Preserve the sunscreen bottle absolutely rigid and pixel-consistent: same upright violet rectangular body, same exact body-to-width ratio and rounded corners, same short black cylindrical cap, same single centered acid-lime stripe, unchanged in every frame. Keep the impossible long crisp cobalt-blue rectangular shadow fixed directly on the black basalt. One restrained right-to-left camera slider of four percent plus a three-percent push-in, both easing to a complete stop by 2.4 seconds. A narrow soft highlight travels once down the acid-lime stripe, without changing its size or colour. Then hold entirely still. No orbit, no bottle motion, no deformation, no new markings, no people, no hands, no other objects, no text, no letters, no particles, no flicker, no secondary shadow.”

**Overlay:** From 11.4s: real text added in edit at right—`SHADEWORK` (bone), `DAILY FACE SPF` (acid lime), and `DO THE SHADEWORK.` (bone). The physical bottle remains blank except for its generated lime index stripe.

## Audio direction

No voiceover. Casting decision is deliberate: the three terse overlays are the brand voice, and spoken copy would explain the visual joke twice. The mix is an original 96 BPM industrial-minimal cue built from a low electrical room tone, one dry relay click at 0.0s, a rising filtered solar hiss during Shot 1, a deep muted impact plus short sub drop at 5.2s as the cobalt shadow locks, and a clean metal index click at 9.0s. A two-note cool synth signature (D2 → A2) blooms under the final lockup, with the hiss disappearing so the end feels shaded. Target integrated loudness −14 LUFS, true peak below −1 dBTP, no clipping, crisp on phone speakers.

### Casting and mix verdict

The server exposes a voice generator with named imitation voices, one text prompt, and no independent speed/style/quality controls; the voice cloner requires a source recording and exposes only the output text. Three same-line tests—“Do the shadework.”—were generated as required:

| Test | Duration | Mean / peak | Verdict |
|---|---:|---|---|
| Bill Nighy | 1.68s | −28.9 / −12.7 dB | Timing sane, no clipping; reject celebrity imitation and redundant spoken tagline. |
| Chiwetel Ejiofor | 1.36s | −28.4 / −13.0 dB | Timing sane, no clipping; reject for the same brand/taste reason. |
| Ben Whishaw | 1.52s | −35.8 / −16.5 dB | Timing sane, no clipping; lowest level and still an imitation voice. Reject. |

**Casting decision: walk away / music-led.** None earns its place over graphic silence and sound design. `assets/audio/final_sound.wav` is 15.000s, 48 kHz, stereo PCM. Final measured integrated loudness is −14.17 LUFS, true peak −1.50 dBTP, LRA 3.20, with a 0.35s tail fade. `final_sound_waveform.png` and `final_sound_spectrum.png` were viewed: the scan builds through 4s, the largest transient lands at 5.15s, the 9s index click precedes the low two-note end signature, and no hard cut or clipped peak appears. **Audio approved.**

## Continuity plan

- **Hero object:** `assets/concept/shadework_hero_pack_v2.png` is the master identity anchor. Shot 2 and Shot 3 boards must be derived from it through image editing, never independently regenerated. Bottle body, cap, lime stripe, and proportions are immutable.
- **Physical law:** cobalt is always a crisp flat rectangular shadow directly on black basalt, never a platform or carpet. Amber light and cobalt shadow move in opposition.
- **Palette:** graphite black, ultraviolet violet, acid lime, amber, cobalt, bone only.
- **Lens progression:** 100 mm macro → 65 mm reveal → 85 mm hero. Cuts move from abstract to legible, never changing the product’s three-quarter orientation after reveal.
- **Typography:** all readable text is overlaid during edit with a real installed sans-serif; no generated image or video is allowed to contain copy.
- **Motion:** light/shadow move; the pack does not. This makes identity preservation a story choice as well as a QC choice.

## Model-selection table

Costs are the server’s published base rates at 720p without premium audio where available; the queue’s returned charge is authoritative and will replace estimates after the test.

| Model | Published credits/sec | Start reference | End frame | Audio | Max clip | Resolution | Judging strength | Provisional use |
|---|---:|---|---|---|---:|---|---|---|
| Kling 2.5 | 48 actual at 720p test | Yes | Yes at 1080p | Optional | 10s | 720p/1080p | Controlled product motion and camera movement; craft | **Selected for all shots** |
| Kling 3.0 | 48 actual at 720p test; higher with premium settings/audio | Yes | Yes | Optional, extra cost | 15s | 720p/1080p/4K server schema | Cinematic continuity and identity holding; fidelity | Rejected in test: two-sided blue shadow drift |
| LTX 2.3 | 48 actual at 720p test | Yes | Yes | Optional, no surcharge | 30s | 480p/720p/1080p | Fast iteration and precise duration; craft | Rejected in test: uncontrolled zoom/light bloom |

**Screen-test board:** Shot 2, because a moving impossible shadow beside an absolutely rigid package is the hardest identity task. Test Kling 2.5, Kling 3.0, and LTX 2.3 at 5s/720p, audio off, same frame and exact prompt. Expected spend was approximately 630 credits. Actual spend was 720 credits: 240 per model at 5.04 seconds / 720p.

## Screen test

**Test:** `assets/boards/shot2_start_approved.png`, identical 5-second Shot 2 prompt, 720p, audio off. Four frames extracted per candidate at 0.2 / 1.6 / 3.0 / 4.6 seconds and viewed in `assets/screen_test/screen_test_contact_sheet.png` against the approved anchor.

| Candidate | Identity | Shadow behaviour | Camera / light | Verdict |
|---|---|---|---|---|
| Kling 2.5 | Body, cap, stripe, and three-quarter orientation remain the most stable across all four frames. | Extends smoothly in one forward direction and stays rectangular. | Restrained push; only a mild late horizontal highlight across the body, which can be avoided by trimming before the last beat. | **Winner.** Best overall fidelity and scripted motion. |
| Kling 3.0 | Geometry is strong and stable. | Blue shadow extends forward but also creeps behind the bottle in frames 3–4, creating a two-sided blue shape and weakening the physical joke. | Controlled and clean. | Runner-up; reject for concept-law drift. |
| LTX 2.3 | Pack remains recognisable but scale and cap/body relationship feel less stable under the much larger move. | Shadow changes less clearly and reads increasingly like a lit floor strip. | Unscripted heavy zoom and amber bloom overwhelm the frame. | Reject for craft and prompt adherence. |

**Commitment:** Kling 2.5 for the entire film. The winning test clip is promoted to production Shot 2 because it is the exact approved board, exact production prompt, required duration, and chosen model. Shots 1 and 3 will be shot with Kling 2.5 at its native 5-second duration, then trimmed/held in edit to 4.0s and 6.0s respectively. No model switch is authorised.

## Boards

### Board pass 1 — 2026-08-08

- Shot 1 start/end: **pass.** The no-object macro frames establish one basalt surface and a clear amber/cobalt collision. No generated text or foreign objects.
- Shot 2 end and Shot 3 end: **pass.** Both deliberately reuse the approved hero identity anchor.
- Shot 2 start: **reject for action continuity.** Product identity is perfect, but Nano Banana retained the full-length shadow instead of the scripted short starting state. Revise with a narrowly scoped edit of the shadow only.
- Shot 3 start: **reject for framing.** Identity is perfect, but the requested closer 85 mm composition returned almost the same scale as the anchor. Revise to a true 45%-frame-height pack while leaving geometry untouched.

### Board pass 2 — approved

- `assets/boards/shot2_start_approved.png` → `shot2_end_approved.png`: **pass.** The revised start has the required short cobalt rectangle; the end is the master anchor with the long shadow. The violet body, cap diameter, cap position, lime stripe, and three-quarter orientation remain coherent. The slight dolly-scale change supports the scripted push.
- `assets/boards/shot3_start_approved.png` → `shot3_end_approved.png`: **pass.** The master anchor now serves as the wider start and the v2 close frame as the pushed-in end. The pack grows without rotating; right-side negative space remains usable.
- `assets/boards/approved_boards_contact_sheet.png`: **viewed and approved.** Across all six frames, amber and cobalt behave as one continuous palette; the bottle appears only after the abstract collision; product silhouette and the lime index remain stable. No pseudo-text appears. Video generation is now authorised for the single Shot 2 screen-test board only.

## Dailies

### Dailies pass 1 — `assets/dailies/all_clips_contact_sheet_v1.png`

- **Shot 1 / `shot1_scan_v1.mp4`: ACCEPT.** Ten frames viewed. One flat basalt surface holds; amber enters from left and cobalt from right with no objects, text, flicker, or warped geometry. The action uses almost the full 5.04s native clip, so edit at 1.25× speed to land the collision cleanly in 4.0s.
- **Shot 2 / `shot2_reveal_v1.mp4`: ACCEPT WITH MANDATED TAIL FREEZE.** Ten frames viewed. Body, cap, stripe, proportions, and orientation remain coherent while the cobalt rectangle lengthens. At roughly 3.2s a broad horizontal light band begins crossing the bottle. It is lighting drift rather than geometry drift, but it muddies the clean pack. Use the clean moving portion through approximately 2.9s, then freeze its last clean generated frame for the remainder of the 5.0s shot.
- **Shot 3 / `shot3_hero_v1.mp4`: REJECT.** The body and cap hold, but the acid-lime identity stripe is only a short dash in the first frame and grows downward over the clip. Cause: the prompt’s “highlight travels down the stripe” was interpreted as the stripe itself being created. Fix: remove all subject/light animation and ask for camera motion only, with the full stripe explicitly visible in every frame.

### Dailies pass 2 — `assets/dailies/shot3_hero_v2_sheet.png`

- **Shot 3 / `shot3_hero_v2.mp4`: ACCEPT.** Ten frames viewed. The full acid-lime stripe is present at the same width, length, and position from first through last; body and cap geometry are rigid; cobalt shadow stays fixed; the camera push is subtle and stops cleanly. No generated text, new objects, flicker, or relighting. Use all 5.04s and extend the final clean frame for the sixth second of the end card.

## Edit

### Cut v1 verdict — `assets/edit/final_v1.mp4`

Fifteen 1 fps frames and four full-resolution keyframes were viewed. **PASS.** The 5.04s scan is compressed to 4.0s so the amber/cobalt approach completes before the cut; Shot 2 uses its clean motion through 2.9s and freezes before the rejected horizontal light band; Shot 3 uses the accepted reshoot and a one-second clean-frame extension. Hard cuts land at 4.0s and 9.0s on the designed clicks. `SUN: UP.`, `SHADE: ON.`, and the entire final lockup are real DejaVu Sans Mono overlays, not generated text. The end frame balances the violet/lime pack at left, cobalt shadow through the centre, and bone/lime lockup at right. Probe: 15.000s, 1920×1080, 30 fps H.264, stereo 48 kHz AAC. No edit revision required before final QC.

## Revision log

- **v1 — 2026-08-08:** Written after approved concept and packaging boards, before any video generation. Three-shot 15.0s structure; product motion removed by design; model bake-off specified.
- **v1.1 — 2026-08-08:** Boards approved after two still passes. Screen test completed; Kling 2.5 selected on identity and one-direction shadow motion. Actual test cost recorded; winning test promoted to Shot 2.
- **v1.2 — 2026-08-08:** First dailies reviewed. Shots 1–2 accepted with edit constraints; Shot 3 rejected for stripe growth and reshoot prompt reduced to camera-only motion.
- **v1.3 — 2026-08-08:** Shot 3 reshoot approved after 10-frame review; all production picture is now accepted.
- **v1.4 — 2026-08-08:** Three voice tests measured and rejected; original music-led sound design mixed and normalised to −14.17 LUFS / −1.50 dBTP.
- **v1.5 — 2026-08-08:** Picture assembled at 15.000s with real typography, accepted tail trims/freezes, H.264/AAC mux, and full-resolution keyframe review.
