# Qualitative source spot-check — 2026-12-12T05:32:25.463353+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `530764555`
- Max pages / school: `3`
- Verdicts: pass `0` · warn `6` · fail `0` · fetch_error `1` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **City Junior School** (`149158`, Camden) — `warn`
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our values
- **Ormiston Queensmill Academy** (`147793`, Hammersmith and Fulham) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — ethos: british values, ethos: ethos, ethos: smsc, send: Attendance Lead Neeta Singh Neeta.singh@oqma.co.uk
- **West Park CofE Primary (Controlled) School** (`126016`, West Sussex) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: gymnastics, enrichment: dance, enrichment: sequences in gymnastics, send: Absence and Attendance
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our vision
- **Sandwell Learning Centre** (`148112`, Oxfordshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: citizenship, curriculum: APPENDICES, curriculum: ASSOCIATED FORMS, curriculum: IMPLEMENTATION
- **South Stoke Primary School** (`123039`, Oxfordshire) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Early Reading & Phonics, enrichment: geography, enrichment: after school club, enrichment: after-school club
- **Milton-on-Stour Church of England Primary School** (`150216`, Dorset) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: geography, enrichment: music, send: Autism Society UK, send: Dorset County Council and SEND
- **Burghclere Primary School** (`115868`, Hampshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: dance, enrichment: drama, ethos: vision, ethos: inclusive
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our ethos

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
