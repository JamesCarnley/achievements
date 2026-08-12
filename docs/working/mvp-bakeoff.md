# MVP substrate and semantics bakeoff

**Status:** proposal for owner review, 2026-08-12. No implementation or production contract is approved by this document.

## Recommendation

Build an **EAP executable model v0** as a narrow vertical slice, then use only its carrier-discriminating traces to compare a thin EFS v2 profile, an EAS profile, and a minimal EAP-native carrier. A subject-oriented static reader or later EFS dashboard pane can demonstrate derived views, but UI work is not part of the substrate decision.

EFS v2 is a design-pressure lane immediately, but it is not allowed to block the first executable oracle or EAS/native measurements while its canonical bytes remain unsettled. Its carrier lane becomes executable only when a post-greenfield candidate freezes enough of Type, Record, authorship/Occurrence, Ethereum-Realm admission, enumeration, and reconstruction for two independent implementations. See the [EFS v2 carrier evaluation](../research/2026-08-12-efs-v2-carrier-evaluation.md).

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

**Strongest case:** smallest slice that tests EAP's actual differentiated bundle and can drive EFS, EAS, and minimal-native carrier mappings without making any one carrier the source of achievement meaning.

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
9. **Malformed record, replay, and tamper:** every executable carrier receives identical canonical semantic bytes and applies the same predeclared admission-versus-reducer validation boundary. Byte-identical re-carriage as explicitly labeled foreign evidence is allowed and idempotent. Replaying it as a fresh source-native admission, issuer-authorized destination action, lifecycle statement, or recognition fails. A conflicting duplicate is explicit, and changing one byte changes/fails the ID or root.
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
| EFS v2 profile adapter | Embed/read the same EAP semantic records through the smallest post-reset typed-assertion profile once its bytes are stable enough to test | Leading future generic-carrier hypothesis; non-blocking until ready |
| EAS carrier adapter | Publish/read schema records in the EAS test configuration | Executable generic Ethereum carrier candidate |
| Minimal EAP-native adapter | Publish/read the same semantic records in the smallest comparison contract | Complexity control and candidate Ethereum carrier |
| Independent verifier | Recompute IDs, state, reason codes, and root | Conformance evidence |
| Static/EFS dashboard reader | Raw, issuer-current, holder-authored, and reader-recognized views | User-selected presentation policy |
| Cache/index | SQLite/IndexedDB or equivalent performance aid | Deletable and non-authoritative |

For the MVP, Gnosis data is historical input and a local Ethereum chain is sufficient for carrier measurements. Pilot Genesis proves deterministic sample processing, not complete POAP coverage. A public testnet transaction or production deployment requires a separate explicit decision.

## Fair carrier comparison

Before either immediately executable adapter (EAS or minimal native) is implemented, freeze:

- identical canonical bytes, semantic IDs, signatures, lifecycle, duplicate policy, malformed-record behavior, and admission-versus-reducer boundary;
- the exact allowed EAS version/source commit, direct non-proxy deployment, zero resolver, no normative Indexer contract, and no privileged registry;
- a fixed minimal-native interface that cannot acquire extra semantics during the comparison;
- deployment/write gas, emitted bytes, batching, RPC ranges/calls, cold-reconstruction time, ordering, replay, and dependency-closure metrics with thresholds chosen in advance; and
- three immediate dispositions: reuse an existing qualifying EAS deployment, directly deploy reviewed EAS code, or deploy a new EAP-native carrier.

The conditional EFS lane has its own entry gate: a named post-greenfield spec/version must first freeze canonical Type/Record IDs, authored occurrence semantics, Ethereum-Realm admission, and bounded enumeration—without requiring paths, lenses, full KEL, or the EFS OS. It then receives the already frozen semantic fixtures and metric thresholds; it does not delay EAS/native work.

Proxy EAS predeploys are potentially useful Public Validation controls if they pass the applicable transparency/recovery rows, but cannot be Frozen contenders unless their upgrade authority is provably removed. Shared privacy, Genesis, evaluator, media, or UI failures do not justify a carrier choice unless caused by that carrier.

## Acceptance criteria

- Two separately authored implementations produce byte-identical IDs, reason codes, reducer state, and Pilot Genesis root.
- Every inclusion, exclusion, conflict, and unknown has a machine-readable reason.
- Chain fact, archive observation, token custody, attendance inference, issuer assertion, eligibility result, recipient response, recognition, and display remain distinct.
- The project-owned indexer, API, gateway, and cache can all disappear without changing correctness.
- Tampered content, signature, block basis, ordering, or manifest fails closed.
- Unavailable evidence yields `UNKNOWN`, never silent false or omission.
- Unknown media is inert until safely inspected; no remote active content is automatically fetched for hostile assertions.
- A Frozen-stage EAS contender uses a direct non-proxy deployment, no resolver, and no normative EAS Indexer. Proxy deployments may supply honestly labeled Public Validation evidence but cannot inherit a Frozen verdict.
- All code, schemas, and vectors have explicit open licenses; artwork remains hash-only unless redistribution rights are known.
- The reader makes unsolicited `UNANSWERED` items easy for the subject to inspect but does not present them to ordinary third-party viewers as accepted achievements.

## Kill and pivot conditions

Carrier selection has one rule:

1. A contender is **eligible** only if it is executable in the round, passes every semantic and carrier-discriminating trace, passes every applicable CROPS row for the target maturity, and stays within every predeclared gas/state/reconstruction bound. An unavailable EFS specification and a deliberately failing control are ineligible; they cannot win by promise.
2. Rank eligible contenders by the least total permanent protocol surface and authority/dependency risk, using a published rubric fixed before measurement.
3. If contenders fall inside the rubric's predeclared equivalence band, break the tie in order by measured developer complexity, gas/state cost, then cold-reconstruction burden.
4. If still tied, extend the existing openly licensed generic carrier rather than add EAP-specific permanent machinery.

EAS may therefore be used for the first carrier-backed validation if it is eligible and EFS is not executable. A direct non-proxy deployment is required for a Frozen EAS contender; a proxy may only support the lower stage it actually passes. EFS may win a later round only after passing the same eligibility and ranking rule. The native carrier may win whenever it is eligible and ranks best; it does not require both generic carriers to fail, but its additional EAP-specific permanent surface counts against it.

Stop expanding the MVP if:

- independent implementations cannot reproduce the output;
- any authoritative result requires an undisclosed manual judgment or proprietary API;
- the model launders token custody into attendance, identity, endorsement, or current ownership;
- the reader/index becomes non-rebuildable authority;
- the Genesis claim requires ignoring reservations, source gaps, conflicts, or media rights; or
- work expands beyond the listed traces before one complete cold reconstruction succeeds.

## Owner gate and later production choices

No importer, canonical encoding, carrier adapter, native contract code, or public transaction begins until the owner approves this bakeoff frame, its provisional assumptions, and the decision rule. Local disposable Solidity is still contract implementation and requires that authorization.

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
4. Drive only the carrier-discriminating records through direct EAS and the frozen minimal local native control; add the thin EFS lane as soon as its post-reset canonical surface is stable enough for independent vectors. Apply the single eligibility, ranking, equivalence-band, and tie-break rule above.
5. After the substrate result, add the subject-oriented reader/EFS pane, expanded evaluator attacks, media corpus, recognition lists, successor, persona, recovery, and live-finality work.

This sprint begins after owner approval of the approach. It does not require choosing the final chain topology, complete Genesis corpus, or production privacy construction.
