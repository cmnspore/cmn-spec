# 03. Spore - Content Format

A **spore** is a signed, content-addressed directory of files. The files and the description of them (`spore.core.json`) are always together in that directory, whatever the content is: a source tree, an agent skill, a binary for several platforms, one episode of a podcast, a video stream with its segments, a dataset, or a collection whose only content is its `bonds`.

**Location:** the `spore` endpoint in `cmn.json` (see [01-substrate §1.2.1](./01-substrate.md#121-domain-entry-point-cmnjson))
**Schema:** [`spore.json`](../../schemas/v1/spore.json) (see [01-substrate §6](./01-substrate.md#6-protocol-versioning))

## 1. The `spore.json` Manifest

```json
{
  "$schema": "https://cmn.dev/schemas/v1/spore.json",
  "capsule": {
    "uri": "cmn://cmn.dev/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL",
    "core": {
      "cmn": "v1/spore",
      "id": "field-notes-01",
      "name": "Field Notes, Episode 1",
      "domain": "cmn.dev",
      "key": "ed25519.F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4",
      "synopsis": "Recording mushrooms after rain",
      "license": "CC-BY-4.0",
      "size_bytes": 48211934,
      "updated_at_epoch_ms": 1700000000000,
      "bonds": [],
      "tree": {
        "algorithm": "tree_blake3_nfc",
        "hash": "b3.CARYUWJvf9kduoyEHSReN3eZcRYTtrbYLAvMj37yNzGk",
        "entry": "ep01.mp4",
        "media_type": "video/mp4"
      }
    },
    "core_signature": "ed25519.3A5iPwfX8mNBH38kxUUGshgkK8TjA9jEr3memx4VK5P7MfU5n9n3vU9uHL6sMv3FgyJfysvHHtvN6ZBXVfrGHtQG",
    "access": "public",
    "replicable": true,
    "dist": [
      { "type": "tree" }
    ]
  },
  "capsule_signature": "ed25519.4D2fpLhrys5ihVjLZrymi7PseRYd3FwZNw4xrpb22SHK8xgVNAndX6KqYeC759hnS4GHLZQ192tqUWBnhftwx6Je"
}
```

## 2. Field Definitions

### 2.1 Common Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `$schema` | String | Schema hint (see [01-substrate §6](./01-substrate.md#6-protocol-versioning)). |
| `capsule` | Object | The signed container. |
| `capsule.uri` | String | `cmn://{domain}/{hash}`; the domain is the host. |
| `capsule_signature` | String | Signature of `capsule` in JCS form, by the host. |

### 2.2 Core Fields (Immutable)

`core` says what the content is. It is signed by the author and determines the hash.

| Field | Type | Description |
| :--- | :--- | :--- |
| `cmn` | String | `v1/spore`. |
| `name` | String | Title. |
| `synopsis` | String | One line that is understandable on its own. |
| `domain` | String | The author's domain. |
| `key` | String | The author's public key. |
| `size_bytes` | Integer | Exact sum of the sizes of all files. |
| `updated_at_epoch_ms` | Integer | When the content was last changed, as declared by the author. |
| `tree` | Object | What the files are (below). |
| `id` | String? | Opaque publisher-defined identifier. |
| `version` | String? | Display label. The protocol never parses or orders it. |
| `intent` | Array? | Why the spore exists, one paragraph per item. Permanent across releases. |
| `mutations` | Array? | What changed relative to the `spawned_from` parent, one item per change. |
| `license` | String? | SPDX license expression (see [01-substrate §4.1](./01-substrate.md#41-license)). |
| `bonds` | Array? | Relations to other spores (§2.4). |

| `tree` field | Type | Description |
| :--- | :--- | :--- |
| `algorithm` | String | Tree hash algorithm, `tree_blake3_nfc` (§4.6). |
| `hash` | String | Root hash of the content tree. |
| `entry` | String? | Path of the file to open first. The file MUST exist in the tree. |
| `media_type` | String? | IANA media type of `entry`, or of the content as a whole if there is no `entry`. |

`capsule.core_signature` is the signature of `core` in JCS form, by the author.

**`id` handling:** consumers MUST treat `id` as opaque and MUST NOT use it directly as a filesystem path, shell token, or URL path segment. A local name derived from it that is unsafe or taken falls back to the hash.

### 2.3 Hosting Fields

These fields are in `capsule`, beside `core`. They describe how this host offers the content, do not take part in the hash, and can be changed by signing the capsule again.

| Field | Type | Description |
| :--- | :--- | :--- |
| `access` | String | `public`: this host serves the content without authentication. `restricted`: this host may require it (see [01-substrate §3.3](./01-substrate.md#33-access-control)). |
| `replicable` | Boolean | Whether third parties may re-host the content (see [01-substrate §4.2](./01-substrate.md#42-replicating)). |
| `dist` | Array | Ways to obtain the content. At least one entry. |

`access` and `replicable` are required, so that a publisher always states them and a client never has to guess.

| `dist` entry | Description |
| :--- | :--- |
| `{"type": "archive"}` | Served by the host's `archive` endpoint. |
| `{"type": "tree"}` | Served by the host's `tree` endpoint. |
| `{"type": "git", "url": "...", "ref": "..."}` | Where the source repository lives. Information for people; clients MUST NOT obtain content from it. |
| `{"type": "ipfs", "cid": "..."}` | Content by IPFS CID. |
| `{"type": "...", ...}` | Extension. Clients skip types they do not know. |

### 2.4 Bond Types

Bonds declare directed relations to other spores:

```json
{
  "bonds": [
    {
      "relation": "spawned_from",
      "uri": "cmn://cmn.dev/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL"
    },
    {
      "relation": "follows",
      "uri": "cmn://cmn.dev/b3.CARYUWJvf9kduoyEHSReN3eZcRYTtrbYLAvMj37yNzGk",
      "id": "strain-payment-method-evm",
      "reason": "Accepts EVM payments",
      "with": { "chains": [8453, 42161] }
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `uri` | String | URI of the bonded spore. |
| `relation` | String | Type of the relation. |
| `id` | String? | Opaque alias, handled like the spore's `id`. |
| `reason` | String? | Why the bond exists. |
| `with` | Object? | Parameters defined by the bonded spore's convention. Opaque to the protocol. |

**Predefined relations:**

- **`spawned_from`** — the spore this one was derived from. Written by publishing tools, not by hand.
- **`absorbed_from`** — a spore whose ideas or material were taken in. A record of the past, not a dependency.
- **`depends_on`** — a spore this one needs.
- **`follows`** — a convention this spore conforms to.
- **`extends`** — the parent of a convention (see [05-strain](./05-strain.md)).

Any other string is allowed, for example to link an excerpt to the full work, an episode to its series, or variants for different platforms. Namespaced names such as `example.com/excerpt_of` avoid collisions.

Bonds are part of `core`. A host cannot remove or change them: a freely replicable excerpt keeps its bond to the full work wherever it is copied.

**Traversal:** a query over the bond graph follows edges outbound (from the declaring spore) or inbound (toward it). The result is a set of directed edges `{from, relation, to, depth}`. A relation filter applies to the edges followed, not to the spores reached. The hash in a bond's URI identifies the target, whichever host the URI names.

### 2.5 Replicated Bonds

A bond's URI may name any host of the target. Publishers MAY replicate the spores they bond to (if those are `replicable`) and point the bonds to their own domain, so that visitors depend on one host only. The author stays recorded in the replicated `core`.

## 3. Schema Validation

Validators MUST embed the schemas ([01-substrate §6.2](./01-substrate.md#62-version-determination)). The schema files are self-contained: none refers to another.

## 4. Signing and Hashing

### 4.1 Two-Layer Signature

```
┌──────────────────────────────────────────────────────┐
│ capsule                                              │
│  ┌────────────────────────────────────────────────┐  │
│  │ core                                           │  │
│  │   cmn, name, domain, key, synopsis, bonds, ... │  │
│  │   size_bytes, tree.hash  ← fix the content     │  │
│  └────────────────────────────────────────────────┘  │
│  core_signature      ← author signs core             │
│  uri                 ← hash of core + core_signature │
│  access, replicable, dist   ← terms of this host     │
└──────────────────────────────────────────────────────┘
capsule_signature     ← host signs capsule
```

### 4.2 Core Signature

The author signs `core` in JCS form. The signature covers `tree.hash` and `size_bytes`, so nobody can attach different content to an author's core.

### 4.3 URI Hash

`BLAKE3(JCS({"core": ..., "core_signature": ...}))`, as for every capsule ([01-substrate §2.2](./01-substrate.md#22-uniform-uri-hash)). It can be checked without the content. Hosting fields and `capsule_signature` are not part of it.

### 4.4 Capsule Signature

The host signs the whole `capsule` in JCS form, including `uri` and the hosting fields. For a replicate, the host is not the author.

### 4.5 Canonical JSON

See [01-substrate §1.3](./01-substrate.md#13-value-formats).

### 4.6 Tree Hash

`tree_blake3_nfc` is a Merkle tree over directories. A file's hash is the plain BLAKE3 hash of its bytes, so it equals the output of `b3sum`, can be computed while streaming, supports verified streaming of parts, and identifies identical files across spores and versions.

#### 4.6.1 What Is Hashed

- **Every** file that is delivered is hashed. There are no exclusion rules: ignore files such as `.gitignore` are ordinary content. Choosing which local files to publish happens before hashing and is the publishing tool's concern.
- Only regular files and directories exist in a tree. Publishers and consumers MUST reject symbolic links, hard links, devices, sockets, and other special files.
- Directories that contain no file, directly or below, are not part of the tree. They are left out before hashing, whether or not the delivery contains them. The tree of a spore without files is the empty tree.
- A file is **executable** or not. Consumers MUST take this from the delivery (the entry's mode in an archive or tree listing), not from the local filesystem after writing, because not every filesystem can store it. In an archive entry, a file is executable if any execute bit is set in its mode.

The content MUST contain `spore.core.json` at its root ([§7](#7-sporecorejson)). The signed `core` is authoritative if the two disagree.

#### 4.6.2 Construction

**File:** `hash = BLAKE3(<file bytes>)`

**Directory:** `hash = BLAKE3("tree " <length> NUL <entries>)`

| Part | Encoding |
| :--- | :--- |
| `"tree "` | ASCII, with the trailing space |
| `<length>` | Byte length of `<entries>`, ASCII decimal, no leading zeros |
| `NUL` | One zero byte |
| `<entries>` | The entries of the directory, concatenated |

**Entry:** `<mode> SP <name> NUL <hash>`

| Part | Encoding |
| :--- | :--- |
| `<mode>` | ASCII: `100644` file, `100755` executable file, `40000` directory |
| `SP` | One space |
| `<name>` | The name in NFC, UTF-8 |
| `NUL` | One zero byte |
| `<hash>` | The 32 hash bytes, not their Base58 form |

Entries are sorted by the bytes of `<name>`, compared as unsigned integers. The mode keeps a file and a directory distinct even though file hashes have no prefix.

The root directory's hash, written as `b3.{base58}`, is `core.tree.hash`. `core.size_bytes` is the sum of the byte lengths of all files.

#### 4.6.3 Names

Unicode operations use **Unicode 18.0**. Implementations MUST reject, with the given error, a tree in which:

| Error | Condition |
| :--- | :--- |
| `filename_invalid` | A name is empty, `.` or `..`, is not valid UTF-8, or contains `/`, `\`, or NUL. |
| `filename_unassigned` | A name contains a code point that is unassigned or for private use in Unicode 18.0. Later versions may give it a normalization or case mapping, so its hash would depend on the implementation. |
| `filename_nfc_conflict` | Two names in one directory have the same NFC form. |
| `filename_portable_conflict` | Two names in one directory have the same portable key. |

The portable key catches names that exist side by side on Linux and collapse into one on common macOS and Windows filesystems:

```
portable_key(name) = NFD(full_case_fold(NFD(name)))
```

It uses canonical normalization and full case folding, not compatibility folding: `Ａ` (fullwidth) and `A` do not conflict. A file and a directory can conflict (`foo` and `FOO/bar`).

#### 4.6.4 Worked Example

```
my-spore/
├── README.md     "hello\n"         (6 bytes)
└── src/
    └── main.rs   "fn main() {}\n"  (13 bytes)
```

```
readme = BLAKE3("hello\n")
main   = BLAKE3("fn main() {}\n")

src_entries = "100644 main.rs\0" + main
src         = BLAKE3("tree 47\0" + src_entries)

root_entries = "100644 README.md\0" + readme
             + "40000 src\0" + src
root         = BLAKE3("tree 91\0" + root_entries)
```

`root` is `b3.8i7eNR1MMWLpTNeukPMbnrH2rtcmS3z4MhixhEf67b2q` and `size_bytes` is `19`.

## 5. Content Delivery

A spore's content is the same tree whichever way it is delivered.

### 5.1 Archive

One compressed file with all the content. It suits small and medium directories.

- `format` in the endpoint selects the decoder; clients MUST NOT guess it from the URL. The registered format is `tar+zstd`.
- Entry paths are relative, separated by `/`, and follow §4.6.3.
- Archives MUST record the executable bit in the entry mode. Other metadata has no meaning.

### 5.2 Tree

A listing of the files, and each file separately. It suits large files and content that is read in part.

**Listing** (`url`, schema [`tree.json`](../../schemas/v1/tree.json)):

```json
{
  "$schema": "https://cmn.dev/schemas/v1/tree.json",
  "cmn": "v1/tree",
  "algorithm": "tree_blake3_nfc",
  "hash": "b3.CARYUWJvf9kduoyEHSReN3eZcRYTtrbYLAvMj37yNzGk",
  "size_bytes": 48211934,
  "files": [
    {"path": "ep01.mp4", "mode": "100644", "size_bytes": 48211702, "hash": "b3.YYDy9FNpwKp3BZwuE1QE5wamqyCNAZ8GEWwJJhVAB96"},
    {"path": "spore.core.json", "mode": "100644", "size_bytes": 232, "hash": "b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL"}
  ]
}
```

- `files` contains every file, sorted by the UTF-8 bytes of `path`. Paths are in NFC.
- The listing is not signed. A client MUST rebuild the root hash from `files` (§4.6.2) and compare it, and the sum of the sizes, with `core.tree.hash` and `core.size_bytes`. Only then are the hashes in it trustworthy.

**Files** (`blob_url`): each file by the hash of its bytes. A client that has verified the listing can fetch only the files it needs, check each one by itself, and skip files it already has from any other spore. A host stores a file that is unchanged between versions once.

**Files by path** (`path_url`, optional): each file at a URL that keeps the relative paths, for content whose files refer to each other, such as a web page or an HLS playlist.

Hosts SHOULD support `Range` requests for files.

### 5.3 Choosing What Belongs Together

Files with the same access terms belong in one spore, even if small text and large media are mixed: with `tree` delivery nobody has to download what they do not need. Content with different terms, or that is reused on its own, belongs in separate spores connected by bonds.

## 6. Content Verification

### 6.1 Integrity (MUST)

A client that obtains the whole content MUST check, before making it available as verified:

1. the tree hash computed from the delivered entries equals `core.tree.hash`, with nothing filtered out;
2. the sum of the file sizes equals `core.size_bytes`. There is no value that disables this check.

A client that obtains single files MUST check the listing (§5.2) and each file's hash and size.

Content MUST be checked before it is written to its destination, or written to a temporary place and moved after the check.

### 6.2 Review

Verification shows that the content is what the author signed. It does not show that the content is good or safe. See [04-taste](./04-taste.md).

### 6.3 Replicates and Spawns

| | Replicate | Spawn |
| :--- | :--- | :--- |
| `core` | The original author's | New |
| Hash | Same | Different |
| `core.domain` | The original author | The new author |
| `core_signature` | The original author's | The new author's |
| `capsule` and its signature | The replicating host's | The new author's |
| Link to the original | Same hash | `spawned_from` bond |

## 7. spore.core.json

Each spore directory contains `spore.core.json`, the part of the description that its author maintains. It is published with the content.

**Schema:** [`spore-core.json`](../../schemas/v1/spore-core.json)

```json
{
  "$schema": "https://cmn.dev/schemas/v1/spore-core.json",
  "cmn": "v1/spore-core",
  "id": "field-notes-01",
  "name": "Field Notes, Episode 1",
  "domain": "cmn.dev",
  "synopsis": "Recording mushrooms after rain",
  "license": "CC-BY-4.0",
  "bonds": [],
  "tree": {
    "entry": "ep01.mp4",
    "media_type": "video/mp4"
  }
}
```

`$schema`, `cmn`, `name`, and `synopsis` are required. The other fields are those of §2.2, with these differences:

| Field | In the draft | On publishing |
| :--- | :--- | :--- |
| `cmn` | `v1/spore-core` | `v1/spore` |
| `domain` | Optional | Filled from the publishing domain. MUST match it if present. |
| `key` | Optional | Filled from the publishing domain. MUST match it if present. |
| `size_bytes`, `updated_at_epoch_ms`, `tree.hash` | Not allowed | Computed |
| `tree.algorithm` | Optional | Filled with the current algorithm |
| `bonds` with `spawned_from` | Not allowed | Added by the publishing tool |

Publishing selects the files, computes the tree hash and size, completes and signs `core`, computes the URI, adds the hosting fields, and signs the capsule. The published `spore.json` is not written back into the directory.
