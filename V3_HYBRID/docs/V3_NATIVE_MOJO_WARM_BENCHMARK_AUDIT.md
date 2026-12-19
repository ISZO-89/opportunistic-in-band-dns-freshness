# Native-Mojo warm-Joiner evidence — corrected, 2026-12-16

The three logs below are copied byte-for-byte from `V3_COMPLETE_ALL_BENCHMARKS_20261031.zip` (SHA-256 `44c2f6e83f2466f24b34f111d909acfb63d0b852807d1fc0880d28576fcfa51f`). They were not part of the 160-file V3 public working copy; these are **supplementary publication evidence**, not alterations to the frozen Chromium implementation or canonical lifecycle evidence.

The first `BENCH_REQUEST_TO_LIVE_US` observation in each run is the initial cold Observer and is excluded when calculating **Joiner** medians. Measurement scope: local browser request-to-LIVE; it is **not** complete navigation or site render timing.

| Additional Joiners | Broker HITs | Origin verify PASS | Median Joiner request-to-LIVE |
|---:|---:|---:|---:|
| 5 | 5 | 5 | 2.987 ms |
| 10 | 10 | 10 | 3.619 ms |
| 20 | 20 | 20 | 3.622 ms |

Source log identities:

- N=5: `evidence/v3/native-mojo-warm-joiners/n5/browser.log` ← `benchmark/results/matched-b2-concurrency-n5/20260915T181223Z/browser.log`; SHA-256 `5f16ffb47b6c66c515faa46820bc437c3262a65b2d70065263152f8167b57d75`.
- N=10: `evidence/v3/native-mojo-warm-joiners/n10/browser.log` ← `benchmark/results/matched-b2-concurrency-n10/20260915T181233Z/browser.log`; SHA-256 `78affd3dfe77117147c2d880801e78137ff1a16f0eb6e06e5ad84f8a0c1c4489`.
- N=20: `evidence/v3/native-mojo-warm-joiners/n20/browser.log` ← `benchmark/results/matched-b2-concurrency-n20/20260915T181245Z/browser.log`; SHA-256 `b093f3121ff0926ab836c0336e6cf1fa182ad82e6fb96b202ca97ecc09670b2d`.

**Scope clarification:** The `CURRENT_SCALE` cases recorded on 2026-10-31 in a different experimental binary have no Broker HITs and are **not** warm Broker tests. The older `v0.2/A4b` 6.600 ms versus 5.900 ms comparison does not benchmark the final V3 Chromium implementation. Refer to the source files and README for qualified comparisons.
