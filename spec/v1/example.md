# End-to-End Example

This walkthrough follows two spores from publishing to use: a freely copyable excerpt and the full recording it leads to.

> Non-normative. The commands use the Hypha CLI and a Synapse node as examples; CMN requires neither. The hashes and signatures show the format and do not verify.

## 1. Publisher (author.example)

### 1.1 Create the Domain Entry

```bash
hypha mycelium root author.example
```

This creates a key pair and a signed `cmn.json` with the standard endpoints under `https://author.example`. See [01-substrate §1.2.1](./01-substrate.md#121-domain-entry-point-cmnjson).

### 1.2 Describe the Content

The directory of the full recording:

```
full-recording/
├── spore.core.json
├── notes.md
└── recording.mp4
```

```json
{
  "$schema": "https://cmn.dev/schemas/v1/spore-core.json",
  "cmn": "v1/spore-core",
  "id": "forest-recording",
  "name": "Forest Recording",
  "synopsis": "One hour in a forest after rain",
  "license": "LicenseRef-AuthorTerms",
  "tree": { "entry": "recording.mp4", "media_type": "video/mp4" }
}
```

### 1.3 Publish It for Members

```bash
hypha release --domain author.example --access restricted --no-replicable --deliver tree
```

The publishing tool selects the files, computes the tree hash and size, completes and signs the core, computes the hash, and signs the capsule with the hosting terms:

```json
{
  "uri": "cmn://author.example/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL",
  "core": { "cmn": "v1/spore", "name": "Forest Recording", "...": "..." },
  "core_signature": "ed25519....",
  "access": "restricted",
  "replicable": false,
  "dist": [ { "type": "tree" } ]
}
```

The manifest is public. The files answer `401`, `402`, or `403` without authorization.

### 1.4 Publish the Excerpt for Everyone

The excerpt is a spore of its own, with a bond to the full work in its `spore.core.json`:

```json
{
  "bonds": [
    {
      "relation": "author.example/excerpt_of",
      "uri": "cmn://author.example/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL",
      "reason": "The complete recording"
    }
  ]
}
```

It is published with `--access public --replicable`. Anyone may copy it. Whoever does cannot remove the author's name or the bond, because both are inside the author's signature.

### 1.5 The Directory

Publishing writes a new mycelium that lists both spores, and a `cmn.json` with a higher `serial` that names it.

## 2. Optional Indexer

A Synapse node receives the signed documents by pulse or finds them by crawling. It verifies each one, recomputes its hash, and indexes the metadata and the bonds. It can do all of this for the restricted recording too, without its files.

## 3. Visitor

### 3.1 Discover and Inspect

```bash
hypha search "forest recording"
hypha sense cmn://author.example/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL
```

`sense` verifies the manifest and shows the author, size, terms, and bonds, without downloading content.

### 3.2 Obtain the Content

After subscribing on the author's site, the visitor configures the token they were given, for example from an environment variable:

```bash
hypha config set auth.author.example.token_secret_env AUTHOR_TOKEN
hypha fetch cmn://author.example/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL
```

The client fetches the tree listing, rebuilds the root hash and compares it with the signed one, then fetches the files and checks each. A file it already has is not fetched again.

### 3.3 Evaluate

```bash
hypha taste cmn://author.example/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL --verdict sweet --domain visitor.example
```

A private verdict needs no domain. With a domain, the verdict is signed and can be shared.

## 4. Later: the Recording Becomes Free

The author signs the capsule again with `access: "public"` and `replicable: true`. The core is unchanged, so the URI, the excerpt's bond, and every taste report still point to it.

## 5. Becoming a Publisher (visitor.example)

For content that is meant to be changed, such as a skill or a program:

```bash
hypha spawn cmn://author.example/b3.CARYUWJvf9kduoyEHSReN3eZcRYTtrbYLAvMj37yNzGk
# change it
hypha release --domain visitor.example --access public --replicable
```

The new spore has its own hash and author, and a `spawned_from` bond to the original.
