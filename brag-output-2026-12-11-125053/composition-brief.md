# Hyperframes Composition Brief: FOOTBALL

## Objective
Create a short launch-style brag video for FOOTBALL (20s, landscape 1920x1080).

## Output
- Composition directory: `brag-output-2026-12-11-125053/composition/`
- Rendered video: `brag-output-2026-12-11-125053/brag.mp4`
- Format: landscape — 1920x1080
- Duration: 20s

## Source Material
- Project root: C:\Users\KIIT\Documents\projects\FOOTBALL
- Primary files read: web/static/index.html, web/static/shared.css, web/static/app/index.html, README.md
- Product name: FOOTBALL
- Tagline / strongest claim: "FOOTBALL does not guess, fabricate numbers, or blend simulated data into factual stores." / Hero labels: "Zero unlabeled inference · Immutable played fixtures · Automatic result retirement · Dual factual & simulated modes"
- Key UI or visual moment to recreate: cockpit masthead (brand FOOTBALL, comp switcher WORLD CUP 2026 / CHAMPIONS LEAGUE / LALIGA EA SPORTS, MODE: FACTUAL STORE pill), SIMULATION ENGINE controls (NUMBER OF SIMULATIONS (N), EXECUTE SIMULATION), 5-SIGNAL ENSEMBLE rows.
- Copy that must appear verbatim:
  - WHAT IF YOU PLAYED THE REST OF THE SEASON?
  - The engine simulates futures. It never rewrites the past.
  - 5-SIGNAL ENSEMBLE
  - REFINED ELO
  - MARKET ODDS
  - ROLLING FORM
  - SQUAD VALUE
  - REST DAYS
  - NUMBER OF SIMULATIONS (N)
  - EXECUTE SIMULATION
  - MODE: FACTUAL STORE
  - A million futures. Zero fabricated facts.
  - World Cup 2026 · Champions League 2026/27 · LaLiga 2026/27

## Creative Direction
- Tone preset: cinematic
- Creative direction: Champions League night telemetry — a million futures, one truth rule
- Interpretation: big held type, dramatic reveals; fast counter motion only where text is numeric, all readable lines hold ≥0.8s settled.
- Angle: Treat a serious simulation terminal like a blockbuster trailer — it will simulate a million futures, but refuses to lie about which results already happened. Recreate the real cockpit in dark/gold identity.
- Hook: "WHAT IF YOU PLAYED THE REST OF THE SEASON?" slam + counter starts.
- Outro / punchline: "A million futures. Zero fabricated facts."
- Avoid:
  - Generic SaaS language
  - Abstract filler visuals
  - Unrelated visual redesign

## Visual Identity
- Background: #090D13 (--pitch), surfaces #111827 / #0F151F
- Text: #F8FAFC (--ink-1), muted #94A3B8
- Accent: #E2B86E (--accent gold); factual/live green #10B981; info #38BDF8
- Display font: Sora (fallback system-ui); Body: Manrope; Mono: JetBrains Mono
- Visual references from the project: cockpit masthead, MODE pill, comp switcher pips (#E8590C WC / #0252CD UCL / #D90429 LaLiga), sim progress bar, prob bars.

## Storyboard
Use the storyboard in `brag-output-2026-12-11-125053/brag-plan.md` as the creative contract.
Scene summary:
1. Hook — 3s — WHAT IF YOU PLAYED THE REST OF THE SEASON?
2. Truth rule — 4s — FACTUAL vs SIMULATION badges; "The engine simulates futures. It never rewrites the past."
3. Cockpit/signals — 5s — masthead + comp cycle + 5 signal rows one by one
4. The run — 5s — counter 0→1,000,000, EXECUTE click, pill flip, prob bars (illustrative placeholders)
5. Outro — 3s — FOOTBALL + tagline

## Audio
- Audio role: cinematic support
- Audio arc: steady low bed; sparse machinery SFX; bell payoff + fade on outro
- Music: assets/music/happy-beats-business-moves-vol-12-by-ende-dot-app.mp3 (copy from brag skill assets)
- Music treatment: volume 0.32, fade out last 1.5s (via data-volume constraints / clip end)
- Music cue guidance: bundled preset assets/music/cues vol-12 (109.96 BPM); strong cues 8.74s, 13.11s, 17.47s as ±0.15s hints only
- Audio-reactive treatment: none
- Audio-coupled moments:
  - Scene 3 signal rows — drop sounds (first/last accented)
  - Scene 4 EXECUTE SIMULATION — click; counter ticks sparse
  - Scene 5 outro slam — bell
- SFX selection guidance: Hyperframes chooses exact files from brag skill sfx library (interface/drop_001, interface/click_001, impact/impactBell_heavy_000). Copy chosen files into composition/assets/.
- Exact SFX choice: Hyperframes chooses.
- Audio files: copy chosen music and SFX into `brag-output-2026-12-11-125053/composition/assets/`

## Hyperframes Instructions
Skip storyline/SPEC/REVIEW steps per brag. Use native Hyperframes conventions (data-* timing, GSAP seek-safe timeline). Requirements: show real UI recreation; keep text readable; 20s; music+SFX per above; check gate must pass with zero errors.
