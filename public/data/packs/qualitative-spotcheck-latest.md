# Qualitative source spot-check — 2026-12-19T16:46:40.116511+00:00

- Mode: `spotcheck`
- Sample size: `7` (requested `7`)
- Seed: `3472391041`
- Max pages / school: `3`
- Verdicts: pass `2` · warn `4` · fail `0` · fetch_error `1` · skip `0`
- Automated fail bar: chrome / PDF junk in offerings, or overclaim with chrome-heavy cells
- Learning candidates written: `0` (auto `0` · gated `0`)
- Auto-learned into learned store: `False`
- Quality apply requested: `False`

## Schools

- **Leigh Stationers' Academy** (`141309`, Greenwich) — `fetch_error`
  - `warn` `fetch_failed`: Could not fetch live school pages for source comparison
- **Caterham High School** (`102849`, Redbridge) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: Alcohol and Drugs, curriculum: Announcements, curriculum: Bereavement, curriculum: Counselling
- **Fordway Centre** (`148123`, Surrey) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: geography, curriculum: including geography, ethos: Democracy, send: Late/Absence Procedures
- **The Annex School House** (`135198`, Kent) — `pass`
- **Springfield Primary School** (`140350`, Surrey) — `pass`
- **St Augustine of Canterbury Catholic Primary School** (`118779`, Medway) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: music, curriculum: draw to music, curriculum: music in 3-time, curriculum: computing
- **Brookmead School** (`110518`, Buckinghamshire) — `warn`
  - `warn` `unsupported_offerings`: Offerings not clearly supported by fetched live page text (may be PDF-only evidence — human check) — curriculum: mathematics
  - `warn` `possible_underclaim` [ethos]: Live pages show distinctive ethos/mission language weakly reflected in product ethos/behaviour cells — jewish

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
