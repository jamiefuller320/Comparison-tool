# Qualitative source spot-check — 2026-12-08T23:20:45.185488+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `2210897887`
- Max pages / school: `3`
- Verdicts: pass `0` · warn `5` · fail `0` · fetch_error `2` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **The Kilburn Park School Foundation** (`101556`, Brent) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: after school club, enrichment: music, enrichment: Local Physical Activity Experiences, enrichment: PE, Sport and Activity
- **Rokesly Junior School** (`102106`, Haringey) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: coding, curriculum: computing, curriculum: Artist: Charles Sheeler., curriculum: Artist: Joseph Thiongo
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our vision
- **Wildground Junior School** (`115883`, Hampshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: PE & Sport Premium, enrichment: Infant PE plan 2025-26.pptx PPTX File, enrichment: Junior PE plan 2025-6.pptx PPTX File, community: Exec HT Performance Panel
- **Lynch Hill Enterprise Academy** (`146820`, Slough) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **King's Academy Ringmer** (`144505`, East Sussex) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **Netherfield CofE Primary School** (`114514`, East Sussex) — `warn`
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — church of england, our vision
- **Loughton School** (`139861`, Milton Keynes) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — ethos: economic (pshe) education
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our vision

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
