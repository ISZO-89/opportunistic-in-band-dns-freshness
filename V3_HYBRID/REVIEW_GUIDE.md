# V3 Hybrid — Start here for technical review

**Author:** Marc Nicolai Fronemann  
**Status:** Published experimental Chromium proof of concept (core frozen 2026-10-31; release v0.3.0 on 2026-12-16).

## Problem, approach, demonstrated scope

**Problem.** A browser can have ongoing authenticated application traffic while DNS-derived service state evolves. Periodic DNS refresh and separate update subscriptions do not necessarily use that existing traffic.

**Approach.** Retain DNS/DNSSEC for bootstrap, root of trust, recovery, and fallback. Carry signed, versioned service-state assertions on actual authenticated Origin application responses. Share scoped candidates through a browser-owned Shared Freshness Broker. A new Joiner starts with **NOTHING** and must independently validate a signed response from the **actual Origin** before gaining local authority; the Broker is never itself an authority oracle. Only an authenticated Primary Observer advances shared CURRENT, with Standby failover, short Grace, bounded candidate Retention, and root-bounded Classic fallback. **No periodic Origin polling or separate network freshness subscription is required.**

**Observed evidence.** The four published canonical lifecycle/boundary tests passed under the documented local lab conditions. Native-Mojo warm Joiners recorded Broker HIT and Origin verification for **5/5, 10/10, and 20/20** Joiners, with request-to-LIVE median **2.987 ms, 3.619 ms, and 3.622 ms**, respectively. These are **not** page navigation timings or matched V3-vs-warm-DNS performance measurements; they demonstrate the implemented admission path, not production readiness or a universal speed advantage.

## Read the evidence

- **[Architecture and lifecycle overview](README.md)** — six-step design, trust boundaries, test results.
- **[Security invariants — I1–I15](docs/V3_SECURITY_INVARIANTS.md)** — copied from the frozen v0.3.0 publication archive.
- **[Native-Mojo warm-Joiner benchmark audit](docs/V3_NATIVE_MOJO_WARM_BENCHMARK_AUDIT.md)** — source-log provenance and corrected measurement scope.
- **[Full frozen V3 implementation and evidence ZIP](https://github.com/ISZO-89/opportunistic-in-band-dns-freshness/releases/tag/v0.3.0)** — authoritative package containing patch, full technical report, raw evidence, scripts, hashes and source freeze.

Within the downloaded complete V3 ZIP, open the top-level directory `v3-hybrid-public-release-working-20261031/`. **Its `README.md` is a rights map, not the technical introduction.** Use these exact relative paths instead:

| Research task | Path *inside the complete release ZIP* |
| --- | --- |
| Read full technical report (including section 15, Reproduction) | `docs/V3_TECHNICAL_REPORT.md` |
| Read 15 security invariants | `docs/V3_SECURITY_INVARIANTS.md` |
| Read warm-Joiner audit | `docs/V3_NATIVE_MOJO_WARM_BENCHMARK_AUDIT.md` |
| Inspect complete frozen Chromium patch | `implementation/chromium-freshness-v3.patch` |
| Check Chromium base, build flags and patch SHA | `implementation/chromium-base-revision.txt`, `implementation/chromium-build-args.gn`, `implementation/chromium-freshness-v3.patch.sha256` |
| Review four canonical lifecycle test records | `evidence/v3/{grace-reattach,retained-origin-revalidation,retention-expiry,root-not-after}/` |
| Review original warm-Joiner browser logs | `evidence/v3/native-mojo-warm-joiners/{n5,n10,n20}/browser.log` |
| Inspect reproduction scripts | `reproduction/v3/` |
| Verify release-file integrity | `PUBLIC_RELEASE_SHA256SUMS`, `FREEZE-MANIFEST.json` |

After extracting the ZIP and changing into `v3-hybrid-public-release-working-20261031/`, `sha256sum -c PUBLIC_RELEASE_SHA256SUMS` verifies the 165 listed package files. The pinned Chromium base revision is `782af9cb30a53f54487e5d2e44738645a8ec457c`; the patch SHA-256 is `417606d09b8555a57152e8cc5a94f68d2e738f25448947577e173b46a4b44c4c`.

## Reproduction boundary

The frozen publication includes code, test scripts and captured evidence. It does **not** contain a self-contained, turnkey copy of the complete original `dns-service-sync-lab` infrastructure, including all required local images/configuration and historical private signing keys. Rebuilding the entire experiment independently requires recreating these prerequisites and generating **fresh test-only keys**. This distinction does not prevent code review or inspection of the provided frozen evidence.

Original V3 material is all rights reserved; Chromium and third-party parts remain under their respective upstream licenses. See [V3 rights](RIGHTS-AND-LICENSE.md). The published archive, its patch and original test records are unchanged by this navigation guide.
