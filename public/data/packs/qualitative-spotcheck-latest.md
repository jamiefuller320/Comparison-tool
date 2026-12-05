# Qualitative source spot-check — 2026-12-05T20:07:48.960297+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `1599299034`
- Max pages / school: `3`
- Verdicts: pass `1` · warn `6` · fail `0` · fetch_error `0` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **Ickburgh School** (`100312`, Hackney) — `warn`
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — rights respecting
- **Park Hill Junior School** (`144382`, Croydon) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Phonics, Reading and Writing, curriculum: Reading Tips, curriculum: Reading for Pleasure, curriculum: Sooper Books
- **Ark Blacklands Primary Academy** (`141021`, East Sussex) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: computing, curriculum: Hunderwasser, curriculum: Jackson Pollock, curriculum: Larson, Zao Wou-Ki
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — jewish, our mission
- **Monkston Primary School** (`144137`, Milton Keynes) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — enrichment: Income-based Jobseeker’s Allowance, enrichment: Income-related Employment and Support Allowance, enrichment: football, enrichment: include cooking
- **The Ridgeway School** (`141843`, Surrey) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Engagement, curriculum: High Expectations, ethos: Facilities, ethos: Leadership Team
- **Bishopswood Junior School** (`116013`, Hampshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — send: SEN and Inclusion, community: Bramley CofE Primary School, community: Silchester CofE Primary School, community: Whitewater CofE Primary School
- **Courtlands Independent Special School** (`149890`, West Sussex) — `pass`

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
