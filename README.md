# CMN Protocol Specification

Content Mycelial Network — a sovereign content distribution protocol where domains publish signed, hash-verified content of any kind without central registries.

## Normative Language

The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` in this specification are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals.

## Start with the path that matches your role

- **New to CMN:** Read [01. Substrate](spec/v1/01-substrate.md), [02. Mycelium](spec/v1/02-mycelium.md), and [03. Spore](spec/v1/03-spore.md) in order.
- **Publishing from your own domain:** Focus on [02. Mycelium](spec/v1/02-mycelium.md), [03. Spore](spec/v1/03-spore.md), and [06. URI](spec/v1/06-uri.md).
- **Consuming or verifying foreign spores:** Read [01. Substrate](spec/v1/01-substrate.md), [04. Taste](spec/v1/04-taste.md), [07. Algorithm Registry](spec/v1/07-algorithm-registry.md), and [08. Security Model](spec/v1/08-security.md).
- **Defining conventions:** Start with [05. Strain](spec/v1/05-strain.md).

## Document Map

### Sovereign Roots

- [01. Substrate](spec/v1/01-substrate.md) — Discovery & identity, `cmn.json`, Ed25519 key binding
- [02. Mycelium](spec/v1/02-mycelium.md) — Domain directory, listed spores, nutrient methods
- [03. Spore](spec/v1/03-spore.md) — Content format, author and host signatures, tree hash, delivery, bonds

### Taste & Trust

- [04. Taste](spec/v1/04-taste.md) — Signed evaluations, verdict scale, effective verdicts
- [08. Security Model](spec/v1/08-security.md) — Threat model, key trust, revocation, replay/rollback analysis

### Shared Strains

- [05. Strain](spec/v1/05-strain.md) — Reference convention pattern for shared conventions built on top of CMN

### Protocol References

- [06. URI](spec/v1/06-uri.md) — `cmn://` addressing scheme
- [07. Algorithm Registry](spec/v1/07-algorithm-registry.md) — Identifiers for hashes, keys, signatures, tree algorithms, archive formats, and their lifecycle

## Supporting references

- [Glossary](spec/v1/glossary.md) — Protocol vocabulary
- [End-to-End Example](spec/v1/example.md) — Full walkthrough: publish → index → inspect → obtain → evaluate

## Release bundles

- Prose specification bundle: [`spec/v1/`](spec/v1/)
- JSON Schema bundle: [`schemas/v1/`](schemas/v1/) — [cmn.json](schemas/v1/cmn.json), [mycelium.json](schemas/v1/mycelium.json), [spore-core.json](schemas/v1/spore-core.json), [spore.json](schemas/v1/spore.json), [taste.json](schemas/v1/taste.json), [tree.json](schemas/v1/tree.json)
- Conformance bundle: [`conformance/v1/`](conformance/v1/) — test vectors listed in [manifest.json](conformance/v1/manifest.json)

## Versioning

Each release bundle shares the same major version segment so prose, schemas, and conformance vectors can be pinned together. See [01. Substrate §6](spec/v1/01-substrate.md#6-protocol-versioning) for versions and evolution rules, and [07. Algorithm Registry §4](spec/v1/07-algorithm-registry.md#4-registry-evolution) for algorithm lifecycle.

## License

CC0-1.0 (Public Domain)
