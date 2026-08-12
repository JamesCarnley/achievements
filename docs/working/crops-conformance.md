# CROPS conformance profile

**Status:** Gate 1A candidate requirements, 2026-08-12. This is a falsifiable conformance proposal, not an owner-ratified specification or a claim that EAP currently conforms.

## Rule of judgment

CROPS is a set of non-compensating gates, not a score. Strong performance in one area cannot erase a critical failure in another. A proxy administrator is still a censorship and permanence risk even when the code is open; a polished hiding UI is still not privacy when the address relationship is public.

The letters mean:

- **C — censorship resistant:** no actor or required service can selectively prevent valid use, rewrite the core, or monopolize reconstruction and recognition.
- **O — open source:** every normative mechanism can be inspected, independently implemented, operated, and reproduced under clear rights.
- **P — privacy:** each flow states what is public, linkable, and disclosed; correlation is minimized; holder-authored presentation is controllable; and any flow advertised as private proves its narrower privacy claim.
- **S — secure:** authority, finality, identity, lifecycle, eligibility, artifacts, and Genesis import fail safely under adversarial conditions.

`M` is an MVP-targeted test that remains applicable in production. `V` is a production-v1 gate. `D` is deferred and must not be advertised. Results are `PASS`, `FAIL`, `NOT_TESTED`, or `NOT_APPLICABLE`; applicability is fixed by the versioned profile, not chosen by the implementer. A **critical** failure defeats the affected conformance profile; a **high** failure defeats the affected component; a **claim** gate is required only if EAP advertises that property. An MVP may report the rows it exercised but may not infer a letter or umbrella verdict from untested rows.

## C — censorship resistant

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| C1 | Anyone can publish in their own namespace without a global issuer/app allowlist. | A fresh EOA and ERC-1271 account publish through raw transactions and an unrelated RPC without an API key, approval, or operator credential. | M model, V live / critical | Receipts, traces, negative access-control tests |
| C2 | The core has no proxy, upgrader, global owner, pause, denylist, mutable canonical registry, or operator-directed fee recipient. | Enumerate ABI, runtime, storage, initialization, and referenced contracts; no actor can change code, halt valid writes, censor an address, or redirect value. | V / critical | Verified bytecode, privilege-surface audit, deployment manifest |
| C3 | Public authoritative state is reconstructible without an EAP-operated service. | Starting from deployment descriptors and one pinned finalized block/hash, an independently operated node and another archival RPC produce identical records and reducer state after all EAP domains, APIs, indexers, and subgraphs are blocked. | M fixture, V live / critical | Reconstruction transcript, output roots, provider comparison |
| C4 | Artifact integrity and availability have explicit, distinct exit paths. | Disable the primary gateway and DNS. Integrity still verifies from user-supplied exact bytes; required availability survives through independently controlled mirrors or a declared retention mechanism. Missing optional bytes become `UNAVAILABLE`, not new meaning. | M, V / high | Digest manifest, mirror/retention inventory, outage exercise |
| C5 | Recognition is plural and raw records remain accessible. | With zero, one, and conflicting curator lists, only the recognized/default view changes. Exact-ID/raw discovery and protocol validity do not. | M, V / high | Signed-list fixtures, raw-query and UI tests |
| C6 | Every advertised L2 has an explicit censorship-exit story. | During sequencer refusal or outage, the documented forced-inclusion or authoritative L1 route admits a record within a specified maximum delay; the test binds the L2 block to the required Ethereum-finalized L1 inbox/batch/output evidence and returns `UNKNOWN` when settlement cannot be established. | V per L2 / critical | Rollup trace and outage exercise |
| C7 | Immutable successors coexist without forced migration. | A v2 fixture cannot change v1 bytes, IDs, meaning, or reads, and no actor can flip a global canonical-version pointer. | M fixture, V live / critical | Cross-version vectors and receipts |

## O — open source

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| O1 | Normative specifications, schemas, contracts, SDKs, vectors, and tools grant the rights needed to inspect, implement, fork, and operate them. | An SPDX and legal-rights inventory finds no missing, incompatible, field-of-use, or source-available-only terms. | M / critical | License inventory and patent commitment or equivalent permission |
| O2 | The normative specification is complete enough for a clean-room implementation. | An implementer derives encodings, IDs, state transitions, rejection reasons, and queries solely from the tagged specification and vectors. | M / critical | Versioned spec and requirement-to-vector map |
| O3 | Independent implementations interoperate. | Two separately authored implementations produce identical IDs, reducer states, reason codes, and Genesis roots for positive and adversarial vectors. | M, V / high | Independent repositories and shared test report |
| O4 | Deployed code is reproducible. | A clean environment produces matching creation/runtime bytecode and verifies every constructor and immutable input. | V / high | Locked toolchain, build attestation, onchain code hash |
| O5 | Assurance and dependencies are public. | Threat models, audits, open findings, SBOMs, deployment configuration, and conformance tests are independently rerunnable; there is no private conformance oracle. | M, V / high | Content-addressed reports, SBOM, public CI |
| O6 | Data and media rights are not laundered. | Every redistributed Genesis or protocol artifact records source and rights status; an archive's code license or token ownership is never treated as an artwork license. | M, V / high | Rights/provenance manifest and unknown-rights scan |

## P — privacy

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| P1 | Public-data semantics are honest. | An unsolicited public assertion reduces to `UNANSWERED`; no protocol query or default UI calls it accepted, endorsed, identity-proving, private, or erasable. | M / critical | Semantic vectors, UI assertions, privacy disclosure |
| P2 | Default displays mitigate unwanted association without amplifying abuse. | A hostile unknown assertion is inspectable in a subject inbox/raw explorer but absent from the holder-authored profile unless adopted. A separate reader-recognized view may expose it only when labeled as reader policy rather than holder presentation. Hiding does not require a public rejection. | M, V / high | Adversarial profile tests and state traces |
| P3 | The protocol minimizes explicit linkage and supports personas. | No name, email, phone number, or universal profile is required; multiple personas and a relayer operate without an explicit protocol-created link or `msg.sender` conflation. Documentation does not promise unlinkability against funding, timing, RPC, signature, or behavioral correlation. | M, V / high | Schema audit and multi-persona traces |
| P4 | Every advertised non-public profile has one specified construction and scoped claim. | The selected holder-carried or commitment profile passes its published disclosure, dictionary-attack, replay, issuer-knowledge, status, and offline-verification tests. Named public assertions remain explicitly public and linkable. | V / critical for that privacy profile | Protocol-specific vectors, public-chain scan, offline trace |
| P5 | Verification does not phone home. | With issuer and EAP API domains blocked and packet capture enabled, verification reaches the correct basis-qualified result from Ethereum and supplied artifacts; stale or unavailable status returns `UNKNOWN` according to declared maximum staleness rather than silently succeeding. | V / high | Packet capture and offline/RPC transcript |
| P6 | Genesis does not disclose reservation data. | Scans find no emails, email hashes, reservation codes, or guessed recipient mappings. Unminted reservations remain aggregate or explicitly unknown. | M / critical | PII scan, reason-code corpus, manifest review |
| P7 | Unlinkable selective disclosure and private revocation work as claimed. | A published adversarial unlinkability game and separate private-status/revocation test meet their security definitions without subject or full-award disclosure. | D / claim | Cryptographic specification, analysis, and adversarial tests |

P7 is not required for v1. A conforming report must use exact flow language, such as “EAP profile X supports a P-conformant holder-carried flow; named public assertions remain public and linkable.” If no privacy profile has passed, report `P: NOT_TESTED`; do not invent a partial CROPS label.

## S — secure

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| S1 | Ethereum/L2 authority and finality are explicit. | Reorged, sequencer-only, L1-posted, L1-finalized, and legacy-Gnosis fixtures produce distinct states. Gnosis history is never labeled EAP-native or Ethereum-final. | M fixture, V live / critical | Chain-profile state machine and finality vectors |
| S2 | The immutable core has production assurance proportionate to irreversibility. | Deployed code matches reviewed/audited code, critical findings are closed, and invariants/fuzzing cover permanent corruption and loss paths. | V / critical | Independent audits, invariant reports, code hash |
| S3 | Identity, authorization, replay, delegation, and recovery are separate. | Forged issuer, cross-chain/version replay, expired delegation, invalid ERC-1271 signature, and duplicate non-repeatable issuance fail. V1 exposes no generic subject-transfer path and follows the declared rebinding policy; it does not claim to detect an offchain sale. | M auth/replay, V recovery / critical | Negative vectors, fuzz coverage, authority traces |
| S4 | The append-only lifecycle reduces deterministically. | Correction, supersession, expiry, suspension, revocation, rejection, renunciation, duplicate, and unavailable evidence preserve history and produce identical state or `UNKNOWN` where specified. | M, V / critical | Reducer vectors and independent roots |
| S5 | Eligibility execution and permissionless spam cannot exhaust or compromise the universal kernel. | Reverting, reentrant, gas-bomb, mutable-proxy, stale-status, and malformed evaluators cannot corrupt core state or silently become `INELIGIBLE`; arbitrary callbacks are not executed in the core. Record and batch bounds prevent attacker-controlled unbounded loops; hostile pushes cannot mutate holder-authored collection state; pagination/reconstruction remains bounded; indexing never auto-fetches unknown media; a large spam corpus cannot block a valid publication. | M model, V measured / critical | Adversarial evaluators, spam corpus, gas/bound tests |
| S6 | Media is integrity-bound and rendered safely. | Malicious SVG/HTML/script, trackers, polyglots, oversized files, and decompression bombs execute no script or network authority; digest/type/length mismatches fail. | M, V client / critical | Malicious-media corpus, CSP/network logs |
| S7 | POAP Genesis is deterministic, source-authenticated, coverage-reported, and provenance-qualified. | An exact source-contract/code/proxy allowlist is scanned from deployment through pinned cutoff blocks and reconciled through independent RPCs. Independent importers reproduce inclusions, exclusions, conflicts, reason codes, counts, coverage, and root; one-byte tampering, spoofed contracts, omitted logs, post-cutoff data, archive conflicts, transfers, burns, migrations, and duplicates are detected or remain explicit. | M sample, V full commitment / critical | Source inventory, scan/coverage report, manifest, roots/proofs, discrepancy report |

## Conformance artifacts

Conformance should be published per named/versioned artifact rather than bestowed by a canonical certifier. The normative suite defines which rows apply to each profile:

- `EAP-Core-v1`
- `EAP-Client-v1`
- `EAP-Genesis-v1`
- `EAP-Private-<construction>-v1`
- `EAP-L2-<chain>-v1`

Each machine-readable `eap-crops-report.json` should bind the artifact/release commit, deployment and code hash where applicable, chain/domain, row ID, applicability, test-suite version, result, evidence digests, verifier, and date. Evidence is classified as a reproducible technical test, independent assessment, or rights/provenance attestation. `NOT_APPLICABLE` is valid only when the normative profile marks the row inapplicable. A failure in any required component defeats an umbrella claim; one reference client's result says nothing about other clients.

The first executable model may publish **pre-conformance evidence for the exact rows exercised**, not a letter or umbrella claim. A full claim requires the named core, client, Genesis, private-flow claim if advertised, and every advertised L2 profile to pass all applicable v1 rows.

## Decisions that block full v1 conformance

1. Mainnet/L2 authority, finality, and forced-inclusion policy.
2. Whether unsolicited public assertions may name a subject and whether the P4 private path is mandatory in v1.
3. Recognition defaults and which recipient responses are local, public, or privately portable.
4. Subject identity, controller history, and the recovery-versus-transfer boundary.
5. Genesis cutoff, exact source deployments, claim strength, addenda policy, and media-rights threshold.

Adminlessness, service-independent reconstruction, immutable successors, and Gnosis's limited role as legacy evidence are clear enough to test now, even though most have not yet been elevated from candidate to ratified requirements.
