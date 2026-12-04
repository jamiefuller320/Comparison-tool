# Qualitative source spot-check — 2026-12-04T20:32:17.693953+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `3909907426`
- Max pages / school: `3`
- Verdicts: pass `0` · warn `4` · fail `0` · fetch_error `3` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **The Rosary Catholic Primary School** (`135261`, Hounslow) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: chess, ethos: Caritas Ambassador Project, ethos: Dignity of Workers, ethos: Solidarity & Peace
- **St Augustines Federated Schools: CofE Primary School** (`101125`, Westminster) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **Beachborough School** (`110550`, Buckinghamshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: drama, community: Brain Tumour Research, community: Lumos Ukraine Appeal, community: St Augustine’s Church, Westbury
- **The Howard School** (`141466`, Medway) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: basketball, curriculum: tennis, enrichment: football, enrichment: cricket
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — rights respecting
- **St Crispin's School** (`145286`, Wokingham) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **Stephenson Academy** (`138253`, Milton Keynes) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: chemistry, curriculum: quantitative chemistry, curriculum: mathematics, curriculum: Teamwork
- **Leigh Academy Hundred of Hoo** (`137119`, Medway) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison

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
