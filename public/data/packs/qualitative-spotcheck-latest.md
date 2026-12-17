# Qualitative source spot-check — 2026-12-17T17:49:15.852994+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `877159782`
- Max pages / school: `3`
- Verdicts: pass `1` · warn `5` · fail `0` · fetch_error `1` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **TLC The Learning Centre** (`136228`, Bromley) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: mathematics, curriculum: computing, curriculum: of mathematics, curriculum: core subjects of mathematics
- **Ibstock Place School** (`101064`, Wandsworth) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: Cambiata, enrichment: Songwriting Club, enrichment: Sutherland Sextet, ethos: excellence
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our values
- **Dartford Science & Technology College** (`118785`, Kent) — `pass`
- **Holne Chase Primary School** (`148229`, Milton Keynes) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: piece of music (intro, enrichment: dance, send: Arbor App, send: DoJo Rewards
- **St Joseph's Catholic Primary School, Christchurch** (`113848`, Bournemouth, Christchurch and Poole) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: computing, curriculum: in computing lessons, curriculum: music, curriculum: geography
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — catholic, our vision
- **Chichester Free School** (`139668`, West Sussex) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **Portfields Primary School** (`152573`, Milton Keynes) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Performance Data, enrichment: Trips & Visits, ethos: british values, ethos: Strengthen

## Notes

- Live fetch; polite rate limit
- Automated checks approximate the human fidelity bar; ethos underclaim and PDF-only evidence still need human review (never auto-learned).
- Sample capped at 21 (requested path stays O(sample) as corpus grows).

## Feedback path

- Digest: `public/data/packs/qualitative-spotcheck-latest.{json,md}`
- Safe chrome/PDF learnings auto-integrate → `output/learned-qa-patterns.json` → quality loop apply (same day when GHA dispatches)
- Human-gated candidates: `output/spotcheck-human-gated-candidates.jsonl` → `npm run qa:human-flags -- --jsonl …` then `npm run loop:qualitative-quality`
- Ethos underclaim / unsupported offerings stay digest-only (never auto-learn)
- Failures are **fidelity signals** for extractor / QA polish — not a hard Pages deploy gate unless `--strict` is set on the loop.
