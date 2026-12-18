# Glamsterdam launch tracker

**Status:** working plan, December 1, 2026. This records owner direction and a disposable prototype, not a production protocol decision, release announcement, or Ethereum Foundation endorsement.

## Goal and dates

- **Owner direction:** ship a public mint-and-view page for Ethereum Achievements, preserve the historical POAP archive and let eligible holders claim, and offer an “I Was There” badge for people participating in or watching Glamsterdam. Build on the real EFS v2 data model and make earned achievements visible in the EFS client.
- **Verified:** [Ethereum Foundation announcement](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule) schedules Hoodi for December 15, 2026, 19:12:24 UTC (1:12:24 p.m. Chicago). Use Hoodi as a rehearsal; the [released mainnet consensus configuration](https://github.com/ethereum/consensus-specs/blob/v1.7.0/configs/mainnet.yaml#L792) schedules Glamsterdam (Gloas) for January 26, 2027, 14:40:23 UTC (8:40:23 a.m. Chicago), epoch 505600. This is not proof of activation or client readiness. Keep rehearsal and mainnet badges unmistakably separate.

## Milestones

| Milestone | Owner | Evidence required | Status |
| --- | --- | --- | --- |
| Native mint and view | Achievements PM | One sample definition, one eligible dev wallet submits a real claim against the EFS v2 model on a disposable chain, then a fresh viewer reads it without a wallet. Verify a nonclaimant and distinguish an unavailable read from proven absence. Demonstrate refusal of duplicate or ineligible claims, with exact limits stated. | Passed on a disposable chain in the standalone prototype; see December 3 review |
| EFS v2 dependency watch | Achievements PM | Track [contracts-v2](https://github.com/efs-project/contracts-v2), [sdk-v2](https://github.com/efs-project/sdk-v2), and [client-v2](https://github.com/efs-project/client-v2). Pin a compatible tested commit set and deployment; rerun after changes to Types, canonical bytes/IDs, permissions, transaction/read APIs, or deployment configuration. | Assigned |
| EFS client display | EFS PM and Achievements PM | Verify recipient, issuer, badge definition and claim at a pinned deployment from a fresh client session. Report whether read-back is in the prototype viewer or the actual EFS client; one does not prove the other. | Standalone prototype passed; actual EFS client display is not verified |
| Hoodi rehearsal | Achievements PM; eligibility choice by project owner | Exercise one opt-in claim flow, including duplicate/invalid behavior. If native publishing is not available, rehearse time-limited signed check-ins and retain only what participants opted to share; clearly label the rehearsal. | Planned |
| POAP Genesis pilot and rollout | Achievements PM | Reproducible pilot for a real minted POAP, with source chain, contract/token, snapshot block, ownership evidence, and duplicate/bridge behavior. Expand coverage with completeness and rights reports; the pilot is not the full archive. | Planned |
| Glamsterdam mainnet release | Achievements PM; project owner go/no-go | Confirm the fork date and distribution path, test the public claim and view flow, and distinguish community check-ins from organizer-backed attendance. No announcement or public deployment implied. | January 26, 8:40 a.m. Chicago in released consensus configuration |

## Constraints and gap routing

- Use the existing [POAP Genesis requirements](poap-genesis.md): token control is not proof of original attendance; preserve provenance and separate chain history, snapshot ownership and voluntary presentation. Do not infer rights to copy artwork or disclose private reservations.
- The claim-page UI, archive pilot and attendance rehearsal can progress in parallel. A mock UI or direct EAP/EAS display alone does **not** satisfy the requested EFS-native prototype.
- The EFS PM verified a matching candidate baseline in the [client vendor lock](https://github.com/efs-project/client-v2/blob/5a5376d4dd6171121604cee6acc191ae62e2a76d/vendor/README.md): client `5a5376d`, SDK `9a44046`, dev fixture `3bcd21c`, contracts `19891fe`. Its [deployment manifest](https://github.com/efs-project/sdk-v2/blob/9a44046fe04f5876543c0ce84a43256657204333/protocol-inputs/contracts/release/efs-deployment.json) is for local chain `31337`. Begin at the [native app write/read test](https://github.com/efs-project/contracts-v2/blob/19891feb6284b754e46e738203d4730698381fa1/test/consumer/NativeApp.t.sol#L67); pins become tested for Achievements only when its own end-to-end test passes. Do not assume a public EFS v2 deployment or a working Achievements client view.
- For each gap, record pinned commits, intended behavior, observed behavior, safe reproduction or interface example, whether the fix belongs in the data model, SDK, client, or app, and the decision owner. Bring confirmed EFS gaps to the EFS PM before treating a workaround as canonical.
- A public time-window check-in establishes that a wallet checked in, not that a person watched. Organizer-linked distribution needs organizer agreement. No real signing keys or funds in the prototype, no production schema freeze, no public deployment.

## POAP archive inputs for the pilot

- [POAP Archive](https://poaparchive.com/) publishes an August 2026 SQLite/WebP snapshot, approximately 15 GB, with checksums and a documented schema. Its owner addresses are historical snapshot observations; its reservation fields are aggregate. Package coverage and checksum verification are still open.
- [EveryBadge](https://ipfs.everybadge.org/) publishes a smaller 145 MB IPFS metadata root and a [per-drop corpus registry](https://github.com/mdws-org/poap-saver/tree/main/registry/corpus). Start by pinning a source version and looking up one public drop, rather than recrawling POAP or copying the full artwork corpus. Availability, coverage, and artwork rights are separate questions.
- Proposed legacy acceptance test: resolve the selected public drop from an archived source; record the source version, content digest, chain, contract and token; independently verify historical ownership at an explicit block and validate claim-time control under the chosen policy. A media checksum is not ownership evidence. Use rights-safe metadata and do not import private reservations. This work does not block the native mint-and-view prototype.

## December 3 weekly review

- The local-only prototype at `2f2df60` recorded a real EFS v2 claim and verified a fresh, walletless read in its **standalone viewer**, not the actual EFS client. It used the candidate pin set above on local chain `31337`. Its recorded tests also distinguish absent from unavailable and reject invalid and duplicate claims. This is not a public release or evidence of issuer endorsement.
- The observed next integration gaps are a supported, basis-pinned SDK read of generic Records and a way for the client to display non-File Records. The standalone viewer used a narrow `LedgerReads` adapter; do not model achievements as Files. Retest against the client pin chosen for the integration, not a newer SDK or contracts pin in isolation.
- The [Fusaka POAP](https://poap.gallery/drops/214812) is a separate candidate for testing chain-qualified legacy evidence: the [distribution](https://ethereumupgrades.com/#poap) advertised Arbitrum One minting for a paid route. A matching on-chain receipt remains to be verified; holding a token does not establish attendance.
- Next proof: claim once and verify it from a fresh session of the actual EFS client. December 15 remains a Hoodi rehearsal; no mainnet date verified.

## December 10 weekly review

- **Mainnet planning:** Core developers kept January 26, 2027 as the conditional target on [ACDC #193](https://github.com/ethereum/pm/tree/master/.github/ACDbot/artifacts/acdc/2026-12-10_193), declining the February 2 proposal. This depends on a successful Hoodi rehearsal and is not a finalized activation announcement. The Foundation's December 15 Hoodi schedule is unchanged.
- **Native client:** The Achievements prototype is still at `2f2df60`, with its original standalone proof. The [current EFS client vendor lock](https://github.com/efs-project/client-v2/blob/main/vendor/README.md) uses SDK and fixture `032f237` (fixture seed 6, contracts `e51cfe9`); this is a retest candidate, not a compatibility claim. Next: capture one claim receipt and a fresh walletless display in the actual EFS client, using matching pins and the deployment genesis hash. Achievements PM owns the retest; EFS PM owns any confirmed SDK or client integration gaps.
- **Legacy POAP:** Verified a successful [Arbitrum One mint receipt](https://arbiscan.io/tx/0x39850c211b167c40073d4b149570268b122ba472c264018ef5d039f84aea82f3) at block `406872102` with a mint event pairing Fusaka drop `214812` with token `7532682`. This is a provenance fixture only. The historical ownership read was unavailable from the checked RPC, and this does not prove attendance, current eligibility, or a complete archive.


## December 17 check

- **Hoodi:** A post-fork finalized execution block on December 15 (`4219734`, consensus slot `4595740`, epoch `143616`) proves the testnet progressed through activation. It does not prove all-client health or a badge rehearsal. The earlier check preceded the release. Later on December 17, the [mainnet scheduling PR](https://github.com/ethereum/consensus-specs/pull/6010) merged and [consensus-specs v1.7.0](https://github.com/ethereum/consensus-specs/releases/tag/v1.7.0) shipped with the January 26 mainnet epoch. The pre-fork Achievements milestone is unchanged.
- **Achievements:** The known claim/readback is still from the standalone local viewer. Next proof: the Achievements PM captures one local claim receipt and opens that same record in a fresh, walletless session of the actual EFS v2 client, preserving the app, SDK, client, and contracts pins and deployment identity. The legacy POAP provenance fixture stays separate.

**Weekly review:** record the last tested milestone, next action, owner, any model gap, and any official fork-date change. Review on Thursdays while this launch is open.
