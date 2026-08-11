# Open Achievements Protocol

Working repository for an open, cross-application achievement and memory protocol for Ethereum and compatible systems.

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

- Credibly neutral, cypherpunk, and CROPS: censorship resistant, open source, private where possible, and secure.
- Immutable protocol contracts with no global owner or upgrade path after audit and approval.
- Permissionless creation and use: no global company controls who may define, issue, claim, or display achievements across the protocol. Individual publishers may still control their own criteria and issuer authority.
- Cross-app discovery and display without making one client, indexer, or curator authoritative.
- Non-transferable achievement meaning is preferred, while account recovery and controller changes must remain possible.
- The owner currently leans toward allowing unsolicited assignment, with acknowledgement and display controls handling spam. This is a leaning, not yet a frozen protocol decision.

## Working hypothesis

The strongest direction found so far is a carrier-neutral semantic standard with:

1. stable achievement identities and immutable definition revisions;
2. append-only award, evidence, correction, revocation, and recipient-response records;
3. a minimal immutable and adminless Ethereum reference layer;
4. optional projections into tokens, EAS, Open Badges, Verifiable Credentials, and private proof systems; and
5. optional EFS storage and discovery adapters.

This hypothesis must still be compared honestly against token-first and attestation-first designs.

Cross-app discovery, RPC-only reconstruction, and EFS's exact role remain working recommendations rather than owner-ratified architecture.

## Repository map

- [Project brief](docs/working/project-brief.md)
- [Issuance, recipient control, and spam](docs/working/issuance-consent-and-spam.md)
- [Working requirements](docs/working/requirements.md)
- [Threat model](docs/working/threat-model.md)
- [Architecture hypotheses](docs/working/architecture-hypotheses.md)
- [Prior-art landscape](docs/research/2026-08-11-landscape.md)
- [Collaborators and adjacent projects](docs/working/collaborators.md)
- [Open questions](docs/working/open-questions.md)
- [Decision-record rules](docs/decisions/README.md)
- [Proposed issuance decision](docs/decisions/0001-issuance-and-recipient-control.md)
- [Documentation status and authority](docs/README.md)

## Process

The next deliverable is a Gate 1 design review: plain-English model, terminology, product traces, requirements, non-goals, threat model, three architecture frames, falsification criteria, and no more than five owner decisions. Detailed encodings, contracts, state machines, SDK work, or deployment belong to Gate 2 only after the frame is approved.
