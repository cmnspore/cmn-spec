# Glossary

Core terms used across the CMN Protocol Specification, in alphabetical order.

## Absorb

Take ideas or material from another [Spore](#spore) into your own work. Recorded as an `absorbed_from` [Bond](#bond).

## Access

Whether a host serves a spore's content without authentication (`public`) or may require it (`restricted`). Stated in the [Capsule](#capsule), outside the hash. See [03-spore §2.3](./03-spore.md#23-hosting-fields).

## Bond

A signed, directed relation from one [Spore](#spore) to another, such as `depends_on`, `follows`, or `spawned_from`. See [03-spore §2.4](./03-spore.md#24-bond-types).

## Capsule

The signed container in a spore, mycelium, or taste document. Holds the [Core](#core), its signature, the [URI](#uri), and, for a spore, the hosting fields. The host signs it.

## Capsule Signature

The host's signature over the entire [Capsule](#capsule). A replicating host signs its own capsule around the original [Core](#core).

## Core

The object that the author signs. It fixes what the document is and, together with its signature, determines the hash. For a spore it includes the hash and exact size of the content.

## Core Signature

The author's signature over the [Core](#core).

## Domain

The name that anchors an identity. Each domain has its own key, published in `cmn.json`. See [01-substrate](./01-substrate.md).

## Effective Verdict

The one verdict that counts for a taster and a target: the newest. See [04-taste §3](./04-taste.md#3-effective-verdict).

## Endpoint

A URL template in `cmn.json` from which one type of object is fetched. See [01-substrate §1.2.1](./01-substrate.md#121-domain-entry-point-cmnjson).

## JCS

JSON Canonicalization Scheme ([RFC 8785](https://datatracker.ietf.org/doc/html/rfc8785)). The byte form of JSON used for all signatures and hashes. See [01-substrate §1.3](./01-substrate.md#13-value-formats).

## Mycelium

The signed directory of a [Domain](#domain): who publishes there and which content it currently lists. See [02-mycelium](./02-mycelium.md).

## Publisher

The owner of a [Domain](#domain) who signs and serves [Spores](#spore).

## Pulse

A signed document sent to a [Synapse](#synapse) node so that it is indexed without waiting for a crawl. The interface is defined by the strains the node follows. See [05-strain §4](./05-strain.md#4-worked-example-synapse).

## Replicable

Whether third parties may re-host a spore. Stated in the [Capsule](#capsule), outside the hash. See [01-substrate §4.2](./01-substrate.md#42-replicating).

## Replicate

The same [Spore](#spore), with the same hash, served by another domain. The [Core](#core) and its signature stay the author's.

## Spawn

A new [Spore](#spore) derived from another, with a `spawned_from` [Bond](#bond) to it.

## Spore

A signed, content-addressed directory of files, including its description `spore.core.json`. Never changes once published. See [03-spore](./03-spore.md).

## Strain

A [Spore](#spore) that defines a convention for others to follow. `follows` and `extends` are not transitive. See [05-strain](./05-strain.md).

## Synapse

The optional indexing and discovery role in CMN. Self-hostable; no instance is required or privileged. See [05-strain §4](./05-strain.md#4-worked-example-synapse).

## Taste

A signed evaluation of a spore, mycelium, or domain, with a verdict from `sweet` to `toxic`. See [04-taste](./04-taste.md).

## Tree Hash

The root hash of a spore's content. `tree_blake3_nfc` is a Merkle tree with one node per directory and the plain BLAKE3 hash of each file. See [03-spore §4.6](./03-spore.md#46-tree-hash).

## Tree Listing

The list of files in a spore with their hashes and sizes, from which the [Tree Hash](#tree-hash) can be rebuilt. See [03-spore §5.2](./03-spore.md#52-tree).

## URI

The `cmn://` address of a domain, mycelium, spore, or taste report. The hash is the identity; the domain is the host. See [06-uri](./06-uri.md).

## Visitor

Anyone who discovers, inspects, and uses spores. Needs no domain or keys.
