# Collaborators and adjacent projects

**Status:** research tracking only. No outreach or partnership has been authorized or performed.

## High-priority prospective collaborators

### Lightclients

On 2026-08-03, Lightclients publicly proposed an “open and ownerless version of POAP that costs nothing to serve beyond using the Ethereum RPC.” [Direct post](https://x.com/lightclients/status/2084419820456759358).

**Classification:** prospective collaborator and design convener, not yet a competing implementation. No linked specification, repository, contract, deployment, or declared working group was found.

**Derived pressure test:** canonical current-state reads should work through standard Ethereum RPC without a proprietary service; the design must state explicitly whether enumeration requires historical logs, archive access, or onchain state/checkpoints.

### Stampd / UsersFirst

**Assessment as of 2026-08-11:** among reviewed projects, [Stampd](https://github.com/UsersFirst/stampd) is the strongest narrow implementation collaborator and a direct competitor.

Potential collaboration topics:

- draft-to-final event definitions, irreversible freeze semantics, and ensuring frozen content is content-addressed or onchain rather than merely a frozen HTTPS URL;
- organizer/signer authority and rotation;
- batch issuance and EIP-712 vouchers;
- ERC-1271 and smart-wallet UX;
- separating the clean contract core from hosted control-plane dependencies;
- durable content closure; and
- interoperability between event stamps and general achievement semantics.

Before code reuse, clarify licensing: the Solidity file has an MIT SPDX marker, but the repository has no root license.

## Preservation and migration collaborators

### Owner-named Genesis communities

Rocket Pool and ETHStaker are owner-named candidates for early POAP Genesis validation and adoption. A bounded pilot could ask each community to verify exact drop identifiers, metadata digests, and intended meaning before any broader claim of community recognition.

**Boundary:** this records a proposed collaboration path only. No outreach, endorsement, rights grant, or authority to speak for either community has been established.

### POAP Saver

[POAP Saver](https://github.com/mdws-org/poap-saver) can inform import bundles, content hashing, offline galleries, and large-corpus preservation. Treat snapshots as versioned and not independently audited for completeness or origin authenticity; preserve their explicit gaps and manifests.

### POAPin Archive

[POAPin Archive](https://github.com/glorylab/poapin-archive) can inform snapshot UX, exports, manifests, and self-hostable browsing.

### POAP Archive

[POAP Archive](https://poaparchive.com) may be a useful fixed dataset. Authentication, completeness, and media/data rights require independent treatment.

## Standards communities to engage later

- [Open Badges / 1EdTech](https://www.imsglobal.org/spec/ob/v3p0) for semantic and portfolio interoperability.
- [Ethereum Attestation Service](https://attest.org) for optional attestation projection and lessons from schema/UID design.
- Ethereum standards authors around ERC-4973 and related account-bound proposals.
- [Zupass/POD](https://pod.org/) for private holder-carried presentations.
- [Hypercerts](https://github.com/hypercerts-org/hypercerts-lexicon) for evidence, evaluation, acknowledgment, and recipient-response semantics.

## Competitors worth continuing to watch

- Noox and any successor or revived oracle service.
- Otterspace forks or replacement community badge systems.
- Galxe credential/quest infrastructure.
- EtherScore.
- [TITSIA continuation platform](https://github.com/ASTROHSU/poap-continuation-platform) — concrete Base-mainnet product competitor, but its UUPS proxy, signer/relayer, Cloudflare, and Magic dependencies make it operationally controlled rather than ownerless.
- [Onchain POAPs](https://github.com/jvaleskadevs/onchain-poaps) — Base Sepolia/SSTORE2 prototype; repository-wide license unclear.
- [ISLPOAP](https://github.com/shakaleikaumaka/islpoap) — CC0 UX experiment; despite “fully onchain” wording, its artwork URL is HTTPS and its contract was documented as undeployed.
- POAP's unannounced or future open-collectibles work, if a public artifact appears.

## Outreach boundary

Public research does not authorize contacting people, representing a team, promising compatibility, or proposing collaboration on James's behalf. Record proposed outreach separately for owner approval.
