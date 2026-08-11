# DR-0001: Issuance and recipient control

**Status:** Proposed
**Date:** 2026-08-11

## Question

May an issuer publish an achievement assertion for a subject without a subject transaction, and if so, what prevents spam or unwanted assertions from becoming the subject's endorsed collection?

## Provisional owner direction

James leans toward unsolicited issuance because it is one low-friction option that preserves automatic unlocks without prior subject authorization. Scoped standing authorization could provide similar UX under a claim/adoption model, but adds onboarding, scope, and revocation semantics.

Spam should be handled through subject acknowledgement, pins/whitelists, client filtering, recognized-app/catalog lists, and community curator lists rather than requiring every subject to submit a claim transaction.

This is a preference awaiting explicit ratification, not yet an adopted protocol rule.

## Recommended ruling for review

1. A unilateral issuer statement about a subject is permissible when attributable to the issuer's own publisher/issuer provenance.
2. An unsolicited statement is not evidence of subject consent, acceptance, adoption, or endorsement.
3. An unsolicited statement may reference a subject but cannot mutate subject-authorized state or force clients to dereference untrusted metadata.

`AwardOccurrence`, `Adoption`, and other names in the linked working notes are candidate terms, not types ratified by this decision.

## Follow-up decisions not bundled here

- Whether positive adoption is local, public/portable, or privately portable.
- Whether trusted clients automatically display recognized issuer statements under local policy.
- Scope and representation of standing authorization.
- Curator-list and recognition semantics.
- Public named assertions versus private delivery or opaque commitments.
- Pull claims, offers, enrollment, vouchers, derived achievements, and projection formats.
- Exact `issuedTo`, `adoptedBy`, and policy-derived `recognizedFor` query surfaces.

## Consequences

- Automatic push UX and permissionless issuer speech survive.
- Public named assertions remain directly queryable; private and commitment-based flows do not expose the same association.
- Public named assertions still create unwanted correlation even when hidden; recipient presentation controls do not undo public disclosure.
- A privacy-sensitive issuer needs private delivery or an opaque public commitment until the subject chooses disclosure. An issuer-created opening alone cannot guarantee subject-exclusive reveal.
- Curator lists improve defaults but create capture/censorship risk if clients pretend one list is canonical.
- Account abstraction helps delegation, sponsorship, batching, and recovery, but does not decide whether an award was valid or adopted.

## Alternatives considered

- Require recipient self-claim for every award.
- Require offer and acceptance before any award exists.
- Treat all received awards as collection membership and leave filtering entirely to clients.
- Make one canonical approved-app list.
- Keep every award private until holder presentation.

## Research and proposal links

- [Issuance, recipient control, and spam](../working/issuance-consent-and-spam.md)
- [Issuance, display, and spam prior art](../research/2026-08-11-issuance-display-and-spam.md)
- [Threat model](../working/threat-model.md)
- [Open questions](../working/open-questions.md)
- [Landscape](../research/2026-08-11-landscape.md)

## Supersedes / superseded by

None.
