---
description: >-
  What a Lab is, what you need before your first call, and a ten-minute path to
  a lab with a file in it.
icon: rocket
---

# 🚀 Getting Started

The Molecule API lets you create a **Lab** — a research project with its own onchain identity and its own file store — and then read and write that Lab's files from code.

This page covers the two things you need before your first call, which way of calling the API fits you, and a ten-minute path that ends with a lab you can open in a browser.

{% hint style="info" %}
**New to the Molecule ecosystem?** The [Glossary](../../references/glossary.md) defines every term used in these guides — Lab, LabNFT, oclId, data room, service token, indexer — in a sentence or two each. Worth keeping open in a second tab.
{% endhint %}

Everything here runs against the **[sandbox](../sandbox.md)** (Base Sepolia), so nothing spends real money. Moving to mainnet later is a matter of swapping a handful of constants: [Running in Production](#running-in-production).

***

## Choose how you'll call the API

Two ways in. Neither is better than the other — pick by who is making the calls.

| If this is you | What you'll use | Start here |
| -------------- | --------------- | ---------- |
| **You're writing a script** in Node/TypeScript and want to see the raw calls | GraphQL requests plus [viem](https://viem.sh) to sign one message | [The tutorials](#the-tutorials) below |
| **You'd rather pay per call** than hold a long-lived credential | The x402 gateway, which settles USDC on Base per request | [x402 Gateway](../x402-gateway.md) |

These combine rather than compete — choosing one now doesn't lock you out of the other. Check out [Common Use Cases](../../use-cases.md) for the path through these docs for what you're building.

***

## The tutorials

Each one walks through the whole flow on the sandbox, with an example response and the failure modes at every step.

| Tutorial | What you have when you finish |
| -------- | ----------------------------- |
| [**Create a lab and upload a public file**](create-lab-and-upload-file.md) — start here | A Lab of your own, with a public file in it |
| [**Upload an encrypted file**](upload-encrypted-file.md) | A confidential file that only certain people that you specify can decrypt |

Both open with the same configuration constants and helper functions, which live on one page: [**Shared Setup**](shared-setup.md). Copy that block once and every snippet in the tutorials runs against it.

***

## Prerequisites

### A consumer credential

Every request to the API carries a consumer credential in the `Authorization` header. To create one:

1. Sign in at [sandbox.app.molecule.xyz](https://sandbox.app.molecule.xyz) for the sandbox, which is what every tutorial in these docs runs against, or at [app.molecule.xyz](https://app.molecule.xyz) for production. Credentials are per environment: a sandbox credential doesn't work against production.
2. Open the **API credentials** page and click **Create**. Give it a name, pick a lifetime (90 days by default, at most 1 year), and accept the API terms the first time.
3. **Copy the credential straight away.** It's shown once and can't be recovered. If you lose it, create a new one and revoke the old one.

What you copy is a single string:

```
mol_usr-<id>_<secret>
```

Send it as the `Authorization` header value **directly — no `Bearer` prefix**:

```bash
Authorization: mol_usr-your-id_your-secret
```

Treat the whole string as one secret. Expiry, the limit of 5 active credentials, revoking and the API terms are all covered in [Authentication](../authentication.md#obtaining-api-access).

{% hint style="warning" %}
`Authorization: Bearer mol_…` fails authentication. `Bearer` is reserved for Privy user tokens.
{% endhint %}

### A keypair

You need an [EOA](../../references/glossary.md#calling-the-api) — an ordinary wallet with a private key. **It needs no funds.** It only signs one message, offline, to issue the service token that write calls carry. The labs you create are minted to this wallet, so it owns them; keep the private key safe.

You do **not** need a pre-issued **service token** — it is proof that you control a particular wallet, and every tutorial issues its own by signing a message in its first step. What it is, what it authorizes and how it is sent: [Authentication](../authentication.md#what-a-service-token-actually-authorizes).

Creating the lab needs no ETH either: [`mintLab`](../labs-api/lab-management.md#mint-lab) mints it with Molecule paying the gas, up to the [sponsored mint limits](../labs-api/lab-management.md#sponsored-mint-limits). You need ETH only if you choose to [mint from your own wallet](../labs-api/lab-management.md#mint-the-labnft) instead.

If — and only if — you are using the **x402 gateway**, you also need testnet **USDC** on Base Sepolia: get it from the [Circle faucet](https://faucet.circle.com/) (select Base Sepolia). Paying with a service token needs no USDC at all. **`mintLab` is not available through the x402 gateway**: create the lab with a consumer credential and a service token, then use the gateway for the calls it offers.

### What it costs

| Item | Cost |
| ---- | ---- |
| **Creating a lab with `mintLab`** | Free. Molecule pays the gas, on the sandbox and in production, up to the [sponsored mint limits](../labs-api/lab-management.md#sponsored-mint-limits): 10 labs per person, or 100 per partner credential unless agreed otherwise, per rolling 24 hours |
| **Minting from your own wallet** | Gas only, paid by your wallet. See [Mint the LabNFT](../labs-api/lab-management.md#mint-the-labnft) |
| **`createLab`, uploads and other content writes** | Free |
| **The same mutations through the x402 gateway** | Quoted per request in the `402` challenge, currently **$0.01 USDC** on both environments. [Read the price off the challenge](../x402-gateway.md#reading-the-402-challenge) rather than hardcoding it |
| **Storage** | 5 GB per lab included — see [Limits](../labs-api/files.md#storage-limits) |

### Tooling

```bash
npm install viem          # signs the sign-in message; Node 18+ has fetch and node:crypto built in
```

***

## Ten-minute quickstart

The shortest path from "I have a credential" to "there is a lab with my file in it". A handful of API calls and no transaction of your own. Each step below is the condensed form of [Create a lab and upload a public file](create-lab-and-upload-file.md), which shows the expected response and the failure modes for every call.

```bash
export CONSUMER_CREDENTIAL="mol_your-consumer-id_your-secret"
export WALLET_PRIVATE_KEY="0x…"          # any keypair; needs no funds
```

1. **Issue yourself a service token** — `getServiceSignInMessage` → sign the message with your wallet (EIP-191 `personal_sign`) → `generateServiceToken`. No human in the loop. Keep the three calls together: the message carries a single-use nonce valid for 10 minutes.
2. **Create the lab** — `mintLab(input: { idempotencyKey, name })`. One call mints the LabNFT to your wallet with Molecule paying the gas, creates the data room your files will live in and sets the name. Read `oclId` from the result.
3. **Repeat until it is finished** — a pending answer (`LAB_MINT_PENDING`), a timeout or a dropped connection means: call again with the same `idempotencyKey` and input. A repeat never mints a second lab.
4. **Upload a file** — `initiateCreateOrUpdateFile` → `PUT` the bytes to the returned presigned URL → `finishCreateOrUpdateFile` with `accessLevel: "PUBLIC"`.
5. **Verify it worked** — see below.

The runnable version is the [complete script](create-lab-and-upload-file.md#complete-script):

```bash
node create-lab-and-upload-file.js ./research-data.csv
```

### Verify it worked

Two checks. The first works on every environment and needs nothing but your credential:

```bash
curl -s -X POST https://sandbox.graphql.api.molecule.xyz/graphql \
  -H 'Content-Type: application/json' \
  -H "Authorization: $CONSUMER_CREDENTIAL" \
  -d '{
    "query": "query($oclId: String!) { labWithDataRoomAndFiles(oclId: $oclId) { oclId shortname name dataRoom { id files { path contentType accessLevel version } } } }",
    "variables": { "oclId": "0xYOUR_OCL_ID" }
  }'
```

Your file appears in `dataRoom.files` with the `path` you sent and `accessLevel: "PUBLIC"`. If `labWithDataRoomAndFiles` comes back `null`, the lab has no data room yet, so `mintLab` did not finish — call it again with the same input. A missing lab nulls the field rather than throwing an error.

The second check is visual — the lab has a page of its own, at `/labs/<slug>`:

| Environment | Lab page |
| ----------- | -------- |
| Sandbox | `https://sandbox.app.molecule.xyz/labs/<slug>` |
| Production | `https://app.molecule.xyz/labs/<slug>` |

The slug is the lab's **`shortname`**, which `mintLab` returns and which is derived from the name you sent — a lab named `Tutorial lab 8b0f9a52` is at `.../labs/tutorial-lab-8b0f9a52`. You need to be signed in to the Labs app to open it. A lab that has no name yet, such as one minted from your own wallet and not yet named, is at `lab-<tokenId>`. Once the owner renames the lab, the slug becomes the `shortname` derived from the new name.

Do not build this URL from `oclId`. It identifies the lab in API calls, it is not a page slug, and it does not resolve here.

***

## Running in Production

The tutorials all run against the sandbox (Base Sepolia, testnet funds). To run the same scripts against production, replace the values in the [Shared Setup](shared-setup.md) config block — nothing else changes, because every step reads from these constants:

| Constant | Sandbox (these tutorials) | Production |
| -------- | ------------------------- | ---------- |
| `GRAPHQL_URL` | `https://sandbox.graphql.api.molecule.xyz/graphql` | `https://production.graphql.api.molecule.xyz/graphql` |
| `ACCESS_RESOLVER_ADDRESS` | `0xE4Dc90D9C5a9331046aFC2Cd569D9f055f3d90fe` | `0x89a14Be8f7824d4775053Edad0f2fA2d6767b72B` |
| `ACCESS_CONDITION_CHAIN` | `"baseSepolia"` | `"base"` |
| `LAB_APP_URL` | `https://sandbox.app.molecule.xyz` | `https://app.molecule.xyz` |

A few things follow automatically from that swap:

* **Headers and the `graphql()` helper** are identical — `Authorization` (consumer credential, no `Bearer`) and the self-issued `X-Service-Token` work the same against both endpoints. Note that credentials are **per environment**: a sandbox `mol_` credential does not authenticate against production.
* **`mintLab` is sponsored in production too**, with the same [limits](../labs-api/lab-management.md#sponsored-mint-limits), so the wallet still needs no ETH. A lab is minted on Base instead of Base Sepolia.
* **The access-condition ABIs** are unchanged; only `contractAddress` and `chain` differ, and both come from the config block.
* **The limits are the same.** The sandbox runs the production release with production's limits — introspection off, query depth capped at 10, the same rate rules — so a query that passes on the sandbox passes on production. See [Rate & Query Limits](../rate-limits.md#sandbox-and-production).

What doesn't follow automatically, and is on you:

* **Real labs.** A lab created in production is permanent, and a sponsored one counts toward your limit. Test on the sandbox first. If you [mint from your own wallet](../labs-api/lab-management.md#mint-the-labnft) instead, that spends real ETH on Base; the factory and LabNFT addresses for both chains are on that page.
* **`SERVICE_NAME`** should identify the real integration; it is echoed into the sign-in message and stored against the issued token.
* Full deployment list, including every other OCL contract on both chains: [Contracts reference](../../references/contracts/README.md).

***

## Getting the schema

**GraphQL introspection is disabled on both the sandbox and production**, deliberately — `__schema` and `__type` return a validation error (`__typename` still resolves), so codegen, playgrounds and SDK generators can't discover the schema from a live endpoint.

The schema is published in these docs instead. [API Types](../types.md) lists every object, input, enum and union with its fields and descriptions, and each operation page in the [Labs API](../labs-api/README.md) gives its arguments and return type. A machine-readable SDL file for codegen isn't published yet; until it is, write your types from those pages.

Both environments also enforce a query-depth limit of 10, which fails at execution time with `errorType: "QueryDepthLimitReached"` and partial data — a plain GraphQL error, not the catalogued shape. Handle both.

***

## Where to go next

| Next | Page |
| ---- | ---- |
| What the sandbox is, and its demo lab | [Sandbox](../sandbox.md) |
| What every term in these guides means | [Glossary](../../references/glossary.md) |
| The config and helpers every tutorial uses | [Shared Setup](shared-setup.md) |
| Every operation, parameter and error code | [Labs API](../labs-api/README.md) |
| What each error code means and how to read it | [Errors](../errors.md) |
| Paying per call, and the gateway base URLs | [x402 Gateway](../x402-gateway.md) |
| What a Lab actually is, onchain | [Molecule Labs](../../technical-deep-dive/onchain-lab.md) |

{% include "../../.gitbook/includes/support.md" %}
