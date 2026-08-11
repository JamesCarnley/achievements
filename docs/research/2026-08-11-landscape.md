# Introductory landscape research

**Research date:** 2026-08-11.
**Status:** evidence ledger and interpretation, not an endorsement.

## Bottom line

No reviewed system combines ownerless immutable operation, mature achievement semantics, reproducible eligibility, recipient control, private presentation, account recovery, durable media, and service-independent discovery.

- **Closest semantic standard:** Open Badges 3.0, with CLR 2.0 for portfolios.
- **Closest deployed Web3 predecessor:** Noox.
- **Closest narrow globally ownerless contract experiment:** Stampd. Individual events still retain organizer/signer authority.
- **Closest recipient-consent/lifecycle precedent:** Otterspace and ERC-4973.
- **Closest configurable onchain eligibility precedent:** Galxe Contract Query Credentials.
- **Useful registries, not achievement standards:** EAS, Verax, and Sign Protocol.
- **Useful public/private carriers:** ERC tokens, W3C VCs, SD-JWT, POD/GPC/Zupass, and AnonCreds.

## POAP status correction

**VERIFIED:** POAP announced on March 12 that it would enter maintenance mode on March 16, 2026. New issuers would lose access to issuer interfaces; existing issuers would retain tools. [Official announcement](https://x.com/poapxyz/status/2032182456481202614).

POAP states that its contracts are governed by POAP Inc. [Official help article](https://help.poap.xyz/hc/en-us/articles/9494654007437-What-is-POAP). Its primary Gnosis deployment is an [admin-upgradeable proxy](https://gnosisscan.io/address/0x22c1f6050e56d2876009903609a2cc3fef83b415), whose [implementation](https://gnosisscan.io/address/0x7851ad5091f2da7ec52cc25455277a64e77a7c55) exposes role-gated event/mint behavior, pausing, and administrative burn paths. Event creation used operated [APIs](https://documentation.poap.tech/reference/postevents), keys, email/edit codes, [test/approval workflows](https://documentation.poap.tech/docs/how-to-do-my-first-test), and [operated authentication](https://documentation.poap.tech/docs/changelog). Token metadata and artwork use POAP-operated HTTPS endpoints.

**UNVERIFIED:** Some community research claimed an August 2026 full shutdown. No first-party evidence for that claim was found. Do not repeat it as fact. Likewise, a planned “standard for open collectibles” was described in a [secondary report](https://thedefiant.io/news/nfts-and-web3/poap-moves-to-maintenance-mode-as-founders-eye-next-generation-of-digital-collectibles), but no official public specification, repository, contracts, or deployment was found.

## Direct and adjacent projects

| Project | Role | Useful lesson | Main limitation |
| --- | --- | --- | --- |
| [Noox](https://docs.noox.world/learn/protocol/) | Closest direct predecessor | Permissionless proof-of-achievement, historical Ethereum rules, non-transferable ERC-1155 badges | Upgradeable role-controlled contracts, mutable metadata, and an operated validating oracle/indexer |
| [Stampd](https://github.com/UsersFirst/stampd) | Direct competitor and likely collaborator | Deployed non-upgradeable ERC-1155, permissionless event creation, no global owner, optional soulbound mode, vouchers, ERC-1271, irreversible freeze | Base Sepolia prototype; hosted Cloudflare/Auth/signing/media control plane; observed metadata not durably frozen; no repository-level license |
| [Otterspace](https://github.com/otterspace-xyz/otterspace-contracts) | Lifecycle precedent | Recipient claim, vouchers/allowlists, revocation, reinstatement, expiry, open GPL contracts | Transferable super-admin raft, UUPS operations, hosted API/subgraph; team dissolved |
| [Galxe Contract Query](https://docs.galxe.com/quest/credential-api/contract-query-cred/introduction) | Eligibility precedent | Chain/contract/ABI/view method, address argument, predicates, optional snapshot | Galxe services execute and mediate verification/claiming |
| [EtherScore](https://docs.etherscore.network/documentation/badges) | Product competitor | Historical onchain conditions and reputation-oriented badges | Operated oracle/factory, partner/team mediation, weak reusable protocol surface |
| [EAS](https://github.com/ethereum-attestation-service/eas-contracts) | Generic carrier/registry | Permissionless schemas/attestations, expiry/revocation, reference UIDs, MIT contracts; official use cases include “Proof of X” attendance | No canonical achievement schema, collectible/media convention, recipient-response lifecycle, recovery mechanism, executable eligibility, or complete service-independent discovery |
| [Verax](https://github.com/Consensys/linea-attestation-registry) | Programmable registry | Portal/module validation, including proof modules | Portal/proxy/governance and subgraph dependencies |
| [Sign Protocol](https://github.com/EthSign/sign-protocol-evm) | Multi-location attestation registry | Linked attestations and onchain/IPFS/Arweave/custom data locations | UUPS owner/pause/hooks, operated indexing, mixed file licenses |
| [Hypercerts lexicons](https://github.com/hypercerts-org/hypercerts-lexicon) | Semantic precedent | Activities, contributions, evidence, measurements, evaluation, badge award and recipient response | AT Protocol service/discovery/archival dependencies; public rather than private graph |

Stampd's reviewed [contract source](https://github.com/UsersFirst/stampd/blob/main/contracts/src/Stampd1155.sol) and [Base Sepolia deployment](https://sepolia.basescan.org/address/0xfe70f7d29686aa8423a5d20d0618afa4929fc88b) apply to the current prototype, not every possible future deployment. No mainnet deployment was documented as of 2026-08-11. The four observed events were unfrozen, and their metadata/artwork used project-controlled Cloudflare HTTPS endpoints.

EAS can encode application-specific achievement meaning through schemas and documents attendance-oriented uses in its [official site](https://attest.org) and [documentation](https://docs.attest.org/docs/welcome). The limitation above concerns absent canonical achievement lifecycle and service-independent discovery, not an inability to represent the words. EAS also distinguishes [onchain and offchain attestations](https://docs.attest.org/docs/core--concepts/onchain-vs-offchain).

### Operational findings behind the classifications

- **Noox:** the [badge proxy](https://etherscan.io/address/0xF1c121A563A84D62a5F11152d064Dd0D554024F9) is upgradeable and role-controlled; published badge metadata may be changed until locked, and collection-level URI authority remains. Eligibility depended on Noox's validating oracle and indexed chain history. Its beta FAQ said users could not create badges despite the permissionless publishing vision. No reusable project repository/license was located in this pass. The [minter](https://etherscan.io/address/0xb6728bff344e2109dbb3a0c153cad65ec4bdb736) showed its last observed actual `Claim` activity in October 2023; later token calls do not establish a live eligibility service. **Inference:** operator-bound eligibility and publishing were likely standardization bottlenecks.
- **Otterspace:** the GPL contracts separated badge specs and recipient claims, but a transferable ERC-721 “Raft” conveyed super-admin authority, making issuer administration portable and also sellable or stealable. UUPS operations, a hosted API, and a subgraph remained continuity dependencies. A [Radworks firsthand account](https://community.radworks.org/t/feedback-requested-upgrading-the-grants-programs-distribution-of-influence-mechanism/3548) later described replacing still-valid Otterspace badges after development ended.
- **Galxe:** a portable version of its useful query descriptor should bind chain, block number and hash, contract runtime/proxy implementation, canonical calldata, raw return data, predicate version, and archive/finality assumptions—not merely a call to an operator API.
- **EtherScore:** its [factory documentation](https://docs.etherscore.network/documentation/factory) still describes public creation as unavailable; partners provide a contract, subgraph, or API and the team releases a badge. The visible [Base Sepolia factory](https://sepolia.basescan.org/address/0x2a503579eddc8e698dff381222b1e283f68271df) is unverified and owner/proxy-shaped. No official reusable implementation repository/license was located.
- **Hypercerts:** the current work has moved from a legacy ERC-1155 design to [AT Protocol lexicons](https://github.com/hypercerts-org/hypercerts-lexicon) that separate definition, award, and recipient response. AT Protocol `StrongRef` binds URI plus CID to an exact revision; this detects mutation but does not guarantee archival availability after deletion.

## Semantic and credential standards

### Open Badges 3.0 and CLR 2.0

[Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0) provides the strongest reviewed vocabulary for reusable achievement definitions, criteria, alignment, evidence, results, endorsements, images, tags, status, and expiry. [CLR 2.0](https://www.imsglobal.org/spec/clr/v2p0/) packages credentials into a learner-controlled portfolio.

Useful as an interoperability target, but mutable external achievement definitions, URL evidence, non-executable criteria, and absent protocol-level recipient response are insufficient for the core.

### W3C Verifiable Credentials 2.0

[VC Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/) is a portable envelope for issuer, subject, validity, status, schema, evidence, related resources, and proofs. It does not establish issuer trust, achievement semantics, recovery, consent, selective disclosure, or status availability. Those properties depend on profiles and proof suites.

VC `relatedResource` can digest-bind exact external artifacts, detecting mutation without retaining the bytes. [Bitstring Status List](https://www.w3.org/TR/vc-bitstring-status-list/) compactly represents revocation, suspension, refresh, or messages, but requires retrieval of a status-list credential. Caches trade freshness for availability; lookup failure is not valid status, and repeated status retrieval can create correlation. Achievement verification therefore needs explicit status source, basis time, maximum staleness, and unavailable-status behavior.

### Ethereum token/account-bound proposals

- [ERC-721](https://eips.ethereum.org/EIPS/eip-721) and [ERC-1155](https://eips.ethereum.org/EIPS/eip-1155) are useful wallet/display carriers, not semantic identity.
- [ERC-4973](https://eips.ethereum.org/EIPS/eip-4973) (Review) contributes bilateral EIP-712 consent and holder `unequip` semantics.
- [ERC-4671](https://eips.ethereum.org/EIPS/eip-4671) (Stagnant) contributes non-tradable issuance and issuer revocation but lacks acceptance, expiry, and recovery.
- [EIP-5192](https://eips.ethereum.org/EIPS/eip-5192) contributes only a standard locked-token signal, not achievement authority or lifecycle.
- [ERC-5484](https://eips.ethereum.org/EIPS/eip-5484) contributes immutable, pre-agreed burn authority.
- [ERC-5633](https://eips.ethereum.org/EIPS/eip-5633) (Stagnant) adds an ERC-1155 soulbound flag, but the flag can change.
- [ERC-5727](https://eips.ethereum.org/EIPS/eip-5727) (Draft) catalogs broad issuance, expiry, delegation, and recovery concerns but is too broad and unsettled as a core dependency.
- [ERC-5114](https://eips.ethereum.org/EIPS/eip-5114) contributes unusually strong content-addressed permanence requirements but weak consent/lifecycle semantics.
- [ERC-5516](https://eips.ethereum.org/EIPS/eip-5516) (Last Call as of this research date) contributes deterministic issuer-derived types, immutable metadata URI, and irreversible holder renunciation, but no issuer revocation or recipient consent at issuance.

“Soulbound” prevents a transfer path. It does not solve key loss, controller rotation, unwanted association, public correlation, correction, issuer trust, or cross-chain identity.

### Privacy adapters

- [Zupass](https://github.com/proofcarryingdata/zupass), [POD](https://pod.org/pod/introduction/), and [GPC](https://pod.org/gpc/introduction/) support issuer-signed data and selective/relationship proofs.
- [SD-JWT, RFC 9901](https://www.rfc-editor.org/rfc/rfc9901.html) provides selective disclosure with optional holder binding.
- [AnonCreds](https://hyperledger.github.io/anoncreds-spec/) provides unlinkable selective disclosure and revocation machinery at greater complexity.

These are adapters, not achievement ontologies. Long-term use requires archiving canonicalization rules, proof systems, keys/circuits where relevant, and status semantics.

### LUKSO correction and actual lessons

No canonical LSP-27 was found. The useful official precedents are [LSP8](https://github.com/lukso-network/LIPs/blob/main/LSPs/LSP-8-IdentifiableDigitalAsset.md) for recipient notification and identifiable assets, [LSP6 Key Manager](https://docs.lukso.tech/standards/access-control/lsp6-key-manager/) for controller delegation/rotation, and [LSP30](https://github.com/lukso-network/LIPs/blob/main/LSPs/LSP-30-ERC725AccountBackupFile.md) for account backup. LSP8 metadata is owner-mutable, so it is not an immutable semantic anchor. The account-control lessons are useful; the asset model is not an achievement standard.

## Gaming and community systems

- [Steam achievements](https://partner.steamgames.com/doc/features/achievements) contribute app-scoped identifiers, binary/progress statistics, hidden achievements, offline cache, and rarity.
- [Xbox achievements](https://learn.microsoft.com/en-us/gaming/gdk/docs/services/player-data/achievements/title-managed/how-to/live-how-to-update-achievements?view=gdk-2604) contribute persistent/challenge categories, percentage progress, secret achievements, queued offline events, and revocation enforcement.
- [Apple Game Center](https://developer.apple.com/help/app-store-connect/reference/game-center/achievements) contributes 0–100 progress and replayable achievements.
- [PlayStation trophies](https://www.playstation.com/en-us/support/games/how-to-earn-trophies-on-playstation--consoles/) contribute tiers, hidden reveal, and a title-level platinum.
- [GitHub achievements](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/manage-visibility-settings-for-private-contributions-and-achievements) contribute per-achievement and global hiding; private contributions can count without revealing details.
- [Stack Overflow badges](https://stackoverflow.com/help/what-are-badges) contribute measurable goals, repeatability, categories, and tiers.

None provides a user-portable, independently verifiable proof that survives the platform.

Their automatic-unlock UX is not unrestricted push issuance. Steam, Xbox, and Game Center operate within a title-owned namespace and an authenticated player context. This is evidence for scoped standing app authorization, while transaction submission and semantic authority remain separate.

## Preservation and migration

- [POAP Saver](https://github.com/mdws-org/poap-saver) code is MIT-licensed and includes a versioned [corpus summary](https://github.com/mdws-org/poap-saver/blob/main/registry/corpus/summary.json). Its completeness claims changed after missing events were later added, so treat it as valuable but not canonical. No conclusion is made about rights in archived POAP metadata or artwork.
- [POAPin Archive](https://github.com/glorylab/poapin-archive) code is MIT-licensed and explicitly identifies its ownership data as a fixed snapshot. Its code license does not license archived data or artwork.
- [POAP Archive](https://poaparchive.com) distributes fixed SQLite/WebP archives with hashes; no independent POAP Inc. signature was verified.

Archives are migration evidence, not live ownership or revocation oracles.

These archives do not recover email custody or prove entitlement to unminted email-reserved POAPs. POAP Archive exposes aggregate reservation statistics, not recipient mappings; POAPin supplements a fixed snapshot but explicitly does not claim live canonical ownership.

## Research corrections to retain

- Do not claim POAP fully shut down in August 2026 without a first-party source.
- Do not claim a public POAP open-collectibles successor exists.
- Do not describe Stampd as fully decentralized or fully immutable end to end.
- Do not claim either preservation corpus is proven complete; do not call POAP Archive an authenticated POAP Inc. artifact without a first-party statement or signed manifest.
- Do not describe EAS as an official or sufficient POAP replacement.
- No canonical LUKSO “LSP-27 Achievement Badge” was found in the official LSP index as of this research date; treat the supplied claim as unsupported.
