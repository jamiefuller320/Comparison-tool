# Qualitative source spot-check — 2026-12-28T22:11:51.366181+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `2492826054`
- Max pages / school: `3`
- Verdicts: pass `2` · warn `4` · fail `0` · fetch_error `1` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **Unique Academy** (`148190`, Hounslow) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Attendance and Punctuality Expectations, curriculum: Homework and Tapestry, curriculum: Ustadah Sanaa-Reception ClassTeacher, Early, curriculum: Attendance and Punctuality Matter
- **St Aidan's Catholic Primary Academy** (`140295`, Redbridge) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Diary Dates, curriculum: Latest Inspection Reports, curriculum: Pupil Premium and Sports Premium, curriculum: Values
- **Bedgrove Infant School** (`110282`, Buckinghamshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: orchestra, enrichment: dimensions of music: pulse, enrichment: Bossa Nova, Pop Classical.
- **Ifield School** (`119040`, Kent) — `pass`
- **Sandcross Primary School** (`144938`, Surrey) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: swimming, enrichment: choir
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our ethos
- **Sutton Courtenay Church of England Primary School** (`146941`, Oxfordshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: music, enrichment: Parents/Carers
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our ethos, our vision
- **RBWM Alternative Learning Provision** (`131596`, Windsor and Maidenhead) — `pass`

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
