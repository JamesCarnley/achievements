# POAP Genesis working requirements

**Status:** one owner-ratified requirement plus proposed interpretation, 2026-08-12. No import mechanism or corpus has been approved.

## Owner requirement

Existing POAPs must be included in the EAP Genesis set so the memories are not lost and communities with substantial POAP history begin with continuity rather than an empty network.

This is a required launch property, not an optional archive feature. See [DR-0002](../decisions/0002-ethereum-native-scope-name-and-poap-genesis.md).

## What Genesis should mean

**RECOMMENDATION:** Genesis is a closed, deterministic, provenance-qualified legacy corpus committed through EAP. It records what source data proves about historical POAP events and tokens at a named cutoff. It is not a mass re-mint that pretends an EAP issuer independently re-awarded every POAP.

The design should keep at least four claims separate:

1. a POAP event/drop and token existed in a particular legacy deployment;
2. a token was minted, transferred, bridged, or burned according to canonical chain history;
3. an address controlled the token at a specified block or in a named external snapshot; and
4. a present-day subject adopts, features, or proves a personal relationship to that legacy record.

These claims are not interchangeable. POAP transferability means current token control does not necessarily identify the attendee, and a historical holder is not necessarily the current controller.

## Ethereum authority boundary

Many POAPs originate on Gnosis Chain, which is not an Ethereum L2. That creates a narrow legacy boundary:

- Gnosis and any other legacy POAP deployment are evidence sources for Genesis.
- Ethereum Mainnet or a defined Ethereum L2 publishes the authoritative EAP Genesis commitment and interpretation.
- Supporting this finite import does not make arbitrary non-Ethereum chains ongoing EAP authority domains.
- Every imported record retains its source chain, contract, token/event identifiers, block basis, and confidence or completeness limits.
- Without an independently verified source-chain proof, an Ethereum commitment authenticates the imported bytes and declared procedure; it does not make Ethereum consensus retroactively verify the underlying Gnosis history.

## Candidate manifest contents

- Genesis version and deterministic cutoff block/hash for every source deployment;
- source chain and contract identifiers, verified runtime/code provenance, and event/drop/token identifiers;
- mint, transfer, bridge, and burn observations needed to interpret holder state;
- original event metadata plus exact raw bytes or a digest, media type, byte length, and location hints;
- media/artwork digests, availability observations, and content-rights or license status;
- each archive or API input, its version/snapshot date, manifest hash, and known omissions;
- normalization, deduplication, conflict-resolution, and record-ID rules;
- inclusion/exclusion reason codes and machine-readable uncertainty;
- deterministic ordering, canonical encoding, and commitment/root construction; and
- reproducible tooling and golden test vectors.

## Source discipline

Canonical source-chain events and contract state are the primary evidence for minted tokens. Preservation projects such as POAP Saver, POAPin Archive, and POAP Archive are valuable secondary sources for metadata, media, and cross-checking, but current research does not establish any of them as complete, authenticated live ownership truth.

The Genesis process must therefore:

- compare independent sources rather than silently choose one archive;
- preserve disagreements and missing data instead of inventing certainty;
- distinguish chain-derived facts from archive-derived observations;
- avoid claiming that a code license grants rights to POAP artwork or metadata; and
- exclude or explicitly segregate email reservations for which no public recipient mapping can be authenticated.

## Required edge-case traces

- a simple minted and never-transferred POAP;
- a POAP transferred once or many times;
- a bridged, burned, or duplicated representation;
- a drop present onchain but missing from one archive;
- conflicting metadata or owner snapshots;
- mutable or missing metadata and media;
- two archives assigning different normalization or identifiers;
- an unminted email reservation;
- a malicious or spoofed POAP-like contract;
- a post-cutoff transfer;
- a later-discovered pre-cutoff record; and
- a holder who wants to feature, hide, or prove a legacy POAP without making raw receipt equal endorsement.

## Minimal acceptance test before Solidity

An offchain reference importer should process a small, representative POAP sample—preferably including ETHDenver and consenting Rocket Pool or ETHStaker community examples—and produce the same normalized records, reason codes, and Genesis root on two independent runs.

The test passes only if a second implementation can:

1. reproduce every included record and exclusion from the declared sources;
2. explain every conflict and unknown without a proprietary API;
3. recompute the exact commitment;
4. distinguish source-chain history, snapshot ownership, and recipient presentation; and
5. render recognized legacy achievements without placing unreviewed or hostile material on the ordinary public profile.

## Open owner/design decisions

- What exact instant closes Genesis, and can the cutoff differ by deployment?
- Does Genesis include every canonical minted POAP, only preserved/reconstructible ones, or a core plus append-only discovered-record addenda?
- Is the canonical commitment on Mainnet, one L2, or a Mainnet-rooted multi-L2 scheme?
- Does a Genesis record model complete token history, cutoff ownership, original mint recipient, or multiple linked observations?
- What rights threshold permits EAP clients or EFS to redistribute artwork instead of only retaining hashes and user-supplied mirrors?
- Which communities and events should form the small public pilot corpus?
