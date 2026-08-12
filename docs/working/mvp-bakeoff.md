# MVP substrate and semantics bakeoff

**Status:** proposal for owner review, 2026-08-12. No implementation or production contract is approved by this document.

## Recommendation

Build an **EAP executable model v0** as a narrow vertical slice, then use only its carrier-discriminating traces to compare an EAS profile against a minimal EAP kernel. A subject-oriented static reader or later EFS dashboard pane can demonstrate derived views, but UI work is not part of the substrate decision.

This is faster and safer than either a Genesis-only archive or an early production contract:

- A Genesis-only importer tests difficult real data but not EAP's native achievement lifecycle.
- A token gallery can look complete while avoiding evidence, recipient response, privacy, recovery, and reconstruction.
- The executable model tests semantic differentiation without freezing immutable contract bytes.

The model's output should be called **Pilot Genesis v0**, not “the EAP Genesis set.” Local-chain or testnet data is not production EAP authority.

## Three implementation approaches

### A. POAP Genesis importer only

Capture a small POAP corpus, normalize it, emit reason codes, and compute a deterministic manifest/root.

**Strongest case:** fastest route to real network-history evidence and preservation value.

**Why not recommended alone:** it can become an archive utility and never prove native achievement semantics, recipient control, or substrate fit.

### B. Executable semantic vertical slice

**Recommended.** Combine the small Genesis importer with one native definition/assertion/lifecycle/recipient-response flow, one concrete private holder-generated commitment flow, deterministic reducers, an independent verifier, and an optional subject-oriented reader.

**Strongest case:** smallest slice that tests EAP's actual differentiated bundle and can drive both the EAS and minimal-kernel carriers.

**Risk:** provisional encoding can accidentally become permanent. Mitigate by labeling it `eap-mvp-0`, publishing golden vectors, and making replacement measurable rather than pretending it is final.

### C. Testnet contract or token gallery first

Deploy a token, EAS schema, or Stampd-like gallery immediately.

**Strongest case:** fastest visual and gas/transaction feedback.

**Why deferred:** it chooses identity, storage, lifecycle, and authority assumptions before they survive the required traces. EAS remains a one-sprint substrate test inside approach B, not an architecture ruling.

## Required end-to-end traces

1. **Simple POAP observation:** declared Gnosis consensus/RPC sources record a mint observation under a pinned basis; metadata/media are digest-bound and source-qualified.
2. **Ambiguous POAP history:** a transfer, burn, missing asset, or archive conflict remains an observation and is never automatically rendered as “this person attended.”
3. **Native push:** a publisher defines an immutable revision and an issuer asserts it for a synthetic subject controlled by an EOA; the recipient response remains `UNANSWERED`.
4. **Recipient presentation:** separate fixtures test acknowledgement, dispute, renunciation, and local hiding; raw history, issuer-current view, holder-authored profile, and reader-recognized view remain distinct.
5. **Lifecycle:** a correction or revocation appends a statement; the original remains visible while the reducer changes the current issuer view.
6. **Eligibility:** a bounded onchain-view recipe records exact chain/block/hash, target code/proxy basis, calldata/output, rule revision, and `ELIGIBLE`, `INELIGIBLE`, or `UNKNOWN`.
7. **Private award:** a holder-generated opaque commitment trace specifies the holder secret, issuer knowledge, public commitment if any, carried opening/envelope, disclosure, status/freshness, and issuer/traffic-correlation limits. Chain scan, dictionary attack, tamper, replay, and no-phone-home tests scope the actual privacy claim.
8. **Smart account and relay:** submitter/gas payer differ from issuer or subject; ERC-1271/delegation behavior does not change semantic authorship. EOA and ERC-1271 controllers are distinct fixtures, not the semantic subject identity.
9. **Malformed record, replay, and tamper:** both carriers receive identical canonical bytes and apply the same predeclared admission-versus-reducer validation boundary. Duplicate import is idempotent, conflicting duplicate is explicit, cross-domain replay fails, and changing one byte changes/fails the ID or root.
10. **Cold reconstruction:** after deleting every cache, native records are regenerated from exact RPC ranges and pinned blocks while frozen legacy evidence remains source-qualified; both implementations rebuild the same records, views, exclusions, reason codes, and root.

## Minimal provisional semantic slice

These names are hypotheses to exercise, not approved protocol types:

- `AchievementRevision`
- `Assertion`
- `EvidenceOrEvaluationBasis`
- `LifecycleStatement`
- `SubjectResponse`
- `LegacyPOAPObservation`
- `GenesisManifest`
- `ArtifactRef`

Every record needs deterministic exact-byte identity, domain separation, author/signature rules where applicable, and explicit provenance. The bakeoff must compare at least one canonical byte encoding rather than assuming JSON should become the final protocol encoding.

Do not add progressive achievements, rarity, universal catalogs, a general recovery protocol, ZK circuits, token projections, or full-corpus import until the required traces pass.

## Components and authority boundary

| Component | Role | Authority |
| --- | --- | --- |
| Frozen POAP capture | Raw logs/state plus separately labeled archive observations | Legacy evidence only |
| Canonical core | Encoding, IDs, signatures, validation, deterministic reducer/root | Proposed EAP semantics |
| EAS carrier adapter | Publish/read schema records in the EAS test configuration | Candidate Ethereum carrier |
| Minimal-kernel adapter | Publish/read the same semantic records in the smallest comparison contract | Candidate Ethereum carrier |
| Independent verifier | Recompute IDs, state, reason codes, and root | Conformance evidence |
| Static/EFS dashboard reader | Raw, issuer-current, holder-authored, and reader-recognized views | User-selected presentation policy |
| Cache/index | SQLite/IndexedDB or equivalent performance aid | Deletable and non-authoritative |

For the MVP, Gnosis data is historical input and a local Ethereum chain is sufficient for carrier measurements. Pilot Genesis proves deterministic sample processing, not complete POAP coverage. A public testnet transaction or production deployment requires a separate explicit decision.

## Fair carrier comparison

Before either adapter is implemented, freeze:

- identical canonical bytes, semantic IDs, signatures, lifecycle, duplicate policy, malformed-record behavior, and admission-versus-reducer boundary;
- the exact allowed EAS version/source commit, direct non-proxy deployment, zero resolver, no normative Indexer contract, and no privileged registry;
- a fixed minimal-kernel interface that cannot acquire extra semantics during the comparison;
- deployment/write gas, emitted bytes, batching, RPC ranges/calls, cold-reconstruction time, ordering, replay, and dependency-closure metrics with thresholds chosen in advance; and
- three distinct dispositions: reuse an existing qualifying EAS deployment, directly deploy reviewed EAS code, or deploy a new EAP kernel.

Proxy EAS predeploys are negative C2 controls, not eligible contenders. If both eligible carriers pass, EAS wins by extension bias. A kernel wins only when a predeclared intrinsic carrier failure is reproduced and the frozen kernel removes exactly that failure. Shared privacy, Genesis, evaluator, media, or UI failures do not justify a kernel unless caused by the carrier.

## Acceptance criteria

- Two separately authored implementations produce byte-identical IDs, reason codes, reducer state, and Pilot Genesis root.
- Every inclusion, exclusion, conflict, and unknown has a machine-readable reason.
- Chain fact, archive observation, token custody, attendance inference, issuer assertion, eligibility result, recipient response, recognition, and display remain distinct.
- The project-owned indexer, API, gateway, and cache can all disappear without changing correctness.
- Tampered content, signature, block basis, ordering, or manifest fails closed.
- Unavailable evidence yields `UNKNOWN`, never silent false or omission.
- Unknown media is inert until safely inspected; no remote active content is automatically fetched for hostile assertions.
- The EAS contender uses a direct non-proxy deployment, no resolver, and no normative EAS Indexer. Proxy deployments are tested only as known-failing controls.
- All code, schemas, and vectors have explicit open licenses; artwork remains hash-only unless redistribution rights are known.
- The reader makes unsolicited `UNANSWERED` items easy for the subject to inspect but does not present them to ordinary third-party viewers as accepted achievements.

## Kill and pivot conditions

Pivot to an EAS-based EAP profile if it passes every carrier-discriminating trace under a reproducible non-proxy deployment with no privileged or hosted authority.

Build a minimal EAP contract only if a predeclared intrinsic carrier failure—such as unstable semantic identity, a threshold-exceeding reconstruction cost, privileged resolver/index dependence, or unavoidable upgrade surface—is reproduced and the frozen kernel fixes exactly that failure.

Stop expanding the MVP if:

- independent implementations cannot reproduce the output;
- any authoritative result requires an undisclosed manual judgment or proprietary API;
- the model launders token custody into attendance, identity, endorsement, or current ownership;
- the reader/index becomes non-rebuildable authority;
- the Genesis claim requires ignoring reservations, source gaps, conflicts, or media rights; or
- work expands beyond the listed traces before one complete cold reconstruction succeeds.

## Owner gate and later production choices

No importer, canonical encoding, EAS adapter, kernel code, or public transaction begins until the owner approves this bakeoff frame, its provisional assumptions, and the decision rule. Local disposable Solidity is still contract implementation and requires that authorization.

After the local bakeoff, production semantics and deployment remain blocked on:

1. Mainnet/L2 authority and finality topology.
2. Final Genesis cutoff, source contracts, claim strength, and addenda policy.
3. Public named-assertion rule and the mandatory v1 privacy floor.
4. Stable subject/controller/recovery model.
5. Immutable deployment, successor, audit, and reconstruction rules.

## Recommended sequence after approval

1. Freeze the traces, concrete private-commitment construction, fair comparator, and small POAP sample, including ordinary, transferred/burned, conflicted, spoofed, omitted-log, post-cutoff, reservation, and missing-media cases.
2. Specify provisional record bytes and golden vectors for the offchain oracle; map each trace to exact CROPS rows and mark all others `NOT_TESTED`.
3. Implement one offchain reducer/importer and commission a genuinely independent verifier; complete cold reconstruction before contract work.
4. Drive only the carrier-discriminating records through direct EAS and the frozen minimal local kernel; record predeclared metrics and apply the default-to-EAS decision rule.
5. After the substrate result, add the subject-oriented reader/EFS pane, expanded evaluator attacks, media corpus, recognition lists, successor, persona, recovery, and live-finality work.

This sprint begins after owner approval of the approach. It does not require choosing the final chain topology, complete Genesis corpus, or production privacy construction.
