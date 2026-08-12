# Competitor and substrate kill test

**Research date:** 2026-08-12.
**Status:** Gate 1A evidence and recommendation. This is not an owner-ratified architecture decision.

## Verdict

No reviewed project is a wholesale substitute for EAP's current requirement bundle. EAS is the only mature generic carrier ready for an executable comparison today; a thin post-reset EFS v2 profile is the strongest future semantic-carrier hypothesis; and a deliberately minimal EAP-native carrier is the complexity control. None owns EAP semantics. See the separate [EFS v2 evaluation](2026-08-12-efs-v2-carrier-evaluation.md).

A verified non-proxy EAS deployment—including Mainnet v0.26 as a conditional candidate or a reproducibly deployed current release—could avoid writing a new universal storage contract while leaving substantial and differentiated EAP work: achievement schemas, stable semantic IDs, lifecycle, eligibility/evidence, recipient response, recognition, privacy, reconstruction, and POAP Genesis.

The distinction between **EAS source code** and **official EAS deployments** is decisive:

- The current [EAS contracts repository](https://github.com/ethereum-attestation-service/eas-contracts) contains simple MIT-licensed `EAS` and `SchemaRegistry` contracts with no owner or upgrade function in those source contracts. Permissionless schemas and attestations, references, expiry, revocation, and delegated signatures are useful EAP building blocks.
- Ethereum Mainnet EAS at [`0xA120…e587`](https://etherscan.io/address/0xA1207F3BBa224E2c9c3c6D5aF63D0eb1582Ce587) reports version `0.26`, points to the expected SchemaRegistry, and both live runtimes contain no `DELEGATECALL`. Mainnet SchemaRegistry bytecode matches its checked-in artifact. A clean-room EAS build using the historical source/toolchain, constructor-set immutables, and deployment inputs has not yet been completed, so EAS reproducibility remains unproven rather than inferred from a raw artifact comparison.
- The official Base and Optimism EAS predeploys at `0x4200…0021` are upgradeable proxies. Live EIP-1967 storage on both chains identifies admin `0x4200…0018`; current EAS implementations observed were Base `0xbeb5…06ed` and Optimism `0xbec6…f7b6`. Their [Base](https://basescan.org/address/0x4200000000000000000000000000000000000021) and [Optimism](https://optimistic.etherscan.io/address/0x4200000000000000000000000000000000000021) proxy surfaces are admin-upgradeable. They cannot pass Frozen gate C2d. They may still produce Public Validation evidence if their complete control surface, implementation history, and upgrade basis satisfy the stage-specific C2a/C2b tests.

Therefore, the official Base/Optimism EAS predeploys are not eligible as **Frozen EAP cores** while upgrade authority remains. They remain useful validation controls and possible temporary carriers if labeled honestly. Reusing reviewed EAS source in a new, reproducible, audited, non-proxy deployment remains eligible for the Frozen bakeoff; this pass did not establish an audit claim for the current source snapshot.

## Hard gates

This comparison is intentionally not totaled into one score. A candidate is killed as a **Frozen complete substitute** if it fails any ratified or likely-non-negotiable terminal gate. A lower-maturity validation deployment is instead judged against the stage-qualified CROPS rows:

| Gate | What a substitute must do |
| --- | --- |
| Declared path to immutable authority | Validation deployments disclose and bound every control; a Frozen core has no proxy, global owner, upgrade admin, pause authority, privileged resolver, or mutable service that can rewrite canonical records. |
| Permissionless use | Any project can define and issue in its own provenance without joining an operated platform. |
| Ethereum authority | Ethereum Mainnet/L2 records, not a vendor database or generic multichain abstraction, are authoritative for native EAP state. |
| Service exit | Public records can be discovered and reconstructed from ordinary RPC plus published artifacts without a canonical indexer. |
| Achievement semantics | Definitions/revisions, assertions, evidence, eligibility basis, lifecycle, recipient response, recognition, and display are not collapsed into token ownership or one `valid` bit. |
| Recipient and privacy honesty | Unsolicited receipt is not endorsement; hostile items need not appear on an ordinary profile; a real non-public path can exist. |
| Smart-account continuity | Relayers, ERC-1271, delegation/controller history, and recovery can be modeled without treating recovery as token transfer. |
| POAP Genesis | Historical POAPs can enter a deterministic, provenance-qualified Genesis corpus without converting custody into attendance. |
| Open rights | Normative code/specifications and redistributed artifacts have sufficient implementation and reuse rights. |

## Current-fit matrix

`Pass` means the candidate provides the property in its core under the reviewed configuration. `Partial` means an EAP profile or a specific deployment may add it. `Fail` means the current system contradicts or omits it. The matrix evaluates deployed/current reality, not everything the software could theoretically encode.

| Candidate | Authority maturity | Permissionless | Push is not endorsement | Achievement semantics | Privacy path | Ethereum authority | RPC reconstruction | POAP Genesis | Disposition |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EAS, verified non-proxy | Pass in reviewed source; reproducibility and independent security assessment pending | Pass | Partial | Fail | Partial | Pass | Partial, test required | Fail | **Bake off as substrate** |
| Official Base/OP EAS predeploy | **At most Public Validation while upgradeable; cannot pass Frozen C2d** | Pass | Partial | Fail | Partial | Pass | Partial | Fail | Validation control if C2a/C2b pass; not a Frozen core |
| Ethereum token/ERC family | Deployment-specific | Pass | Partial across different ERCs | Partial and fragmented | Fail | Pass | Deployment-specific/partial | Fail | Optional projections only |
| Open Badges 3.0 / VC 2.0 | Issuer/profile-dependent | Pass | Strong issuer/holder/presentation separation; acceptance is profile-specific | Pass vocabulary, weak executable rules | Partial to strong by proof profile | Fail | Fail | Fail | Export/private-carrier profile |
| Stampd | Pass for global contract; per-event authority remains | Pass | Fail: mint is balance membership | Narrow event model | Fail | Pass on Base | Partial | Fail | Collaborate; borrow patterns |
| Otterspace | Fail: UUPS and transferable super-admin Raft | Partial | Stronger dual push/claim precedent | Partial | Fail | Pass | Partial with subgraph dependence | Fail | Borrow lifecycle precedents |
| POAP plus archives | Fail | Fail | Claim-first/product-mediated | Narrow attendance-token model | Fail | Partial; legacy mostly Gnosis | Partial and metadata-host dependent | It is the source corpus | Import as evidence only |
| Noox | Fail: upgrade/roles and validating oracle | Partial in aspiration | Claim-first | Partial onchain-action model | Fail | Pass | Fail without operated validation/history | Fail | Study evaluator concepts |
| Galxe Contract Query | Fail as protocol substitute | Platform-mediated | Claim/campaign model | Useful query descriptor | Fail | Multichain product, not EAP authority | Fail | Fail | Borrow descriptor/test-vector ideas |
| EtherScore | Fail | Fail in reviewed factory path | Claim/product model | Narrow badge model | Fail | Partial | Fail without operated oracle/indexing | Fail | Historical product evidence only |

Three hard gates are too deployment/profile-specific to compress safely into those columns:

- **Artifacts:** EAS is neutral bytes and needs an EAP artifact profile; Stampd event metadata is mutable until organizer freeze and collection metadata is mutable HTTPS; Open Badges/VC can digest-bind resources only when the chosen profile requires it; token/ERC interfaces do not guarantee durable metadata.
- **Smart accounts/recovery:** current EAS source supports ERC-1271 delegation but Mainnet v0.26 does not provide the same path; Stampd implements ERC-1271 for event signers but not a general subject-recovery model; the other candidates leave continuity to wallets/profiles or operators.
- **Open rights:** EAS contracts and the cited standards are openly published under their respective terms; Stampd's Solidity files carry MIT identifiers but repository-wide rights are incomplete; no reusable open implementation was established for the managed products in this pass.

## Candidate analyses

### EAS: profile or deploy directly; do not inherit deployment trust blindly

[EAS](https://docs.attest.org/docs/welcome) is generalized attestation infrastructure. Its native record includes schema, recipient, attester, creation time, expiration, revocation time, reference UID, revocability, and arbitrary bytes. That is enough storage capacity for EAP records.

Mainnet v0.26 and current v1.4-era source are different contenders, not interchangeable labels. In particular, the reviewed current source supports ERC-1271 delegated verification while the historical Mainnet v0.26 embedded source uses ECDSA recovery and does not provide the same smart-account delegation path. Mainnet may pass as an immutable storage carrier while failing an EAP smart-account trace that a direct current release passes.

It does not settle EAP's hard semantic questions:

- An EAS UID incorporates publication-time data. It should be treated as an admission occurrence ID, not EAP's stable cross-domain achievement or record identity.
- Native `refUID` points to an attestation on the same EAS deployment. EAP needs its own stable target IDs inside record data for Mainnet/L2 and imported-record references.
- Native revocation belongs to the original attester and is one lifecycle event. Correction, supersession, suspension, recipient acknowledgement/dispute/renunciation, and recognition still require EAP records and a deterministic reducer.
- A resolver can enforce mutable or privileged policy. EAP schemas should use no resolver in the bakeoff; arbitrary eligibility callbacks must remain outside the universal kernel.
- EAS's optional Indexer contract is not a canonical completeness source. The kill test must scan `Attested`/`Revoked` logs from a published deployment block and retrieve records through the base contract.

If that thin schema family and reducer pass every required trace, EAS becomes an eligible contender rather than an automatic winner. Apply the one selection rule in the [MVP bakeoff](../working/mvp-bakeoff.md#kill-and-pivot-conditions): eligibility gates first, then least total permanent surface and authority/dependency risk, then the predeclared DX/gas/reconstruction tie-breakers, then extension bias if still tied. EFS and the native control receive exactly the same treatment.

### Stampd: closest implementation collaborator, not a full substitute

[Stampd](https://github.com/UsersFirst/stampd) is the closest candidate implementation collaborator found. Its single ERC-1155 contract has no global owner, makes event creation permissionless, implements host-funded push minting and voucher claims, checks ERC-1271 signatures, and defaults to soulbound badges.

The tradeoff is explicit in its README: all claim policy lives in a Cloudflare Worker and D1. Organizers can rotate an event signer, transfer organizer authority, and mutate some settings until freeze; `contractURI()` is a hard-coded mutable HTTPS document; and POAP import is an explicit v1 non-goal. At the reviewed snapshot it is pre-alpha on Base Sepolia, Base mainnet is untouched, the contract has no events, and claim-code/voucher services are deferred; the organizer UI works, but this is not a used mainnet protocol. Solidity files declare MIT individually, while no repository-wide license was found for the apps/docs/assets, so copied reuse must stay within demonstrated rights. Its product is intentionally a narrow event keepsake system rather than a general achievement/evidence/privacy standard. Stampd is a strong candidate collaborator for immutable contract engineering, organizer UX, batch issuance, and adversarial reconstruction tests.

### Open Badges and VC: strongest semantics and private carrier, wrong authority layer

[Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0) has the richest reviewed achievement vocabulary: definition, criteria, evidence, result, issuer, validity, and related resources. Together with VC it strongly separates issuer assertions, holder custody, and holder-selected presentation; the actual exchange and recipient-acceptance ceremony remains profile-specific.

[Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/) contributes the crucial rule that cryptographic verification does not establish truth; a reader applies its own trust policy. VC profiles can support selective disclosure, but privacy, status, issuer discovery, and correlation depend on the chosen proof and status mechanisms.

These standards are excellent EAP vocabulary and interoperability inputs. They are not an Ethereum authority/reconstruction layer: URLs, DID methods, status services, exchange APIs, and proof suites remain profile choices.

### Token and account-bound ERCs: useful projections, incompatible combined assumptions

No single reviewed ERC supplies EAP's whole model. [ERC-4973](https://eips.ethereum.org/EIPS/eip-4973) contributes bilateral consent and holder unequip; [ERC-5114](https://eips.ethereum.org/EIPS/eip-5114) strong content-addressing; [ERC-5516](https://eips.ethereum.org/EIPS/eip-5516) unsolicited issuance and renunciation; and [ERC-5727](https://eips.ethereum.org/EIPS/eip-5727) broad lifecycle/recovery ideas. Combining their token interfaces would import inconsistent identity, consent, transfer, and lifecycle assumptions.

Tokens should be optional wallet-facing projections after EAP semantics are defined, not the semantic source of truth.

### Managed achievement products: learn from descriptors and UX, not their authority

- [Noox](https://docs.noox.world/learn/protocol/) is useful precedent for reusable onchain-history rules, but a validating oracle synchronized indexed history and mediated the claim result.
- [Galxe Contract Query Credentials](https://docs.galxe.com/quest/credential-api/contract-query-cred/introduction) use a practical descriptor—chain, contract, ABI, view method, address argument, predicate, and optional snapshot. EAP should extend that with exact block/hash, runtime or proxy implementation, calldata, raw return, rule revision, finality, and `UNKNOWN` behavior.
- EtherScore demonstrates demand for action-derived achievements, but reviewed creation and evaluation remained team/service mediated.

These systems validate the product need for automatic evaluation. They do not satisfy ownerless, service-independent Ethereum authority.

Lightclients remains a high-alignment collaborator lead for the RPC-first/ownerless problem statement, but no public specification, repository, contract, or deployment was found to score as a substitute. Invite review of the reconstruction fixture without attributing an implementation or commitment.

## What remains genuinely differentiated

The inbox/gallery decision is useful but easy to copy. EAP is viable only if it delivers the harder conjunction:

- ownerless, immutable Ethereum/L2 publication reconstructible through standard RPC;
- stable achievement meaning separated from exact revisions and publication occurrences;
- definitions, evidence, eligibility basis, lifecycle, recipient response, recognition, and display as distinct layers;
- permissionless push where receipt is explicitly neither consent nor endorsement;
- cryptographic validity, eligibility correctness, and issuer trust as separate judgments;
- public, holder-carried private, smart-account, and recovery-capable paths sharing one semantic model;
- safe content-addressed artifacts; and
- a deterministic POAP Genesis that preserves source lineage and uncertainty.

No ingredient is unique. The integrated protocol, conformance tests, independent reconstruction, Genesis corpus, and first live integrations are the defensible public good.

## Bounded carrier kill test

Before writing EAP production Solidity:

1. Encode achievement revision, assertion, evidence/evaluation basis, lifecycle statement, recipient response, and Genesis provenance using fixed EAP-on-EAS schemas with no resolver.
2. Include traces for push issuance, recipient response, correction/revocation, smart-wallet controller change, conflicting evidence, hostile spam, one private holder-carried award, and imported POAP history.
3. Give records stable EAP semantic IDs inside their data; treat EAS UIDs as domain-specific publication occurrences.
4. Reconstruct every public record, commitment, and public status input using ordinary RPC/logs and contract reads—no EAS indexer, subgraph, hosted API, or mutable resolver. Verify the private artifact locally only when the holder supplies it; never require its undisclosed body to be publicly reconstructible.
5. Require two independent reducers to produce identical IDs, state, reason codes, and Genesis root.
6. Compare executable EAS configurations and a deliberately minimal native control immediately. Add the thin EFS v2 typed-assertion lane once its post-reset canonical Type/Record/authorship/admission/index surface is stable enough for independent vectors. Measure gas, state, log completeness, schema ergonomics, delegation, RPC reconstruction, portable identity, developer surface, and failure modes.

### Pass condition

If a thin EAP schema/profile on a qualifying EAS deployment satisfies all eligibility gates without authoritative side infrastructure, EAS is suitable for the current carrier-selection round and early validation. It becomes a Frozen carrier only after passing the Frozen stage. A later EFS contender reopens comparison only through the same frozen fixtures, bounds, and ranking rule—not merely by being associated with EFS.

### Kill condition

Any contender that needs a privileged resolver, mandatory indexer, mutable canonical registry, unstable semantic IDs, or hidden side database to recover EAP meaning is ineligible for the target Frozen profile. The native carrier may win if it passes and ranks best under the common rule; upgradeability alone is not a validation-stage kill, while an upgrade path that cannot be eliminated is a Frozen-stage kill.

## Research evidence captured in this pass

- EAS repository snapshot reviewed: `e6e970286ff18bbdfc5d8eff2742c5ece46040e4`.
- Stampd repository snapshot reviewed: `6cee72a2077ff512686451e5643c315966d26101`.
- Mainnet EAS public reads: `VERSION()` = `0.26`; SchemaRegistry = `0xA7b39296258348C78294F95B872b282326A97BDF`; live runtime code hash = `0xdc4e3b055c93ce12c7188c76658cce45692eaae0df07dd1e35176aa26b52513b`; no `DELEGATECALL` opcode found.
- Base EAS public reads: EIP-1967 admin slot = `0x4200000000000000000000000000000000000018`; implementation slot = `0xbeb5fc579115071764c7423a4f12edde41f106ed`; proxy runtime contains `DELEGATECALL`.
- Mainnet SchemaRegistry's artifact runtime hash exactly matched live code. A clean-room historical EAS build with immutable substitution has not yet been run; no reproducibility verdict is claimed.
- Optimism EAS public reads: EIP-1967 admin slot = `0x4200000000000000000000000000000000000018`; implementation slot = `0xbec660b456b84a081e90af29be43385bda5bf7b6`.
