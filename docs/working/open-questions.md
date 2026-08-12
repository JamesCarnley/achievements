# Open questions

**Status:** live Gate 1 question inventory. Owner questions are intentionally kept small; most technical questions belong to research and prototypes.

## Open owner questions

### 1. Mainnet and L2 authority topology

EAP is Ethereum-native, but should one Mainnet deployment anchor all canonical state, should defined L2 deployments be independent authority domains, or should L2 records become canonical only through an explicit Mainnet commitment/finality rule?

**Recommendation:** decide the authority and finality semantics before identifiers or contracts. Do not let a shared frontend or bridge silently create universal state.

### 2. POAP Genesis cutoff and claim strength

What exact cutoff closes Genesis, which deployed POAP contracts are covered, and does each entry commit full token lineage, original mint, cutoff custody, normalized metadata, or linked records for each distinct observation?

**Recommendation:** use a deterministic, provenance-qualified legacy corpus with append-only recovery supplements. Never translate transferable custody into “this person attended” without separate evidence or ratification.

### 3. Public naming and private-capable issuance

If an issuer can act before subject acceptance, may it immediately publish the subject address? Must v1 also standardize private holder-carried awards, or is it sufficient that the semantic core does not preclude them?

**Recommendation:** support named public assertions and a commit/deliver/reveal seam, while deferring production ZK machinery. Clients must clearly distinguish them. A commitment needs a high-entropy opening; `hash(address)` is not private.

### 4. Portable acknowledgement versus local filtering

If unsolicited awards are allowed, should a holder's acknowledgement/pin be:

- local to each client;
- a public portable signed response;
- a private portable response disclosed selectively; or
- a hybrid where positive acknowledgement may be portable while hiding/rejection defaults to local/private?

**Recommendation:** hybrid. A portable positive acknowledgement lets a chosen collection travel across clients. Hiding/blocking should normally remain local or private so rejecting a defamatory or sensitive assertion does not amplify the association onchain.

### 5. Stable subject identity and recovery boundary

Is a subject initially an Ethereum account, an EAP principal controlled by one or more Ethereum accounts, or both through an explicit binding history?

**Recommendation:** do not freeze this until smart-account, EOA-loss, multiple-persona, and multi-L2 traces are compared.

### 6. What “immutable metadata” includes

Must every translation and display asset be frozen with a definition revision, or may new non-semantic translations/accessibility descriptions be appended without changing the revision?

**Recommendation:** immutable semantic closure plus separately provenance-bound supplemental renderings; never let supplements alter criteria or meaning.

## Specification and research questions

- Canonical encoding and domain separation.
- Stable definition/revision/award ID derivations.
- Whether awards require issuer signatures, eligibility proofs, holder signatures, or configurable combinations.
- Exact repeatability, season, tier, and prerequisite semantics.
- Event/log-only versus stored-index contract tradeoffs.
- Bounded RPC reconstruction and completeness reporting.
- Issuer rotation, compromise declaration, and backdating semantics.
- Subject recovery/re-binding and controller-history representation.
- Gas/storage anti-spam economics without privileged fees.
- Artifact closure, retention commitments, and malicious-media policy.
- Loss-aware token, EAS, Open Badges/VC, and private-proof projections.
- Cryptographic agility and 50-year offline verification bundles.
- Whether the thin EFS v2 typed-assertion profile beats EAS and a minimal EAP-native control on stability, developer surface, gas/state, bounded queries, reconstruction, and portable evidence. EFS remains a candidate carrier vocabulary, not a coequal source of achievement meaning or unqualified global authority.
- Genesis source contracts, cutoff blocks, manifest/root structure, recovery supplements, archive conflicts, and content-rights handling.

## Required architecture critics before Gate 1 closes

- architecture and protocol minimality;
- Solidity/security and immutable-deployment risk;
- privacy, identity, and unwanted-association analysis;
- standards and interoperability;
- gaming/product semantics;
- developer experience and RPC-only reconstruction; and
- independent adversarial reconciliation rather than raw report accumulation.
