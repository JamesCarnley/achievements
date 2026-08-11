# Issuance, display, and spam prior art

**Research date:** 2026-08-11.
**Status:** evidence and proposed interpretation, not an approved design.

## Bottom line

**INFERENCE:** Permissionless receipt and usable profiles are compatible only when the raw record and the normal profile are different views.

The strongest combined precedent is:

1. games and platforms unlock achievements automatically inside a bounded app/title namespace;
2. the holder may hide one achievement, one game, or the entire profile;
3. wallets and marketplaces keep unsolicited assets onchain while filtering them from ordinary profile views;
4. open token lists allow plural curators, but each client still chooses its defaults; and
5. private credential systems keep issuance separate from holder presentation.

No reviewed system provides all of this without an operator. Closed gaming systems prevent spam by controlling publishers and certifying titles. Permissionless asset systems move curation into products, classifiers, and lists. Claim-driven Web3 systems avoid unsolicited records at the cost of user friction and operated eligibility services.

## What automatic achievement systems actually do

| System | Issuance | Holder visibility control | Why spam is tractable |
| --- | --- | --- | --- |
| [Steam](https://partner.steamgames.com/doc/features/achievements) | The game, configured progress rule, game server, or official game server unlocks automatically. Official servers improve cheat resistance. | Profile audience plus [per-game privacy](https://help.steampowered.com/en/faqs/view/1150-C06F-4D62-4966), which hides achievements and activity for that game. | Only a Steamworks title controls its AppID namespace; Valve controls platform access and discovery. |
| [Xbox](https://learn.microsoft.com/en-us/xbox/gdk/docs/services/player-data/achievements/live-achievements-eb-vs-tm?view=gdk-2604) | The title calls the achievement service or Xbox evaluates title telemetry. Offline updates queue and sync; the player does not claim. | Audience policy applies to reads. Unlocks normally enter the list and activity feed automatically. | Partner Center, certification, and [achievement policy](https://learn.microsoft.com/en-us/gaming/gdk/docs/store/policies/pc/live-policies-pc?view=gdk-2604) constrain publishers, counts, rules, and direct-purchase/cheat unlocks. |
| [PlayStation](https://www.playstation.com/en-us/support/games/how-to-earn-trophies-on-playstation--consoles/) | A game awards trophies for objectives; no recipient claim exists. | Privacy presets and [per-game hiding](https://www.playstation.com/en-us/support/games/hide-games-playstation-library/) suppress game activity and trophy-list entries. | Publishing requires PlayStation partner access; detailed trophy controls are not public. |
| [Apple Game Center](https://developer.apple.com/documentation/gamekit/rewarding-players-with-achievements) | An authenticated app or developer server reports progress; 100 percent completes the achievement. | The player chooses who sees game activity; definitions may also be spoiler-hidden until earned. | Definitions go through App Review and remain scoped to one app. |
| [GitHub](https://docs.github.com/en/account-and-profile/reference/profile-reference) | GitHub derives achievements from GitHub events; there is no external issuer or claim path. | The user may [hide one achievement or all achievements](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/manage-visibility-settings-for-private-contributions-and-achievements). | GitHub is the only evaluator and issuer. |
| [Stack Overflow](https://stackoverflow.com/help/what-are-badges) | Site queries automatically bestow badges for measurable goals. | Badges are public; there is no publisher plurality. | Stack Overflow owns the database, definitions, and evaluator. |

**INFERENCE:** These systems demonstrate automatic issuer-side award UX, not permissionless push. Their invisible prerequisite is a centrally controlled publisher namespace. Their closest decentralized analogue is scoped issuer/catalog authority plus optional, plural certification.

## What Web3 achievement and credential systems do

### Claim-first systems

- **Noox** uses a claim-only flow: the user asks its validating oracle to check indexed history and then submits a claim for a public, non-transferable ERC-1155 badge. This prevents unsolicited badges but introduces an oracle/indexer dependency, a transaction, and migration when a badge definition changes. [Protocol](https://docs.noox.world/learn/protocol/), [FAQ](https://docs.noox.world/faqs/faq/).
- **Galxe Contract Query Credentials** let a campaign specify a chain, contract, view method, address input, predicate, and optional snapshot. The user verifies and claims through Galxe. This avoids push spam, but Galxe sees the address, executes or caches the query, and operates the campaign and claim services. [Contract Query](https://docs.galxe.com/quest/credential-api/contract-query-cred/introduction).
- **EtherScore** similarly makes the user select and claim an eligible badge through an operated oracle. Its current documentation still describes public factory creation as a future goal. [Badges](https://docs.etherscore.network/documentation/badges), [factory](https://docs.etherscore.network/documentation/factory).
- **POAP's** common distribution methods are collector actions such as one-time links, QR codes, secrets, dispensers, or reservations. A central Curation Body approves drops and may revoke issuer privileges. The resulting ERC-721 is public and transferable. [Distribution methods](https://help.poap.xyz/hc/en-us/articles/9721389158029-POAP-Distribution-Methods-101), [creation workflow](https://documentation.poap.tech/docs/how-to-do-my-first-test).

**INFERENCE:** Claim-first products bought a clean recipient profile and some farming resistance, but paid with missed claims, wallet/gas ceremony, operated eligibility, and abandonment risk. POAP additionally relied on central issuer curation, so its claim UX was not its only spam defense.

### Push and dual-path systems

- **Otterspace** deliberately supports both non-consensual `airdrop` and recipient-consented EIP-712 `take()`. The holder may burn/dissociate a public badge, but the issuer statement already happened. Its issuer authority is represented by a transferable Raft NFT and the product depended on an API/subgraph and UUPS operations. [Airdrop](https://docs.otterspace.xyz/documentation/contracts/airdrop-a-badge), [key concepts](https://docs.otterspace.xyz/overview/key-concepts).
- **Stampd** supports organizer-push `mintBatch` and a recipient-bound EIP-712 voucher claim. Its shipped event workflow prioritizes organizer scanning and batching; attendee self-claim is deferred because the organizer path works for current events. The global contract has no owner, but each event organizer can rotate its signer, transfer control, edit metadata until freeze, and push unwanted badges. The holder may burn; no holder-response or profile protocol exists. Hosted operations use Cloudflare, D1, R2, signer secrets, Google image screening, and an operator queue. [Repository and design rationale](https://github.com/UsersFirst/stampd), [contract](https://github.com/UsersFirst/stampd/blob/main/contracts/src/Stampd1155.sol).
- **EAS** is unilateral by default: an attester may make an attestation with an optional recipient; recipient consent is not native. Trust comes from the attester, schema, resolver, and reader policy. Onchain records are public; private offchain attestations remain unknown to EASSCAN until published. [Attestation record](https://docs.attest.org/docs/tutorials/make-an-attestation), [private offchain storage](https://docs.attest.org/docs/tutorials/storing-offchain-data), [privacy options](https://docs.attest.org/docs/core--concepts/privacy).
- **Hypercerts badge lexicons** separate issuer `badge.award` from recipient `badge.response` with accepted or rejected state. Both are public AT Protocol records: response solves adoption semantics, not privacy or erasure. [Lexicons](https://github.com/hypercerts-org/hypercerts-lexicon), [AT Protocol rationale](https://docs.hypercerts.org/core-concepts/why-at-protocol).

**INFERENCE:** Stampd validates the owner's operational concern: push is materially better for door throughput and automatic UX. Hypercerts and EAS validate the semantic counterpoint: an issuer's statement is not recipient ownership or endorsement.

### Holder-carried private systems

- **Open Badges 3.0 / VC 2.0** treat a badge as an issuer credential, wallet acceptance as a separate step, and holder presentation as another step. A backpack may receive a scoped OAuth grant so issuers can deliver without per-badge prompts. The verifier—not a global registry—chooses which issuers to trust. [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0/), [VC overview](https://www.w3.org/TR/vc-overview/).
- **POD/GPC/Zupass** keep issuer-signed data in a private holder store and generate selective zero-knowledge proofs. A Zapp needs user-granted permission to insert a POD or request a proof. There is no global public achievement index. [POD](https://pod.org/pod/introduction/), [GPC](https://pod.org/gpc/introduction/), [Z-API permissions](https://pod.org/z-api/getting-started/).

**VERIFIED:** Encrypting an onchain achievement payload does not hide the sender, named recipient, timing, or transaction graph. EAS documents private offchain credentials and Merkle-root attestations, but a public root associated with a recipient still discloses an association. [EAS privacy](https://docs.attest.org/docs/core--concepts/privacy).

**INFERENCE:** A truly private achievement cannot use a public `qualifies(address)` query or a public named recipient record. It needs private delivery, an unlinked commitment, or a zero-knowledge proof whose public inputs do not identify the holder.

## What wallets, explorers, and marketplaces do with unsolicited assets

| Product | Default treatment | User escape | Centralization/failure mode |
| --- | --- | --- | --- |
| [OpenSea](https://support.opensea.io/en/articles/8867101-what-nfts-and-tokens-are-in-hidden-status-on-my-profile) | Moves some unsolicited items to Hidden, removing them from the normal profile and activity feed. | Hide/unhide, report, burn, and holder-curated Galleries. | OpenSea explicitly warns that legitimate items may be hidden and malicious items may remain visible. Badging and moderation are centrally adjudicated. |
| [Etherscan](https://info.etherscan.com/token-ignore-list/) | Keeps raw transfers but applies token reputation, masks names, and may hide flagged/zero-value spam from default views. | Private token ignore list and spam-hiding preferences. | [Reputation](https://info.etherscan.com/etherscan-token-reputation/) is subjective and finally discretionary; manual ignore does not erase transfer history. |
| [MetaMask](https://support.metamask.io/manage-crypto/tokens/how-to-display-tokens-in-metamask/) | Aggregates community lists and provider risk signals; suspicious NFTs may be hidden and remote URLs redacted. | Exact-address import, hide/unhide, mark suspicious/not suspicious. | Indexer/provider failures hide legitimate assets; “unverified” is not equivalent to unsafe. |
| [Phantom](https://help.phantom.com/hc/en-us/articles/12983715032083-Manage-hidden-NFTs-in-Phantom) | Auto-hides suspected spam; mobile Home defaults to verified collectibles. | Restore/report; pin an unverified collectible. | Some filters are non-overridable and depend on other marketplaces, creating cascading curator power and documented false positives. |
| [Coinbase](https://help.coinbase.com/en/coinbase/trading-and-funding/trade-on-dex/dex-risks) | Third-party classification can automatically hide spam or malicious assets while ownership remains onchain. | Inspect and unhide. | Coinbase says risk flags are incomplete and not guaranteed accurate. |
| [Uniswap Token Lists](https://github.com/Uniswap/token-lists) | Anyone may publish a conforming list, but an interface chooses its bundled/default lists and warnings. | Exact-contract discovery and alternative clients/lists. | The open format does not remove curator power; list semver is explicitly not a security mechanism. Uniswap Labs separately excludes assets from its interfaces while the protocol remains permissionless. |

**INFERENCE:** The owner's OpenSea/Etherscan analogy is supported, with one important correction: hidden or unrecognized material generally disappears from the public social profile. It remains visible to the owner, in a hidden tab, transfer history, or a raw explorer. Showing hostile names and images at the bottom of every third-party profile would still let strangers graffiti that profile.

## Candidate synthesis for Achievements

**RECOMMENDATION, not ratified:** Keep a permissionless push-capable assertion layer, but make the default product view a four-lane projection:

1. **Featured by the holder** — an explicit, portable positive presentation choice.
2. **Recognized automatic achievements** — valid issuer assertions from publishers/catalogs recognized by the user's or client's selected curator policy; displayed without per-achievement approval.
3. **Unreviewed** — unknown assertions visible to the account owner in an inert, collapsed inbox, not on the ordinary third-party profile.
4. **Filtered/unsafe** — known spam or dangerous metadata hidden by default but reversibly inspectable through a deliberately raw view.

A separate raw explorer may expose every public assertion with provenance and warnings. It must not imply holder acceptance.

The record and UI should independently represent:

- assertion existence and current issuer status;
- issuer/publisher identity and definition revision;
- eligibility/evidence authority;
- holder acceptance, rejection, adoption, or silence;
- curator recognition and filtering provenance; and
- holder/client presentation choice.

### Curator-list requirements

**RECOMMENDATION:** Borrow the plurality and portability of Token Lists, not marketplace financial heuristics.

- Lists are signed, versioned, and content-addressed; mutable heads point to immutable snapshots.
- A list may recognize an exact definition, catalog revision, publisher, or deliberately scoped publisher wildcard.
- Every classification includes source, reason, scope, timestamp/version, and whether user override is permitted.
- Clients disclose bundled defaults and allow import/export, composition, replacement, and exact-ID lookup.
- No list is protocol truth; a user may run with no curator or a different set.
- Liquidity, trading volume, and exchange listing are not achievement-quality signals.

Recognizing an issuer forever is risky: a previously benign publisher can add a political or malicious definition. Exact definition/catalog revisions are safer; publisher-wide trust is more responsive but explicitly delegates judgment over future definitions.

### Automatic UX without per-achievement prompts

- A public, recognized app may issue an automatic assertion directly or have any relayer submit a publicly verifiable eligibility result.
- For sensitive or holder-endorsed records, one scoped standing authorization may cover an app, catalog, season, or session. It should bind subject, action, scope, expiry, nonce/replay domain, and privacy/display policy.
- Smart accounts, ERC-1271, relayers, session keys, and account recovery require separating subject, controller, issuer, evaluator, and transaction submitter. `msg.sender` is not the identity model.
- Holder response and profile presentation do not need an onchain transaction. A signed portable profile manifest can be public for positive highlights; hides and mutes should default to local/private state to avoid creating more correlation.

### Rendering requirements

- Never fetch or render active remote content from an unknown assertion automatically.
- Display inert canonical text or a placeholder until issuer/metadata trust is established.
- Bind media by content digest, MIME type, and size; allow EFS/IPFS retrieval without making one gateway authoritative.
- Keep hide/unhide gasless and reversible. Burning is a separate historical action and cannot erase a public assertion.

## Options after the research

### A. Claim before any public record

Best privacy and cleanest default profiles. Worst automatic-game and event UX; causes missed achievements and pushes delegation, relaying, gas sponsorship, and recovery into the critical path.

### B. Push everything and show unknown items publicly at the bottom

Best issuer simplicity and completeness. Worst harassment and profile-graffiti behavior; filtering does not undo a permanent public address association. Every client must safely classify and render adversarial metadata.

### C. Push-capable assertions plus layered recognition and holder presentation

**RECOMMENDED.** Preserves automatic unlocks for recognized public achievements and raw permissionless issuer speech, while keeping unknown material off the normal public profile. Adds curator-list, safe-rendering, and portable-profile complexity, but these are explicit plural policy layers rather than an owner in the immutable protocol.

## Next owner decision

**OPEN:** Should an unrecognized assertion be visible by default to third parties at the bottom of the normal profile, or only to the account owner and in an explicitly raw explorer?

**RECOMMENDATION:** owner plus raw explorer only. A third-party profile should show recognized automatic achievements and holder-featured items; otherwise an attacker retains the power to write political or abusive material onto someone else's ordinary profile.
