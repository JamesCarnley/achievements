# Documentation status and authority

These documents preserve the introductory research and design conversation through 2026-08-12. They are intentionally more durable than chat context, but most are **working notes**, not an approved specification.

## Authority labels

Use these labels when adding claims:

- **OWNER** — stated directly by James. A phrase such as “I lean toward” remains a preference, not a final ruling.
- **VERIFIED** — supported by a linked primary source, deployed contract, repository, or direct local evidence.
- **INFERENCE** — reasoned conclusion from one or more facts.
- **RECOMMENDATION** — agent proposal awaiting review.
- **CANDIDATE REQUIREMENT** — proposed Gate 1 acceptance criterion; not binding until ratified.
- **RATIFIED DECISION** — an explicit owner ruling recorded in `docs/decisions/`.
- **RATIFIED REQUIREMENT** — a requirement traceably derived from a ratified decision or explicitly approved specification.
- **OPEN** — unresolved question or mechanism.
- **UNVERIFIED** — a claim retained for investigation and not safe to repeat as fact.

Keep factual and normative authority separate:

- **Empirical claims:** current primary evidence and deployed code outrank secondary reports and memory. An owner decision cannot change what an external standard or deployed contract actually does.
- **Normative direction:** ratified owner decisions and ratified requirements outrank candidate requirements, recommendations, and working notes.
- **Repository state:** Git history and current files outrank remembered chat state about what has been recorded.

## Current document set

### Owner idea and working design

- [Project brief](working/project-brief.md)
- [Issuance, recipient control, and spam](working/issuance-consent-and-spam.md)
- [Requirements](working/requirements.md)
- [Threat model](working/threat-model.md)
- [Architecture hypotheses](working/architecture-hypotheses.md)
- [Collaborators](working/collaborators.md)
- [Open questions](working/open-questions.md)
- [POAP Genesis working requirements](working/poap-genesis.md)
- [CROPS conformance profile](working/crops-conformance.md)
- [MVP substrate and semantics bakeoff](working/mvp-bakeoff.md)
- [Proposed next phase](working/next-phase.md)

### Evidence

- [Introductory landscape, 2026-08-11](research/2026-08-11-landscape.md)
- [Issuance, display, and spam prior art, 2026-08-11](research/2026-08-11-issuance-display-and-spam.md)
- [Competitor and substrate kill test, 2026-08-12](research/2026-08-12-competitor-kill-test.md)
- [EFS v2 carrier evaluation, 2026-08-12](research/2026-08-12-efs-v2-carrier-evaluation.md)

### Decisions

- [Decision-record rules and template](decisions/README.md)
- [Proposed: issuance and recipient control](decisions/0001-issuance-and-recipient-control.md)
- [Ratified: Ethereum-native scope, working name, and POAP Genesis](decisions/0002-ethereum-native-scope-name-and-poap-genesis.md)
- [Ratified: staged upgradeability and frozen destination](decisions/0003-staged-upgradeability-and-frozen-destination.md)

## Decision discipline

An immutable protocol magnifies early mistakes. A recommendation becomes adopted only when James explicitly approves it. Approved design work will later live in a dated specification with a self-review and separate owner-review gate.

The current unsolicited-assignment direction is recorded in detail because it affects privacy and spam, but remains a provisional owner leaning. The Ethereum-native scope, EAP working name, and requirement to preserve existing POAPs through a Genesis set are ratified owner direction.
