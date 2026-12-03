# Qualitative source spot-check — 2026-12-03T14:49:52.727720+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `1056852977`
- Max pages / school: `3`
- Verdicts: pass `0` · warn `5` · fail `0` · fetch_error `2` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **St Edward's Catholic Primary School** (`101128`, Westminster) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **Avenue Primary School** (`102710`, Newham) — `warn`
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our mission, our values
- **Chidham Parochial Primary School** (`125976`, West Sussex) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **The Hamble School** (`116413`, Hampshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: childcare, curriculum: Course/Apprenticeship of Interest, curriculum: Higher Education Roadmap, curriculum: Technical & Vocational
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our ethos
- **Bridport Primary School** (`142690`, Dorset) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: netball, enrichment: choir, enrichment: rugby, enrichment: tag rugby
- **Emmer Green Primary School** (`109794`, Reading) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: geography, enrichment: orchestra, enrichment: choir
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our mission
- **Ferndown Middle School** (`148163`, Dorset) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: March, April and May, curriculum: Dear Parents and Carers, curriculum: Sarah J Middleton, curriculum: School Crossing Patrol
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — our values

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
