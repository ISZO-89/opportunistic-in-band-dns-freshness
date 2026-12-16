# V3 Hybrid v0.3.0 — publication notes

**Project:** Opportunistic In-Band DNS Freshness  
**Author:** Marc Nicolai Fronemann  
**Frozen implementation:** 31 October 2026  
**Documentation publication:** 16 December 2026

V3 Hybrid adds DNSSEC-rooted, demand-coupled signed service-state reconciliation, browser-wide Shared Broker continuity via native Mojo, Primary-only publication, deterministic Standby failover, mandatory actual-Origin verification for all fresh Joiners, distinct LIVE / Grace / RETAINED states and bounded DNSSEC recovery.

The **core novelty hypothesis** concerns how already-authenticated application traffic, browser-local state sharing and revalidation are combined—not the assertion that DNS, in-band metadata or individual cryptographic primitives were invented anew.

**Validated observations:** warm-Joinder n=5/10/20 Broker-HIT and Origin-verification rates of 5/5, 10/10 and 20/20, and request-to-LIVE medians of 2.987 ms, 3.619 ms and 3.622 ms respectively. The four named security/lifecycle tests passed. These measurements do not establish universal page-load superiority.

**Freeze provenance:** Chromium base `782af9cb30a53f54487e5d2e44738645a8ec457c`, V3 patch SHA-256 `417606d09b8555a57152e8cc5a94f68d2e738f25448947577e173b46a4b44c4c`.

**Published release:** The complete 166-file V3 implementation/evidence archive is available as an asset of the [GitHub v0.3.0 release](https://github.com/ISZO-89/opportunistic-in-band-dns-freshness/releases/tag/v0.3.0) (published 16 December 2026). The V3 Zenodo version DOI is [10.5281/zenodo.25295567](https://doi.org/10.5281/zenodo.25295567). The automatically generated GitHub source snapshot and the separately attached complete V3 release archive are distinct files.

Full rights statement: [RIGHTS-AND-LICENSE.md](RIGHTS-AND-LICENSE.md); earlier public V1 research remains available at [v0.1.0](https://github.com/ISZO-89/opportunistic-in-band-dns-freshness/releases/tag/v0.1.0).
