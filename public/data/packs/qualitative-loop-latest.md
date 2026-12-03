# Qualitative capture loop

- Ran at: `2026-12-03T08:55:32.268842+00:00`
- Ingest policy / phase: `auto` / `se_tail`
- Scope: `parallel`
- LA: `Milton Keynes, Oxfordshire, Slough`
- Index: `public/data/packs/milton-keynes/schools-index.json`
- Remaining with website (pre-capture): `1`
- Batch limit (per stream): `60`
- Sidecar records before → after: `8031` → `8034`
- Parallel streams: `3`
- Synthesize provider: `none`
- QA provider: `none`
- QA reviewed / changed: `16` / `0`
- Learned terms: `500`
- Learned QA phrases: `0`
- Dry run: `False`

## Streams

- `Milton Keynes`: status=ok added=1 remaining=1 index=`public/data/packs/milton-keynes/schools-index.json`
- `Oxfordshire`: status=ok added=1 remaining=1 index=`public/data/packs/oxfordshire/schools-index.json`
- `Slough`: status=ok added=1 remaining=1 index=`public/data/packs/slough/schools-index.json`

## Notes

- Hydrated working sidecar from 8031 published URN shards (prior=0 → 8031).
- Ingest policy=auto phase=se_tail (non-London remaining=3, London remaining=0, pending London packs=0).
- Stream preferred=Hampshire exhausted (remaining=0); advanced to Milton Keynes (remaining=1).
- Stream preferred=Dorset exhausted (remaining=0); advanced to Oxfordshire (remaining=1).
- Stream preferred=East Sussex exhausted (remaining=0); advanced to Slough (remaining=1).
- Enriched schoolWebsite from GIAS (seed + ready packs).
- Stream LA=Milton Keynes index=public/data/packs/milton-keynes/schools-index.json remainingWithWebsite=1.
- Stream LA=Oxfordshire index=public/data/packs/oxfordshire/schools-index.json remainingWithWebsite=1.
- Stream LA=Slough index=public/data/packs/slough/schools-index.json remainingWithWebsite=1.
- Running 3 capture streams in parallel (limit 60 each).
- Merged 3 partial sidecar(s) → 8034 records (union size 8034).
- Captured batch (sidecar 8031 → 8034); learned terms now 501.
- Merged sidecar into 3 schools-index file(s).
- Selective synth provider=none; learned terms after citation merge=500.
- QA provider=none: reviewed 16, changed 0, learned phrases +0.
