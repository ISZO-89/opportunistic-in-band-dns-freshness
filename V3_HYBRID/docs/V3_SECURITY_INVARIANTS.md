# V3 Hybrid Security Invariants

Author: Marc Nicolai Fronemann

## I1 — DNSSEC bootstrap

A client without locally established service authority uses Classic DNS/DNSSEC.

## I2 — Fresh Joiner starts with NOTHING

A fresh Joiner begins with no local Service authority, Scope, CURRENT, Observer, or publish right.

## I3 — Broker is not authority

Reading Shared Broker state cannot by itself create local authority.

## I4 — Actual-Origin revalidation

A fresh Joiner consuming a retained Broker candidate must connect to the actual Origin and verify the signed Origin object locally.

## I5 — State identity

State identity includes generation and digest.

Same generation with a different digest fails closed.

## I6 — Scope isolation

Shared Broker state is keyed by hostname, NetworkAnonymizationKey, and effective port.

## I7 — Broker consumption does not grant publication authority

A Joiner cannot progress Broker CURRENT merely because it consumed a candidate.

## I8 — Single progress authority

Only the authenticated Observer / selected Primary may progress shared CURRENT.

## I9 — Grace preserves existing continuity

Inside Grace, the same already-authorized continuity may reattach without a fresh admission.

## I10 — Grace expiry kills old continuity

After Grace expiry, the old reattachment capability is invalid. A returning client is fresh NOTHING.

## I11 — Retention is candidate state

RETAINED is not local authority for a fresh Joiner.

## I12 — Reads do not extend Retention

Broker reads cannot refresh or extend retained-state lifetime.

## I13 — Retention expiry returns to DNS

After retained state expires:

`Broker MISS → Classic DNS/DNSSEC`

## I14 — Root boundary

Without a LIVE Observer, the retained deadline is bounded by the earlier of the Broker retention deadline and `root_not_after`.

Therefore:

`root_not_after exceeded + no LIVE Observer → no usable retained Broker HIT`

## I15 — Fail closed

Authority, generation, digest, scope, signature, validity, endpoint binding, or root mismatch causes rejection rather than silent reconciliation.
