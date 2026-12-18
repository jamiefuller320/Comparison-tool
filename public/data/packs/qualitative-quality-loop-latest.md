# Qualitative quality loop — 2026-12-18T16:08:58.914230+00:00

- Mode: `apply`
- Provider: `none`
- Limit / min-score: `250` / `1.5`
- Records: `8040`
- Suspects before → after: `35` → `35`
- QA reviewed / changed: `35` / `0`
- Findings applied: `0`
- Learned phrases added: `0`
- Merged to index: `False`
- Apply trigger: `periodic ceiling: last full apply 7.5d ago (>= 7d)`

- Corpus sweep: `phrase fingerprint unchanged`
- Chrome offerings removed: `0` across `0` schools (0 shards scanned)

## Top flag counts (before)

- `cms_chrome`: 14
- `admissions`: 13
- `high_score_thin_signals`: 4
- `implausible_offerings`: 4

## Notes

- Rebalanced learned QA phrases: active=900 candidates=2000.
- Learning fingerprint: {'phraseHash': 'c1cab978c0b2fcec967e', 'phraseCount': 900, 'candidateCount': 2000, 'eventCount': 11860, 'updatedAt': '2026-12-18', 'chromeDenylistCount': 9}
- Apply decision: periodic ceiling: last full apply 7.5d ago (>= 7d)
- Corpus sweep decision: phrase fingerprint unchanged
- Hydrated working sidecar from 8040 published URN shards (prior=0 → 8040).
- Before: 35 suspects across 8040 records.
- Reviewed top 35 suspect(s); provider=none.
- No schools changed — merge skipped.
- After: 35 suspects across 8040 records.
- Updated output/learned-qa-apply-state.json
