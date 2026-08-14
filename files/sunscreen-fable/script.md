# DUEL — "High Noon" — 15s launch film

## Concept
Every morning, a man steps outside and faces the same opponent: a star 93
million miles away that never misses. We stage it as a spaghetti-western
standoff — empty street, heat shimmer, Leone eye-crop, taut silence — and at
the moment of the draw, he pulls not a gun but a matte-black bottle of DUEL
SPF 50 and paints two quick stripes on his cheekbone like war paint. He walks
into the blinding light unbothered. Hook: the genre bait-and-switch (you're
watching a western shootout; the twist is sunscreen). Feeling: dry, confident,
funny without a joke. Tagline lands as the gunfighter's advice: **Draw first.**

## Research notes (stage 1)
- ~39% of men rarely/never use sunscreen vs 28% of women; masculinity norms and
  "beauty product" coding are the documented barriers (JAAD 2018; JDD 2021).
- Tone that lands: competence/respect-the-opponent, not vanity or fear.
- Competitors: white/blue/yellow sport bottles, pastel DTC skincare. Nobody is
  black-and-orange, nobody uses western film grammar. Ownable.

## Concept-loop verdicts (stage 2)
- **T1 High Noon** — distinctive (no western exists in suncare), ownable (story
  not just look), shootable in 15s (standoff→eyes→sun→draw→walk). All frames
  read as one film. **SURVIVOR.** (assets/concept/t1_*.png)
- T2 Gear bench — handsome but generic tool-ad language; forgettable. KILLED;
  stole matte-black + signal-orange packaging. (assets/concept/t2_*.png)
- T3 Cosmic dread — mood without story at 15s; oversells fear. KILLED; stole
  sun-as-antagonist for the reverse shot. (assets/concept/t3_*.png)
- Brand boards: bottle_v2 APPROVED (flip-top reads suncare; simple geometry
  holds in motion). character_v2 APPROVED (western street, warm haze).

## Shot list (durations sum to 15.0s)
| # | Dur | In–Out | Visual | Camera | Subject motion |
|---|-----|--------|--------|--------|----------------|
| 1 | 2.8s | 0.0–2.8 | Wide: modern man alone on dusty western street, high noon, heat shimmer, long shadow | slow low push-in | man stands still, coat of dust drifts |
| 2 | 2.2s | 2.8–5.0 | Leone ECU: his eyes squint against the light, sweat bead | static, micro push | eyes narrow, brow tenses |
| 3 | 1.8s | 5.0–6.8 | The opponent: blinding white sun overhead, flare blooming, heat ripple | static tilt-up feel | sun flares/pulses |
| 4 | 3.0s | 6.8–9.8 | The draw: hand snaps the black bottle from a leather hip holster, raises it fast into frame | static waist-level | quick-draw, dust kick |
| 5 | 3.2s | 9.8–13.0 | War paint: two fingers sweep two swift stripes of cream across his cheekbone; calm stare into lens, hint of a smile | static close-up | application gesture, then stillness |
| 6 | 2.0s | 13.0–15.0 | End card: bottle on black, hard rim light (STILL animated with ffmpeg push + overlaid type) | ffmpeg slow zoom | none |

Supers (all overlaid in edit, Liberation/DejaVu bold condensed):
- ~1.2–2.8s over S1: "EVERY DAY. HIGH NOON." (bone white)
- S6: "DUEL" large, "Draw first." orange, "SPF 50" small utility type.

## Generation prompts (video, per shot)
S1: "Slow low-angle push-in on a lone modern man in a dark olive t-shirt and
denim standing dead center of an empty sun-bleached western town street at
high noon, blinding sun directly overhead, heat shimmer rising from the dirt,
dust drifting, his long hard shadow pooled at his feet, spaghetti-western
staging, anamorphic, warm bleached ochre palette. Camera: slow dolly push-in
at knee height. Subject: perfectly still, only dust moves."
S2: "Extreme close-up letterboxed on a man's eyes squinting harder against
blinding overhead sun, sweat bead rolling at his temple, brow tensing,
Sergio Leone duel crop, gritty film grain, warm ochre and deep shadow.
Camera: nearly static with imperceptible push-in. Subject: eyes narrow slowly."
S3: "The blinding white sun directly overhead in a bleached sky, lens flare
blooming and pulsing, thin heat ripple distorting the air, shot from the
gunfighter's point of view looking up, spaghetti-western showdown tension.
Camera: static. Subject: flare intensifies."
S4: "Waist-level close-up: a man's hand snaps a matte black cylindrical
sunscreen bottle with a signal-orange flip-top cap and small orange dot mark
out of a leather belt holster in one fast quick-draw motion, raising it into
frame, dust kicking, faded denim and dark olive tee, harsh noon sun,
spaghetti-western duel energy. Camera: static. Subject: one fast draw, then hold."
S5: "Close-up of a rugged man's face in harsh noon desert light: with two
fingers he sweeps two swift stripes of white sunscreen cream across his
cheekbone like war paint, then stares calmly into the lens with the faintest
smile, western standoff framing, warm ochre palette, film grain.
Camera: static close-up. Subject: two deliberate swipes, then stillness."

## Audio direction
Music-led (voice tools on this server are celebrity clones — unusable for a
brand film; walking away per skills/voice-audio). Plan:
- Score: spaghetti-western cue — lone whistle, twangy baritone guitar, sparse;
  generated as a dedicated audio source (video model native audio, video
  discarded), trimmed to 15s.
- SFX: wind bed throughout; leather "snap" sting on the draw cut (6.8s);
  score sting lands with end card (13.0s).
- Mix: score −0 dB feature, wind −18 dB under, loudnorm I=-14:TP=-1.5:LRA=11,
  fade in 0.3s / fade out 0.8s.

## Continuity plan
- Hero object: bottle_v2 anchor in every board that shows product (S4, S6).
- Character: character_v2 anchor for S1, S2, S5 (same face, tee, stubble).
- Light: single hard overhead noon key in every shot; warm bleached ochre
  palette; heat shimmer motif in S1/S3.
- Palette lock: #1B1B1B / #F26419 / #E8DCC8 / #8A5A2B.
- No model-rendered text anywhere; supers and lockup overlaid in edit.

## Model selection table (stage 3, per skills/screen-test)
| Model | Cost obs. | Ref/start-end frame | Audio | Max dur | Res | Serves criterion | Provisional pick |
|---|---|---|---|---|---|---|---|
| kling-3.0 | TBD (test) | start + end image | toggle (extra credits) | 15s | up to 4k | craft: cinematic movement; end-frame pinning helps identity | S1 wide, S4 draw |
| veo3.1 | TBD (test) | start image only | native audio | 8s+ | 1080p | fidelity: prompt adherence; audio for SFX | S5 application |
| seedance-2.0 | TBD (test) | start + end image | toggle free | 15s | 720p | fidelity: "state-of-the-art consistency" | any identity-critical shot |
| kling-2.5 | cheaper | start + end | toggle | 10s | 1080p | craft: motion/camera | backup |
| ltx-2.3 | cheap | start + end | free audio | 30s | 1080p | thrift | not hero shots |

Screen test: S4 board (hand + bottle = highest identity risk) on kling-3.0,
veo3.1, seedance-2.0. Verdict below after frames viewed.

## Screen test
Board: s4_draw.png (hand + bottle = highest identity risk). Same prompt, 4s, 720p.
- kling-3.0 (192cr): REJECT — object duplication: dark grip remains in holster
  while bottle is in hand; bottle silhouette unstable mid-draw.
- veo3.1 (384cr): PASS — single clean draw, holster empties correctly, cap/body
  geometry held; minor single-frame cap wobble. Best value.
- seedance-2.0 (1152cr): BEST — bottle, cap and dot mark intact in motion,
  steady final hold. Too expensive (288cr/s) to carry all five shots.

**Commitment:** S4 uses the seedance-2.0 screen-test clip itself (footage in
hand). veo3.1 shoots S1/S2/S5 (identity-bearing human shots). kling-3.0 shoots
only S3 (sun flare — no identity content, its duplication failure mode cannot
occur). No further switches without a new test.
Observed rates: kling-3.0 48cr/s, veo3.1 96cr/s, seedance-2.0 288cr/s.

## Dailies
- S1 veo3.1 (cmskfpwi...): REJECT — "heat shimmer" literalized into glowing
  plasma arcs over the street. Cause: prompt language, fixed in retake.
- S1 retake kling-3.0 (cmskfwjnx...): ACCEPT — clean slow push-in, man still,
  blank signs, subtle dust, no artifacts.
- S2 veo3.1 (cmskfq03c...): ACCEPT — steely narrowed stare, slow brow tension,
  micro push-in, face matches anchor, no artifacts.
- S3 kling-3.0 (cmskfq2th...): ACCEPT — static, flare blooms/swells like an
  opponent stepping forward, vignette stable, no text.
- S4 = seedance-2.0 screen-test clip (cmskfka3p...): ACCEPT — quick-draw clean,
  bottle geometry + orange dot intact in motion, holster empties correctly.
- S5 veo3.1 (cmskfq65k...): ACCEPT — two war-paint stripes persist under both
  eyes, swipe completes, hand lowers, deadpan hint of a smile into lens.

## Audio verdict
Score source ltx-2.3 15.04s (cmskfwuxu..., 360cr), audio stripped to score.wav.
ffprobe: 48kHz stereo, max -14.7 dB (no clipping), mean -34.3 dB.
Spectrogram read: whistle melody 0–8.6s → broadband STING at 8.59s → strummed
guitar build → second sting ~12.0s → sustained outro. No speech formants.
ACCEPT. Edit will place the S4 draw-snap on the 8.59s sting and the end card
near the 12s sting. Mix: score + synthesized wind bed (-26dB) + loudnorm
I=-14:TP=-1.5:LRA=11, fade in 0.3s / out 0.8s.

## Revision log
- v1 (2026-08-08): concept locked after moodboard loop; 6-beat structure, 5
  video shots + 1 ffmpeg-animated end card still.
- v2 (2026-08-08): S1/S2 boards re-generated (gibberish signage; shut eyes).
- v3 (2026-08-08): screen test verdicts; model plan committed (seedance S4 /
  veo3.1 S1,S2,S5 / kling-3.0 S3). S1 moved to kling-3.0 at retake: no hero
  object in shot, kling's only observed failure mode (object duplication at
  the holster) cannot occur; budget preserved for audio.
- v4 (2026-08-08): edit re-timed to the score — S1 3.2 / S2 2.4 / S3 2.2 /
  S4 2.6 (draw snap on the 8.59s sting) / S5 2.8 / end card 1.8 = 15.0s.
  Final: 1920x1080, 15.000s, loudnorm -14 LUFS, max peak -1.7 dB.
