# FERAL BURGER CO. — "APEX" (15s)

## Concept
A burger ad shot as a prestige wildlife documentary. At night, in the city,
the camera stalks the rarest species of them all: The Apex — a double smash
burger — filmed like a predator in its habitat. Hushed, reverent narration
over macro food cinematography: the griddle glowing like a savanna dawn, the
smash as a predator strike, molten cheddar like a slow force of nature. The
hook is the genre transplant — Planet-Earth solemnity applied dead-straight
to a cheeseburger — landing on the reveal: FERAL BURGER CO. Top of the food
chain. Feeling: awe, appetite, and a dry smile.

## Brand
See `brand.md`. Palette: charcoal #141414, ember orange #FF7A1A, deep forest
green #1E3D2F, molten cheddar #F5A623, cream #F2E9DC.

## Hero identity (criterion 1)
THE APEX: sesame-speckled glossy brioche crown, two char-crusted smash
patties, molten sharp cheddar cascading between layers, brioche heel, on
dark slate. NO lettuce/tomato — the stack stays minimal so it can stay
IDENTICAL in every shot. Master anchor: `assets/concept/moodA1_apex_hero.png`.

## Shot list (target 15.0s)

| # | Time | Shot | Camera | Board |
|---|------|------|--------|-------|
| 1 | 0.0–3.5 | HABITAT: night diner kitchen, lone griddle glowing ember, steam drifting sideways like dawn mist | slow push-in toward griddle | board_s1_habitat.png |
| 2 | 3.5–7.0 | THE STRIKE: steel spatula smashes patty, slow-mo sizzle eruption, droplets in air | static macro, subject in slow motion | board_s2_strike.png (= moodA3) |
| 3 | 7.0–10.5 | THE MELT: macro — molten cheddar cascades over char-crusted patty edges of the stacked burger, steam curls | slow top-down-to-side drift / rack focus | board_s3_melt.png |
| 4 | 10.5–15.0 | THE PORTRAIT: The Apex complete on dark slate, steam rising, ember rim light, jungle-dark bokeh | slow push-in; end title overlaid in edit | board_s4_hero.png (= moodA1) |

### Generation prompts (video, per shot)
1. "Slow cinematic push-in toward a dark diner griddle glowing ember orange.
   Thick steam drifts sideways like dawn mist over a savanna. The kitchen is
   nearly black; volumetric warm light. Subject motion: only steam and heat
   shimmer. Camera: slow steady push-in. Light: ember key from griddle, cool
   dark surround. No people, no text."
2. "Extreme slow motion: the steel spatula presses the beef patty onto the
   scorching griddle; sizzling oil droplets erupt and hang in the air, steam
   bursts upward. Camera: locked-off macro, slight slow push. Light: hard
   ember under-light, black background. No hands, no text."
3. "Macro: molten cheddar slowly cascades over the char-crusted edge of a
   stacked double smash burger; steam curls upward. Subject motion: cheese
   flowing slowly, steam. Camera: slow lateral drift with rack focus. Light:
   warm ember key from left, deep green-black bokeh background. No text."
4. "Slow cinematic push-in on the complete double cheeseburger on dark
   slate; steam rises steadily; sesame brioche glistens. Subject motion:
   steam only, burger perfectly still. Camera: slow push-in at burger eye
   level. Light: warm ember rim from right, dark jungle-green bokeh. No text."

## Audio direction
- VO (documentary whisper, unhurried, reverent):
  "Night falls on the city. And a predator stirs.
   Behold... the apex. Few encounter it. None forget it."
  (19 words — documentary pacing with long pauses across 15s)
- Casting shortlist per skills/voice-audio: David Attenborough (nature-doc
  register, the genre itself), Werner Herzog (dry awe, alt), Morgan Freeman
  (warm gravitas, alt). Same test line each; ffprobe; commit to one.
- Bed: native model audio (sizzle, griddle ambience) from video generations
  where supported; ducked 6–9 dB under VO. Final: loudnorm I=-16:TP=-1.5.
- Text overlays (edit only, real text): "FERAL BURGER CO." + "TOP OF THE
  FOOD CHAIN." over shot 4; small "OBSERVED NIGHTLY" super optional.

## Continuity plan
Constant across all shots: near-black surround, single warm ember key,
steam always present, dark green-black bokeh, the identical Apex stack
(anchor = moodA1). Shots 3 and 4 share the burger identity anchors; shots
1 and 2 share griddle/ember language.

## Model selection table (from server schemas)

| Model | Res | Durations | Audio | End-frame | Notes / criterion served |
|-------|-----|-----------|-------|-----------|--------------------------|
| kling-3.0 | 720p/1080p/4k | 3–15s | yes (extra credits) | yes | cinematic camera control → craft |
| veo3.1 | 720p/1080p | 4/6/8s | yes (extra credits) | no | realism + prompt adherence, native SFX → craft/sound |
| seedance-2.0 | 480p/720p | 4–15s | yes (free) | yes (≤720p) | consistency SOTA → fidelity, but 720p max |
| kling-2.5 | 720p/1080p | 5/10s | yes (free) | no | strong motion → strike shot |
| wan-2.2 | ≤1080p | 3–15s | no | no | no audio; bench |
| ltx-2.3 | ≤1080p | 1–30s | yes (free) | yes | cheap iteration; bench |

Provisional pick: kling-3.0 (1080p, flexible durations) vs veo3.1 (realism,
native SFX) vs seedance-2.0 (consistency) — screen test on Shot 4 (hero
push-in; hardest identity hold: full burger in motion).

## Concept verdicts (stage 2)
- Territory A "wildlife doc / apex" — APPROVED: distinctive, ownable, 4-shot
  shootable; all three mood frames hold one palette and one mood; hero frame
  is genuinely crave-worthy. Chosen.
- Territory B "2AM neon" — KILLED: stock AI aesthetic, flat burger, gibberish
  neon text; forgettable.
- Territory C "precision lab" — KILLED: sterile, gibberish gauge text,
  emotionally cold; polished-but-forgettable archetype.

## Screen test
Board: board_s4_hero (full burger in motion = hardest identity hold).
Same prompt, 720p, no audio:
- kling-3.0 (5s, 240cr = 48/s): identity holds across push-in — bun
  geometry, sesame layout, drip shapes stable; steam alive; light constant.
- veo3.1 (4s, 384cr = 96/s): identity also holds; slightly warmer cheese;
  only 4/6/8s durations; 2x price.
- seedance-2.0: ERRORED on false-positive content filter (refunded 1440cr);
  disqualified — unreliable and ~288cr/s.
VERDICT: **kling-3.0** — equal fidelity at half price, 3–15s flexibility,
end-frame support, 1080p headroom. Committed; no mid-film switch.

## Dailies
- shot1_habitat (kling-3.0, 4s, audio): ACCEPT — steam mist drift, ember
  pulse, brief flame lick (wild energy), no text/people.
- shot2_strike (kling-3.0, 4s, audio): ACCEPT — slow-mo droplet eruption,
  patty geometry intact, no hands.
- shot3_melt (kling-3.0, 4s, audio): ACCEPT — cheese flows slowly, steam,
  identity matches anchor (bun, sesame, cheddar, char).
- shot4_hero (kling-3.0 screen-test clip reused, 5s, no audio): ACCEPT —
  push-in, identity perfect, steam; ambience bed added in mix.

## Voice casting (protocol)
Same full line, 3 candidates, ffprobe evidence:
- Attenborough: 8.16s / mean −30.6 dB / max −9.0 dB → doc register IS the
  genre; healthy headroom. **CAST.**
- Freeman: 8.4s / max −1.9 dB (near clipping). Pass.
- Herzog: 7.76s / mean −33.6 dB (buried). Pass.
Delivery: 4 separate phrase files (vo_p1..p4) for exact shot alignment:
p1 2.24s, p2 3.28s, p3 1.76s, p4 3.20s.

## Revision log
- v1 (2026-08-08): initial script after concept lock.
- v2 (2026-08-08): screen test verdict (kling-3.0), dailies all-accept,
  VO cast (Attenborough, 4 phrase files). Shot 4 = reused screen-test clip.
- v3 (2026-08-08): cut v1 reviewed on contact sheet — tagline moved into
  bottom letterbox bar (was low-contrast over cheese), shadows added to
  supers. Cut v2 reviewed — VO gain +3 dB after measuring only ~3 dB
  separation over sizzle bed; final windows measure 4.6–7.7 dB over floor.
  Final: 15.000s, 1280x720, H.264+AAC, loudnorm −14 LUFS, max −1.5 dB.
