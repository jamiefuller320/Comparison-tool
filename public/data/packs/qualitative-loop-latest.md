# Qualitative capture loop

- Ran at: `2026-12-09T22:20:33.730363+00:00`
- Ingest policy / phase: `auto` / `maintenance`
- Scope: `parallel`
- LA: `Bracknell Forest, Gloucestershire, Oxfordshire`
- Index: `public/data/packs/bracknell-forest/schools-index.json`
- Remaining with website (pre-capture): `1`
- Batch limit (per stream): `15`
- Sidecar records before → after: `8036` → `8039`
- Parallel streams: `3`
- Synthesize provider: `none`
- QA provider: `none`
- QA reviewed / changed: `16` / `1`
- Learned terms: `500`
- Learned QA phrases: `0`
- Dry run: `False`

## Streams

- `Bracknell Forest`: status=ok added=1 remaining=1 index=`public/data/packs/bracknell-forest/schools-index.json`
- `Gloucestershire`: status=ok added=1 remaining=1 index=`public/data/packs/gloucestershire/schools-index.json`
- `Oxfordshire`: status=ok added=1 remaining=1 index=`public/data/packs/oxfordshire/schools-index.json`

## Notes

- Hydrated working sidecar from 8036 published URN shards (prior=0 → 8036).
- Ingest policy=auto phase=maintenance (non-London remaining=0, London remaining=0, pending London packs=0).
- Maintenance phase: core region website ingest complete — prioritise stale re-screens, qualitative-quality-loop, and pack-quality / selective Cursor polish; expand into adjacent LAs only when ready packs exist and maintenance budgets allow (see PROGRESSIVE_NATIONAL_PACK_BUILD_ORDER).
- Stream preferred=Hampshire exhausted (remaining=0); no replacement LA with website work.
- Stream preferred=Lambeth exhausted (remaining=0); no replacement LA with website work.
- Stream preferred=Tower Hamlets exhausted (remaining=0); no replacement LA with website work.
- Enriched schoolWebsite from GIAS (seed + ready packs).
- Stream preferred=Hampshire exhausted (remaining=0); advanced to Bracknell Forest (remaining=1).
- Stream preferred=Lambeth exhausted (remaining=0); advanced to Gloucestershire (remaining=1).
- Stream preferred=Tower Hamlets exhausted (remaining=0); advanced to Oxfordshire (remaining=1).
- Stream LA=Bracknell Forest index=public/data/packs/bracknell-forest/schools-index.json remainingWithWebsite=1.
- Stream LA=Gloucestershire index=public/data/packs/gloucestershire/schools-index.json remainingWithWebsite=1.
- Stream LA=Oxfordshire index=public/data/packs/oxfordshire/schools-index.json remainingWithWebsite=1.
- Running 3 capture streams in parallel (limit 15 each).
- Merged 3 partial sidecar(s) → 8039 records (union size 8039).
- Captured batch (sidecar 8036 → 8039); learned terms now 500.
- Merged sidecar into 3 schools-index file(s).
- Selective synth provider=none; learned terms after citation merge=500.
- QA provider=none: reviewed 16, changed 1, learned phrases +0.
- Re-merged affected schools-index files after QA fixes.
