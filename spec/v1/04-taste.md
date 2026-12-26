# 04. Taste - Evaluation

A **taste report** is a signed evaluation of a spore, a mycelium, or a domain. Any domain can publish one about any target. There is no global authority and no global score: each visitor decides which tasters to believe.

**Location:** the `taste` endpoint in `cmn.json`
**Schema:** [`taste.json`](../../schemas/v1/taste.json) (see [01-substrate §6](./01-substrate.md#6-protocol-versioning))

## 1. Verdict Scale

| Verdict | Meaning |
| :--- | :--- |
| `sweet` | Used it, and recommend it. |
| `fresh` | Examined thoroughly, no issues found. |
| `safe` | Examined briefly, nothing obviously wrong. |
| `rotten` | Poor quality: broken, misleading, or fundamentally flawed. Not malicious. |
| `toxic` | Dangerous: malware, data theft, backdoors, or destructive behavior. |

The scale is ordered from most positive (`sweet`) to most negative (`toxic`).

## 2. Format

```json
{
  "$schema": "https://cmn.dev/schemas/v1/taste.json",
  "capsule": {
    "uri": "cmn://bob.dev/taste/b3.nbxNXhZfPuqUzgN1Nrg35xpAnz97scacaiAoaBhqbxL",
    "core": {
      "cmn": "v1/taste",
      "domain": "bob.dev",
      "key": "ed25519.F25s3DdjXdCxYBhh2z8FBusVEMT4b9bGNFVKJi3wFoF4",
      "target_uri": "cmn://cmn.dev/b3.CARYUWJvf9kduoyEHSReN3eZcRYTtrbYLAvMj37yNzGk",
      "verdict": "safe",
      "notes": ["No network access in src/"],
      "tasted_at_epoch_ms": 1739280000000
    },
    "core_signature": "ed25519.3A5iPwfX8mNBH38kxUUGshgkK8TjA9jEr3memx4VK5P7MfU5n9n3vU9uHL6sMv3FgyJfysvHHtvN6ZBXVfrGHtQG"
  },
  "capsule_signature": "ed25519.4D2fpLhrys5ihVjLZrymi7PseRYd3FwZNw4xrpb22SHK8xgVNAndX6KqYeC759hnS4GHLZQ192tqUWBnhftwx6Je"
}
```

| Field | Description |
| :--- | :--- |
| `capsule.uri` | `cmn://{domain}/taste/{hash}`; the domain is the host. |
| `core.cmn` | `v1/taste`. |
| `core.domain` | The taster's domain. |
| `core.key` | The taster's public key. |
| `core.target_uri` | What was evaluated: `cmn://{domain}`, `cmn://{domain}/{hash}`, or `cmn://{domain}/mycelium/{hash}`. |
| `core.verdict` | A verdict from §1. |
| `core.notes` | Findings. Optional. |
| `core.tasted_at_epoch_ms` | When the evaluation was made, as declared by the taster. |

Signatures and the URI hash are those of every capsule ([01-substrate §2.2](./01-substrate.md#22-uniform-uri-hash)). A report can be hosted by a domain other than the taster's; `core` and `core_signature` stay the taster's, and the host signs the capsule.

## 3. Effective Verdict

Reports are immutable. A taster changes a verdict by publishing a new report.

**Target.** Reports about a spore or mycelium are about its **hash**: the same content at another host is the same target. A report about a domain is about that domain.

**Taster.** The taster is `core.domain`. A key rotation does not make a new taster.

For each pair of taster and target, one report is effective:

1. the one with the greatest `tasted_at_epoch_ms`;
2. among reports with the same time, the most negative verdict.

The result MUST NOT depend on the order in which reports arrive, so receiving an old report again never replaces a newer one. Anything that counts or summarizes verdicts MUST count effective verdicts only: one per taster and target, however many reports or mirrors of them exist.

## 4. Verification

A report counts only if it verifies as a capsule: signatures, URI hash, and trust in the taster's key for the taster's domain ([08-security §2](./08-security.md#2-key-trust-model)). A Synapse node that returned it is not trusted for this.

## 5. Use by Clients

What a client does with a verdict is the client's policy, not a protocol rule. The protocol requires valid signatures, and content that matches the signed hash and size.

Clients that run or build foreign code SHOULD have a policy for content that nobody they trust has evaluated, and SHOULD refuse content they consider `toxic`. For content that is only displayed or played, a warning is usually enough. A visitor can also record private verdicts; they need no domain, signature, or publication.

## 6. Trust Model

- **Subjective.** Each visitor chooses which taster domains to trust and how to weigh them.
- **Verifiable.** A report can be checked independently of where it was found.
- **Advisory.** Synapse nodes collect and return reports. They do not adjudicate.
- **Accountable.** A verdict is signed by a domain that has a cost and a reputation to lose.
