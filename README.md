# Ethereum Achievement Protocol

Working repository for an open, cross-application achievement and memory protocol for Ethereum Mainnet and Ethereum L2s.

The project aims to combine durable POAP-like memories with Steam/Xbox-style achievements while removing the dependency on one company, hosted API, privileged issuer registry, or upgrade administrator. Any app should be able to publish an achievement catalog. Achievements should remain understandable and verifiable after the original app disappears.

## Status

**Gate 1: requirements and architecture research.** No contract architecture has been approved, and no contracts should be implemented or deployed yet.

This repository distinguishes:

- **Owner direction** — James's stated goals or preferences.
- **Verified evidence** — checked against a primary source, deployed contract, or repository.
- **Inference** — a conclusion drawn from evidence.
- **Recommendation** — a proposed direction awaiting owner review.
- **Open question** — deliberately unresolved.

## Current owner direction

- **Ethereum Achievement Protocol (EAP)** is the working name. “Achievement” includes event participation and attendance memories such as “Attended ETHDenver 2027,” not only game challenges.
- EAP is an Ethereum protocol. Ethereum Mainnet and Ethereum L2s are the authoritative data domains; generic cross-chain or non-blockchain portability is not a v1 goal.
- Credibly neutral, cypherpunk, and CROPS: censorship resistant, open source, private where possible, and secure.
- Immutable protocol contracts with no global owner or upgrade path after audit and approval.
- Permissionless creation and use: no global company controls who may define, issue, claim, or display achievements across the protocol. Individual publishers may still control their own criteria and issuer authority.
- Cross-app discovery and display without making one client, indexer, or curator authoritative.
- Non-transferable achievement meaning is preferred, while account recovery and controller changes must remain possible.
- The owner currently leans toward allowing unsolicited assignment, with acknowledgement and display controls handling spam. This is a leaning, not yet a frozen protocol decision.
- Existing POAPs must be represented in an EAP Genesis set so their history is preserved and existing communities have a continuity path. Exact coverage and treatment of non-public reservations remain open.

## Working hypothesis

The strongest direction found so far is an Ethereum-native semantic protocol with:

1. stable achievement identities and immutable definition revisions;
2. append-only award, evidence, correction, revocation, and recipient-response records;
3. a minimal immutable and adminless Ethereum publication and reconstruction layer;
4. optional, explicitly lossy projections into tokens, EAS, Open Badges, Verifiable Credentials, and private proof systems; and
5. optional EFS storage and discovery adapters.

This hypothesis must still be compared honestly against token-first and attestation-first designs.

The exact relationship among Mainnet and multiple L2 deployments, RPC-only reconstruction, Genesis mechanics, and EFS's role remain working questions rather than owner-ratified architecture.

## Repository map

- [Project brief](docs/working/project-brief.md)
- [Issuance, recipient control, and spam](docs/working/issuance-consent-and-spam.md)
- [Working requirements](docs/working/requirements.md)
- [Threat model](docs/working/threat-model.md)
- [Architecture hypotheses](docs/working/architecture-hypotheses.md)
- [Prior-art landscape](docs/research/2026-08-11-landscape.md)
- [Competitor and substrate kill test](docs/research/2026-08-12-competitor-kill-test.md)
- [CROPS conformance profile](docs/working/crops-conformance.md)
- [MVP substrate and semantics bakeoff](docs/working/mvp-bakeoff.md)
- [Collaborators and adjacent projects](docs/working/collaborators.md)
- [Open questions](docs/working/open-questions.md)
- [Decision-record rules](docs/decisions/README.md)
- [Proposed issuance decision](docs/decisions/0001-issuance-and-recipient-control.md)
- [Ratified Ethereum scope, working name, and POAP Genesis decision](docs/decisions/0002-ethereum-native-scope-name-and-poap-genesis.md)
- [POAP Genesis working requirements](docs/working/poap-genesis.md)
- [Proposed next phase](docs/working/next-phase.md)
- [Documentation status and authority](docs/README.md)

## Process

Gate 1A now has a candidate CROPS profile and bounded competitor/substrate kill test. Subject to owner approval, the recommended executable sequence is an offchain semantic vertical slice and POAP Pilot Genesis, independent reconstruction, then a fair local comparison of a verified non-proxy EAS carrier and a frozen minimal kernel. Production Solidity remains a later, separately approved gate.
