# Open questions

**Status:** live Gate 1 question inventory. Owner questions are intentionally kept small; most technical questions belong to research and prototypes.

## Open owner questions

### 1. Public naming and private-capable issuance

If an issuer can act before subject acceptance, may it immediately publish the subject address? Must v1 also standardize private holder-carried awards, or is it sufficient that the semantic core does not preclude them?

**Recommendation:** support named public assertions and a commit/deliver/reveal seam, while deferring production ZK machinery. Clients must clearly distinguish them. A commitment needs a high-entropy opening; `hash(address)` is not private.

### 2. Portable acknowledgement versus local filtering

If unsolicited awards are allowed, should a holder's acknowledgement/pin be:

- local to each client;
- a public portable signed response;
- a private portable response disclosed selectively; or
- a hybrid where positive acknowledgement may be portable while hiding/rejection defaults to local/private?

**Recommendation:** hybrid. A portable positive acknowledgement lets a chosen collection travel across clients. Hiding/blocking should normally remain local or private so rejecting a defamatory or sensitive assertion does not amplify the association onchain.

### 3. Stable subject identity and recovery boundary

Is a subject initially an Ethereum account, a chain-neutral principal controlled by accounts, or both through profiles/adapters?

**Recommendation:** do not freeze this until smart-account, EOA-loss, multiple-persona, and cross-chain traces are compared.

### 4. What “immutable metadata” includes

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
- Whether EFS earns a role as artifact-location adapter, application profile, optional record carrier, or none of these during the architecture bakeoff.

## Required architecture critics before Gate 1 closes

- architecture and protocol minimality;
- Solidity/security and immutable-deployment risk;
- privacy, identity, and unwanted-association analysis;
- standards and interoperability;
- gaming/product semantics;
- developer experience and RPC-only reconstruction; and
- independent adversarial reconciliation rather than raw report accumulation.
