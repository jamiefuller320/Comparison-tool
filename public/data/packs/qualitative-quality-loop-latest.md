# Qualitative quality loop — 2027-01-01T18:13:23.225184+00:00

- Mode: `apply`
- Provider: `none`
- Limit / min-score: `250` / `1.5`
- Records: `8041`
- Suspects before → after: `37` → `35`
- QA reviewed / changed: `37` / `2`
- Findings applied: `2`
- Learned phrases added: `0`
- Merged to index: `True`
- Apply trigger: `periodic ceiling: last full apply 7.0d ago (>= 7d)`

- Corpus sweep: `phrase fingerprint unchanged`
- Chrome offerings removed: `0` across `0` schools (0 shards scanned)

## Top flag counts (before)

- `cms_chrome`: 14
- `admissions`: 13
- `high_score_thin_signals`: 4
- `implausible_offerings`: 4
- `chrome`: 2

## Notes

- Rebalanced learned QA phrases: active=900 candidates=2000.
- Learning fingerprint: {'phraseHash': 'c1cab978c0b2fcec967e', 'phraseCount': 900, 'candidateCount': 2000, 'eventCount': 11862, 'updatedAt': '2027-01-01', 'chromeDenylistCount': 9}
- Apply decision: periodic ceiling: last full apply 7.0d ago (>= 7d)
- Corpus sweep decision: phrase fingerprint unchanged
- Hydrated working sidecar from 8041 published URN shards (prior=0 → 8041).
- Before: 37 suspects across 8041 records.
- Applied QA fixes to 2 school(s) (2 area finding(s)).
- Learned 0 new junk phrase(s) (store size 900).
- Reviewed top 37 suspect(s); provider=none.
- Merged cleaned sidecar into 57 schools-index file(s).
- After: 35 suspects across 8041 records.
- Updated output/learned-qa-apply-state.json
