# Working threat model

**Status:** introductory threat inventory. Mitigations are requirements or hypotheses, not proof of security.

| Threat | Consequence | Candidate design response |
| --- | --- | --- |
| Unsolicited spam | Wallet/gallery pollution and storage griefing | Separate raw assertions from recipient acknowledgement, curator recognition, and client display; bound protocol writes |
| Defamatory or sensitive assignment | Permanent unwanted association | Never infer consent from receipt; provide local/private filtering and renunciation; make public-data consequences explicit |
| Namespace impersonation | Fake “official” achievements | Publisher-qualified identities, provenance, explicit reader trust, no global canonical app claim |
| Issuer key compromise | Forged awards or revocations | Controller history, scoped keys, succession events, compromise basis, no silent history rewrite |
| Forged backdating | False claims before compromise | Bind signatures and admission time separately; do not treat claimed occurrence time as chain-confirmed fact |
| Mutable evaluator | Eligibility meaning changes after issuance | Bind exact evaluator/rule revision and execution basis; preserve raw evidence/results |
| Proxy or external dependency drift | Same address behaves differently | Record runtime code and proxy implementation where applicable; return `UNKNOWN` when dependencies cannot be reconstructed |
| Arbitrary callback griefing | Reverts, excessive gas, reentrancy, dependency chains | Keep callbacks outside the universal kernel; cap resources and catch failures in optional evaluators |
| Replay or duplicate submission | Multiple awards or cross-domain forgery | Domain-separated IDs, nonces, subject/definition binding, explicit repeatability rules |
| Reorg/finality ambiguity | Award based on disappearing state | Record block number, block hash, chain, and stated finality basis |
| L2 authority confusion | Sequencer-confirmed or bridged data is presented as universally Ethereum-final | Define each authority domain, settlement/finality stage, and copying rule explicitly |
| Poisoned or incomplete Genesis source | False POAP histories become permanently blessed | Commit exact source inventories and extraction rules; preserve conflicts/unknowns; independently reproduce the corpus |
| Legacy semantic laundering | Transferable token custody is presented as proof of attendance or earning | Keep mint, custody, transfer, burn, issuer ratification, and holder adoption as separate facts |
| Legacy media rights confusion | EAP redistributes copyrighted artwork without authority | Record rights status separately from token ownership, availability, and archive-code licensing |
| Archive/RPC disappearance | Historical proof cannot be recomputed | Portable evidence bundles, multiple mirrors, explicit availability limits, optional succinct proofs |
| Indexer censorship or omission | Incomplete portfolio or fake absence | Primary-record reconstruction, independent indexers, pagination basis/completeness, `UNKNOWN` distinct from absent |
| Metadata loss | Meaning/art disappears | Artifact closures, digests, multiple locations, retention planning, import/export tools |
| Malicious media | Client compromise or tracking | Media-type restrictions, sandboxing, size limits, no ambient scripts/network authority |
| Public graph correlation | Location, affiliation, or behavior surveillance | Multiple personas, private credentials, selective disclosure, opt-in public presentation |
| Guessable recipient commitment | “Private” commitment is dictionary-searched against addresses | Require high-entropy openings and precise subject binding; never use bare `hash(address)` as privacy |
| Curator capture | De facto centralized censorship | Multiple signed lists, user choice, transparent scope/version, raw access always available |
| Account loss or controller change | Achievement becomes stranded | Stable principal/re-binding model, smart accounts, auditable controller succession |
| Transfer masquerading as recovery | Achievement market or identity theft | Separate controller change from semantic subject change; explicit recovery provenance |
| Upgradeable validation bug or capture | Silent semantic drift, storage corruption, censorship, or indefinite admin dependence | Complete privilege/implementation history; queued, reproducible, fork-rehearsed upgrades; no reinterpretation of old bytes; objective promotion and freeze gate |
| Frozen contract bug | Permanent loss or corruption | Tiny core, audits, formal invariants, independent reconstruction, freeze rehearsal, versioned successors, escape by coexistence rather than proxy upgrade |
| Signature or hash obsolescence | Long-term verification failure | Algorithm identifiers, cryptographic agility at projection/bundle layers, archived test vectors |
| Achievement-set trust list | Badge holders become automatic authority | Prohibit implicit authorization/reputation; require explicit reader policy, basis, boundedness, and anti-Sybil caveats |
| Rarity manipulation | Misleading prestige | Keep rarity outside core and disclose population, window, data source, omissions, and signer |

## Adversaries

- anonymous spammer;
- malicious or compromised publisher/issuer;
- dishonest validator or witness;
- hostile recipient attempting replay or duplication;
- censoring or incomplete indexer;
- captured curator list;
- abandoned storage provider;
- malicious media publisher;
- Ethereum/L2, legacy source-chain, bridge, or RPC failure;
- compromised admin—if any design still contains one; and
- well-intentioned client that accidentally converts a contextual badge into global reputation.

## Fifty-year assumptions

Assume websites, DNS names, APIs, explorers, subgraphs, gateways, relays, teams, companies, and issuer services disappear. Assume CIDs lose all providers, archive nodes prune history, chains split, keys are lost, cryptography ages, and schema/canonicalization code becomes hard to find. A serious architecture must state which facts remain verifiable under each failure rather than use “onchain” or “IPFS” as shorthand for permanence.
