# Qualitative source spot-check — 2026-12-13T04:07:39.851901+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `1762852271`
- Max pages / school: `3`
- Verdicts: pass `0` · warn `6` · fail `0` · fetch_error `1` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **Goodrich Community Primary School** (`100790`, Southwark) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **St Paul With St Luke CofE Primary Federation** (`100958`, Tower Hamlets) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: choir, enrichment: Flat, Scale. Degree., enrichment: Tenor and Bass., enrichment: breakfast club
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — church of england, our mission, our values, our vision
- **Thames Valley School** (`139728`, Reading) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — behaviour: Sarah Milne
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our vision
- **King's School, Rochester** (`118948`, Medway) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: mathematics, curriculum: (particularly mathematics, curriculum: chemistry, enrichment: football
- **St Nicholas' Church of England Infants' School and Nursery Class, Wallingford** (`145650`, Oxfordshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Research, enrichment: after-school club, enrichment: music, enrichment: P.E. & Sport Premium
- **St Peter and St Paul Church Primary School** (`125165`, Surrey) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Curriculum Map, curriculum: Non-Fiction, curriculum: Reading Activities, curriculum: Traditional Tales
- **Chawton Church of England Primary School** (`116281`, Hampshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: music, enrichment: PE and Sport Premium, ethos: ethos, ethos: Late? Absent? Sickness?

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
