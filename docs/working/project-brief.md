# Project brief

**Status:** owner source plus working interpretation, updated 2026-08-12.

## Ratified owner direction

- **Ethereum Achievement Protocol (EAP)** is the working name.
- EAP is for Ethereum Mainnet and Ethereum L2s. Those chains are the protocol's authoritative data domains; a generic cross-chain or non-blockchain standard is not the goal.
- “Achievement” includes event participation and memories, including POAP-like attendance such as “Attended ETHDenver 2027.”
- Existing POAPs must be included in an EAP Genesis set rather than abandoned. This is both a continuity requirement and a starting adoption path for communities such as Rocket Pool and ETHStaker.

The detailed Genesis representation, cutoff, source hierarchy, L1/L2 authority rules, and migration UX remain open design questions. See [DR-0002](../decisions/0002-ethereum-native-scope-name-and-poap-genesis.md).

## Owner-authored idea

Build an open standard to replace the company-controlled parts of POAP and extend the idea into cross-app achievements similar to Steam and Xbox:

- Any app can publish a catalog of achievements.
- Anyone can attempt to claim or submit an achievement for an account.
- An achievement may declare a read-only eligibility function.
- Users can view achievements from many apps in a shared collection.
- Eligibility, claiming, evidence, issuers, revocation, and privacy remain explicit rather than collapsed into token ownership.
- James is considering onchain, IPFS, and EFS storage and wants to forbid HTTP dependencies.
- Anyone can create an achievement and define its requirements.

The owner's original public framing was:

> I have a plan / design to replace POAP with a standard protocol consisting of an extensible immutable smart contract for preserving memories / achievements.
>
> I’d like to create an open, cross-app achievement standard, something combining Steam/Xbox achievements with POAP-style records of meaningful participation. Each app could publish its own catalog of achievements and a read-only eligibility function for checking whether someone has earned one, while users could view all their achievements across apps in a shared collection. The standard would keep eligibility, claiming, evidence, issuers, revocation, and privacy explicit. Images and metadata could be stored onchain once and anyone could submit their address to run the configurable verification function to see if they quality to be added to the list. Anyone can create an achievement, set the requirements, then others can claim and be proud of theirs forever.

## Working interpretation

- The later owner ruling resolves the earlier storage ambiguity: authoritative EAP records live on Ethereum Mainnet or defined Ethereum L2 domains. EFS v2 is now being evaluated as a generic typed-record/admission carrier inside those Ethereum domains as well as for digest-bound artifacts and application discovery; it is not a separate source of achievement meaning or unqualified cross-domain authority.
- “Forbid HTTP” should mean that mutable HTTP URLs are not semantic or normative availability anchors. Hash-verified bytes may still travel through an HTTP gateway or mirror without trusting that transport.
- Durable meaning requires separate definition revisions, awards/assertions, evidence, validator results, subject actions, lifecycle events, and reader recognition.
- “Forever” means preserving the historical statement and exact meaning, not guaranteeing that every reader treats a revoked, expired, disputed, or renounced assertion as currently effective.
- Definitions and earned records should remain reconstructible after the originating app disappears.

## Values

**OWNER:** The project should be cypherpunk and CROPS.

Working translation into testable properties:

- **Censorship resistance:** direct use through public Ethereum interfaces; no mandatory company API, allowlist, frontend, or global curator.
- **Open source:** openly licensed specifications, schemas, contracts, test vectors, and reference clients; reproducible builds where practical.
- **Privacy:** recipient-controlled presentation, minimized public linkage, private-persona support, no mandatory phone-home verification, and a path to selective disclosure.
- **Security:** a small auditable core, explicit trust boundaries, bounded evaluation, replay protection, artifact integrity, and distinguishable failure states. Early deployments may upgrade while learning under an explicit maturity profile; the Frozen core is adminless.

## Permissionlessness is not one property

The design must state separately whether anyone may:

1. create a project identity or catalog;
2. define an achievement;
3. publish an immutable definition revision;
4. assert, offer, issue, or claim an award;
5. submit an eligibility evaluation;
6. validate evidence;
7. index or mirror records;
8. publish a recognition or catalog list; and
9. display a record.

Permissionless publication does not imply that every issuer is trusted, every assertion is true, or every client must display it.

## Product scope

The standard should support:

- event attendance and participation memories;
- ordinary binary game achievements;
- progressive, tiered, repeatable, seasonal, prerequisite, composite, expiring, and hidden achievements;
- organizer-issued accomplishments;
- self-claims proved from public state;
- third-party witnesses and validators;
- achievements derived from public state without minting;
- private or holder-carried credentials; and
- Ethereum-native records with explicitly lossy import/export adapters where useful.

Private progress should normally stay local. The durable protocol records what was earned and the evidence basis, not every progress tick.

## Non-goals

- A universal reputation score.
- Proof of personhood, identity, safety, or trustworthiness.
- Automatic authorization based on an achievement holder list.
- A mandatory global issuer registry or canonical app directory.
- A governance token.
- A mandatory hosted indexer, gallery, oracle, or media server.
- Making every achievement public.
- Claiming that public-chain data can later be made private.
- Making non-Ethereum chains or non-blockchain carriers coequal canonical databases for v1.
- Treating a third-party POAP archive, a fixed ownership snapshot, or an unminted email reservation as self-authenticating current truth.
