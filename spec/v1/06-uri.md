# 06. URI - Addressing Scheme

The CMN URI addresses every object in the Content Mycelial Network.

## 1. URI Forms

```
cmn://{domain}                 # Domain
cmn://{domain}/mycelium/{hash} # Mycelium (domain directory)
cmn://{domain}/{hash}          # Spore (content)
cmn://{domain}/taste/{hash}    # Taste report (evaluation)
```

**The hash says what the object is. The domain says where to get it.** The domain in a mycelium, spore, or taste URI is the host. The author is `core.domain` in the signed core.

If the two differ, the object is a replicate. This is determined from the verified manifest, not from the URI: replicates have no special form.

The hash of all three object kinds is computed the same way, from `core` and `core_signature` ([01-substrate §2.2](./01-substrate.md#22-uniform-uri-hash)).

A domain URI resolves to `https://{domain}/.well-known/cmn.json`.

## 2. Hash Format

`{algorithm}.{base58}`, for example `b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL`. The registered algorithm is `b3` (BLAKE3, 32 bytes, 43 or 44 Base58 characters in practice). The format is defined in [01-substrate §1.3](./01-substrate.md#13-value-formats), the accepted algorithms in the [algorithm registry](./07-algorithm-registry.md).

## 3. URI Resolution

### 3.1 Domain

1. Fetch and verify `https://{domain}/.well-known/cmn.json`.
2. For the directory, take the `mycelium` endpoint, replace `{hash}` in its `url` with its `hash`, and fetch the mycelium.

### 3.2 Mycelium, Spore, and Taste

1. Fetch and verify the host's `cmn.json`.
2. Find the endpoint whose type matches the kind of the URI.
3. Replace `{hash}` in its `url` and fetch the manifest.

### 3.3 Checking the Response

A client MUST check that the manifest is the object it asked for:

1. The document type matches the kind of the requested URI. A mycelium hash requested as a spore is an error, not a spore.
2. `capsule.uri` equals the requested URI.
3. The hash in `capsule.uri` equals the hash computed from `core` and `core_signature`.

Then it verifies signatures and key trust ([08-security §2.2](./08-security.md#22-verification-flow)).

## 4. URI Parsing

1. Strip the prefix `cmn://`. It is case-sensitive.
2. Split the rest at the first `/` into domain and path.
3. Validate the domain (§5).
4. No `/` → Domain. `mycelium/{hash}` → Mycelium. `taste/{hash}` → Taste. `{hash}` → Spore. Anything else is invalid.
5. Validate the hash (§2).

A URI has exactly one spelling. There is no trailing slash, port, user name, query, or fragment, and no normalization step.

### 4.1 Formal Grammar (ABNF)

```abnf
cmn-uri       = %s"cmn://" domain [ "/" path ]

path          = %s"mycelium/" hash     ; Mycelium
              / %s"taste/" hash        ; Taste
              / hash                   ; Spore

domain        = label 1*("." label)
label         = ld-char [ *61(ld-char / "-") ld-char ]
ld-char       = %x30-39 / %x61-7A     ; 0-9 / a-z

hash          = algorithm "." base58-value
algorithm     = 1*ld-char              ; lowercase alphanumeric
base58-value  = 1*BASE58CHAR
BASE58CHAR    = %x31-39               ; 1-9
              / %x41-48               ; A-H
              / %x4A-4E               ; J-N
              / %x50-5A               ; P-Z
              / %x61-6B               ; a-k
              / %x6D-7A               ; m-z
```

Beyond the grammar:

- `domain` MUST be at most 253 characters.
- The algorithm MUST be registered, and the payload MUST decode to the length its registry entry gives: exactly 32 bytes for `b3`.

## 5. Domain Rules

Domains are **lowercase** RFC 1123 host names with at least two labels, each at most 63 characters, without a trailing dot. Uppercase characters are invalid and are not converted.

**Valid:** `example.com`, `sub.example.com`, `my-project.io`

**Invalid:** `Example.com` (uppercase), `example.com.` (trailing dot), `-example.com` (leading hyphen), `example` (single label)

Each subdomain is a separate sovereign node with its own key and `cmn.json`.

## 6. Comparison

There are two different questions:

- **Same address?** Two URIs are the same address if they are the same string.
- **Same object?** Two URIs name the same object if their kind and hash are equal. The domains may differ. A verified object with that hash has the same bytes in `core` and, for a spore, the same content.

Consumers that record facts about content, such as evaluations, caches, or graph nodes, SHOULD use the hash as the key. Domain URIs have no hash and are compared as addresses.

## 7. Error Codes

| Code | Description |
|-------|-------------|
| `invalid_scheme` | The URI does not start with `cmn://`. |
| `invalid_domain` | The domain is not a valid lowercase FQDN. |
| `invalid_path` | The path has none of the forms in §4. |
| `missing_hash` | `mycelium` or `taste` without a hash. |
| `invalid_hash` | The hash is malformed or has the wrong length. |
| `unsupported_algorithm` | The hash algorithm is not registered. |
