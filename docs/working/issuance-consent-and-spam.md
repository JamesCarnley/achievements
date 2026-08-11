# Issuance, recipient control, and spam

**Status:** working analysis. The owner currently leans toward permissionless unsolicited assignment, with recipient and client controls deciding presentation.

## Actors and terms

- **Subject:** the principal the achievement statement is about.
- **Controller:** a key or account currently authorized to act for the subject.
- **Issuer:** the actor making an award statement under explicit publisher/catalog provenance.
- **Delegate:** an actor granted a limited issuer or subject role.
- **Submitter:** the account or relayer that sends bytes or pays gas; not automatically the issuer, subject, or controller.
- **Holder:** the party possessing a private credential or proof; often, but not necessarily, the subject.

## Owner's two initial options

### 1. Anyone may assign an achievement

This supports the familiar automatic-unlock experience:

- a game unlocks an achievement when the player completes an action;
- an event organizer issues attendance records in a batch;
- an app records an accomplishment without asking for a separate wallet transaction at the moment of success; and
- any relayer can submit a valid award without becoming a trusted intermediary.

The cost is permissionless spam, harassment, defamatory labels, sensitive associations, and storage griefing. The owner's proposed answer is layered filtering: many assertions may exist, while only acknowledged achievements, selected apps, selected definitions, or curator-recognized catalogs appear in the user's normal collection.

Analogies include email spam filters, wallet/explorer token filtering, and community-maintained token lists. The protocol should learn from those systems without installing one canonical censor.

### 2. The subject must claim

The subject/controller authorizes a claim; a delegate or relayer may submit it. Eligibility binds to the subject rather than `msg.sender` or the gas payer, and success creates the award.

This prevents unsolicited permanent association. A naïve per-award directly submitted claim adds friction, gas, missed achievements, and poor offline or automatic game UX; signed queued claims, relayers, batching, and session grants can reduce that friction. Checking only `msg.sender` is not future-proof: smart accounts, relayers, multiple device keys, session keys, and delegated actors separate the subject, authorizer, submitter, and gas payer.

## Additional models the initial binary misses

These are not all mutually exclusive.

### Enroll, perform, award

The holder opts into a quest, challenge, season, or sensitive activity before it begins. The app may then issue achievements automatically inside the enrollment scope. This is useful when even evaluating or publishing participation without prior consent would be sensitive.

### Issuer offer, subject acceptance

An issuer publishes a targeted offer. The subject later accepts it. This creates clean bilateral semantics but still requires an acceptance ceremony unless a standing delegation exists. A bearer voucher is different because it may defer subject binding until redemption.

### Gasless or third-party submission

The issuer or holder signs a typed authorization and any relayer submits it. Transaction sender and semantic actor are separate. This improves UX but does not by itself decide whether unsolicited awards are allowed.

### Scoped standing authorization

A holder authorizes a particular project, catalog, definition family, or session key to accept or claim matching achievements for a limited scope and time. This is the wallet-native analogue of “let this game unlock achievements automatically.” OAuth may be a useful application adapter, but it should not be the protocol's authority root.

The authorization should bind at least the principal, authorizer, publisher/catalog scope, permitted actions, expiry, nonce/replay domain, and optional privacy/display policy. Revocation stops future actions; it cannot rewrite prior issuer statements.

### Issuer-signed voucher, later redemption

An issuer signs a bearer or subject-bound voucher that a holder or relayer later redeems. This works for offline events and lets the eventual wallet be selected later. Bearer vouchers require strong nonces/nullifiers, expiry, and front-running/theft defenses. Subject-bound vouchers behave more like targeted offers. Bearer-voucher privacy lasts only until public redemption unless the redemption uses selective disclosure.

### Commit, deliver, reveal

An issuer publishes a salted commitment to an award while privately delivering the opening and credential to the intended subject. The public chain proves that an award existed by a time without naming the subject. The subject may later reveal the opening or prove control selectively.

This is a genuine middle path between public unsolicited assignment and fully private delivery. A plain `hash(address)` is not private because every address can be dictionary-tested; the commitment needs a high-entropy secret and precise subject-binding rules. An issuer-created commitment does not guarantee subject-controlled disclosure because the issuer knows the subject and opening. Subject-exclusive reveal requires a subject-provided secret/key or an explicit subject-authorization gate.

### Derived achievement without issuance

A client computes eligibility from a pinned public-state basis and displays the result without creating an award. This is valuable for cheap discovery, but it is not equivalent to a durable authored occurrence and may change as state or code changes.

### Holder-carried private award

An issuer delivers a signed credential privately. The holder decides when and how to present it, potentially with selective disclosure or a zero-knowledge proof. This minimizes spam and correlation but reduces public discovery and requires separate status/currentness rules.

## The important separation

The protocol should not answer spam with one overloaded `minted` boolean. It should separate:

1. **Definition:** what achievement and exact revision are being discussed?
2. **Eligibility result:** who evaluated what rule, against which basis, and what was the result?
3. **Issuer assertion or award:** who says the subject earned it?
4. **Subject action:** did the subject accept an offer, adopt an award into a portable collection, dispute it, renounce it, or say nothing?
5. **Reader recognition:** does this reader trust the publisher, issuer, validator, or curator for this context?
6. **Presentation:** does this client show it here, now, under the user's local policy?

An unsolicited issuer assertion can exist without forcing itself into the holder's endorsed portfolio.

The statement must be scoped to the assertion's publisher/issuer namespace. Permissionless issuance means anyone may make a signed statement under their own provenance; it does not let a stranger impersonate another game's catalog or mutate the recipient's canonical adopted collection.

## What gaming systems actually validate

Steam, Xbox, and Game Center constrain achievement issuance to title/app namespaces. Client paths commonly operate in an authenticated-player context, while trusted publisher/server paths can update named players. This demonstrates bounded issuer authority and subject identification—not per-award subject consent or a general dual-authorization model. Scoped holder authorization is our proposed bridge to automatic UX.

- [Steam](https://partner.steamgames.com/doc/features/achievements) distinguishes client, game-server, and official-game-server unlock authority.
- [Xbox](https://learn.microsoft.com/en-us/xbox/gdk/docs/services/player-data/achievements/live-achievements-eb-vs-tm?view=gdk-2604) distinguishes title-managed updates from service-evaluated events.
- [GameKit's client reporting path](https://developer.apple.com/documentation/gamekit/authenticating-a-player) uses an authenticated local player; [server submissions](https://developer.apple.com/documentation/appstoreconnectapi/game-center-player-achievements) can update named player-achievement records.

Steam also documents [secure publisher updates](https://partner.steamgames.com/doc/webapi/ISteamUserStats) and [game-server updates](https://partner.steamgames.com/doc/api/ISteamGameServerStats). Xbox's update path binds the target XUID to the [authenticated user](https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/live/rest/uri/achievements/uri-usersxuidachievementsscidupdatepost).

## Layered spam resistance

### Protocol layer

- Publisher-qualified namespaces prevent one actor from redefining another publisher's achievement.
- Signatures and explicit roles identify who asserted what; they do not make the assertion trustworthy.
- Bounded writes, anti-replay rules, and economic costs limit state griefing.
- Subject-authored acceptance/adoption is distinct, never inferred from receipt.
- An unsolicited award may reference a subject but cannot mutate a subject-owned collection root, counter, or index or force clients to dereference untrusted metadata.
- No global “approved apps” owner exists in the immutable core.

### Recipient layer

- Local hide, block, and filter rules.
- Optional portable adoption records; pins remain presentation choices.
- App-, publisher-, catalog-, or achievement-scoped allowlists.
- Separate personas to avoid forced correlation.
- A way to renounce association without deleting the issuer's historical statement. Public rejection or renunciation creates correlation, so hide/mute defaults to local or private state.

### Curator layer

Independent parties may publish signed, versioned, content-addressed recognition lists for projects, catalogs, definitions, issuers, or known spam. Users and clients choose zero, one, or several lists. Lists are advisory inputs, not protocol consensus.

Curator lists require provenance, scope, version, update basis, and explicit client policy. Their risks include capture, censorship, bribery, abandonment, stale entries, and clients misleading users by presenting one list as canonical.

### Client layer

A default client view might show:

- locally pinned or portably adopted achievements prominently;
- recognized automatic awards in the normal profile without per-award approval;
- unknown assertions in an inert, collapsed inbox visible to the subject, but not on the ordinary third-party profile;
- hidden, rejected, disputed, or sensitive records only under explicit user control; and
- the exact reason a record is recognized or filtered.

Raw protocol access must remain possible even when a client filters aggressively. An explicit raw explorer may expose every public assertion, but must distinguish issuer speech from holder acceptance and avoid automatically rendering adversarial metadata.

This four-lane projection is the current **RECOMMENDATION**, not an owner ruling:

1. holder-featured;
2. recognized automatic;
3. unreviewed, owner-only by default; and
4. filtered or unsafe.

Wallet and marketplace prior art generally keeps unknown or hidden material off the public social profile while preserving it in a hidden tab, raw transfer history, or explorer. Showing hostile names and images at the bottom of every third-party profile would still allow profile graffiti.

## Account abstraction requirements

- Do not equate `msg.sender` with the achievement subject.
- Support smart-contract signature validation such as ERC-1271 where applicable.
- Permit relayed transactions and ERC-4337-style user operations without granting the bundler semantic authority.
- Model principals and controller history separately from individual EOAs or device keys.
- Support narrowly scoped session/device keys and auditable controller rotation.
- Domain-separate every authorization by protocol version, action, definition/revision, subject, chain or deployment where relevant, nonce, and expiry.
- Treat migration to a replacement account as identity continuity or re-binding, not transfer of the achievement for sale.
- Treat batching as transport only: each claim/adoption remains independently referenceable, correctable, and withdrawable.

## Candidate record separation

- `Definition` — exact meaning and publisher-qualified namespace.
- `IssuerAuthorityGrant` — issuer delegation to evaluate or issue, recording grantor role, grantee, actions, exact issuer/definition scope, not-before/expiry, limits, replay domain, and revocation basis.
- `ClaimAuthorization` or `AdoptionPolicy` — subject-signed authority to claim or create portable adoption records, with the same explicit scope and limits.
- `Offer` or `Enrollment` — optional pending or prospective intent.
- `Claim` — holder/delegate request, optionally consuming a voucher.
- `AwardOccurrence` — immutable issuer statement; distinguishes issuer, submitter, evaluator, and any subject authorization.
- `Acceptance` — subject accepts a targeted offer.
- `Adoption` — subject adds an existing award to a portable collection without certifying that the issuer was truthful.
- `Dispute` — a contest of the issuer assertion, separate from merely hiding it.
- `DisplayPolicy` — local presentation, pin, mute, trust, and curator choices; not semantic authority.
- `SubjectBinding` — stable subject and controller/account history.

Queries must keep `issuedTo(subject)`, `adoptedBy(subject)`, and policy-derived `recognizedFor(subject, readerPolicy)` distinct.

## Current owner leaning

**OWNER, provisional:** Prefer model 1—permissionless unsolicited assignment—because it preserves automatic app/game issuance without prior subject authorization. Scoped standing authorization could provide similar UX under a claim/adoption model, but adds onboarding, scope, and revocation semantics.

**RECOMMENDATION:** Adopt a push-capable assertion layer plus separate recipient-response, recognition, and presentation layers. Also support pull claims, signed vouchers, scoped standing authorization, derived results, and private credentials as complementary paths.

The current researched display recommendation is to show recognized public achievements automatically, require no per-achievement holder ceremony, and keep unknown assertions out of the ordinary third-party profile. The holder can inspect them, and any reader can deliberately enter a raw explorer. See [issuance, display, and spam prior art](../research/2026-08-11-issuance-display-and-spam.md).

## Still unresolved

The next semantic decision is whether acknowledgement/pinning is:

- only local client state;
- a portable holder-signed public record;
- a private portable record revealed selectively; or
- a hybrid in which positive acknowledgement can be portable while hiding/rejection defaults to local/private state.

A still more fundamental privacy question is whether an unsolicited public assertion may name the subject before acceptance, or whether privacy-sensitive issuers should publish only an opaque commitment until the subject reveals or proves it.
