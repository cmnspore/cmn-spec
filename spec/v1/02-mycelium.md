# 02. Mycelium - Domain Directory

The **mycelium** is the signed directory of a domain: who publishes there, and which content the domain currently chooses to list.

**Location:** the `mycelium` endpoint in `cmn.json` (see [01-substrate §1.2.1](./01-substrate.md#121-domain-entry-point-cmnjson))
**Schema:** [`mycelium.json`](../../schemas/v1/mycelium.json) (see [01-substrate §6](./01-substrate.md#6-protocol-versioning))

## 1. Format

```json
{
  "$schema": "https://cmn.dev/schemas/v1/mycelium.json",
  "capsule": {
    "uri": "cmn://cmn.dev/mycelium/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL",
    "core": {
      "cmn": "v1/mycelium",
      "domain": "cmn.dev",
      "key": "ed25519.F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4",
      "name": "CMN",
      "synopsis": "Reference specification and tools",
      "updated_at_epoch_ms": 1769777183174,
      "spores": [
        {
          "id": "cmn-spec",
          "hash": "b3.CARYUWJvf9kduoyEHSReN3eZcRYTtrbYLAvMj37yNzGk",
          "name": "CMN Protocol Specification",
          "synopsis": "Sovereign content distribution"
        },
        {
          "hash": "b3.YYDy9FNpwKp3BZwuE1QE5wamqyCNAZ8GEWwJJhVAB96",
          "name": "Episode 1"
        }
      ]
    },
    "core_signature": "ed25519.3A5iPwfX8mNBH38kxUUGshgkK8TjA9jEr3memx4VK5P7MfU5n9n3vU9uHL6sMv3FgyJfysvHHtvN6ZBXVfrGHtQG"
  },
  "capsule_signature": "ed25519.4D2fpLhrys5ihVjLZrymi7PseRYd3FwZNw4xrpb22SHK8xgVNAndX6KqYeC759hnS4GHLZQ192tqUWBnhftwx6Je"
}
```

## 2. Field Definitions

### 2.1 Mycelium Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `$schema` | String | Schema hint (see [01-substrate §6](./01-substrate.md#6-protocol-versioning)). |
| `capsule.uri` | String | `cmn://{domain}/mycelium/{hash}` |
| `capsule.core.cmn` | String | `v1/mycelium`. |
| `capsule.core.domain` | String | The domain described. |
| `capsule.core.key` | String | The public key that made `core_signature`. |
| `capsule.core.name` | String | Name of the person, project, or organization. |
| `capsule.core.synopsis` | String | One-line description. May be empty. |
| `capsule.core.bio` | String? | Markdown with full details. |
| `capsule.core.nutrients` | Array? | Ways to pay this domain, in order of preference (§2.3). |
| `capsule.core.updated_at_epoch_ms` | Integer | When this directory was written. MUST be greater than in every earlier mycelium of the domain. |
| `capsule.core.spores` | Array? | Listed spores (§2.2). |
| `capsule.core.tastes` | Array? | Published taste reports, as `{hash, target_uri}`. |
| `capsule.core_signature` | String | Signature of `core` in JCS form. |
| `capsule_signature` | String | Signature of `capsule` in JCS form. |

### 2.2 Spore Entries

| Field | Type | Description |
| :--- | :--- | :--- |
| `hash` | String | The hash of the spore's URI. Identifies the entry; it MUST NOT appear twice. |
| `name` | String | Title. |
| `id` | String? | The spore's `id`, if it has one. |
| `synopsis` | String? | Short description. |

The spore URI is `cmn://{domain}/{hash}`. An entry can refer to a replicate; the author is stated in the spore's own core.

**What the directory means:** it lists what the domain chooses to show now. It is not a history and not an update channel:

- A spore that is not listed is not withdrawn or invalid. Its URI keeps its meaning.
- Two entries MAY have the same `id`. Consumers MUST NOT conclude from an `id`, a `version`, or the order of entries that one spore replaces another. A publishing tool may replace its own earlier entry with the same `id`; that is a convenience of the tool.
- The directory carries protocol data only. Media types, access terms, and other display information are in the spore manifests.

### 2.3 Nutrients

Each entry is an object with `type` and fields defined by the matching payment convention. All entries MAY have a `label`.

```json
{
  "nutrients": [
    {"type": "lightning", "address": "user@example.com"},
    {"type": "lightning", "offer": "lno1qgsq..."},
    {"type": "onchain_btc", "address": "bc1q..."},
    {"type": "evm", "chain_id": 8453, "token": "native", "recipient": "0x1a2b..."},
    {"type": "webpage", "url": "https://github.com/sponsors/alice", "label": "GitHub Sponsors"}
  ]
}
```

`type` is an open string; new payment networks need no protocol change. The types below correspond to the `strain-payment-method-*` conventions, which define their fields:

| Type | Required fields | Optional fields | Description |
| :--- | :--- | :--- | :--- |
| `lightning` | `address` or `offer` | | Lightning address, or BOLT12 offer. One entry per form. |
| `onchain_btc` | `address` | | Bitcoin address. |
| `liquid` | `address` | `asset_id` | Liquid address. |
| `evm` | `chain_id`, `recipient` | `token` | Ethereum or an L2. `token`: contract address or `native` (default). |
| `solana` | `recipient` | `token` | Solana address. `token`: SPL mint address or `native` (default). |
| `monero` | `address` | | Monero address. |
| `webpage` | `url` | | A payment, sponsorship, or checkout page. |

Entries say *where* to pay, not how much. They are inside the signed core, so a mirror cannot redirect payments.

## 3. Signing and Hashing

1. Sign `core` in JCS form → `core_signature`.
2. Compute the URI hash from `core` and `core_signature` ([01-substrate §2.2](./01-substrate.md#22-uniform-uri-hash)).
3. Build `capsule` with `uri`, `core`, and `core_signature`.
4. Sign `capsule` in JCS form → `capsule_signature`.
5. Publish the mycelium, then publish a `cmn.json` with a higher `serial` whose `mycelium` endpoint names the new hash.

A mycelium is immutable. Every change produces a new one with a new hash.

## 4. Which Mycelium Is Current

**With `cmn.json`:** the mycelium named by the accepted `cmn.json` with the highest `serial` is current, unconditionally. Its `updated_at_epoch_ms` does not matter. A mycelium has no serial of its own, so there is one clock and it is the domain's.

**Without `cmn.json`:** some channels deliver a mycelium alone, for example a pulse or a relay event. A receiver that has no newer `cmn.json` to consult compares `updated_at_epoch_ms` with the mycelium it holds:

| Offered mycelium | Result |
| :--- | :--- |
| Same hash | Duplicate. Nothing changes; not an error. |
| Later time | Becomes current. |
| Same time, different hash | Conflict. Rejected. |
| Earlier time | Stale. Rejected. |

A mycelium accepted this way is superseded by whatever a later `cmn.json` names, and does not supersede a mycelium named by a `cmn.json` until the domain's `cmn.json` has been checked again.

To support this, publishers MUST write an `updated_at_epoch_ms` greater than that of the mycelium they replace, even if the local clock is behind it.

## 5. Resolution

1. Resolve and verify `cmn.json`.
2. Take `url` and `hash` of the `mycelium` endpoint and fetch the mycelium.
3. Verify it as described in [08-security §2.2](./08-security.md#22-verification-flow).

A missing endpoint is an error; there are no default URLs. A Synapse node is a fallback for an unreachable domain, not a default source.

Everything can be served as static files:

```
site_root/
├── .well-known/
│   └── cmn.json
└── cmn/
    ├── mycelium/{hash}.json
    ├── spore/{hash}.json
    ├── archive/{hash}.tar.zst
    ├── tree/{hash}.json
    ├── blob/{blob_hash}
    └── taste/{hash}.json
```

Files under `cmn/` are named by hash and can be cached without expiry. `cmn.json` cannot.
