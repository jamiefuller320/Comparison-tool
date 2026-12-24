# Qualitative source spot-check — 2026-12-24T18:31:03.600351+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `4029431062`
- Max pages / school: `3`
- Verdicts: pass `1` · warn `6` · fail `0` · fetch_error `0` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **Cranford Park Academy** (`138613`, Hillingdon) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: swimming, enrichment: PE and Sport Premium, enrichment: PE and Sports Grant Expenditure 2025-26pdf, enrichment: Sports Grant Statementpdf
- **The Minster Junior School** (`149113`, Croydon) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: celebrated further in pshe
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — church of england
- **The Iffley Academy** (`139312`, Oxfordshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: after school club, enrichment: music, enrichment: bespoke services such as art therapy, enrichment: music therapy
- **Thorpe CofE Aided Primary School** (`125174`, Surrey) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: St Ann’s Heath Junior School, curriculum: Trumps Green Infant School, enrichment: swimming, enrichment: supporting swimming activities
- **Carisbrooke Church of England Controlled Primary School** (`118183`, Isle of Wight) — `pass`
- **Coleshill Church of England Infant School** (`110426`, Buckinghamshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: National Curriculum Assessment Results, enrichment: holiday club, enrichment: tennis, enrichment: tennis club
- **Bayside Academy** (`145496`, Bournemouth, Christchurch and Poole) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: computing, curriculum: coding, curriculum: mathematics, behaviour: citizenship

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
