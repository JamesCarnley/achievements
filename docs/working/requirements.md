# Working requirements

**Status:** Gate 1 draft. The three items under “Ratified MUST” are owner-ratified inputs. All remaining items are proposed for review and are not yet frozen.

## Ratified MUST

- EAP is Ethereum-native: Ethereum Mainnet and Ethereum L2s are its authoritative data domains. Generic cross-chain and non-blockchain canonicality are not v1 requirements.
- Existing POAPs are represented in an EAP Genesis set so their history and community continuity are not lost.
- Early EAP contracts may be upgradeable while the protocol is being validated. Upgrade/admin authority should be minimized, and immutable contracts remain the destination as soon as they are safe to freeze. Exact controls and promotion tests remain unratified mechanisms.

## Candidate MUST

### Neutrality and operation

- Anyone can publish a project/catalog and immutable achievement definition without a global administrator.
- Canonical verification and reconstruction must not require one company's API, website, indexer, subgraph, explorer, oracle, or media host.
- A frozen EAP Ethereum core has no proxy, global owner, pause switch, privileged registry, mutable fee recipient, or privileged resolver. Earlier validation deployments may be upgradeable only under a declared maturity profile with a complete privilege manifest, reconstructible implementation history, bounded control, and an objective freeze gate.
- An upgrade may not silently reinterpret already admitted canonical bytes or conceal the implementation and policy basis under which a record was admitted.
- Successor deployments coexist by explicit version; they never silently alter old records.
- Specifications, schemas, contracts, canonicalization rules, test vectors, and reference implementations have clear open-source licenses.

### Semantic identity

- Separate publisher/project identity, stable achievement key, immutable definition revision, individual award/assertion identity, evidence, evaluation result, and recipient response.
- Do not let a mutable URL, token ID, EAS UID, or contract address alone stand for semantic identity. EAP identifiers retain explicit Ethereum origin and protocol-version provenance.
- Namespace collisions and hostile project forks remain provenance-qualified rather than resolved by a universal “official app” registry.
- Anyone may assert under their own provenance, but cannot impersonate another publisher or create a holder-signed acceptance or endorsement.
- Identical content asserted by different actors remains distinguishable.

### Lifecycle

- Protocol statements and hash-bound evidence references are append-only. External evidence sources may disappear or change and must not be mistaken for immutable bytes.
- Distinguish correction, supersession, expiry, issuer revocation for fraud, reversible suspension, holder rejection, holder renunciation, and display hiding.
- Absence of a subject response is `UNANSWERED`, never accepted.
- Preserve history without forcing a client to treat an old or revoked assertion as currently effective.
- Define duplicate and repeatable achievement behavior explicitly.

### Eligibility and evidence

- Keep eligibility, progress, claim submission, award assertion, evidence, validation, recognition, and display separate.
- Every reproducible eligibility evaluation identifies its exact rule revision and basis.
- Onchain evaluations bind chain, block number and hash, target contract, code/proxy implementation where relevant, canonical inputs, raw outputs, predicate version, and finality assumptions.
- Results include `ELIGIBLE`, `INELIGIBLE`, and `UNKNOWN`; execution failure or unavailable evidence is never silently false.
- Arbitrary untrusted callbacks do not execute inside a universal immutable kernel.
- Resource use is bounded and replay is domain-separated.
- Cryptographic validity, eligibility correctness, and issuer trust are three separate verifier judgments.
- Status checks declare their source, basis time, maximum staleness, and failure behavior; unavailable or stale status is never silently treated as valid.

### Recipient control and privacy

- An unsolicited assertion may name an intended subject, but does not prove subject control, consent, endorsement, or real-world identity and does not require prominent display.
- Clients support holder-controlled hiding and filtering.
- The semantic model must not preclude holder-carried private credentials, multiple personas, or later selective-disclosure adapters. Whether v1 standardizes a private credential profile remains open.
- Documentation states clearly that hidden UI is not cryptographic privacy and public-chain facts cannot be unpublished.
- No mandatory verification request phones home to the issuer.

### Authority and recovery

- Distinguish subject, publisher, issuer, validator, witness, submitter, relayer, gas payer, controller, curator, and reader.
- Preserve semantic compatibility with EOAs, ERC-1271 smart accounts, relayed calls, device/session keys, scoped delegation, controller rotation, and issuer succession without requiring v1 to invent a general recovery cryptosystem.
- Issuer compromise, backdating, disappearance, and namespace forks have explicit semantics.
- Recovery/re-binding is not treated as commercial transfer.

### Data and durability

- Integrity-bind definitions, schemas, metadata, media, code, and evidence with digest, media type, byte length, and optional location hints.
- Content identity and availability are separate. A CID or hash proves exact bytes, not continued hosting.
- Old achievements do not silently acquire new meaning when metadata, criteria, code, or translations change.
- Media has explicit licensing/provenance and clients safely handle malicious SVG, HTML, scripts, decompression bombs, and oversized content.
- Mutable HTTP URLs are not semantic or normative dependencies. Hash-verified HTTP transport or gateways may remain usable.

### POAP Genesis continuity

- Genesis records retain the original POAP chain, deployment, event/drop identity, token identity, and the exact evidence basis used for inclusion.
- A deterministic cutoff and reproducible manifest or commitment make the closed Genesis corpus independently auditable; later corrections or discoveries are append-only addenda rather than silent mutation.
- Importing a POAP preserves a provenance-qualified legacy fact. It does not silently claim that a current EAP issuer re-awarded it, that a current account endorses it, or that transferable token ownership has always meant a non-transferable personal achievement.
- Canonical onchain history outranks convenience archives. Third-party archives may supply metadata and availability evidence but must retain their source, snapshot date, completeness limits, and conflicts.
- Unminted email reservations, missing media, burned or transferred tokens, disputed mappings, and content-rights uncertainty have explicit outcomes rather than guessed ownership.
- Gnosis Chain and any other non-L2 POAP origin are historical Genesis inputs, not coequal canonical EAP publication domains. The resulting Genesis commitment and EAP interpretation are published on Ethereum Mainnet or a defined Ethereum L2 authority domain.

### Queries

- Reconstruct public authoritative definitions, revisions, awards, issuers, subjects, evidence, and lifecycle events from Ethereum primary records. Voluntarily disclosed portable bundles may prove, cache, mirror, or export records but cannot independently create authoritative EAP state. Public reconstruction guarantees do not apply to undisclosed private records.
- Enumerations are bounded and paginated, with basis and completeness explicit.
- `UNKNOWN`, absent, omitted by an index, and false remain distinguishable.
- Independent indexers can be replaced and cross-checked.
- Mainnet/L2 records and legacy imports retain their origin and finality basis; copying or importing does not create universal current state.
- Every adapter declares which semantics it loses, especially acceptance/adoption, status, privacy, and revision identity.

## Candidate NICE

- Progressive, tiered, repeatable, seasonal, prerequisite, composite, expiring, and secret achievements.
- Local/private progress with durable completion evidence.
- Gasless signed claims and batched organizer issuance.
- Scoped app/session authorization for game-like automatic unlocks.
- Signed curator/recognition lists chosen by the user.
- Prospective enrollment and commit/deliver/reveal for privacy-sensitive achievements.
- Open Badges/CLR, VC, EAS, ERC-721/1155/account-bound, POD/GPC, SD-JWT, and other adapters.
- Rarity reports that disclose numerator, denominator, population, window, basis, and publisher.
- Localization, accessibility metadata, and multiple artifact mirrors.
- Offline verification bundles with explicit freshness limits.
- An optional Ethereum-L3 consumer profile that recognizes EAP evidence from a defined Mainnet/L2 source through an explicit bridge, proof, or checkpoint. The L3's unlock/recognition state is local application policy, not EAP source admission or unqualified current state.
- Reproducible POAP Genesis import tooling, archive comparison, and safe offline galleries.

## Candidate DEFERRED

- A production zero-knowledge achievement system.
- Generalized non-Ethereum cross-chain interoperability and automatic cross-domain finality/currentness.
- General cryptographic account-recovery protocol design.
- Onchain storage of all artwork and evidence.
- A universal economic anti-spam mechanism.
- Canonical app discovery or ranking.
- Rarity consensus.
- Social feeds, comments, scoring, recommendations, or leaderboards.

## Anti-requirements

- No governance token is required.
- No mandatory global allowlist or “verified issuer” administrator.
- No assumption that token ownership equals achievement meaning.
- No transfer market for earned semantics.
- No automatic trust, reputation, authorization, or Sybil-resistance inference from holder sets.
- No requirement to put every progress update onchain.
- No promise of permanence without an explicit retention and reconstruction model.
- No generic chain abstraction that makes Ethereum merely one optional carrier.
