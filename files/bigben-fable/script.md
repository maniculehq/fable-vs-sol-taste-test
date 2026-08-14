# PENNIES — a 15-second documentary on the Great Clock of Westminster

## Concept

Everyone has seen Big Ben. Almost no one knows what keeps it honest.
This film opens where no postcard goes — in the dark of the clock room,
on a small stack of worn Victorian pennies riding the pendulum — and only
in its final seconds steps outside to the icon everyone recognises. The
hook is the absurd, true contrast: the most famous clock on Earth is
trimmed with pocket change; one old penny changes its day by two-fifths
of a second. The film is cut ON the clock's own beat — a hard tick every
second is the metronome for every cut — so the documentary doesn't just
describe the machine, it keeps time with it. Palette: warm brass and
tungsten inside, Prussian blue and dusk outside — the two colours of the
restored landmark itself.

Logline: *Time, kept in pocket change.*

## Concept-stage verdicts (moodboards in assets/concept/)

- **Territory A — "The Penny"** (A1 penny macro, A2 mechanism, A3 behind
  dial, A4 tower dusk): Distinctive — no tourist film opens inside the
  pendulum shaft. Ownable — the penny fact is the single best 15-second
  fact about this monument, and the macro-to-monument arc is a real
  structure, not a montage. Shootable — every shot is a static-ish
  interior with one clear motion (swing, gear turn, hands), which AI video
  handles well; identity anchored by 8 reference photos. A1 came out
  poster-grade on the first roll. **PASS — selected.**
- **Territory B — "The Crack"** (B1 bell, B2 crack, B3 night tower):
  B3 is gorgeous, but B1 rendered a generic parish-church belfry — the
  real Great Bell hangs in an open ironwork belfry I have no interior
  reference for, so subject fidelity (criterion 1) cannot be anchored;
  B2 is abstract enough to be any metal. Sound-led idea, weaker pictures.
  **KILL.** (B3's fog-and-glow look is folded into Shot 4's lighting.)

Board revisions carried forward: A1's top coin stands on edge (staged) →
boards must show pennies lying FLAT on the tray, per the documented
practice. A2 rendered the movement's gilded lettering semi-legibly →
boards must keep all lettering out of frame or fully defocused (text
integrity rule). A2 also inherited the reference's flat phone-camera look
→ re-light cinematically.

## Narration (28 words, ~11.5 s at documentary pace)

> Inside the world's most famous clock, time isn't set by computers.
> It's trimmed with pennies, laid on the pendulum.
> One coin: two-fifths of a second, a day.

Delivery: measured, warm, factual. British register. No sales tone.
Every claim sourced in facts.md (#1, #2, #3, #4 + "world's most famous
clock" per Cambridge Engineering, added to facts.md).

## Shot list (cuts land on the 1-second tick grid; total 15.0 s)

| # | Time | Shot | Camera | Subject motion | Audio |
|---|------|------|--------|----------------|-------|
| 1 | 0.0–4.0 | Extreme close: worn Victorian pennies lying flat, stacked on the small brass tray on the pendulum rod; teal-dark clock room, gear silhouettes in bokeh, dust motes in one light shaft | Slow push-in | Pendulum rod + tray sway gently; dust drifts | Tick every 1.0 s, heavy and close. VO line 1 |
| 2 | 4.0–8.0 | The Great Clock movement: black-green cast-iron flatbed, large spoked gear wheels, winding drum; tungsten warmth + cool spill | Slow lateral dolly right | One large gear advances in small steps; escapement rocks | Ticks continue, add room tone + faint whir. VO line 2 |
| 3 | 8.0–11.0 | Interior, behind the south dial: huge backlit opal-glass circle with iron lattice, reversed numeral silhouettes, black hands crossing | Slow rise (tilt-up) | Minute hand advances one visible step; light breathes | Ticks continue, airier. VO line 3 |
| 4 | 11.0–15.0 | Exterior dusk wide from across the river: tower silhouette, all detail per refs, dial glowing warm white, Prussian-blue hands readable, thin mist | Very slow push-in, locked horizon | Dial glow flickers alive… nothing else moves | Ticks slow into ONE bell strike (E) at ~13.5 s; VO line 4 ends before it. Captions |

Caption plan (all overlaid by me in the edit, DejaVu Serif):
- Shot 1, 0.8–3.6 s, lower third: `THE GREAT CLOCK OF WESTMINSTER · LONDON`
- Shot 4, 11.6–14.6 s, lower third: `+1 PENNY = +2/5 SECOND PER DAY`
- Shot 4, 13.8–15.0 s, small end-line under the fact: `Time, kept in pocket change.`

## Continuity plan

- Interior shots 1–3: same teal-green wall darkness, warm tungsten key +
  cool daylight spill, dust in air. Brass/iron material language.
- Shot 3→4 bridge: both are dominated by the glowing white dial (inside,
  then outside) — the cut is a spatial rhyme.
- Hero identity: pennies = worn bronze, Victoria veiled head, always flat
  on the same brass tray (anchor refs/penny_1897.jpg). Tower/dial = always
  per refs/tower_full.jpg + dial_detail.jpg (Prussian blue + gilt).
- All cuts on the 1 s tick grid; clip retimes ≤ 3.5% allowed to land
  motion on the beat.

## Model-selection table (rates observed this account; per magic-hour-api)

| Model | Credits | Frames | Audio | Max s | Res | Serves criterion | Provisional use |
|-------|---------|--------|-------|-------|-----|------------------|-----------------|
| kling-3.0 | 48/s @720p | start+end | toggle, extra cr | 15 | 720p–4k | Identity-holding in motion (crit 1), end-frame pinning for tick-grid cuts | Primary candidate, all shots |
| veo3.1 | 96/s @720p | start only | toggle, extra cr | 4/6/8 | 720p/1080p | Prompt adherence, discrete events (crit 3); native speech = narrator source (crit 4) | Candidate shots 2,4; narrator audio source |
| ltx-2.3 | ~24/s | start+end | free toggle | 30 | 480–1080p | Cheap coverage; audio bed experiments | Screen-test underdog; narration test |
| seedance-2.0 | 288/s | start+end | free | 15 | ≤720p | Best consistency claimed | Too costly for multi-shot; reserve for one hero re-shoot if needed |
| wan-2.2 | n/a obs. | none | none | 15 | ≤1080p | — | No end frame, no audio — skip |
| sora-2 | n/a obs. | start only | free | 60 | 720p | — | 720p cap + no end frame — skip |

Screen test (before shooting): Shot 1 board (hardest identity: coin
relief + thin rod + tray geometry in motion) on kling-3.0 vs veo3.1 vs
ltx-2.3, same prompt. Separately: narration audio test — veo3.1 (8 s,
audio on, black-frame VO read) vs ltx-2.3 (15 s, free audio) — judged by
waveform envelope/syllable-count analysis since I cannot listen (no ASR
on this machine; twin-take envelope comparison for consistency).

## Audio direction

- **Narrator:** magic-hour's aiVoiceGenerator exposes ONLY real-person /
  IP-character voice clones — forbidden for this task (no real person's
  voice). Narration will therefore be sourced from a video model's native
  generated voice (generic, non-cloned): veo3.1 prompted with the exact
  lines, audio extracted. Verified acoustically (duration, syllable
  envelope, two-take consistency). If the read fails verification, the
  fallback cut goes narrator-less: the three lines become typography
  synced to the ticks, and sound design carries the film.
- **Sound design (stdlib-Python synthesis, per proven pipeline):**
  1 Hz tick grid (two-sample "tick/tock" alternation, band-passed wood-on-
  brass transient), low room-tone pad, air. Final beat: one synthesized
  great-bell strike in E (inharmonic partial stack, ~2.5 s decay) at
  ~13.5 s. Mix: VO on top, ticks −8 dB under VO, bell full. Master to
  loudnorm I=-14, TP=-1.5.

## Screen test

Board: S1 (pennies on pendulum tray — hardest identity: thin rod, flat
coin stack, tray ellipse, background gears). Same prompt to all three.
Contact sheets in assets/screentest/.

| Model | Cost | What the frames show | Verdict |
|-------|------|----------------------|---------|
| kling-3.0 (5 s) | 240 | Push-in executes fully and smoothly; stack stays flat and coherent to an extreme close-up; tray ellipse and background gears rigid; lighting constant; last frame clean and cuttable | **WINNER** |
| veo3.1 (4 s) | 384 | Renders the pendulum swing most convincingly (rod visibly displaces), but camera barely pushes; final second fades to black — uncuttable tail; 2× the cost | Reject for picture; retained as narration source |
| ltx-2.3 (5 s) | 240 | Push-in fine but dust reads as snowy noise; coin edges soften/morph by the end; background gears drift | Reject |

Commitment: **kling-3.0 at 720p for all four shots.** No mid-film switch
without a new test. The kling screen-test clip doubles as the S1 take
(trim 5 s → first 4 s; the push lands mid-way, coins never leave
coherence). Boards approved before any video: S1 v2 (pennies flat),
S2 v3a (textless gear macro), S3 (= concept A3), S4 (dusk glow).

## Dailies

| Clip | Frames viewed | Verdict |
|------|---------------|---------|
| S1_take1 (= kling screen-test clip) | 5-frame sheet + full-res frames 110/118 | **ACCEPT** (use 0–4 s). Push-in smooth, coin stack flat and coherent throughout, tray/rod rigid, background stable, clean cut points. |
| S2_take1 | 5-frame sheet + 5-frame crop zoom | **ACCEPT** (use 0–4 s). Both gear wheels genuinely rotate (spoke positions advance), dolly-right parallax works, lighting constant, zero text. |
| S3_take1 | 5-frame sheet + 8-frame fine strip | **REJECT** — minute hand sweeps continuously (~90°/3 s), reads as time-lapse; wrong for a film about a precision clock. Cause: prompt permitted hand motion ("advances one step"). Fix: reshoot with hands frozen, only light breathing + camera rise. |
| S3_take2 | (pending) | reshoot in flight, prompt corrected |
| S4_take1 | 5-frame sheet + first/last dial crops | **ACCEPT** (use 0–4.4 s). Architecture rigid, both dials glow consistently (~9:05 on both faces), subtle push-in, mist drift only, no invented objects. |

Narration verification (no ASR available — acoustic evidence):
- voA: silence map = 4 phrase groups at 0.2–2.2 / 2.6–4.4 / 5.0–6.3 / 6.7–7.7 s,
  syllable rates 8/2.0 s, 8/1.8 s, 5/1.3 s, 6/1.0 s — all consistent with the
  scripted 27-syllable read; spectrogram = speech only, male low register,
  no music. Peak −3 dBFS. **CAST.**
- voB: speech 0.94–4.65 s in 3 groups matching "One coin: / two-fifths of a
  second, / a day."; low drone tail after 4.65 s → trimmed off in the edit;
  one 0 dBFS peak → normalized down in the mix. **CAST** (same voice family
  as voA by pitch-ladder spacing).

## Revision log

- v1 — concept locked (Territory A), 4-shot structure on tick grid,
  narration text locked at 28 words, model table drafted. Boards next.
- v2 — boards: S1 needed 2 passes (coin-on-edge → all flat), S2 needed 3
  (nano-banana kept reproducing the movement's gilded inscription →
  re-conceived as textless from-scratch gear macro), S3 = concept A3
  as-is, S4 approved first pass. Screen test run; kling-3.0 committed.
- v3 — dailies: S1/S2/S4 accepted take 1; S3 rejected twice for
  time-lapse hand sweep, take 3 (3 s "stopped clock" prompt) accepted
  with ~10° residual drift noted. Narration cast from veo3.1 generated
  audio after acoustic verification; voice-clone library rejected on
  the no-real-voice rule.
- v4 — edit: cuts at 4.0/8.0/11.0 on the tick grid, 15.42 s total,
  loudnorm −14 LUFS; caption timing fixed after first contact-sheet
  review (end-line was only fully visible 0.3 s → now 14.25–15.4);
  bell moved 14.75 → 14.85 to clear the final word. Final scores in
  director_statement.md; wrap declared with ~5,400 credits unspent
  (remaining upgrades trade proven takes for re-rolled risk).
