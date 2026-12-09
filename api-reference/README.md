# 📡 API Overview

## Overview

The Molecule Protocol provides programmatic APIs for building applications, integrations, and automated workflows on top of decentralized science infrastructure. These APIs enable developers to query project data, tokenize research, and manage research datarooms.

> **New here? Start at [🚀 Getting Started](getting-started/README.md).** It explains what a Lab is, lists the two prerequisites, and walks a ten-minute quickstart that ends in a lab with a file in it.

## API Areas

### 📁 Labs API

Upload files to lab datarooms for secure, decentralized research data storage, and query labs, members, activity, and legal-agreement status.

**Purpose:**

- Create labs (datarooms) for onchain labs (OCLs)
- Automate file uploads to lab datarooms
- Integrate with data pipelines and CI/CD
- Batch upload research data
- Manage file versions, metadata, and LabNFT display metadata
- Query labs, files, members, activity, and onchain events (mostly public access)
- Manage service tokens

**Authentication:**

- **Queries** (read operations): consumer credential only — public.
- **Write mutations** (write operations): consumer credential plus **either** a Service Token (`X-Service-Token`) **or** a Privy user session (`Authorization` + `x-wallet-address`) — the two paths are interchangeable. Exceptions: `extendServiceToken` and `revokeServiceToken` are Service-Token-only, and `generateServiceToken` bootstraps a token from a Privy session or wallet signature.

[View Labs API Documentation →](labs-api/README.md) · [Tutorials →](getting-started/README.md)

---

### 🔐 Tokenization API

Tokenize Labs into fungible IP Tokens (IPTs) on Base.

**Purpose:**

- Tokenize Labs into tradeable ERC-20 tokens
- Generate Lab (OCL) membership agreements
- Manage the complete onchain tokenization workflow

**Authentication:** Consumer credential required

[View Tokenization API Documentation →](tokenization-api.md)

---

### 💳 x402 Gateway

Pay-per-call HTTP 402 gateway that fronts a set of Labs API write mutations with per-request USDC settlement on Base.

**Purpose:**

- Give autonomous agents and third-party tools write access without a long-lived service token
- Pay per mutation call in USDC, settled on Base
- Mint short-lived, scoped service tokens on the fly after payment

**Authentication:** Per-request stablecoin payment (no long-lived service token required)

[View x402 Gateway Documentation →](x402-gateway.md)

---

## Authentication

All Molecule APIs require a consumer credential; the Labs API additionally uses a Service Token for write operations, which callers **issue for themselves** by signing a message with their wallet — no manual provisioning. Obtaining credentials, the per-API header requirements, and the full Labs API authentication model (public queries vs. protected mutations) are documented on the dedicated [Authentication](authentication.md) page.

{% hint style="info" %}
Create, list and revoke your `mol_` consumer credentials on the **API credentials** page of the Labs app — see [Obtaining API access](authentication.md#obtaining-api-access).
{% endhint %}

---

## API Endpoints

All APIs use the same GraphQL endpoint:

```
Production: https://production.graphql.api.molecule.xyz/graphql
Sandbox:    https://sandbox.graphql.api.molecule.xyz/graphql
```

---

## Quick Start

The full quickstart — prerequisites, costs, and a ten-minute path to a lab with a file in it — is on **[🚀 Getting Started](getting-started/README.md)**. In short:

| If you want to...                               | Go to                                                                                                |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Get from zero to a lab with a file in it        | [Getting Started](getting-started/README.md)                                                         |
| Upload files to a Lab dataroom                  | [Labs API](labs-api/README.md) · [Tutorials](getting-started/README.md)                              |
| Let another wallet write into your Lab          | [Roles & Permissions](../technical-deep-dive/roles-and-permissions.md#onchain-interface)             |
| Tokenize a Lab into IP Tokens (IPTs)            | [Tokenization API](tokenization-api.md)                                                              |
| Pay per call without a long-lived token         | [x402 Gateway](x402-gateway.md)                                                                      |
| Handle errors and retries across every API      | [Errors](errors.md)                                                                                  |
| Know the rate, query and storage limits         | [Rate & Query Limits](rate-limits.md)                                                                |

### Make your first request

**Example (Labs API — public `labs` query, consumer credential only):**

```bash
curl -X POST https://production.graphql.api.molecule.xyz/graphql \
  -H 'Content-Type: application/json' \
  -H 'Authorization: YOUR_CONSUMER_CREDENTIAL' \
  -d '{
    "query": "query { labs(perPage: 5) { nodes { oclId name shortname } totalCount } }"
  }'
```

---

## Getting Support

If you encounter any issues or have questions about the APIs:

- **Questions**: ask in [GitHub Discussions](https://github.com/moleculeprotocol/community/discussions)
- **Bugs**: [open an issue](https://github.com/moleculeprotocol/community/issues/new/choose), including the `requestId` from the failing response
- **Documentation**: Check the specific API documentation pages linked above
- **Private matters**: email [support@molecule.to](mailto:support@molecule.to)

---

## Additional Resources

- [Glossary](../references/glossary.md) — every Molecule term used in these docs, defined in a sentence
- [Getting Started](getting-started/README.md) — prerequisites, costs, ten-minute quickstart
- [Getting the schema](getting-started/README.md#getting-the-schema) — introspection is off on the sandbox and production; the schema is published in these docs
- [Smart Contract Addresses](../references/contracts/)

---

_Last updated: July 2026_

{% include "../.gitbook/includes/support.md" %}
