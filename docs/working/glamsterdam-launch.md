# Glamsterdam launch tracker

**Status:** working plan, December 1, 2026. This records owner direction and a disposable prototype, not a production protocol decision, release announcement, or Ethereum Foundation endorsement.

## Goal and dates

- **Owner direction:** ship a public mint-and-view page for Ethereum Achievements, preserve the historical POAP archive and let eligible holders claim, and offer an “I Was There” badge for people participating in or watching Glamsterdam. Build on the real EFS v2 data model and make earned achievements visible in the EFS client.
- **Verified:** [Ethereum Foundation announcement](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule) schedules Hoodi for December 15, 2026, 19:12:24 UTC (1:12:24 p.m. Chicago). Use Hoodi as a rehearsal; mainnet activation is not announced. Keep rehearsal and mainnet badges unmistakably separate.

## Milestones

| Milestone | Owner | Evidence required | Status |
| --- | --- | --- | --- |
| Native mint and view | Achievements PM | One sample definition, one eligible dev wallet submits a real claim against the EFS v2 model on a disposable chain, then a fresh viewer reads it without a wallet. Verify a nonclaimant and distinguish an unavailable read from proven absence. Demonstrate refusal of duplicate or ineligible claims, with exact limits stated. | Assigned, not verified |
| EFS v2 dependency watch | Achievements PM | Track [contracts-v2](https://github.com/efs-project/contracts-v2), [sdk-v2](https://github.com/efs-project/sdk-v2), and [client-v2](https://github.com/efs-project/client-v2). Pin a compatible tested commit set and deployment; rerun after changes to Types, canonical bytes/IDs, permissions, transaction/read APIs, or deployment configuration. | Assigned |
| EFS client display | EFS PM and Achievements PM | Verify recipient, issuer, badge definition and claim at a pinned deployment from a fresh client session. Report whether read-back is in the prototype viewer or the actual EFS client; one does not prove the other. | Not verified |
| Hoodi rehearsal | Achievements PM; eligibility choice by project owner | Exercise one opt-in claim flow, including duplicate/invalid behavior. If native publishing is not available, rehearse time-limited signed check-ins and retain only what participants opted to share; clearly label the rehearsal. | Planned |
| POAP Genesis pilot and rollout | Achievements PM | Reproducible pilot for a real minted POAP, with source chain, contract/token, snapshot block, ownership evidence, and duplicate/bridge behavior. Expand coverage with completeness and rights reports; the pilot is not the full archive. | Planned |
| Glamsterdam mainnet release | Achievements PM; project owner go/no-go | Confirm the fork date and distribution path, test the public claim and view flow, and distinguish community check-ins from organizer-backed attendance. No announcement or public deployment implied. | Mainnet date unannounced |

## Constraints and gap routing

- Use the existing [POAP Genesis requirements](poap-genesis.md): token control is not proof of original attendance; preserve provenance and separate chain history, snapshot ownership and voluntary presentation. Do not infer rights to copy artwork or disclose private reservations.
- The claim-page UI, archive pilot and attendance rehearsal can progress in parallel. A mock UI or direct EAP/EAS display alone does **not** satisfy the requested EFS-native prototype.
- The initial public baseline includes a [local EFS v2 deployment manifest](https://github.com/efs-project/contracts-v2/blob/29077ac2d837fbb58fc3c185b9e23e248d4974d9/release/efs-deployment.json). Do not assume a public EFS v2 deployment or a working Achievements client view.
- For each gap, record pinned commits, intended behavior, observed behavior, safe reproduction or interface example, whether the fix belongs in the data model, SDK, client, or app, and the decision owner. Bring confirmed EFS gaps to the EFS PM before treating a workaround as canonical.
- A public time-window check-in establishes that a wallet checked in, not that a person watched. Organizer-linked distribution needs organizer agreement. No real signing keys or funds in the prototype, no production schema freeze, no public deployment.

**Weekly review:** record the last tested milestone, next action, owner, any model gap, and any official fork-date change. Review on Thursdays while this launch is open.
