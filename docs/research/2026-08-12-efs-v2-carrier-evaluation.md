# EFS v2 as an EAP carrier

**Status:** working evaluation, 2026-08-12. This is not an adoption of EFS v2, an EAP wire specification, or a claim that EFS v2 is frozen. The authority/status conclusions reflect the checked-in EFS planning repository at `07f9cdd`. The concrete `TypeRevision` / `Record` / `Envelope` / `Occurrence` mapping is an unversioned candidate reported by the active EFS design task and is treated here as a provisional EAP pressure-test proposal, not durable EFS authority.

## Conclusion

EFS v2 is the strongest **semantic-carrier hypothesis** for EAP, but it is not yet a safe production dependency.

The candidate EFS split among immutable typed content, authored occurrences, and realm-local admission is unusually well matched to EAP. It could give EAP stable record identity, batched issuer signatures, generic typed relationships, onchain indexes, and exact signed evidence that can be copied from an Ethereum L2 to an L3 without changing its semantic identity.

The blocker is maturity, not conceptual fit. EFS v2 is being restarted as a greenfield design. Its `TypeRevision`, `Record`, `Envelope`, `Occurrence`, `Principal`, `Realm`, and receipt shapes remain candidates; canonical bytes, ID formulas, authority grammar, index APIs, upgrade succession, and several reducers are still in flux. EAP must not freeze those provisional terms by accident.

**Recommendation:** make EAP a deliberate EFS v2 pressure test now, but keep the storage/admission carrier behind a narrow adapter until EFS freezes its canonical bytes and IDs. Compare the same EAP semantic traces through:

1. a thin EFS v2 typed-assertion profile;
2. a direct, non-proxy EAS profile; and
3. a minimal EAP-native carrier used as a complexity control.

EAP should define achievement meaning and lifecycle. A generic carrier should only supply reusable records, authorship, admission, indexes, and reconstruction.

## Source and authority boundary

The controlling checked-in EFS ruling is the 2026-08-08 greenfield restart in `EFS/planning/Decisions.md`. It requires universal deterministic EFS identities, canonical minimal records, derived identifiers, immutable non-retroactive shared context, and narrow independently testable modules; it makes EAS and every inherited v1/v2 mechanism re-earn inclusion.

`EFS/planning/Kanban.md` explicitly treats the older native-envelope, EAS 1.5, and v1 designs as evidence rather than competing frozen implementations. `EFS/planning/Designs/efsv2/README.md` likewise warns that nothing in that directory is ceremony-final.

Accordingly, this document distinguishes:

- **surviving EFS requirements:** useful inputs that the current EFS task reports as owner-adopted or retained;
- **candidate EFS mechanisms:** promising shapes that EAP can pressure-test; and
- **EAP recommendations:** conclusions for this project that still require owner review.

## Provisional pressure-test model

The following decomposition is not present as a post-reset normative specification in the checked-in EFS corpus. EAP may use it to expose requirements and awkward edges to the EFS design, but must not cite it as an adopted EFS interface.

| Candidate concept | Current meaning | Likely EAP use |
| --- | --- | --- |
| `TypeRevision` | Immutable reusable semantic schema with canonical shape, bounded fields, typed references, constraints, and logical index declarations | EAP project, achievement revision, assertion, evidence, lifecycle, response, and legacy-observation types |
| `Record` | Author-neutral exact typed content with a content-derived identity | One immutable EAP statement body, independent of who republishes it |
| `Envelope` | One signed ordered batch sharing a Principal, Actor, authority witness, and immutable context | A game or organizer signs one or many award occurrences in one batch |
| `Occurrence` | One authored assertion in an Envelope, provisionally addressed by `(EnvelopeId, entryIndex)` | “Issuer I asserted record R,” distinct from another issuer asserting identical content |
| `Principal` | Stable logical identity | Publisher, issuer, subject persona, curator, or validator identity that can survive key changes |
| `Actor` | Replaceable or scoped key/account acting for a Principal | EOA, ERC-1271 account, app/session key, or delegated organizer key; verification and authorization remain source-basis-qualified |
| `Realm` | Named deployment/authority domain that admits and orders Occurrences, maintains indexes and qualified current state, and emits receipts | A defined Ethereum Mainnet/L2 EAP admission domain |
| `AdmissionReceipt` | Realm-bound proof/basis that an Occurrence was admitted under that realm's rules | Source-qualified ordering, validation basis, and reconstruction anchor |

The decomposition could address several EAP requirements cleanly, subject to unresolved EAP identity and lifecycle choices:

- identical achievement content can have one shared content identity while different issuers remain distinguishable. The bakeoff must decide whether stable issuer identity is committed inside the assertion body, derived from the Envelope Principal plus an authority proof, or bound by both; relying on only a transient Actor key is insufficient for re-carriage and controller rotation;
- submitter and gas payer need not become the semantic author;
- definitions, assertions, evidence, recipient responses, and lifecycle statements can all be immutable records rather than bespoke kernel kinds;
- a Type can declare the exact equality/reference indexes EAP needs; and
- current state can be a deterministic realm-qualified reduction without mutating history.

Likewise, withdrawing one EFS Occurrence only changes that carriage. It is not the same as revoking an EAP assertion. The EAP bakeoff needs a stable assertion target and must test how one lifecycle statement is discovered and reduced across multiple carriages; cross-realm consistency is not assumed.

It does **not** remove the need for an EAP specification. EAP still owns the meaning of eligibility, issue/claim flows, recipient acknowledgement, correction, suspension, revocation, renunciation, spam/display views, privacy profiles, and POAP Genesis claims.

## Example mapping

Consider “Won 100 matches in Game X” on an Ethereum L2:

1. `AchievementRevision` is an EAP Record typed by an immutable EAP TypeRevision.
2. The game's stable Principal authorizes an Actor, perhaps a scoped smart-account session key.
3. The game signs an Envelope containing an `Assertion` Record naming the achievement revision, subject persona, evidence basis, and issuance nonce.
4. The assertion's Occurrence is admitted by the L2 Realm and receives an L2-qualified receipt and order.
5. Later revocation, correction, recipient acknowledgement, or renunciation are new typed Records and Occurrences. The original bytes remain unchanged.

An EAP reader derives at least four views rather than one token balance:

- raw authored history;
- issuer-current state;
- holder-authored presentation; and
- reader-selected recognition.

## L2 to L3: what portability really means

Suppose Game X launches a new L3 and wants an old L2 achievement to unlock an item. Export:

- the required TypeRevision closure;
- exact Record bytes;
- the signed Envelope and selected Occurrence; and
- optionally the L2 AdmissionReceipt plus a source finality/state proof.

The L3 can recompute the TypeRevision, Record, Envelope, and Occurrence identities and retain the package as foreign evidence. A direct-key signature may be checked against the frozen source signing domain, but it proves only that key signed those bytes—not that the key was authorized for the issuer at the relevant time. An ERC-1271 signature is not independently portable by calling a lookalike destination address; it requires the source account code/state and authorization basis or a verified source admission proof.

The following do **not** become portable merely because the bytes are:

- L2 finality or block canonicality;
- the L2 Realm's admission or policy result;
- current Principal-to-Actor authorization;
- later key revocation, assertion withdrawal, or issuer correction;
- current binding, selection, lens, or recognition result;
- index completeness or proof of absence; and
- an unqualified global chronology or “current” state.

Therefore an L3 unlock policy must say what it accepts:

1. signature bytes as an unauthoritative historical artifact, with no issuer-authority claim unless the source authorization basis also verifies;
2. the signature plus a verified L2 admission/finality proof;
3. a consumer-local recognition/unlock record under the L3 game's policy; or
4. a source checkpoint with a declared freshness/revocation window.

An L3 contract needs an explicit verifier, bridge, or locally installed commitment. Otherwise it must treat the package as unqualified evidence. EFS cannot make cross-domain trust synchronous or automatic.

This preserves EAP's ratified scope: Ethereum Mainnet and L2s remain EAP authority domains, while an L3 may consume or locally recognize portable EAP evidence without calling its local decision EAP admission, source status, or a second source of global truth.

## Thinnest useful EFS profile

An EAP/EFS integration should be a **portable typed-assertion profile**, not “EAP imports the whole filesystem.”

Include only:

- canonical TypeRevision encoding and identity;
- canonical Record encoding and identity;
- signed Envelope and Occurrence reference;
- an explicit Principal plus a minimal direct-Actor authority profile;
- source Realm/basis fields for imported admission evidence;
- bounded enumeration by Type and the exact scalar/reference indexes EAP needs; and
- EAP-owned admission, ordering, withdrawal, and current-state reducers.

Exclude unless a named trace proves the need:

- paths, folders, mounts, packages, and OS concepts;
- generic tag/property UI;
- social lenses and trust compilation;
- full KEL/recovery/device management;
- arbitrary validator plugins;
- live cross-chain authority machinery;
- EAS projection; and
- EFS media/mirror machinery unrelated to a required EAP artifact.

A developer should be able to publish and verify an achievement without learning EFS filesystem vocabulary. If the thin SDK cannot make that true, the profile is too heavy.

## Three-carrier comparison

| Criterion | EFS v2 profile | EAS profile | Minimal EAP-native carrier |
| --- | --- | --- | --- |
| Current maturity | Greenfield candidate; bytes and IDs not frozen | Implemented and widely integrated; deployment trust varies | Does not exist yet |
| Stable portable semantic identity | Explicit design goal | EAS UID is occurrence/deployment-shaped rather than a universal semantic ID | Can be designed exactly for EAP |
| Typed reusable data | Strong candidate TypeRevision model | Mature schemas; schema/deployment details are EAS-specific | Only what EAP builds |
| Authorship versus content | Candidate Record/Occurrence split is a strong fit | Attestation UID naturally binds attester/recipient/time/data | Must be designed |
| Cross-realm evidence | Explicitly separates portable evidence from realm currentness | Import/export needs an EAP semantic layer | Must be designed |
| Onchain query model | Logical indexes are a surviving EFS requirement but exact API is in flux | Base attestations reconstructible; richer indexing is usually external or an added contract | Can optimize for EAP's exact bounded queries |
| Dependency cost | Risks inheriting unfinished EFS concepts and timeline | Risks EAS-shaped identity, version/deployment differences, and proxy predeploys | Risks reinventing EFS/EAS plus a new audit/spec burden |
| Strategic value | Validates EFS through its intended application class | Uses mature Ethereum prior art | Maximum local simplicity if genuinely smaller |

No option wins by brand or familiarity. Use identical semantic traces and predeclared measurements.

## Adoption test

EFS v2 should win the EAP carrier decision only if it can demonstrate all of the following:

- the thin profile represents every required EAP trace without adding an EAP-specific kernel primitive;
- exact semantic IDs survive copying and independent admission;
- realm-qualified authority is explicit and testable;
- ordinary-RPC reconstruction and required queries remain bounded;
- a game developer can use a small EAP SDK without understanding the wider EFS stack;
- canonical EFS bytes and IDs freeze before EAP accepts durable public authorship; and
- EAP can still export and verify its records if the EFS project or preferred client disappears.

EAP should not use EFS v2 if any of these falsifiers survives testing:

1. EAP needs production-stable durable data before EFS freezes its canonical Type/Record/Envelope surfaces.
2. EAP gains no material value from reusable Types, universal IDs, portable signatures, or generic backlinks, and the EFS subset is measurably heavier than a small native assertion.
3. The product requires an L3 to inherit L2 finality, current authorization, or revocation without an explicit verifier/bridge/commitment, or to turn consumer-local recognition into a second unqualified EAP authority.
4. Required queries are mostly range, full-text, ranking, arbitrary joins, or mutable aggregates outside EFS's bounded onchain index contract.
5. EAP cannot accept append-only evidence and realm-qualified currentness.

The EAP-native option must also earn its existence under the same common rule: pass every eligibility gate, then rank all eligible contenders by permanent surface and authority/dependency risk, with predeclared DX/gas/reconstruction tie-breakers and final extension bias. “We can customize it” is not enough justification for another permanent contract and data standard; neither is EFS association enough to select EFS.

## Next pressure test

Before production Solidity:

1. Freeze EAP's logical traces and expected reducer outcomes independently of any carrier's final bytes.
2. Map the provisional EAP records into the current EFS candidate model and return every awkward field, missing index, or leaky abstraction to the EFS design as evidence.
3. Keep an adapter boundary so EFS byte changes do not rewrite EAP application code.
4. Once EFS publishes a candidate canonical encoding, run the same fixtures through EFS, direct non-proxy EAS, and the deliberately minimal native control.
5. Measure developer surface, byte/gas cost, state growth, RPC reconstruction, portability, authority clarity, and independent implementation agreement.

Until then, the honest status is: **EFS v2 is EAP's leading generic-carrier hypothesis and architecture donor, not an adopted, versioned, or deployable substrate.**
