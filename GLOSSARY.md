# Bitcoin cryptography migration

Established terminology and clearly defined constructions used across these
discussions. Proposed constructions are labeled as such; disputed policy
arguments and proposal-specific classifications belong in the source notes.

## Threats and cryptography

**Post-quantum cryptography (PQC)**:
Cryptography intended to resist attacks by both classical and quantum computers;
the label is not a guarantee against future cryptanalysis.

**Cryptographically relevant quantum computer (CRQC)**:
A quantum computer capable of executing attacks that threaten the cryptography
under discussion at practically relevant scale.

**Elliptic-curve cryptography (ECC)**:
Cryptography based on elliptic-curve groups, including Bitcoin's existing
signature schemes; the ECC schemes discussed here are not post-quantum secure.

**Elliptic-curve discrete logarithm problem (ECDLP)**:
The problem of recovering a secret scalar from its public elliptic-curve point;
the security of the ECC schemes discussed here relies on its difficulty.

**[secp256k1](proposals/curve-selection.md#candidates-and-positions)**:
The elliptic curve used by Bitcoin's existing ECDSA and BIP340 Schnorr signatures;
`k1` and `256k1` are shorthand in the discussion.

**[P-521](proposals/curve-selection.md#candidates-and-positions)**:
The standardized elliptic curve also called `secp521r1` or `521r` in these
discussions; it offers a larger classical security margin than secp256k1,
not post-quantum protection.

**[P-384](proposals/curve-selection.md#candidates-and-positions)**:
The standardized elliptic curve also called `secp384r1`, considered as a
smaller alternative to P-521; it is not post-quantum secure.

**[Decaf448](proposals/curve-selection.md#candidates-and-positions)**:
A prime-order group abstraction implementable using edwards448, specified in
RFC 9496 and proposed for Schnorr-style Bitcoin signatures; it is not post-quantum secure.

**[SHRINCS](proposals/shrincs.md)**:
A proposed SHA-256-based signature construction offering stateless and smaller
stateful signing modes.

**[Scalable transparent argument of knowledge (STARK)](proposals/stark-aggregation.md)**:
A proof system that lets a verifier check a computation without repeating it
in full. Here the computation checks many signatures at once.

**[Stateful hash-based signing](proposals/shrincs.md#stateful-hash-based-signing)**:
Hash-based signing whose security requires reliable tracking of limited-use
signing material, including across backups and multiple devices.

**[Stateless hash-based signing](proposals/shrincs.md#stateless-hash-based-signing)**:
Hash-based signing that does not require the signer to maintain an evolving
record of previously consumed signing material.

**[Hybrid signature requirement](proposals/cryptography-upgrade.md#proposed-construction)**:
A spending condition requiring authentication under multiple signature schemes
together, intended to resist forgery while at least one remains secure; this is
not the same as offering alternative spending branches.

**Hardware security module (HSM)**:
A hardware device designed to protect cryptographic keys and perform
cryptographic operations.

## Output constructions and mechanisms

**[Non-interactive transaction compression (NTC)](proposals/stark-aggregation.md)**:
Ethan Heilman's proposed method for compressing independently signed payments
and proving their validity together without another round of signing.

**[Hashcover](proposals/hashcover.md)**:
A proposed Bitcoin upgrade combining P2MR outputs with optional SHRINCS signature
verification, retaining secp256k1 without adding P-521 or mandatory Tripwire.

**[Practical Quantum Safe Bitcoin (PQSB)](proposals/pqsb.md)**:
A family of experimental hash-based one-time locking constructions designed
to authorize transactions under existing Bitcoin consensus rules.

**[Pay-to-Merkle-root (P2MR)](proposals/cryptography-upgrade.md#proposed-construction)**:
An output construction committing directly to a Merkle root of scripts, without
Taproot's exposed elliptic-curve output key and key-spending path.

**Hidden branch**:
A spending alternative committed to in a script tree but not yet revealed;
its secrecy depends on scripts and keys not being disclosed elsewhere.

**[Tripwire](proposals/tripwire.md)**:
A proposed consensus trigger that disables specified ECC spending paths when
the discrete logarithm of a designated point is revealed; it is not an
early-warning system.

**Nothing-up-my-sleeve (NUMS) point**:
A publicly reproducible curve point constructed so that no participant is
expected to know its discrete logarithm.
