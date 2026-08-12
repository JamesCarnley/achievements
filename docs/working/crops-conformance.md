# CROPS conformance profile

**Status:** Gate 1A candidate requirements, 2026-08-12. This is a falsifiable conformance proposal, not an owner-ratified specification or a claim that EAP currently conforms.

## Rule of judgment

CROPS is a set of non-compensating gates, not a score, but conformance is **stage-qualified**. Strong performance in one area cannot erase a critical failure in another. At the same time, an honestly governed experimental deployment is not judged as though it had already claimed to be a frozen century-scale protocol. A missing frozen-only gate blocks promotion to Frozen; it does not by itself make an Experimental or Public Validation deployment dishonest.

Upgrade authority is a stage-specific risk, not a moral verdict. A declared, minimized, transparent, and time-bounded upgrade path can be responsible while the project is learning. Frozen conformance requires its provable removal. No deployment may claim a later maturity stage early.

The letters mean:

- **C — censorship resistant:** no actor or required service can selectively prevent valid use, rewrite the core, or monopolize reconstruction and recognition.
- **O — open source:** every normative mechanism can be inspected, independently implemented, operated, and reproduced under clear rights.
- **P — privacy:** each flow states what is public, linkable, and disclosed; correlation is minimized; holder-authored presentation is controllable; and any flow advertised as private proves its narrower privacy claim.
- **S — secure:** authority, finality, identity, lifecycle, eligibility, artifacts, and Genesis import fail safely under adversarial conditions.

Stage-qualified reports may describe which C/O/P/S rows pass, but they are not a full “CROPS-conformant” umbrella claim. That phrase is reserved for the Frozen profile with the required privacy baseline and every other applicable component passing.

Results are `PASS`, `FAIL`, `NOT_TESTED`, or `NOT_APPLICABLE`; applicability is fixed by the versioned profile and observable deployment facts, not chosen by the implementer or its marketing label. A **critical** failure defeats the affected stage/profile claim; a **high** failure defeats the affected component; a **claim** gate is required only if EAP advertises that property. An executable model may report the rows it exercised but may not infer a letter or umbrella verdict from untested rows.

## Maturity ladder

| Maturity | Upgrade posture | Minimum evidence | Permitted language |
| --- | --- | --- | --- |
| **Experimental (`E`)** | Upgradeable or resettable is allowed; local/private, or a public testnet explicitly excluded from durable protocol authority and valuable irreversible rights | Open source, versioned fixtures, complete declaration of any authority that can affect the experiment, export path, reset/disposal warning, and no permanence claim | “Experimental; pre-conformance evidence only” |
| **Public Validation (`PV`)** | A proxy is allowed while every control and implementation basis is disclosed and history remains reconstructible | No hidden roles; controller security and every bypass disclosed; normal upgrades queued; any immediate emergency path separately declared and traced; source/code hash; semantic and storage diff; migration plus rollback-or-forward-recovery procedure; cold reconstruction; clear warning that state and semantics are not frozen | “Public validation; upgradeable and not frozen” |
| **Hardening / Freeze Candidate (`H`)** | Feature freeze; only blocker fixes; smallest temporary admin surface | Independently controlled multisig; every upgrade passes an onchain timelock at least as long as the documented exit window; no emergency bypass; reproducible builds; independent reducers; audit, fuzz, and invariant evidence; exact freeze blockers | “Hardening; candidate bytes, not immutable” |
| **Frozen (`F`)** | No proxy/upgrader, owner, pause, denylist, mutable canonical registry, redirectable fee, or privileged resolver | Exact runtime/storage audit; reproducible deployment; onchain freeze or immutable deployment evidence; independent reconstruction; successor-only change path | “Frozen EAP-Core-vN”; eligible for a full CROPS verdict |
| **Preservation-current (`PRES`)** | Dated maintenance overlay on a Frozen deployment; it cannot change frozen meaning | Recent walk-away, export/import, carrier-repair, format-understanding, and cryptographic-renewal exercises | “Preservation program current as of DATE,” never “guaranteed for 100 years” |

A shared public deployment that invites or accepts third-party writes represented as persistent/durable EAP data is at least Public Validation, regardless of its label or chain. A public testnet remains Experimental only when its state is explicitly disposable, excluded from protocol authority and Genesis, and grants no valuable irreversible right. A retained emergency upgrade bypass keeps a deployment in Public Validation. Good intentions or a nominal “freeze candidate” label do not substitute for an enforceable timelock and removal of bypasses.

The stage abbreviations in the matrices identify when evidence first becomes required. `E model, PV live` means the behavior is tested in fixtures before publication and against a live deployment from Public Validation onward. `D / claim` is deferred and must not be advertised until its named profile passes.

## C — censorship resistant

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| C1 | Anyone can publish in their own namespace without a global issuer/app allowlist. | A fresh EOA and ERC-1271 account publish through raw transactions and an unrelated RPC without an API key, approval, or operator credential. | E model, PV live / critical | Receipts, traces, negative access-control tests |
| C2a | Every control is completely declared. | Enumerate proxy type, implementations, admins, roles, pause/denylist/fee/resolver powers, initialization, timelocks, and every emergency bypass from source, ABI, runtime, and storage. The published manifest matches the live surface. | E onward / critical | Privilege manifest, verified code, `adminSurfaceHash` |
| C2b | Public Validation control is observable and recoverable. | Every normal upgrade is publicly queued with code hash/source commit, reproducible build, semantic and storage diff, migration procedure, test evidence, and rollback-or-forward-recovery plan. Any immediate emergency path is explicitly declared, separately logged, and tested; its retention prevents promotion to Hardening. | PV / critical | Upgrade history, queue/bypass traces, fork rehearsal, recovery exercise |
| C2c | Hardening control is enforceably bounded. | The admin is not a naked EOA; every upgrade passes an onchain timelock at least as long as the documented exit window; no emergency bypass exists; only published freeze blockers may change; the exit/walk-away path succeeds. | H / critical | Multisig/timelock proof, blocker ledger, exit exercise |
| C2d | The frozen core is adminless. | Enumerate ABI, runtime, storage, initialization, and referenced contracts; no actor can change code, halt valid writes, censor an address, redirect value, or mutate a canonical-version pointer. | F / critical | Verified bytecode, privilege-surface audit, deployment/freeze manifest |
| C3 | Public authoritative state is reconstructible without an EAP-operated service. | Starting from deployment descriptors and one pinned finalized block/hash, an independently operated node and another archival RPC produce identical records and reducer state after all EAP domains, APIs, indexers, and subgraphs are blocked. | E fixture, PV live / critical | Reconstruction transcript, output roots, provider comparison |
| C4 | Artifact integrity and availability have explicit, distinct exit paths. | Disable the primary gateway and DNS. Integrity still verifies from user-supplied exact bytes; required availability survives through independently controlled mirrors or a declared retention mechanism. Missing optional bytes become `UNAVAILABLE`, not new meaning. | E model, PV live / high | Digest manifest, mirror/retention inventory, outage exercise |
| C5 | Recognition is plural and raw records remain accessible. | With zero, one, and conflicting curator lists, only the recognized/default view changes. Exact-ID/raw discovery and protocol validity do not. | E model, PV live / high | Signed-list fixtures, raw-query and UI tests |
| C6 | Every advertised L2 has an explicit censorship-exit story. | During sequencer refusal or outage, the documented forced-inclusion or authoritative L1 route admits a record within a specified maximum delay; the test binds the L2 block to the required Ethereum-finalized L1 inbox/batch/output evidence and returns `UNKNOWN` when settlement cannot be established. | PV per L2 / critical | Rollup trace and outage exercise |
| C7 | Immutable successors coexist without forced migration. | A v2 fixture cannot change v1 bytes, IDs, meaning, or reads, and no actor can flip a global canonical-version pointer. | H fixture, F live / critical | Cross-version vectors and receipts |

## O — open source

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| O1 | Normative specifications, schemas, contracts, SDKs, vectors, and tools grant the rights needed to inspect, implement, fork, and operate them. | An SPDX and legal-rights inventory finds no missing, incompatible, field-of-use, or source-available-only terms. | E onward / critical | License inventory and patent commitment or equivalent permission |
| O2 | The normative specification is complete enough for a clean-room implementation. | An implementer derives encodings, IDs, state transitions, rejection reasons, and queries solely from the tagged specification and vectors. | H / critical | Versioned spec and requirement-to-vector map |
| O3 | Independent implementations interoperate. | Two separately authored implementations produce identical IDs, reducer states, reason codes, and Genesis roots for positive and adversarial vectors. | H / high | Independent repositories and shared test report |
| O4 | Deployed code is reproducible. | A clean environment produces matching creation/runtime bytecode and verifies every constructor and immutable input. | H onward / high | Locked toolchain, build attestation, onchain code hash |
| O5 | Assurance and dependencies are public. | Threat models, audits, open findings, SBOMs, deployment configuration, and conformance tests are independently rerunnable; there is no private conformance oracle. | E model, PV live / high | Content-addressed reports, SBOM, public CI |
| O6 | Data and media rights are not laundered. | Every redistributed Genesis or protocol artifact records source and rights status; an archive's code license or token ownership is never treated as an artwork license. | E model, PV redistribution / high | Rights/provenance manifest and unknown-rights scan |

## P — privacy

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| P1 | Public-data semantics are honest. | An unsolicited public assertion reduces to `UNANSWERED`; no protocol query or default UI calls it accepted, endorsed, identity-proving, private, or erasable. | E model, PV live / critical | Semantic vectors, UI assertions, privacy disclosure |
| P2 | Default displays mitigate unwanted association without amplifying abuse. | A hostile unknown assertion is inspectable in a subject inbox/raw explorer but absent from the holder-authored profile unless adopted. A separate reader-recognized view may expose it only when labeled as reader policy rather than holder presentation. Hiding does not require a public rejection. | E model, PV client / high | Adversarial profile tests and state traces |
| P3 | The protocol minimizes explicit linkage and supports personas. | No name, email, phone number, or universal profile is required; multiple personas and a relayer operate without an explicit protocol-created link or `msg.sender` conflation. Documentation does not promise unlinkability against funding, timing, RPC, signature, or behavioral correlation. | E model, PV live / high | Schema audit and multi-persona traces |
| P4 | Every advertised non-public profile has one specified construction and scoped claim. | The selected holder-carried or commitment profile passes its published disclosure, dictionary-attack, replay, issuer-knowledge, status, and offline-verification tests. Named public assertions remain explicitly public and linkable. | PV when advertised / critical for that privacy profile | Protocol-specific vectors, public-chain scan, offline trace |
| P5 | Verification does not phone home. | With issuer and EAP API domains blocked and packet capture enabled, verification reaches the correct basis-qualified result from Ethereum and supplied artifacts; stale or unavailable status returns `UNKNOWN` according to declared maximum staleness rather than silently succeeding. | PV live / high | Packet capture and offline/RPC transcript |
| P6 | Genesis does not disclose reservation data. | Scans find no emails, email hashes, reservation codes, or guessed recipient mappings. Unminted reservations remain aggregate or explicitly unknown. | E sample, H full corpus / critical | PII scan, reason-code corpus, manifest review |
| P7 | Unlinkable selective disclosure and private revocation work as claimed. | A published adversarial unlinkability game and separate private-status/revocation test meet their security definitions without subject or full-award disclosure. | D / claim | Cryptographic specification, analysis, and adversarial tests |

P7 is not required for v1. The v1 privacy baseline consists of the applicable P1–P6 rows; P4 applies only when a non-public construction is advertised. A conforming report must use exact flow language, such as “EAP profile X supports a P-conformant holder-carried flow; named public assertions remain public and linkable.” If the applicable baseline has not passed, report `P: NOT_TESTED` or `P: FAIL`; do not invent a partial umbrella CROPS label.

## S — secure

| ID | Candidate requirement | Observable pass/fail test | Stage / severity | Evidence |
| --- | --- | --- | --- | --- |
| S1 | Ethereum/L2 authority and finality are explicit. | Reorged, sequencer-only, L1-posted, L1-finalized, and legacy-Gnosis fixtures produce distinct states. Gnosis history is never labeled EAP-native or Ethereum-final. | E fixture, PV live / critical | Chain-profile state machine and finality vectors |
| S2a | Every upgrade preserves the declared semantic and storage invariants. | Fork-rehearse each upgrade; compare storage layouts; run negative, invariant, and fuzz suites; cold-reconstruct roots before and after; bind the result to old/new implementations and exact blocks. No upgrade silently reinterprets an admitted byte sequence. | PV and H / critical | Upgrade dossier, fork transcript, before/after roots |
| S2b | The frozen core has assurance proportionate to irreversibility. | Exact deployed code matches independently reviewed/audited code, critical and high findings are closed, and invariants/fuzzing cover permanent corruption and loss paths. Any post-review code change resets affected evidence. | F / critical | Independent audits, invariant reports, reproducible code hash |
| S3 | Identity, authorization, replay, delegation, and recovery are separate. | Forged issuer, cross-chain/version replay, expired delegation, invalid ERC-1271 signature, and duplicate non-repeatable issuance fail. V1 exposes no generic subject-transfer path and follows the declared rebinding policy; it does not claim to detect an offchain sale. | E auth/replay, H recovery boundary / critical | Negative vectors, fuzz coverage, authority traces |
| S4 | The append-only lifecycle reduces deterministically. | Correction, supersession, expiry, suspension, revocation, rejection, renunciation, duplicate, and unavailable evidence preserve history and produce identical state or `UNKNOWN` where specified. | E model, PV live / critical | Reducer vectors and independent roots |
| S5 | Eligibility execution and permissionless spam cannot exhaust or compromise the universal kernel. | Reverting, reentrant, gas-bomb, mutable-proxy, stale-status, and malformed evaluators cannot corrupt core state or silently become `INELIGIBLE`; arbitrary callbacks are not executed in the core. Record and batch bounds prevent attacker-controlled unbounded loops; hostile pushes cannot mutate holder-authored collection state; pagination/reconstruction remains bounded; indexing never auto-fetches unknown media; a large spam corpus cannot block a valid publication. | E model, PV measured / critical | Adversarial evaluators, spam corpus, gas/bound tests |
| S6 | Media is integrity-bound and rendered safely. | Malicious SVG/HTML/script, trackers, polyglots, oversized files, and decompression bombs execute no script or network authority; digest/type/length mismatches fail. | E corpus, PV client / critical | Malicious-media corpus, CSP/network logs |
| S7 | POAP Genesis is deterministic, source-authenticated, coverage-reported, and provenance-qualified. | An exact source-contract/code/proxy allowlist is scanned from deployment through pinned cutoff blocks and reconciled through independent RPCs. Independent importers reproduce inclusions, exclusions, conflicts, reason codes, counts, coverage, and root; one-byte tampering, spoofed contracts, omitted logs, post-cutoff data, archive conflicts, transfers, burns, migrations, and duplicates are detected or remain explicit. | E sample, H full commitment / critical | Source inventory, scan/coverage report, manifest, roots/proofs, discrepancy report |

## Conformance artifacts

Conformance should be published per named/versioned artifact rather than bestowed by a canonical certifier. The normative suite defines which rows apply to each profile:

- `EAP-Core-v1`
- `EAP-Client-v1`
- `EAP-Genesis-v1`
- `EAP-Privacy-Baseline-v1`
- `EAP-Private-<construction>-v1`
- `EAP-L2-<chain>-v1`

Each machine-readable `eap-crops-report.json` should bind the artifact/release commit, deployment and code hash where applicable, chain/domain, maturity, basis block, implementation history, `adminSurfaceHash`, timelock, freeze blockers, freeze evidence, dated preservation evidence, row ID, applicability, test-suite version, result, evidence digests, verifier, and date. Evidence is classified as a reproducible technical test, independent assessment, or rights/provenance attestation. `NOT_APPLICABLE` is valid only when the normative profile marks the row inapplicable. A failure in any required component defeats that stage/profile claim; one reference client's result says nothing about other clients.

The first executable model may publish **pre-conformance evidence for the exact rows exercised**, not a letter or umbrella claim. A public deployment may publish a stage-qualified report such as “Public Validation; all applicable rows pass; upgradeable and not frozen.” A full unqualified CROPS claim always requires a passed `EAP-Privacy-Baseline-v1` covering the eventual owner-ratified v1 privacy floor, as well as Frozen maturity, the named core, client, Genesis, and every advertised L2 profile. Until that privacy floor is ratified, a full CROPS claim is blocked. An advertised non-public flow additionally requires its named private-construction profile to pass.

## Objective freeze trigger

Enter Hardening only after feature freeze. Freeze in the next timelock window once all of these are true:

- the owner has ratified the authority and semantic frame;
- canonical bytes, identifiers, lifecycle, and negative vectors are stable;
- two independent implementations agree;
- gas, state-growth, bounded-query, and reconstruction measurements pass;
- no critical or high security finding remains unresolved;
- the exact release-candidate bytecode is reproducibly built and independently reviewed;
- two unrelated RPC paths cold-reconstruct identical state with EAP services blocked;
- the export and walk-away package is complete;
- immutable deployment or freeze/renunciation is rehearsed on a fork; and
- a successor preserves old bytes and cannot force migration.

Once blockers are zero, continued upgradeable feature development instead of freezing requires an explicit owner exception. This makes “immutable as soon as safe” measurable rather than aspirational.

## Decisions that block full v1 conformance

1. Mainnet/L2 authority, finality, and forced-inclusion policy.
2. Whether unsolicited public assertions may name a subject and whether the P4 private path is mandatory in v1.
3. Recognition defaults and which recipient responses are local, public, or privately portable.
4. Subject identity, controller history, and the recovery-versus-transfer boundary.
5. Genesis cutoff, exact source deployments, claim strength, addenda policy, and media-rights threshold.

The maturity ladder, fully declared temporary control, eventual adminlessness, service-independent reconstruction, immutable successors, and Gnosis's limited role as legacy evidence are clear enough to test now, even though most have not yet been elevated from candidate to ratified requirements.
