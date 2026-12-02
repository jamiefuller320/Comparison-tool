# Qualitative capture loop

- Ran at: `2026-12-02T04:21:08.268112+00:00`
- Ingest policy / phase: `auto` / `se_tail`
- Scope: `parallel`
- LA: `Camden, Kent, Merton`
- Index: `public/data/packs/kent/schools-index.json`
- Remaining with website (pre-capture): `2`
- Batch limit (per stream): `60`
- Sidecar records before → after: `8027` → `8031`
- Parallel streams: `3`
- Synthesize provider: `none`
- QA provider: `none`
- QA reviewed / changed: `16` / `1`
- Learned terms: `500`
- Learned QA phrases: `0`
- Dry run: `False`

## Streams

- `Camden`: status=ok added=1 remaining=1 index=`public/data/packs/camden/schools-index.json`
- `Kent`: status=ok added=2 remaining=2 index=`public/data/packs/kent/schools-index.json`
- `Merton`: status=ok added=1 remaining=1 index=`public/data/packs/merton/schools-index.json`

## Notes

- Hydrated working sidecar from 8027 published URN shards (prior=0 → 8027).
- Ingest policy=auto phase=se_tail (non-London remaining=5, London remaining=1, pending London packs=0).
- Stream preferred=Hampshire exhausted (remaining=0); advanced to Kent (remaining=2).
- Stream preferred=Dorset exhausted (remaining=0); advanced to Merton (remaining=1).
- Stream preferred=East Sussex exhausted (remaining=0); advanced to Milton Keynes (remaining=1).
- Enriched schoolWebsite from GIAS (seed + ready packs).
- Stream preferred=Dorset exhausted (remaining=0); advanced to Camden (remaining=1).
- Stream preferred=East Sussex exhausted (remaining=0); advanced to Merton (remaining=1).
- Stream LA=Kent index=public/data/packs/kent/schools-index.json remainingWithWebsite=2.
- Stream LA=Camden index=public/data/packs/camden/schools-index.json remainingWithWebsite=1.
- Stream LA=Merton index=public/data/packs/merton/schools-index.json remainingWithWebsite=1.
- Running 3 capture streams in parallel (limit 60 each).
- Merged 3 partial sidecar(s) → 8031 records (union size 8031).
- Captured batch (sidecar 8027 → 8031); learned terms now 502.
- Merged sidecar into 3 schools-index file(s).
- Selective synth provider=none; learned terms after citation merge=500.
- QA provider=none: reviewed 16, changed 1, learned phrases +0.
- Re-merged affected schools-index files after QA fixes.
