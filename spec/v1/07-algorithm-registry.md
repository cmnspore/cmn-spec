# 07. Algorithm Registry

This chapter defines the algorithm identifiers used across CMN, and how they are introduced and withdrawn.

## 1. Purpose

Every hash, key, signature, content tree, and archive names its algorithm. The registry is the only place that says which names are accepted. Schemas check only the general form of the values, so that adding an algorithm does not change them.

## 2. Registry Entries

### 2.1 Value Prefixes (`{algorithm}.{base58}`)

| Kind | Identifier | Meaning | Payload | Status |
| :--- | :--- | :--- | :--- | :--- |
| Hash | `b3` | BLAKE3 | 32 bytes | `active` |
| Key | `mldsa87` | ML-DSA-87 public key ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) | 2592 bytes | `active` |
| Signature | `mldsa87` | ML-DSA-87 signature ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), empty context) | 4627 bytes | `active` |
| Key | `ed25519` | Ed25519 public key | 32 bytes | `verify_only` |
| Signature | `ed25519` | Ed25519 signature | 64 bytes | `verify_only` |

### 2.2 Tree Algorithms (`core.tree.algorithm`)

| Identifier | Meaning | Status |
| :--- | :--- | :--- |
| `tree_blake3_nfc` | Merkle tree of directories, plain BLAKE3 file hashes, NFC names, portable name conflicts rejected ([03-spore §4.6](./03-spore.md#46-tree-hash)) | `active` |

### 2.3 Archive Formats (`format` of an `archive` endpoint)

| Identifier | Meaning | Status |
| :--- | :--- | :--- |
| `tar+zstd` | POSIX tar compressed with Zstandard ([RFC 8878](https://datatracker.ietf.org/doc/html/rfc8878)), without an external dictionary | `active` |

An archive format does not affect any hash. A client that does not support a format tries the host's other endpoints.

## 3. Statuses

| Status | New signatures and content | Verifying existing content |
| :--- | :--- | :--- |
| `active` | Allowed | Allowed |
| `verify_only` | MUST NOT be produced | Allowed |
| `compromised` | MUST NOT be produced | MUST be rejected |

- `verify_only` retires an algorithm in favor of a better one. Published content, its signatures, and the bonds that point to it stay valid.
- `compromised` is only for an algorithm whose security has failed, so that its values prove nothing any more.

Implementations MUST reject an identifier that is not in the registry (`unsupported_algorithm`) or is `compromised` (`compromised_algorithm`), and a payload of the wrong length. They MUST NOT skip the check that needs the algorithm. Publishing tools MUST produce only `active` algorithms.

## 4. Registry Evolution

- A new identifier is added here as `active` before it is used. Consumers that do not know it reject the values that use it, so publishers SHOULD wait until implementations support it.
- The meaning of a registered identifier never changes. A different construction gets a different identifier.
- An identifier is one token of lowercase letters, digits, and (for tree algorithms and formats) `_`, `+`, `-`. A value prefix does not contain a dot.

### 4.1 Replacing an Algorithm

1. The successor is registered as `active`.
2. When implementations support it, the old algorithm becomes `verify_only`. Publishers use the successor for new content.
3. Old content does not have to be signed again. If the old algorithm later fails, it becomes `compromised`.

### 4.2 Post-Quantum Signatures

`mldsa87` (NIST FIPS 204 ML-DSA-87, pure mode with an empty context string) is the active signature algorithm. `ed25519` is `verify_only`: existing content and key-rotation proofs signed with Ed25519 remain valid, while new signatures use `mldsa87`. A domain rotates from an `ed25519` key to an `mldsa87` key using the standard `history` rotation proof in `cmn.json`.
