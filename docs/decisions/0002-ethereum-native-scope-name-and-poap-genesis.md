# DR-0002: Ethereum-native scope, working name, and POAP Genesis

**Status:** Ratified
**Date:** 2026-08-12

## Question

Is this a generic achievement standard that may optionally use Ethereum, or an Ethereum protocol? What is its working name, and does launch preserve the existing POAP corpus?

## Owner ruling

1. **Ethereum Achievement Protocol (EAP)** is the working name for now.
2. “Achievement” includes event memories and attendance, not only game-style challenges. “Attended ETHDenver 2027” is an intended use case.
3. EAP is an Ethereum protocol. Ethereum Mainnet and Ethereum L2s are the databases that matter. Generic cross-chain or non-blockchain neutrality is not an owner goal.
4. Existing POAPs must be included in an EAP **Genesis set** so they are not lost. Their inclusion should also give EAP a starting network effect and a path into existing communities such as Rocket Pool and ETHStaker.

## Confirmation evidence

On 2026-08-12 James said:

> My goal unless I have a really good reason is to make this for Ethereum and be an Ethereum protocol. I don't remember saying I want to make this cross chain or even nonblockchain. Ethereum is primary. Ethereum and its L2s is the database that matters.

He then confirmed the working name and Genesis requirement:

> I think I'm good with Ethereum Achievement Protocol for now.

> One more requirement I have for this project is that existing POAPs need to be included into the Genesis set so they aren't lost.

## Consequences

- The earlier carrier-neutral framing with an optional Ethereum layer is superseded. EAP semantics, authority, and reconstruction are designed for Ethereum Mainnet and Ethereum L2s first.
- Other token, attestation, credential, storage, or proof formats may be compatibility adapters. They are not coequal canonical databases unless a later owner decision changes scope.
- IPFS and EFS may improve content availability, artifact closure, discovery, and applications without replacing Ethereum as protocol authority.
- Precise Mainnet/L2 topology remains open: the design still must decide whether deployments are independent authority domains, rooted to L1, or constrained in another explicit way.
- Most historical POAPs originate on Gnosis Chain. EAP may read Gnosis and other legacy POAP deployments as bounded historical Genesis sources without adopting generic cross-chain support.
- Genesis inclusion must preserve original provenance and limitations. It must not silently turn a historical token observation into a new issuer claim, recipient endorsement, identity assertion, or unbroken current-ownership claim.
- A working acronym collision remains known: “EAP” is also widely used for Extensible Authentication Protocol. This does not block the working name, but final naming and namespace clearance remain future work.

## Mechanisms not decided here

- Genesis cutoff block/date, exact source contracts, completeness threshold, and correction process.
- Whether Genesis commits raw histories, normalized records, state snapshots, or more than one of these.
- How transferred, burned, bridged, duplicated, disputed, missing-media, and unminted-reservation cases appear.
- The Mainnet/L2 authority and finality model.
- Contract interfaces, identifiers, encodings, Merkle structures, storage layout, and gas policy.
- Whether and how the EFS dashboard automatically recognizes imported POAPs.

## Alternatives considered

- A carrier-neutral achievement standard with optional Ethereum contracts.
- A generic cross-chain protocol.
- A new protocol that leaves historical POAPs available only through the old contracts and third-party archives.

## Research and proposal links

- [Project brief](../working/project-brief.md)
- [Working requirements](../working/requirements.md)
- [POAP Genesis working requirements](../working/poap-genesis.md)
- [Preservation research](../research/2026-08-11-landscape.md#preservation-and-migration)
- [Architecture hypotheses](../working/architecture-hypotheses.md)

## Supersedes / superseded by

Supersedes the optional-Ethereum and carrier-neutral recommendations in the initial working notes. No earlier ratified decision is superseded.
