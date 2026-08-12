# Proposed next phase

**Status:** recommendation for owner review, 2026-08-12. This is not a ratified roadmap.

## Recommendation

Do a short **authority and CROPS closure**, then make the **normative data model** the next substantive phase. Exercise that model immediately through the POAP Genesis migration traces and an offchain executable importer. Do not start production Solidity yet.

Competitor evaluation remains a bounded kill test, not an open-ended research phase. The existing landscape is already broad enough to define the test.

The inbox/display approach is valuable but is not enough by itself to justify a new protocol; a competitor can copy that UI. EAP's candidate differentiated bundle is harder:

- immutable, ownerless Ethereum contracts;
- permissionless catalogs and push-capable assertions without treating receipt as endorsement;
- reproducible eligibility and explicit evidence/lifecycle semantics;
- public reconstruction without a mandatory hosted service;
- privacy-capable presentation paths and plural, transparent recognition; and
- faithful POAP Genesis continuity.

If one existing open system satisfies this whole bundle or can do so through a thin, non-privileged profile, EAP should extend or collaborate rather than duplicate it.

**Current research result:** none of the reviewed systems is a wholesale substitute. EFS v2 is the strongest semantic fit but is not yet a frozen or executable dependency; EAS is the mature generic-carrier baseline, but deployment configuration matters; and a minimal EAP-native carrier is the complexity control. After an independently reconstructible offchain model exists, compare a thin post-reset EFS profile when ready, a verified direct non-proxy EAS configuration, and a deliberately minimal native carrier. See the [EFS evaluation](../research/2026-08-12-efs-v2-carrier-evaluation.md), [competitor kill test](../research/2026-08-12-competitor-kill-test.md), [CROPS profile](crops-conformance.md), and [MVP bakeoff](mvp-bakeoff.md).

## Three options

### A. Ruling closure → data model → executable model → contract design

**Recommended.** Spend three to five focused days turning owner rulings and CROPS values into testable invariants. Then define only the records and relationships exercised by named product, spam, privacy, recovery, L2, and Genesis traces.

This keeps immutable contract design from deciding semantics by accident. Its risk is abstract overdesign; the defense is to reject every field that no required trace uses.

### B. Competitor evaluation → requirements → model → prototype

Run a formal build-versus-profile comparison against the strongest alternatives before more design. This is useful as a falsification exercise, but the existing research already shows the principal gaps. Time-box it to one concise necessity memo.

### C. Solidity prototype first

This gives early gas and developer-UX evidence but prematurely freezes assumptions about authority, identity, lifecycle, Genesis authenticity, enumeration, and L2 finality. If early executable work is desired, build the importer, reducer, and read-only explorer offchain instead.

## Recommended gates

### Gate 1A — authority, CROPS, and necessity

Produce:

- a small owner-decision packet for Ethereum/L2 authority, Genesis meaning, issuance/recipient response, subject recovery, and the v1 privacy floor;
- a CROPS conformance matrix in which every value has an observable pass/fail test; and
- a one-page kill test: if EAS, Stampd, another immutable contract, or a thin profile can satisfy every non-negotiable requirement without privileged infrastructure, prefer extension or collaboration over a new protocol.

Exit when there is no ambiguity about where authoritative EAP state lives, what Genesis claims, or what an implementation must never violate.

### Gate 1B — normative data model and trace bakeoff

Define the minimum vocabulary, roles, cardinalities, identity derivations, and lifecycle rules for:

- publisher/catalog and immutable achievement revisions;
- issuer assertions, claims, evidence, and evaluations;
- subject, controller, submitter, relayer, and gas payer;
- correction, supersession, expiry, suspension, revocation, rejection, and renunciation;
- recipient response, reader recognition, and client display; and
- provenance-qualified legacy POAP observations.

Exit when every required trace has one deterministic interpretation without relying on a hosted service or unstated UI convention.

### Gate 1C — executable offchain model

Implement canonical encoding, identifier derivation, a deterministic reducer/import verifier, and golden vectors. Use a small real POAP corpus as the first vertical slice.

Exit when independent implementations produce identical IDs, normalized records, rejection reasons, and commitment roots.

### Gate 1D — Ethereum carrier bakeoff

Only then compare the EFS v2 profile when stable enough, direct non-proxy EAS, and an EAP-native control; within native designs, compare event-only, stored-index, and hybrid contracts. Test ordinary-RPC reconstruction, bounded enumeration, spam cost, Genesis admission, ERC-1271/delegation, gas/storage budgets, upgrade history, freeze readiness, and explicit successor rules.

Exit with one measured architecture and a Solidity readiness/security packet for owner approval.

## Why POAP Genesis is the best first vertical slice

It simultaneously tests real historical data, legacy provenance, transfers, metadata durability, content rights, discovery, spam/display separation, reproducibility, and network-effect continuity. A synthetic achievement demo would avoid most of the difficult requirements that determine whether EAP actually deserves to exist.
