# Bitcoin cryptography glossary

## Threats and cryptography

**Post-quantum cryptography (PQC)**:
Cryptography designed to resist attacks by both classical and quantum computers.

**Cryptographically relevant quantum computer (CRQC)**:
A quantum computer powerful enough to break the scheme in question in practice.

**Elliptic-curve cryptography (ECC)**:
Cryptography based on elliptic-curve groups. None of the ECC signature schemes
discussed here offers post-quantum protection.

**Elliptic-curve discrete logarithm problem (ECDLP)**:
The problem of recovering a secret scalar from its public elliptic-curve point.
Bitcoin's ECC signatures rely on this being hard.

**[secp256k1](proposals/curve-selection.md#candidates-and-positions)**:
The elliptic curve used by Bitcoin's existing ECDSA and BIP340 Schnorr signatures;
`k1` and `256k1` are shorthand in the discussion.

**[P-521](proposals/curve-selection.md#candidates-and-positions)**:
A standardized curve (`secp521r1`, also called `521r`) with a larger classical
security margin than secp256k1.

**[P-384](proposals/curve-selection.md#candidates-and-positions)**:
A standardized curve (`secp384r1`) considered as a smaller alternative to P-521.

**[Decaf448](proposals/curve-selection.md#candidates-and-positions)**:
A prime-order group defined in RFC 9496, implementable using edwards448.
[Golditree](proposals/golditree.md) proposes using it for Schnorr signatures.

**[bk383 and bk511](proposals/curve-selection.md#bk383-and-bk511)**:
Proposed k1-style curves over 383- and 511-bit prime fields, respectively.

**[SHRINCS](proposals/shrincs.md)**:
A proposed SHA-256-based scheme with stateless and smaller stateful signatures.

**[Scalable transparent argument of knowledge (STARK)](proposals/stark-aggregation.md)**:
A proof system that lets a verifier check a computation without repeating it
in full or relying on a trusted setup.

**[Stateful hash-based signing](proposals/shrincs.md#stateful-hash-based-signing)**:
Signing that requires tracking which limited-use keys have been used, even
across devices and backups.

**[Stateless hash-based signing](proposals/shrincs.md#stateless-hash-based-signing)**:
Signing that does not require a persistent record of past key use.

**[Hybrid signature requirement](proposals/cryptography-upgrade.md#proposed-construction)**:
A spending condition requiring signatures from multiple schemes together.
An attacker must defeat all of them to forge a spend through that branch.

**Hardware security module (HSM)**:
A device that protects cryptographic keys and performs operations with them.

## Output constructions and mechanisms

**[Non-interactive transaction compression (NTC)](proposals/stark-aggregation.md)**:
A proposal to compress independently signed payments and prove their validity
together without asking users to sign again.

**[Waystone](proposals/waystone.md)**:
A proposed P2MR upgrade supporting P-521 and SHRINCS, with secp256k1
available only in hybrids.

**[Hashcover](proposals/hashcover.md)**:
A proposed upgrade that adds P2MR and optional SHRINCS signatures while
retaining secp256k1.

**[Golditree](proposals/golditree.md)**:
A proposed upgrade combining P2ST outputs, Decaf448 Schnorr signatures
and BIP54 consensus cleanup.

**[Practical Quantum Safe Bitcoin (PQSB)](proposals/pqsb.md)**:
Experimental hash-based one-time locks that use existing Bitcoin rules.

**[Pay-to-Merkle-root (P2MR)](proposals/cryptography-upgrade.md#proposed-construction)**:
An output construction committing directly to a Merkle root of scripts, without
Taproot's exposed elliptic-curve output key and key-spending path.

**[Pay-to-script-tree (P2ST)](proposals/golditree.md#what-would-golditree-change)**:
Golditree's proposed SegWit v2 output that commits to a Merkle tree of
scripts evaluated under LeafScript rules.

**Hidden branch**:
A spending alternative committed to in a script tree but not yet revealed;
its secrecy depends on scripts and keys not being disclosed elsewhere.

**[Tripwire](proposals/tripwire.md)**:
A proposed rule that disables specified ECC spending paths after on-chain
proof of key recovery for a designated point.

**Nothing-up-my-sleeve (NUMS) point**:
A publicly reproducible curve point constructed so that no participant is
expected to know its discrete logarithm.
