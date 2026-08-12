# Architecture hypotheses

**Status:** pre-bakeoff working notes. Ethereum authority scope is owner-ratified; contract shape, domain coordination, storage layout, and record semantics remain open.

## Ratified architecture boundary

EAP is Ethereum-native. Ethereum Mainnet and Ethereum L2s are the authoritative data domains; an optional-Ethereum, generic carrier-neutral, or generic cross-chain core is no longer a candidate direction. Exact Mainnet/L2 authority and finality rules remain unresolved. See [DR-0002](../decisions/0002-ethereum-native-scope-name-and-poap-genesis.md).

## Frame A — token first

Each award is represented directly as an ERC-721, ERC-1155, or account-bound token.

**Strongest case:** immediate wallet compatibility, familiar minting, onchain ownership, cheap ERC-1155 batches, and existing marketplace/explorer tooling.

**Main risks:** token IDs and balances collapse semantics into ownership; transfer restrictions do not solve key rotation or privacy; metadata and enumeration often depend on hosted systems; unsolicited tokens are spam; issuer/admin/revocation models fragment; private credentials fit poorly.

**Falsification criterion:** reject as the semantic core if account recovery, immutable revisions, evidence, nuanced lifecycle, and private presentation require nonstandard side registries that contain the real meaning.

## Frame B — attestation or credential first

Represent awards through either a public attestation registry or holder-carried credentials such as Open Badges/VCs.

**Strongest case:** public registries offer onchain currentness and composability; holder-carried credentials offer portable signed objects, offline verification, and better subject-controlled presentation. Both provide better issuer/subject/evidence vocabulary and standards interoperability than raw token balances.

**Main risks:** generalized registries do not supply achievement identity, recipient response, executable evidence, or durable discovery; holder-carried credentials need status/currentness and delivery rules; onchain schemas and UIDs can become chain-bound identities; public attestations create correlation and spam while offchain status services reintroduce availability dependencies. Deployment trust is separate from source-code capability: the official Base/Optimism EAS predeploys are upgradeable proxies even though direct EAS source contracts are adminless.

**Falsification criterion:** reject as the core if one existing carrier's IDs, trust model, upgrade policy, service, or proof suite becomes a permanent semantic dependency. Conversely, reuse a verified non-proxy carrier if a thin EAP profile passes the full reconstruction and lifecycle traces without privileged infrastructure.

## Frame C — Ethereum-native semantic records with optional projections

Define stable EAP achievement identities, immutable revisions, award/assertion records, evidence, lifecycle, and recipient responses through a minimal immutable Ethereum publication/admission layer. Tokens, EAS, Open Badges/VCs, private proofs, EFS, and other formats are explicitly scoped adapters or applications rather than coequal canonical carriers.

**Strongest case:** preserves meaning across Ethereum Mainnet/L2 domains and lossy projections; supports public and private-capable paths; lets old records survive replacement clients and successor contracts without making Ethereum optional.

**Main risks:** greater specification burden; canonical encoding and identity design become consensus-critical; wallet UX is less automatic; discovery and indexing must be specified carefully; adapters can be lossy or inconsistent.

**Falsification criterion:** reject or narrow it if independent implementations cannot produce identical IDs, verify portable bundles, reconstruct state through ordinary RPC, and project into simple developer workflows without a hidden canonical service.

## Provisional recommendation

**RECOMMENDATION:** Frame C, revised to honor the Ethereum-native boundary and layered as:

1. **Ethereum Achievement Protocol:** terms, Ethereum-qualified identities, canonical encodings, definitions/revisions, assertions, evidence, recipient responses, lifecycle, and Mainnet/L2 authority rules.
2. **Ethereum contracts:** permissionless publication/admission, replay protection, compact events or storage, bounded canonical reads, and version discovery. Validation deployments may be transparently upgradeable; a frozen release is adminless and changes only through explicit successors.
3. **Candidate thin EFS v2 profile:** reusable Types, author-neutral Records, signed authored Occurrences, bounded indexes, and realm-qualified admission. This is the leading generic-carrier hypothesis, not an adopted dependency while EFS bytes and IDs remain in flux.
4. **Optional compatibility adapters:** tokens, EAS, Open Badges/VCs, private-proof presentations, and legacy imports, each declaring semantic loss.
5. **Clients/SDKs:** progress, evaluator execution, wallet ceremonies, curator lists, spam filtering, indexing, galleries, and safe media rendering.

The achievement itself is an earned semantic relationship or occurrence, not inherently an NFT. A non-transferable token can project that fact into wallet tooling. A transferable commemorative collectible, if desired, should be a separately linked artifact rather than the earned achievement.

## Immutability hypothesis

- Definitions and exact revisions are immutable.
- Issued assertions, evidence bundles, and validation results are immutable occurrences.
- Corrections, revocations, suspensions, expiry, supersession, and recipient responses are new records.
- Publisher and issuer controller histories evolve explicitly without changing old signatures.
- Early experimental/public-validation deployments may use fully disclosed and bounded proxy upgrades while semantics are being learned.
- A frozen protocol deployment has no proxy/upgrader, owner, pause, denylist, mutable canonical registry, or privileged resolver; later change happens through opt-in successors.
- The semantic format must stabilize before outsiders are invited to create data represented as durable, and upgrades must never silently reinterpret earlier bytes.
- Reader recognition and client presentation are contextual and mutable by the reader/user.

## Eligibility hypothesis

An evaluator descriptor may identify a pure rule, onchain view, proof verifier, offchain evidence format, or issuer-trusted process. A result is always basis-qualified and tri-state. The universal core should not synchronously invoke arbitrary mutable contracts. Optional evaluators may execute under a gas bound and return structured failure/unknown states.

## EFS hypothesis

EFS v2 should be evaluated as EAP's primary **generic semantic carrier**, not merely as an artifact host. Its candidate TypeRevision / Record / Envelope / Occurrence split maps cleanly to achievement definitions, assertions, evidence, lifecycle, and recipient responses while keeping authorship distinct from content. Its Realm model also gives EAP a principled way to distinguish portable signed evidence from domain-qualified admission and current state.

This does not make EFS the source of achievement meaning or one global EAP authority. EAP owns the domain Types and reducers; a named Ethereum Realm supplies admission, ordering, indexes, and basis. EFS paths, folders, lenses, KEL, OS, and generic validators remain outside the thin profile unless a required trace earns them.

EFS v2 is currently too unsettled to adopt as a production dependency. See the [EFS carrier evaluation](../research/2026-08-12-efs-v2-carrier-evaluation.md). Semantic records must still integrity-bind exact artifact bytes and may include plural location hints. Neither a CID nor an onchain locator proves continued availability; hash-verified transport may be used without making mutable URLs semantic anchors.

## POAP Genesis hypothesis

The Genesis set should be an Ethereum-published commitment to provenance-qualified POAP history, not a mass replacement mint. A legacy record preserves exact source-chain facts and their limitations; later holder adoption, community recognition, or organizer ratification can add stronger EAP statements without rewriting Genesis.

Gnosis Chain is a bounded historical source for legacy POAP evidence, not an ongoing EAP authority domain. Publishing a commitment on Ethereum authenticates the exact imported corpus and procedure; absent a source-chain proof mechanism, it does not make Ethereum consensus retroactively verify every Gnosis fact.

## Bakeoff traces still required

- POAP-like event attendance;
- automatic normal game achievement;
- hidden game achievement;
- progressive/tiered and repeatable achievement;
- onchain public-state proof;
- organizer-issued offchain fact;
- duplicate/replay attempt;
- issuer rotation and compromise/backdating;
- issuer/app disappearance and hostile fork;
- correction, expiry, revocation, dispute, rejection, and renunciation;
- Mainnet/L2 copy, replay, origin, and finality behavior;
- legacy Gnosis POAP import, transfers, burns, conflicting archives, and missing media;
- unwanted assignment;
- private persona and selective presentation; and
- import/export through tokens, EAS, Open Badges/VC, and EFS.
