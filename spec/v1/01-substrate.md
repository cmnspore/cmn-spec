# 01. Substrate - Discovery & Identity

The **Content Mycelial Network (CMN)** is a **domain-sovereign, distributed network** for publishing content. Each domain is a sovereign node with full control over its content, identity, and distribution. The protocol does not care what the content is: source code, native binaries, agent skills, audio, video, books, datasets, and model weights are all files under a signature and a hash.

CMN provides:

- **Sovereign identity** — a domain binds a public key, its rotation chain, and its distribution endpoints in one signed document, `cmn.json`.
- **Content addressing with separate author and host signatures** — the author's signature fixes what the content is; the host's signature covers where and how it is served.
- **A signed, directed relationship graph** — `bonds` express derivation, dependency, conformance, series, variants, and any other relation between published content.
- **Decentralized evaluation** — any domain can sign a verdict about any content. There is no central judge.

## 1. Core Principles

### 1.1 Domain Sovereignty

**Every domain is an independent, self-governing node:**

- **Identity**: The domain's key is the cryptographic identity; the domain is the discovery and name resolution layer
- **Control**: Full authority over published content and endpoints
- **Responsibility**: Maintains its own cryptographic keys and content
- **Independence**: No central authority, no permission required

**FQDN sovereignty:**

- Each **Fully Qualified Domain Name** is a sovereign node (e.g., `cmn.dev`, `api.cmn.dev`)
- Subdomains are independent: trust is not inherited from parent domains
- Each domain publishes its own public key via `cmn.json`
- A keypair MAY be shared across domains (an operational choice, not a protocol requirement)

**Why a domain, not a bare public key (design rationale):**

A bare public key would be a more *portable* identity, but public keys are free in unlimited quantity. That gives an indexing and discovery layer no way to resist sybil and spam floods. (Nostr, which uses bare-pubkey identities, retrofitted domain verification with NIP-05 for this reason.) CMN anchors identity to a domain: registration and renewal impose a continuous, real-world cost and an accountable owner. **This is the network's primary sybil-resistance mechanism, and it is a deliberate trade-off, not inherited centralization.**

The cost of the trade-off is that identity **continuity** is tied to domain control. If a domain lapses, is seized, or is transferred, a new client can no longer establish *first-class* trust in that identity, and the new owner of the name becomes the authority for it.

This does **not** weaken the **verifiability** of already-published content. Spores, mycelia, and taste reports are content-addressed and carry `core.key`, so any holder of the bytes can still verify signatures and hashes without the origin domain. What a lost domain forfeits is trust bootstrapping for new clients and discovery, not the integrity of content already in hand.

### 1.2 Trust Anchor: Domain Identity

#### 1.2.1 Domain Entry Point (cmn.json)

Every CMN domain publishes a `cmn.json` file. It provides the domain's current public key and the endpoints from which its content is fetched.

**Location:** `https://{domain}/.well-known/cmn.json` ([RFC 8615](https://datatracker.ietf.org/doc/html/rfc8615))
**Schema:** [`cmn.json`](../../schemas/v1/cmn.json) (see [§6](#6-protocol-versioning))

```json
{
  "$schema": "https://cmn.dev/schemas/v1/cmn.json",
  "core": {
    "cmn": "v1/domain",
    "domain": "cmn.dev",
    "serial": 1,
    "key": "ed25519.F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4",
    "history": [],
    "endpoints": [
      {"type": "mycelium", "url": "https://cmn.dev/cmn/mycelium/{hash}.json", "hash": "b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL"},
      {"type": "spore",    "url": "https://cmn.dev/cmn/spore/{hash}.json"},
      {"type": "archive",  "url": "https://cmn.dev/cmn/archive/{hash}.tar.zst", "format": "tar+zstd"},
      {"type": "tree",     "url": "https://cmn.dev/cmn/tree/{hash}.json",
                           "blob_url": "https://cmn.dev/cmn/blob/{blob_hash}",
                           "path_url": "https://cmn.dev/cmn/tree/{hash}/{path}"},
      {"type": "taste",    "url": "https://cmn.dev/cmn/taste/{hash}.json"}
    ]
  },
  "core_signature": "ed25519.3A5iPwfX8mNBH38kxUUGshgkK8TjA9jEr3memx4VK5P7MfU5n9n3vU9uHL6sMv3FgyJfysvHHtvN6ZBXVfrGHtQG"
}
```

`cmn.json` describes exactly one domain: the one that serves it. It has no capsule, because a domain entry is never hosted on behalf of another domain.

| Field | Type | Description |
|-------|------|-------------|
| `$schema` | String | Schema hint (see [§6](#6-protocol-versioning)). |
| `core` | Object | The signed domain state. |
| `core.cmn` | String | `v1/domain`. |
| `core.domain` | String | The domain described. MUST equal the domain from which the document was requested. |
| `core.serial` | Integer | Domain-state serial. Starts at `1` and MUST increase whenever `core` changes. |
| `core.key` | String | Current public key of the domain. |
| `core.history` | Array | Former keys (see [§1.2.3](#123-key-rotation)). Empty if the key was never rotated. |
| `core.endpoints` | Array | Typed endpoints. Empty if the domain serves no content. |
| `core_signature` | String | Signature of `core` in JCS form, made with `core.key`. |

**Endpoint types:**

| Type | Required fields | Description |
|------|----------------|-------------|
| `mycelium` | `url`, `hash` | Mycelium manifests. `hash` is the hash of the current one. |
| `spore` | `url` | Spore manifests. |
| `archive` | `url`, `format` | The whole content of a spore as one compressed file. `format` is an identifier from the [algorithm registry](./07-algorithm-registry.md). |
| `tree` | `url`, `blob_url` | The content of a spore file by file: `url` is a listing of its files, `blob_url` serves one file by the hash of its bytes, and the optional `path_url` serves one file by its path. See [03-spore §5](./03-spore.md#5-content-delivery). |
| `taste` | `url` | Taste reports. |

**URL templates:**

- `{hash}` is the hash in the URI of the requested mycelium, spore, or taste report. The `archive` and `tree` endpoints use the hash in the **spore URI**, not the tree hash.
- `{blob_hash}` is the hash of a file's bytes, as listed in the tree listing.
- `{path}` is a file path from the tree listing. Each segment is percent-encoded; the separating `/` is not.

**URL fields:** signed documents hold URLs and URL templates in `url`, `blob_url`, and `path_url`. They are public, so publishers MUST NOT put credentials in them, neither as userinfo nor as query parameters. `url` has no Agent-First Data suffix: a program that writes it in its own output SHOULD declare `url` as a URL field, so that it is redacted like `blob_url`. A signed document that is passed on MUST NOT be redacted or changed in any other way, because its signatures would no longer verify.

A domain MAY list several endpoints of one type (for example, mirrors or archive formats). Clients SHOULD try them in listed order. Clients MUST ignore endpoints whose `type` they do not know.

**Resolution flow:**

```
1. Download cmn.json from the domain
2. Check that core.domain is the requested domain
3. Verify core_signature with core.key
4. Apply the domain-state pin (§1.2.3)
5. Read the mycelium endpoint's hash; if it is unchanged, the cached mycelium is current
6. Otherwise fetch the mycelium with the endpoint's url
7. Resolve spores, content, and taste reports with the matching endpoints
```

**HTTPS security model:** a valid TLS certificate shows control of the domain; Certificate Transparency logs provide auditability.

**Cross-origin access (CORS):** domains MUST serve `cmn.json`, mycelia, spore manifests, tree listings of public spores, and taste reports with `Access-Control-Allow-Origin: *`, and SHOULD do so for content, so that browser clients work. A host that serves restricted content to browsers also has to allow the `Authorization` request header in its preflight response.

#### 1.2.2 Identity Verification Flow

Signed content carries the author's public key in `core.key`, so signatures can be checked offline. Trust in the key is a separate question:

```
Any capsule, any source:
1. Verify core_signature with core.key
2. Is core.key confirmed for core.domain by fresh local trust state? → trusted
3. Otherwise fetch the domain's cmn.json
   → key confirmed → trusted, remember it
   → key not confirmed → untrusted
   → domain unreachable → ask a Synapse node, if local policy allows it → second-class trust, not remembered
```

The key trust model for all capsules is specified in [08-security §2](./08-security.md#2-key-trust-model).

#### 1.2.3 Key Rotation

A domain rotates its key by publishing a new `cmn.json` with a higher `serial`, a new `key`, and a `history` entry in which the old key authorizes its successor:

```json
{
  "key": "ed25519.F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4",
  "status": "retired",
  "retired_at_epoch_ms": 1772000000000,
  "replaced_by": "ed25519.Bow1CGKGDB9mNxeWdw85E2aCthQ1oZX4oFEe7fYT17ew",
  "effective_serial": 42,
  "rotation_signature": "ed25519.3A5iPwfX8mNBH38kxUUGshgkK8TjA9jEr3memx4VK5P7MfU5n9n3vU9uHL6sMv3FgyJfysvHHtvN6ZBXVfrGHtQG"
}
```

**History states:**

| `status` | Meaning | Verification behavior |
| :--- | :--- | :--- |
| `retired` | Normal rotation. The old key is no longer used. | Signatures by this key stay valid for content declared at or before `retired_at_epoch_ms`, if `rotation_signature` verifies. |
| `revoked` | Compromise or suspected compromise. | **Every** signature by this key MUST be rejected, whatever time the content declares. |

Content times are declared by the signer. The holder of a stolen key can write any time they like, so a revocation cannot be limited to content "after" the compromise. `revoked_at_epoch_ms` is audit information only. For the same reason, retirement does not protect against a stolen key: use `revoked`.

`retired` entries MUST have `replaced_by`, `effective_serial`, and `rotation_signature`. `revoked` entries MUST have `revoked_at_epoch_ms`.

`rotation_signature` is made by the old key over this statement in JCS form:

```json
{
  "purpose": "cmn-key-rotation-v1",
  "domain": "example.com",
  "from": "ed25519.F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4",
  "to": "ed25519.Bow1CGKGDB9mNxeWdw85E2aCthQ1oZX4oFEe7fYT17ew",
  "effective_serial": 42,
  "retired_at_epoch_ms": 1772000000000
}
```

`effective_serial` is the `serial` of the `cmn.json` that first carried the rotation. It is part of the signed statement and does not change when later serials are published.

**A history is valid only if:**

- no key appears in it more than once, and none equals the current `core.key`;
- every `effective_serial` is at most the current `serial`;
- every `rotation_signature` verifies;
- along each chain of `replaced_by` links, `effective_serial` strictly increases.

Clients MUST reject a `cmn.json` with an invalid history.

**Verification of historical content:**

1. If the content's key is `core.key`, it is confirmed.
2. If it is a `retired` key in a valid history, and the declared content time is not later than `retired_at_epoch_ms`, it is confirmed.
3. Otherwise it is not confirmed.

The content time is `updated_at_epoch_ms` of a spore or mycelium and `tasted_at_epoch_ms` of a taste report. A verifier that cannot determine it MUST NOT confirm a retired key.

**Domain-state pinning:**

Clients SHOULD store, per domain, the highest accepted `serial`, the BLAKE3 hash of `core` in JCS form, and the `key`:

- A lower serial MUST be rejected as `domain_state_rollback`.
- The same serial with a different hash MUST be rejected as `domain_state_equivocation`.
- A forward jump larger than the implementation's threshold (default `1000`) SHOULD be rejected as `domain_state_jump`.
- If the key differs from the pinned key, clients MUST follow a chain of verified `retired` entries from the pinned key to the current key, or reject as `domain_key_rotation_unproven`.

A pin that exists but cannot be read MUST NOT be treated as a first contact.

**Rotation guidance:** keep retired keys in `history` for as long as content signed with them is served. If a rotation coincides with other high-risk changes, such as new endpoint hosts, clients SHOULD warn (`key_rotation_review`) before treating the new key as first-class.

### 1.3 Value Formats

**Hashes, public keys, and signatures** use `{algorithm}.{base58}`:

- **Hash**: `b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL`
- **Public key**: `ed25519.F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4`
- **Signature**: `ed25519.3A5iPwfX8mNBH38kxUUGshgkK8TjA9jEr3memx4VK5P7MfU5n9n3vU9uHL6sMv3FgyJfysvHHtvN6ZBXVfrGHtQG`

Base58 uses the alphabet `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz` (no `0`, `O`, `I`, `l`). Leading zero bytes are encoded as leading `1` characters. Decoders MUST check the decoded length defined by the [algorithm registry](./07-algorithm-registry.md) (for example, 32 bytes for a `b3` hash; 2592 bytes for an `mldsa87` public key and 4627 bytes for its signature; 32 and 64 bytes for `ed25519`). The accepted algorithms are those in the [algorithm registry](./07-algorithm-registry.md).

This format is the same in URIs, JSON fields, filenames, and API paths.

**Canonical JSON (JCS):** signatures and hashes are computed over the **JSON Canonicalization Scheme** form ([RFC 8785](https://datatracker.ietf.org/doc/html/rfc8785)).

- **Verify what was received.** A verifier MUST canonicalize the JSON value it received, including fields it does not know, and MUST NOT rebuild it from a parsed data structure. Dropping an unknown field, or adding or removing an empty array, changes the signed bytes.
- **Integers.** Every JSON number that is an integer MUST be within `[0, 2^53 - 1]`. Producers MUST NOT emit, and verifiers MUST reject, an integer beyond `2^53 - 1` in absolute value anywhere in a signed document, because implementations that read numbers as IEEE 754 doubles canonicalize it differently.
- **Duplicate keys.** A document with a duplicate object key MUST be rejected.
- **No string normalization.** Unicode normalization applies to filenames in the tree hash ([03-spore §4.6](./03-spore.md#46-tree-hash)), not to JSON strings. Producers SHOULD write human-entered text in NFC; verifiers MUST NOT normalize it.

### 1.4 Distributed Architecture

- **Publishers** are the primary source of truth. They publish mycelia and spores and control their distribution endpoints.
- **Synapse nodes** (optional) crawl and index signed metadata, answer discovery queries, and help when an origin is offline. They have no write authority: everything they return is verified against its signatures.
- **Visitors** discover, inspect, evaluate, and fetch content. They need no domain, keys, or infrastructure.

## 2. Identity System

### 2.1 CMN URI Format

- **Domain**: `cmn://{domain}`
- **Mycelium**: `cmn://{domain}/mycelium/{hash}`
- **Spore**: `cmn://{domain}/{hash}`
- **Taste report**: `cmn://{domain}/taste/{hash}`

**The hash is the identity of the content. The domain in the URI says who serves it.** Two URIs of the same kind with the same hash name the same immutable object at different hosts. The author is `core.domain` inside the signed core, not the domain in the URI. See [06-uri](./06-uri.md).

### 2.2 Uniform URI Hash

The hash in every mycelium, spore, and taste URI is computed the same way:

```
hash = BLAKE3(JCS({"core": <core>, "core_signature": <core_signature>}))
```

Anyone who holds a manifest can recompute it without the content. For a spore, `core.tree.hash` and `core.size_bytes` in turn fix the content, so the author's signature covers every byte that is delivered.

### 2.3 Synapse (Optional Indexing & Discovery)

CMN does not require any particular Synapse implementation, or any Synapse at all. The interfaces of a Synapse node are defined by the strains it follows (see [05-strain §4](./05-strain.md#4-worked-example-synapse)).

## 3. Content Distribution

### 3.1 Endpoints and Hosts

Endpoints are templates, so content can be served from any static host or CDN. A replicate serves the same core from its own domain and its own endpoints (see [§4.2](#42-replicating)).

### 3.2 HTTP Transport

A client that fetches over HTTP MUST accept only these URLs:

- `https://` URLs;
- `http://` URLs whose host ends in `.onion` or `.i2p`, because those networks authenticate the host themselves.

URLs MUST NOT contain a user name or password. The same rule applies to every redirect target.

`.onion` and `.i2p` hosts are reachable only through a proxy configured for that network. Without one, a client MUST fail locally and MUST NOT look the name up in the public DNS.

Other transports MAY be used through extension endpoints and distribution types. They MUST provide the content bytes to the same verification.

### 3.3 Access Control

Whether content requires payment or membership is a matter between the host and the visitor, and is settled at the HTTP layer:

- Manifests (`cmn.json`, mycelia, spore manifests, taste reports) SHOULD be public, so that visitors can see what is offered, by whom, and with which hash and size, before they pay.
- Public content is answered with `200` or `206`. Hosts SHOULD support `Range` requests.
- Restricted content is answered with `401`, `402`, or `403` when the request is not authorized. Clients SHOULD be able to send an `Authorization` header configured for a domain, and to follow redirects to pre-signed URLs. A client MUST send a domain's credentials only to the hosts of that domain's endpoints and MUST drop them on a redirect to another host.
- Delivered bytes are the published bytes. CMN has no per-user encryption or DRM; it would break content addressing.

`access` and `replicable` in the spore capsule declare the host's terms (see [03-spore §2.3](./03-spore.md#23-hosting-fields)). They are outside `core`: changing them re-signs the capsule and leaves the URI, bonds, and taste reports unchanged.

### 3.4 Pulse (Push Notification)

Domains MAY notify a Synapse node after publishing by sending it the signed document. The interface is defined by the strains the node follows. Crawlers discover changes without it.

## 4. Licensing and Redistribution

### 4.1 License

A spore MAY declare a license as an SPDX expression; terms outside the SPDX list use a `LicenseRef-` identifier. The protocol does not require open licensing. A spore without a license grants nothing by being published.

### 4.2 Replicating

A **replicate** serves the same spore, with the same hash, from another domain. `core` and `core_signature` are the original author's; the replicating host writes and signs its own capsule.

- `core_signature` verifies with the author's key, and `core.domain` remains the author.
- The domain in the URI differs from `core.domain`.
- Replication services MUST replicate content only if the capsule they received says `replicable: true`. A host MUST NOT turn `replicable: false` into `true` for content of another author.

`replicable` states whether third parties may re-host the content. It is independent of `access`: content can be free to view and still not be offered for re-hosting.

### 4.3 Spawning

A **spawn** is a new spore derived from another: a new core, a new hash, a new author, and a `spawned_from` bond to the original.

## 5. Coexistence and Retention

### 5.1 No Protocol-Level Winner

Any number of domains can derive from the same spore. All of them coexist; the protocol does not name a canonical one. Visitors choose by the publishers and tasters they trust.

### 5.2 Spore Retention

- Domains SHOULD keep serving published spores after they leave the mycelium, because bonds refer to them by hash.
- Synapse nodes MAY prune what they hold.

### 5.3 File Formatting

Signatures and hashes use JCS. The formatting and key order of published JSON files carry no meaning.

## 6. Protocol Versioning

### 6.1 Version Identity

Every signed core states its generation and type in the field `cmn`:

| Object | `cmn` | Schema file |
| :--- | :--- | :--- |
| Domain entry core | `v1/domain` | `cmn.json` |
| Mycelium core | `v1/mycelium` | `mycelium.json` |
| Spore core | `v1/spore` | `spore.json` |
| Taste core | `v1/taste` | `taste.json` |
| Spore draft (`spore.core.json`, unsigned) | `v1/spore-core` | `spore-core.json` |
| Tree listing (unsigned) | `v1/tree` | `tree.json` |

The field is inside the signature, so an object signed as one type can never be presented as another. A verifier MUST check that `cmn` matches the type of the document that contains it.

### 6.2 Version Determination

Consumers select the schema from the `$schema` value by its last path segments, `v1/{file}`, for example `https://cmn.dev/schemas/v1/spore.json`. The host is not significant: anyone may mirror the schemas anywhere, and `cmn.dev` is only their reference publisher. A `$schema` that does not resolve to a known version and file MUST be rejected; implementations MUST NOT guess the type from the shape of a document.

Validation MUST use an embedded copy of the schema and MUST NOT depend on fetching it.

### 6.3 Evolution Rules

- **Additions** within `v1` are optional fields. Consumers MUST ignore fields they do not know, and MUST keep them when verifying signatures and hashes (§1.3). Producers MUST NOT rely on consumers understanding them.
- **Algorithms** are added and withdrawn through the [algorithm registry](./07-algorithm-registry.md#4-registry-evolution), without a new protocol version.
- **Breaking changes** use a new version segment (`v2/...`). Objects signed as `v1` remain valid `v1` objects.
