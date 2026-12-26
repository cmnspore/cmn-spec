# 08. Security Model

This chapter states the CMN trust policy and threat analysis. Data formats are defined in their own chapters.

## 1. Threat Model

The network, mirrors, caches, Synapse nodes, and content hosts may be hostile. Clients verify signatures and hashes after every fetch.

| Threat | Mitigation |
| :--- | :--- |
| Network attacker modifies manifests or content | HTTPS protects the discovery of `cmn.json`; manifests are signed, and content is checked against the signed hash and size. |
| Host attaches different content to an author's spore | `core.tree.hash` and `core.size_bytes` are inside the author's signature. |
| Index is fed a manifest with a false hash | The URI hash can be recomputed from the manifest alone, for every kind of object. |
| Object of one type is presented as another | The signed `cmn` field states the type. |
| Another object is returned than the one requested | Clients compare the kind, domain, and hash of the request with `capsule.uri` and the computed hash. |
| CA compromise or wrongly issued certificate | Pinned domain state and rotation proofs make a substituted key detectable; Certificate Transparency gives operators an audit trail. |
| Synapse node returns forged data | Synapse nodes are not authoritative. Clients verify signatures, hashes, and key trust. |
| Domain hijack or DNS takeover | A hijacker can publish a new `cmn.json` while control lasts. Clients with a pin reject rollbacks, forks of the same serial, and key changes without a proof from the old key. |
| Stolen signing key | The key is `revoked`; all its signatures are rejected, however they are dated. |
| Files smuggled into a delivery | Every delivered entry is part of the hash. There are no exclusion rules, and content is checked before it is put in place. |
| Path traversal or links in a delivery | Absolute paths, `..`, backslashes, links, and special files are rejected before anything is written. |
| Names that collapse on some filesystems | Rejected when publishing and when receiving ([03-spore §4.6.3](./03-spore.md#463-names)). |
| Oversized content | `size_bytes` is signed and known before the download. Clients SHOULD stop reading when a delivery exceeds it. |
| Requests to internal hosts through endpoint URLs | Clients that fetch URLs chosen by others SHOULD refuse private, loopback, and link-local addresses, after resolving names and after every redirect. |
| Hidden-service names leaked to public DNS | `.onion` and `.i2p` names are never resolved without their proxy ([01-substrate §3.2](./01-substrate.md#32-http-transport)). |
| Old verdict replayed to hide a newer one | The effective verdict depends only on declared times, not on arrival ([04-taste §3](./04-taste.md#3-effective-verdict)). |

### 1.1 Parser and Extension Field Safety

Unknown fields MUST be ignored for every decision: they MUST NOT influence trust, filesystem writes, network requests, algorithm choice, or revocation. They MUST be kept when signatures and hashes are verified.

Security-sensitive behavior MUST come only from recognized fields that are covered by the appropriate signature. Fields outside the signed object are hints.

Duplicate object keys and integers outside the safe range MUST be rejected ([01-substrate §1.3](./01-substrate.md#13-value-formats)), because implementations would read or canonicalize them differently.

## 2. Key Trust Model

`core.key` lets anyone check `core_signature` offline. A valid signature alone does not establish trust: anyone can generate a key and claim a domain in `core.domain`.

### 2.1 Trust Tiers

| Tier | Source | Trust level | Remembered |
| :--- | :--- | :--- | :--- |
| Domain confirmation | `cmn.json` from the domain | First-class | Yes, for a limited time (7 days by default) |
| Synapse witness | A Synapse node says it saw the key | Second-class | No |

Domain confirmation fetches `cmn.json`, verifies its signature and history, applies the domain-state pin, and checks that the content's key is the current key or an acceptable `retired` key ([01-substrate §1.2.3](./01-substrate.md#123-key-rotation)).

A Synapse witness is a fallback for a domain that is unreachable. A domain that is reachable and does not confirm the key is a refusal, and no witness overrides it.

### 2.2 Verification Flow

For any capsule, in this order:

1. Parse the received bytes, rejecting duplicate keys and unsafe integers.
2. Determine version and type from `$schema`, and validate against the embedded schema.
3. Check that `core.cmn` matches the type, and that `core.domain` is a valid domain.
4. Check that the requested kind, domain, and hash equal `capsule.uri`, and that its hash equals the hash computed from the received `core` and `core_signature`.
5. Verify `core_signature` with `core.key`.
6. Verify `capsule_signature` with the current key of the host (the domain in `capsule.uri`).
7. Establish trust in `core.key` for `core.domain`, at the time the content declares.
8. If content is obtained, verify it ([03-spore §6.1](./03-spore.md#61-integrity-must)).

A capsule for which any step fails MUST NOT be reported as verified. An implementation that reports partial results MUST say which steps were done; a valid signature by an unconfirmed key is not a verified author.

If the host has rotated its key since it signed the capsule, step 6 accepts a `retired` key of the host under the same rule as step 7.

### 2.3 Policy Choices

Clients may offer policies for refreshing trust (when expired, always, or never from the network) and for Synapse witnesses (allow or refuse). Without network access, missing or expired trust fails closed. A client that lets the first key of a domain come from a source other than the domain MUST document that this weakens protection against malicious indexes.

### 2.4 Inspection Is Not Trust

Reading metadata does not create trust in a key, record a verdict, or permit running code.

## 3. Key Rotation and Revocation

The rules are in [01-substrate §1.2.3](./01-substrate.md#123-key-rotation).

- `retired` keys confirm content declared up to the retirement.
- `revoked` keys confirm nothing. Content that was signed with a revoked key and is still wanted has to be published again, which gives it a new hash.

A client learns of a revocation from the domain's `cmn.json`. An attacker who controls the domain's service path can withhold it by replaying an older `cmn.json`; clients with a pin reject the lower serial, and others are exposed until they reach an honest source. Clients SHOULD refresh stale trust before high-risk operations.

## 4. Replay and Rollback Analysis

- **`cmn.json`** is mutable. The domain-state pin rejects rollbacks, forks, large jumps, and unproven key changes.
- **Mycelia** are immutable; which one is current is decided by `cmn.json`, and by time only where there is no `cmn.json` ([02-mycelium §4](./02-mycelium.md#4-which-mycelium-is-current)).
- **Spores** are immutable. A request for an old hash returns the old content, as asked.
- **Taste reports** are immutable. The effective verdict is a function of the set of reports, so replay does not change it.

## 5. Credentials and Local State

- Credentials for restricted content or for a Synapse node are bearer secrets. Clients MUST NOT accept them as command-line argument values, write them to logs, or store them readable by other users.
- A credential configured for a domain is sent only to the hosts of that domain's endpoints, over HTTPS (or to its `.onion` or `.i2p` host).
- Domain-state pins and key trust are security state, not cache. Clearing a cache MUST NOT remove them, and unreadable state MUST fail closed.
- Trust state SHOULD NOT be shared between users who do not trust each other.
