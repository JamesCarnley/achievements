# DR-0003: Staged upgradeability and frozen destination

**Status:** Ratified
**Date:** 2026-08-12

## Question

Does EAP require every experimental contract to be immutable immediately, or may early implementations retain an upgrade path while the protocol is being validated?

## Owner ruling

1. EAP may use upgradeable contracts during an early learning and validation period.
2. Upgrade/admin authority is minimized rather than treated as the desired permanent architecture.
3. The destination remains immutable protocol contracts, and EAP should freeze them as soon as confidence and safety justify it.
4. A later maturity framework may define the evidence and objective trigger for promotion; this decision does not ratify a specific proxy, administrator, timelock, audit threshold, or freeze mechanism.

## Confirmation evidence

On 2026-08-12 James corrected the first CROPS draft:

> Even EFS has upgradable contracts right now as freezing them is dangerous until we are absolutely sure they are rock solid for 100 years. We might have upgradable contracts for a bit as well. But the goal is to minimize it and be immutable ASAP.

## Consequences

- EAP requirements and evaluations must distinguish early upgradeable implementations from the intended immutable destination.
- The existence of temporary upgrade authority is not by itself a rejection of the project or an early prototype.
- An upgradeable deployment cannot honestly be described as already immutable or adminless.
- Exact control safeguards, promotion tests, data-compatibility rules, and successor mechanics remain candidate requirements rather than consequences ratified by this record.

## Mechanisms not decided here

- Whether early contracts use a proxy, redeploy-and-reseed model, or another validation mechanism.
- Who controls an early upgrader and whether a multisig, security council, or timelock is used.
- Whether any upgradeable deployment may accept data advertised as durable.
- Exact feature-freeze, audit, independent-implementation, reconstruction, and renunciation gates.
- Which components, if any, remain intentionally replaceable while the semantic core is frozen.

## Alternatives considered

- Require adminless immutable contracts from the first local/testnet prototype.
- Permit permanent governance-controlled upgrades.
- Treat upgradeability as irrelevant to CROPS so long as source code is open.

## Research and proposal links

- [CROPS conformance profile](../working/crops-conformance.md)
- [Working requirements](../working/requirements.md)
- [MVP carrier bakeoff](../working/mvp-bakeoff.md)

## Supersedes / superseded by

Refines earlier working language that treated the no-proxy/no-upgrade goal as applicable from the first experiment. It does not supersede the immutable destination in the original owner direction.
