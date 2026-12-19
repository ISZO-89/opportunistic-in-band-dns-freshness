# V3 Hybrid — DNSSEC-rooted, demand-coupled service-state freshness

**Author and research concept:** Marc Nicolai Fronemann  
**Status:** Experimental Chromium research prototype; not a standard or production-ready implementation.  
**Core freeze:** 31 October 2026  
**Publication documentation:** 16 December 2026  
**Predecessor:** [V1 v0.1.0](https://github.com/ISZO-89/opportunistic-in-band-dns-freshness/releases/tag/v0.1.0), [DOI 10.5281/zenodo.22120931](https://doi.org/10.5281/zenodo.22120931).

> **For technical reviewers:** [Start here: V3 review guide](REVIEW_GUIDE.md). Read the [15 security invariants](docs/V3_SECURITY_INVARIANTS.md) and [Native-Mojo benchmark audit](docs/V3_NATIVE_MOJO_WARM_BENCHMARK_AUDIT.md) directly on GitHub. The **full technical report** (`docs/V3_TECHNICAL_REPORT.md`), **complete Chromium patch** and **raw evidence** are inside the [v0.3.0 release archive](https://github.com/ISZO-89/opportunistic-in-band-dns-freshness/releases/tag/v0.3.0), not in this GitHub directory. Within the archive, the top-level `README.md` is the rights map; start with the technical report for an implementation review.


## Core idea

Classic DNS/DNSSEC is retained as **bootstrap, recovery and root of trust**. During genuine authenticated application traffic, the Origin can carry a signed, versioned service-state update. An authorized client verifies and commits the update; a browser-owned Shared Broker makes the current state available across NetworkContexts without becoming an independent source of authority.

The objective is **demand-coupled authenticated service-state reconciliation**: freshness information rides existing traffic instead of requiring a separate DNS update channel for every active service.

This is *not* a replacement for DNS or DNSSEC, and it does not depend on an always-maintained external DNS Push subscription. Internal browser subscriptions to Shared Broker state are a separate mechanism.

## Six-step lifecycle

1. **First Joiner / Classic DNS.** A first consumer performs DNS/DNSSEC discovery and obtains a signed current-state assertion from the actual Origin over authenticated application traffic.
2. **Primary Observer.** After verifying authority, scope, signature, version/digest and validity, the admitted consumer becomes LIVE. The Primary is the only Observer authorized to advance the Broker's shared CURRENT state.
3. **Fresh Joiner.** Every new consumer starts with **NOTHING**: no local authority, CURRENT, Observer or publish right. A Broker HIT provides a full state **candidate**, not authority. The Joiner contacts the actual Origin, verifies its signed response against the candidate, locally commits, then becomes LIVE Observer. Standby Observers do not publish to the Broker.
4. **Primary failure and Grace.** When a Primary disappears, a remaining active Standby takes over immediately (lowest active consumer ID wins). A one-second Grace window begins only when **zero** active Observers remain, allowing the same still-authorized continuity to reattach.
5. **Grace expiry.** The previous authorization/reattachment capability is invalidated. Returning clients start from NOTHING and must pass Broker candidate revalidation or a fresh Classic DNS/DNSSEC bootstrap.
6. **Broker retention and root boundary.** After Grace, state may survive only as a **RETAINED candidate**, for at most the configured Broker retention interval and never beyond the original `root_not_after` without LIVE continuity. Reads do not renew retention. A continuously authorized LIVE Observer may maintain service-state continuity beyond the original root boundary; if all LIVE authority subsequently disappears beyond that boundary, the Broker cannot provide an authorized retained HIT and the next new Joiner falls back to Classic DNS/DNSSEC. The signed state field `valid_until` is distinct from the Broker retention timer.

## Trust and isolation

- The Broker key is `(hostname, NetworkAnonymizationKey, effective_port)`.
- Broker reads never confer authority.
- A fresh Joiner must verify signed state from the **actual Origin**.
- State identity requires generation **and** digest; same generation with different digest fails closed.
- Only a selected, authenticated Primary advances shared state.
- Retention expiry and expired unobserved root authority lead to Classic DNS/DNSSEC fallback.

## Experimental evidence

**Native-Mojo warm Broker tests (15 September 2026)** — Joiner request-to-LIVE median:

| Concurrent Joiners | Broker HIT + Origin verify | Median |
|---:|---:|---:|
| 5 | 5 / 5 | 2.987 ms |
| 10 | 10 / 10 | 3.619 ms |
| 20 | 20 / 20 | 3.622 ms |

These values measure the *state-admission path*, not complete navigation. Each run required one Classic target-name DNS bootstrap for the initial Observer; the measured warm Joiners used a Broker candidate and mandatory Origin verification.

Four canonical lifecycle checks passed: inside-Grace reattachment, retained-state Origin revalidation, retention expiry with Classic fallback, and the `root_not_after` boundary without a LIVE Observer. In the root-boundary test, a configured 180-second Broker retention interval was clipped to 89.784 seconds by the remaining DNSSEC root lifetime; the subsequent Joiner observed a Broker MISS and Classic DNSSEC recovery.

An earlier pre-V3 hot-fetch comparison reported Classic p50 6.600 ms versus Freshness p50 5.900 ms (10.61% reduction); **this is predecessor evidence, not a final V3 matched benchmark**. V3's 2.987–3.622 ms cannot be compared directly to browser `page.goto` timings.

## Implementation and evidence provenance

The frozen experimental build used patched Chromium 151 with HTTP/3, real DNSSEC discovery, native Mojo Broker transport, signed Origin state, lifecycle instrumentation and verification.

- Chromium base revision: `782af9cb30a53f54487e5d2e44738645a8ec457c`
- Frozen complete V3 Chromium patch SHA-256: `417606d09b8555a57152e8cc5a94f68d2e738f25448947577e173b46a4b44c4c`
- V3 binary SHA-256: `e236166bee6fc1bef1133177d2339806fa0e7026ffcafdbe5feb4eedda2453ed`
- Freeze date: `2026-10-31`.
- Canonical runs: `20260920T072132Z`, `20260920T081625Z`, `20260920T082936Z`, `20261031T085739Z`.

**Publication state:** V3 Hybrid v0.3.0 was published on 16 December 2026. The complete V3 implementation-and-evidence ZIP is attached to the [GitHub v0.3.0 release](https://github.com/ISZO-89/opportunistic-in-band-dns-freshness/releases/tag/v0.3.0). Its Zenodo version DOI is [10.5281/zenodo.25295567](https://doi.org/10.5281/zenodo.25295567). The automatically generated Zenodo source snapshot is separate from the complete V3 release asset; consult the GitHub release for the complete implementation archive.

## Limits

This is a research proof of concept. It does not assert universal end-to-end speed improvement, production readiness, full formal security proof or completed broad deployment testing with CDNs, proxies, mobile handoffs and other network conditions.

## Rights

Original V3 documentation and project-owned material: © 2026 Marc Nicolai Fronemann. All rights reserved. This does **not** supersede the different licenses of publicly released V1 material or the original Chromium and third-party material. See [V3 rights](RIGHTS-AND-LICENSE.md).
