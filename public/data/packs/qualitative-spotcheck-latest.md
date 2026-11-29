# Qualitative source spot-check — 2026-11-29T20:11:27.523038+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `2248187075`
- Max pages / school: `3`
- Verdicts: pass `0` · warn `6` · fail `0` · fetch_error `1` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **St John and St James CofE Primary School** (`132137`, Hackney) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: democracy (school council), curriculum: Chinese New YearSt Valentine’s Day, curriculum: Remembrance DayAnti-Bullying WeekRoad Safety Week, ethos: Democracy
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — church of england
- **Gayhurst Community School** (`130303`, Hackney) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: geography, enrichment: music, enrichment: choir, enrichment: & choir
- **The Buckinghamshire Primary Pupil Referral Unit** (`136684`, Buckinghamshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: swimming, enrichment: Sport Premium
- **Froxfield Church of England Primary and Pre-School** (`116289`, Hampshire) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **Cherbourg Primary School** (`115887`, Hampshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: music, ethos: vision, ethos: RE, Values & Beliefs, ethos: responsibility
- **St Andrew's Church of England Infant School** (`144330`, Surrey) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: orchestra, curriculum: Articles, ethos: Articles
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our ethos
- **Lift St James the Great** (`138074`, Kent) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — behaviour: BEAT Eating DisordersVisit, behaviour: Beyond WordsVisit, behaviour: Bipolar UKVisit, behaviour: ChildlineVisit
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our mission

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
