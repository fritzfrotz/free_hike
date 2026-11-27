# Decision Ledger

Technical, load-bearing decisions, with their reasons. Format:
decision / optimizing-for / traded-away / premises / reasons. Reversible
decisions don't get nodes; one-way doors do. Predictions and their
results are kept outside the repo; DL-001 to DL-004 keep theirs as
history. Reversals are recorded before patching.
Prefix convention: DL-### = decision ledger, D### = tracker debt.

## DL-001 · Methodology v2.1 (2026-09-09)
- Optimizing for: decision ownership, review integrity, defensible architecture.
- Traded away: review overhead on load-bearing diffs.
- Premise: v0.1 scope small enough to absorb it.
- Prediction (author, primary): ~80% slowdown; ~10 defects caught by review by 2026-09-22.
- Prediction (Claude, second opinion): <=10% slowdown; >=1 real defect caught by review that v1 would have shipped.
- Wrong if: ship date at risk from review overhead, or reviews rubber-stamped.
- Checkpoint: 2026-09-22. Verdict (2026-09-23): inconclusive — W37–W38 not method data (operator ill). The re-score set for 2026-10-07 did not take place. Verdict (2026-11-03, operator): net positive; v2.1 stays, no revert to v1. Final verdict: to follow a defect search; none recorded as of 2026-11-27. On 2026-11-27 the method became v3.

## DL-002 · Map-first re-scope for v0.1 (2026-08-21)
- Optimizing for: credibility of the core claim (the phone compiles its own map).
- Traded away: a routing demo in v0.1. Routing gated behind ship.
- Premise: half-baked map + half-baked routing loses to one solid map.
- Prediction: v0.1 ships on time with zero routing code in the demo path; test_graph.tar server path removed rather than fixed.
- Wrong if: the demo feels incomplete to a stranger without routing.
- Checkpoint: 2026-10-20.

## DL-003 · Portugal demo region from a public extract mirror (2026-09-10)
- Optimizing for: a compile long enough that kill-survival and airplane mode mean something.
- Traded away: the trivially fast Innsbruck-fixture demo; ingestion now depends on a third-party mirror's uptime and layout.
- Demo region: Portugal (Geofabrik extract, `europe/portugal-latest.osm.pbf`). Demo area: Lisbon / Sintra / Arrábida. Innsbruck test fixtures unchanged. (Amended 2026-09-10: originally Tirol via download.openstreetmap.fr; the Range/MD5/state-file verification recorded for that mirror does not carry over and must be re-run against Geofabrik before the first fetch.)
- Premise: the Geofabrik Portugal extract is served with Range support and a published checksum, and is small enough to fit the on-device storage preflight while large enough to outlast a single foreground session.
- Prediction (operator): breaks at scale — Android kills the compile before finish.
- Prediction (Claude): Pass 1 at Portugal scale stays under the 50 MB dirty-heap posture (mmap + redb are out-of-core by design); the first on-device break is the terrain phase integration, not memory.
- Wrong if: Pass 1 at Portugal scale breaks the 50 MB posture on the Samsung.
- Fallback if wrong: pre-clipped Lisbon–Sintra–Setúbal box on a static host, same fetch mechanism, one URL change (Option C of the 2026-09-10 sovereignty audit).
- Checkpoint: first Portugal-scale on-device run. Verdict: ___

## Backlog (to backfill in finish-line Phase 3)
Valhalla over GraphHopper · redb · FlatGeobuf · on-device compile over server tiles · 50MB dirty-heap ceiling (out-of-core) · checkpointed resume · OPFS · PMTiles output · terrain real-or-cut

## DL-004 · Cut real terrain from v0.1; delete the placeholder (2026-09-16)
- Optimizing for: an honest demo by 2026-09-28 with zero slack.
- Traded away: hillshade/contours on the demo map; the real terrain path (4–6 chunks incl. a DEFLATE dependency gate, per the 2026-09-15 inventory).
- Premises: the thesis is compile-on-device, and terrain isn't the server's job; the real path is deferred, not dead — stretch candidate ranked ahead of routing, decided when Phases 1–3 close.
- Scope of the closing chunk: delete the simulated Terrain block loop from the job engine (`demPath = null` is the only path, not a skip; the terrain crate stays in the tree, unused by jobs), map style tolerates an absent terrain archive, AND the D6 Rust belt (`to_job_spec` refuses a `pbf_path` without a verified sidecar). Chunk plan: P-SOV.C3 (LOOPLOG).
- Prediction (operator): "I expect the terrain cut to be one small chunk; wrong if Code stops at the checkpoint-semantics gate or it needs a second chunk." (Recorded with the chunk already including the belt.)
- Prediction (Claude, second opinion): one chunk at the proposed budget; the engine deletion and the belt are mechanical, the risk is the map style — wrong if "no terrain archive" needs more than removing the terrain/hillshade/contour wiring from MapView (i.e. the style JSON itself has to fork).
- Checkpoint: when P-SOV.C3 closes. Verdict: ___

## DL-005 · v0.1 ships zoom 14 only, stated honestly (2026-10-14)
- Decision (operator): the v0.1 map is street level only — zoom-14 tiles, overzoom above, no zoom-out below 14. The job spec, the picker label and the native defaults say 14–14; the README says so. Closes D012.
- Optimizing for: a shipped claim that matches the archive, four working days before the tag.
- Traded away: zoom-out in v0.1; an overview of the compiled region.
- Reasons: the engine has never built a tile below 14 — the z5–14 range predates Pass 3 (2026-07-13 vs 2026-07-14) and nothing on a device ever consumed it; coarse zooms are a new feature under the v0.1 scope rule (map compile, serverless, one region, airplane-mode verified; new features out); the P9.C9 view clamp (2026-10-12) already settles the demo view at the archive's zoom and bounds.
- Next: coarse zooms are the first post-ship engine item — lower-zoom rows written inside Pass 3 per way, filtered per zoom; first step a measurement run (rows, bytes and time per zoom on the Portugal extract). Tracked in Base Camp, not in the repo.

## DL-006 · Version 0.1.0 is versionCode 100 (2026-10-15)
- Decision (operator): `versionCode = major*10000 + minor*100 + patch`; v0.1 ships as versionName 0.1.0, versionCode 100 (`android/app/build.gradle`). Debug and release builds share the pair; a build is told apart by its SHA-256 and signing certificate in the LOOPLOG build-identity block.
- Optimizing for: a code any APK can be traced back to by arithmetic, increasing with every release.
- Traded away: build numbers inside a version (two builds of 0.1.0 carry the same code); minor and patch cap at 99.
- Context: release signing with the operator's key from P10.C1 on (LOOPLOG). The earlier debug installs (versionCode 1, debug key) cannot be updated in place by a release build: different signer.
