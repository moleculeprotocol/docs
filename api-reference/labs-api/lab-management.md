# Lab Management

Operations for creating and administering a Lab: creating it, managing its LabNFT display metadata, managing members, and linking its decentralised identifier (DID).

***

## Two ways to create a lab

| Path | What you call | Gas | Use it when |
| ---- | ------------- | --- | ----------- |
| **Sponsored mint** (default) | [`mintLab`](#mint-lab), one mutation | Paid by Molecule. Your wallet needs no ETH | You want a lab from code. This is the path the [tutorials](../getting-started/README.md) use |
| **Mint from your own wallet** | [`OnChainLabFactory.mintAndCreateAccount`](#mint-the-labnft), then [`createLab`](#create-lab) and [`updateLabNftMetadata`](#update-labnft-metadata) | Paid by your wallet | You want to send the mint yourself, or you have reached the [sponsored mint limits](#sponsored-mint-limits) |

Both paths end in the same place: a LabNFT owned by your wallet, its ERC-6551 account (Token Bound Account), a data room, and the lab's display metadata. You can also create a lab in the Molecule app, which needs no code: see [Creating a Lab](../../user-guides/scientists-researchers.md#creating-a-lab).

***

## Mint Lab

{% include "../../.gitbook/includes/api/mutation-mintlab.md" %}

`mintLab` does everything that creating a lab takes in one call. It mints the LabNFT to your wallet with Molecule paying the gas, creates the lab's data room and applies the name and other metadata you send. Your wallet only signs the sign-in message for its service token, so it needs no ETH.

> **Authentication**: a `mol_` consumer credential in `Authorization` together with a [self-issued](service-tokens.md#obtaining-a-token) service token in `X-Service-Token`, or a signed-in Privy session. The LabNFT goes to the wallet that the service token or session proves; no input field names a recipient. A service token on its own, without a consumer credential that identifies you, is refused with `UNAUTHORIZED` and `details.reason: LAB_MINT_CREDENTIAL_REQUIRED`, because the [limits](#sponsored-mint-limits) are counted per credential owner.

{% hint style="warning" %}
**`mintLab` is not available through the [x402 gateway](../x402-gateway.md).** The gateway has no route for it, and a service token issued by the gateway is refused. Call `mintLab` directly with a consumer credential.
{% endhint %}

**GraphQL Mutation:**

```graphql
mutation MintLab($input: MintLabInput!) {
  mintLab(input: $input) {
    oclId
    shortname
    accountAddress
    failedStep
    error {
      code
      message
      requestId
      retryable
      details
    }
  }
}
```

**Example Request:**

```bash
curl -X POST https://sandbox.graphql.api.molecule.xyz/graphql \
  -H 'Content-Type: application/json' \
  -H 'Authorization: YOUR_CONSUMER_CREDENTIAL' \
  -H 'X-Service-Token: YOUR_SERVICE_TOKEN' \
  -d '{
    "query": "mutation MintLab($input: MintLabInput!) { mintLab(input: $input) { oclId shortname accountAddress failedStep error { code message requestId retryable details } } }",
    "variables": {
      "input": {
        "idempotencyKey": "8b0f9a52-4c1e-4d7a-9b33-0e6f2c7d1a45",
        "name": "ApoB Lab",
        "description": "Lipoprotein research"
      }
    }
  }'
```

**Success Response:**

```json
{
  "data": {
    "mintLab": {
      "oclId": "0x01010000000000000000002a1234567890123456789012345678901234567890",
      "shortname": "apob-lab",
      "accountAddress": "0x1234567890123456789012345678901234567890",
      "failedStep": null,
      "error": null
    }
  }
}
```

`oclId` identifies the lab in every later call. `shortname` is the lab's page slug, derived from `name`: the lab page is at `https://sandbox.app.molecule.xyz/labs/apob-lab` on the sandbox.

### Idempotency and retrying

Every call carries an `idempotencyKey` that you choose, such as a UUID (universally unique identifier). It names one lab you mean to create. Generate it once, store it before the first call, and send the same key with the same input on every repeat.

**Repeating a call with the same key and the same input never mints a second lab.** The repeat picks up the request where it stopped and returns its current state. That makes the rule for every uncertain outcome simple: call again with the same input.

* **On any error with `retryable: true`**, call again with the same input after `details.retryAfterSeconds` (5 seconds when it is not given). That covers `LAB_MINT_PENDING`, a failed `DATA_ROOM` step and an unexpected server error. The exceptions are the two [mint limits](#sponsored-mint-limits): they are retryable too, but a spent limit frees up only after hours, so stop when the wait is long.
* **On a timeout or a dropped connection**, call again with the same input. The first call may still be running on the server: until it ends, a repeat answers `LAB_MINT_IN_PROGRESS`, and the one after that returns its result.
* **Never switch to a new key** while a request is unfinished. A new key starts a new lab, and a lab cannot be deleted.

Keys are per caller: two callers can use the same key without affecting each other. A key you reuse with different input, or from another wallet, fails with `CONFLICT` and `details.reason: LAB_MINT_IDEMPOTENCY_KEY_REUSED`.

### Pending result

A mint takes some seconds to confirm onchain, and a call stops waiting before the API times out. When the lab is not finished yet, the call returns `LAB_MINT_PENDING`:

```json
{
  "data": {
    "mintLab": {
      "oclId": null,
      "shortname": null,
      "accountAddress": null,
      "failedStep": null,
      "error": {
        "code": "UPSTREAM_UNAVAILABLE",
        "message": "The lab is still being created. Call again with the same input to pick it up.",
        "requestId": "3d9a7c10-5e2b-4f8a-a1c6-7b0e9d2f4c81",
        "retryable": true,
        "details": "{\"reason\":\"LAB_MINT_PENDING\",\"retryAfterSeconds\":5}"
      }
    }
  }
}
```

`oclId` and `accountAddress` stay `null` until the mint is confirmed. Once it is, they are set on every later answer, a pending one included. Call again with the same input until `error` is `null`:

```javascript
let result;
for (let attempt = 1; attempt <= 20; attempt++) {
  result = (await graphql(MINT_LAB, { input })).mintLab; // the same input, the same key
  if (!result.error) break;
  const { retryAfterSeconds = 5 } = parseDetails(result.error.details);
  // Stop on a permanent error, and on a spent limit, which frees up only after hours.
  if (!result.error.retryable || retryAfterSeconds > 60) break;
  await new Promise((r) => setTimeout(r, retryAfterSeconds * 1000));
}
```

[Step 2 of Create a lab and upload a public file](../getting-started/create-lab-and-upload-file.md#step-2-create-the-lab) has the complete version, which also repeats the call after a timeout.

### When a step after the mint fails

After the mint, `mintLab` creates the data room and then applies the metadata. If one of those steps fails, the lab already exists: a mint cannot be undone. The answer then carries the lab's `oclId` and `accountAddress`, names the step in `failedStep`, and gives its failure in `error`. The lab keeps its default name, `Lab #<tokenId>`, and the shortname `lab-<tokenId>` until the metadata is applied.

```json
{
  "data": {
    "mintLab": {
      "oclId": "0x01010000000000000000002a1234567890123456789012345678901234567890",
      "shortname": null,
      "accountAddress": "0x1234567890123456789012345678901234567890",
      "failedStep": "METADATA",
      "error": {
        "code": "CONFLICT",
        "message": "The shortname derived from this name is already in use",
        "requestId": "a4f2e9b1-7c3d-4e60-8b15-2d9c0f6a3e77",
        "retryable": false,
        "details": "{\"reason\":\"SHORTNAME_TAKEN\",\"field\":\"name\"}"
      }
    }
  }
}
```

How to finish the lab depends on the step:

| `failedStep` | How to finish |
| ------------ | ------------- |
| `DATA_ROOM` | Call `mintLab` again with the same input. This is the only way to finish this step |
| `METADATA` | Call `mintLab` again with the same input, or set the metadata yourself with [`updateLabNftMetadata`](#update-labnft-metadata). With `details.reason: SHORTNAME_TAKEN`, another lab took the name after the mint, so only `updateLabNftMetadata` with a different name finishes it |

Once you have finished a `METADATA` failure with `updateLabNftMetadata`, do not call `mintLab` again with that key: the repeat would apply the original input again, over your change.

### Sponsored mint limits

Molecule pays the gas for every `mintLab`, so the number of sponsored mints is capped. Each cap counts the mints of the last 24 hours, on a rolling window:

| Who | Mints per rolling 24 hours |
| --- | -------------------------- |
| One person, across all of their personal `mol_usr-…` credentials and their signed-in session | 10 |
| One partner credential | 100, unless agreed otherwise with Molecule |
| All callers together | 500 |

The caps are the same on the sandbox and in production. A call that is refused uses up nothing: you can repeat it later with the same key and input. A call that is still running counts toward the cap until it ends.

Over a cap, `mintLab` mints nothing and returns `RATE_LIMITED`, with the time to wait in `details.retryAfterSeconds`:

```json
{
  "data": {
    "mintLab": {
      "oclId": null,
      "shortname": null,
      "accountAddress": null,
      "failedStep": null,
      "error": {
        "code": "RATE_LIMITED",
        "message": "This caller reached its limit of sponsored lab mints. Retry after the interval given in details.retryAfterSeconds.",
        "requestId": "6e1b4d07-2a9f-4c38-b5e0-9f7a3c1d8b62",
        "retryable": true,
        "details": "{\"reason\":\"LAB_MINT_OWNER_LIMIT\",\"retryAfterSeconds\":41260}"
      }
    }
  }
}
```

`details.retryAfterSeconds` is the time until your oldest counted mint leaves the window, which can be hours. A cap that is only reached because other calls of yours are still running gets a short interval of 2 to 10 seconds instead, and a message that says so: send fewer calls at the same time. If you need more labs than the cap allows, [mint from your own wallet](#mint-the-labnft) or contact Molecule.

### Error reasons

`mintLab` reports failures in-band, like every mutation: `error` is `null` on success. Branch on `error.code` and `details.reason`, read with the tolerant [`parseDetails`](../errors.md#reading-details), never on the message text.

| `error.code` | `details.reason` | What happened | What to do |
| ------------ | ---------------- | ------------- | ---------- |
| `UPSTREAM_UNAVAILABLE` | `LAB_MINT_PENDING` | The lab is still being created | Call again with the same input after `retryAfterSeconds` |
| `RATE_LIMITED` | `LAB_MINT_IN_PROGRESS` | Another call is working on the request with this key | Call again with the same input after `retryAfterSeconds` |
| `UPSTREAM_UNAVAILABLE` | `LAB_MINT_RELAYER_UNAVAILABLE` | The mint could not be prepared, or its outcome could not be read | Call again with the same input |
| `RATE_LIMITED` | `LAB_MINT_OWNER_LIMIT` | You reached your cap of sponsored mints | Wait `retryAfterSeconds`, or mint from your own wallet. See [Sponsored mint limits](#sponsored-mint-limits) |
| `RATE_LIMITED` | `LAB_MINT_GLOBAL_LIMIT` | All callers together reached the cap | Wait `retryAfterSeconds`, or mint from your own wallet |
| `UPSTREAM_UNAVAILABLE` | `LAB_MINT_LIMIT_UNAVAILABLE` | The limits could not be checked, so nothing was minted | Call again after `retryAfterSeconds` |
| `FAILED_PRECONDITION` | `LAB_MINT_FEE_ABOVE_ZERO` | Sponsored mints are paused because the LabNFT mint fee is above 0. Nothing was minted | Mint from your own wallet, or try again later |
| `UPSTREAM_UNAVAILABLE` | `CHAIN` | The mint fee could not be read from the chain, so nothing was minted | Call again later |
| `CONFLICT` | `SHORTNAME_TAKEN` | Without `failedStep`: the shortname derived from `name` is taken, and nothing was minted. With `failedStep: METADATA`: see [above](#when-a-step-after-the-mint-fails) | Without `failedStep`, send the new `name` with a new key. Nothing was minted |
| `INTERNAL_ERROR` | `HANDLER_ERROR` | An unexpected error on the server. It can come before or after the mint | Call again with the same input |
| `CONFLICT` | `LAB_MINT_IDEMPOTENCY_KEY_REUSED` | The key was used before with other input, or from another wallet | Send the original input, or use a new key for a new lab |
| `CONFLICT` | `LAB_MINT_REVERTED` | The mint was mined but reverted. No lab exists, and the request is finished | Use a new key to try again |
| `FAILED_PRECONDITION` | `LAB_MINT_OUTCOME_UNKNOWN` | The mint's outcome cannot be settled automatically, so a lab may or may not have been minted to your wallet. The request is finished under this key | Contact Molecule with the `requestId` before you try again |
| `VALIDATION_FAILED` | varies, with `details.field` | An input field is not valid: the key, the name, a URL or a taxonomy slug | Fix the field named in `details.field`. Nothing was minted |
| `UNAUTHORIZED` | `LAB_MINT_CREDENTIAL_REQUIRED` | The request carries no consumer credential or session that identifies you | Send your `mol_` credential in `Authorization` together with the service token |

***

## Mint the LabNFT

{% hint style="info" %}
**This is the second path: minting from your own wallet.** Your wallet sends the transaction and pays the gas, then you register the lab with `createLab` and set its name with `updateLabNftMetadata`. If you want a lab without holding ETH, use [`mintLab`](#mint-lab) instead.
{% endhint %}

Before `createLab` can attach a data room, an onchain lab (OCL) has to exist: a LabNFT minted to your wallet with its ERC-6551 account (Token Bound Account) deployed. On this path you send that transaction yourself. See [Lab Creation](../../technical-deep-dive/architecture.md#lab-creation) for the contract-level flow and [Molecule Labs](../../technical-deep-dive/onchain-lab.md) for what a Lab is.

Your wallet needs ETH for gas: testnet ETH on Base Sepolia for the [sandbox](../sandbox.md#testnet-funds), from a [Base Sepolia faucet](https://docs.base.org/base-chain/tools/network-faucets), or real ETH on Base in production.

### Contract Addresses

| Chain                  | `OnChainLabFactory`                         | `LabNFT` (proxy)                            |
| ----------------------- | -------------------------------------------- | -------------------------------------------- |
| Base Mainnet (`8453`)   | `0xECdF4f05384056507485C90aeAb0a83268760D6E` | `0x9F96027eeAFb9ad5F2b5d7043B36Ee96B2EeBE92` |
| Base Sepolia (`84532`, sandbox) | `0x66CCDDbe7d5EF968d0EFD8F6f7B2A3Ee527825DB` | `0x0FCACD29bE871688EeF853e9fBc6DCEA78343a14` |

Full deployment list, including every other OCL contract: [Contracts reference](../../references/contracts/README.md).

### Mint

Call `mintAndCreateAccount` on the factory. It mints the LabNFT to `to` and deploys the bound account in the same transaction, returning `(account, tokenId)`. The call is `payable` — read the current fee off the LabNFT's `mintFeeWei()` and send it as `value`, or the transaction reverts.

```solidity
function mintAndCreateAccount(address to) external payable returns (address account, uint256 tokenId);
```

**Example (viem):**

```javascript
import {
  createPublicClient,
  createWalletClient,
  http,
  parseAbi,
  parseEventLogs,
} from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { baseSepolia } from "viem/chains"; // use `base` + the mainnet addresses in production

const FACTORY_ADDRESS = "0x66CCDDbe7d5EF968d0EFD8F6f7B2A3Ee527825DB";
const LABNFT_ADDRESS = "0x0FCACD29bE871688EeF853e9fBc6DCEA78343a14";

const factoryAbi = parseAbi([
  "function mintAndCreateAccount(address to) external payable returns (address account, uint256 tokenId)",
]);
const labNftAbi = parseAbi([
  "function mintFeeWei() external view returns (uint256)",
  "event OclIdentityCreated(address indexed account, bytes32 indexed oclId, uint256 indexed tokenId, bytes32 salt, uint256 canonicalChainId)",
]);

const account = privateKeyToAccount(process.env.WALLET_PRIVATE_KEY);
const publicClient = createPublicClient({ chain: baseSepolia, transport: http() });
const walletClient = createWalletClient({ account, chain: baseSepolia, transport: http() });

const mintFeeWei = await publicClient.readContract({
  address: LABNFT_ADDRESS,
  abi: labNftAbi,
  functionName: "mintFeeWei",
});

const txHash = await walletClient.writeContract({
  address: FACTORY_ADDRESS,
  abi: factoryAbi,
  functionName: "mintAndCreateAccount",
  args: [account.address],
  value: mintFeeWei,
});

const receipt = await publicClient.waitForTransactionReceipt({ hash: txHash });

// The canonical oclId comes straight off the LabNFT's OclIdentityCreated
// event — no manual packing needed for the happy path.
const [identity] = parseEventLogs({
  abi: labNftAbi,
  eventName: "OclIdentityCreated",
  logs: receipt.logs.filter(
    (l) => l.address.toLowerCase() === LABNFT_ADDRESS.toLowerCase(),
  ),
});

console.log("oclId:", identity.args.oclId);
console.log("tokenId:", identity.args.tokenId.toString());
console.log("labAccountAddress:", identity.args.account);
```

`OclIdentityCreated` fires on the LabNFT contract itself (not the factory); filter receipt logs to `LABNFT_ADDRESS` before decoding. The factory's own `AccountProvisioned` event confirms the account was deployed but does not carry `oclId` as a topic.

### How `oclId` Is Derived

`identity.args.oclId` above is already the value `createLab` expects — normalize to lowercase and you're done. For reference, or to cross-check the emitted value, `oclId` is a bit-packed `bytes32`:

| Bytes    | Field     | Value                                          |
| -------- | --------- | ----------------------------------------------- |
| 1 (MSB)  | version   | `0x01`                                          |
| 1        | namespace | `0x01` (EVM)                                    |
| 10       | tokenId   | big-endian `uint80`                             |
| 20 (LSB) | account   | the ERC-6551 Token Bound Account, lowercased    |

```javascript
function computeOclId(tokenId, accountAddress) {
  const packed =
    (0x01n << 248n) |
    (0x01n << 240n) |
    (tokenId << 160n) |
    BigInt(accountAddress.toLowerCase());
  return "0x" + packed.toString(16).padStart(64, "0");
}
```

Note the chain id is **not** encoded in `oclId` — it's implied by which `LabNFT` deployment minted the token.

Once you have `oclId`, continue to [Create Lab](#create-lab) below.

***

## Create Lab

{% include "../../.gitbook/includes/api/mutation-createlab.md" %}

> **Prerequisite — the LabNFT must be minted first.** `createLab` is the second step of [minting from your own wallet](#two-ways-to-create-a-lab). It does not mint anything; it attaches a data room to an OCL that already exists onchain. See [Mint the LabNFT](#mint-the-labnft) above for the contract call and how to derive `oclId` from the result. A lab created with [`mintLab`](#mint-lab) already has its data room, so it never needs `createLab`. After `createLab`, the lab has its default name until you set one with [`updateLabNftMetadata`](#update-labnft-metadata).

> **Owner authorization required**: this mutation requires either a **self-issued** service token (see [Service Tokens](service-tokens.md#obtaining-a-token) — no need to ask anyone for one) or a valid Privy session. The caller must be the LabNFT owner (or an authorized multisig signer) for the given `oclId`.

**GraphQL Mutation:**

```graphql
mutation CreateLab($oclId: String!) {
  createLab(input: { oclId: $oclId }) {
    message
    error {
      code
      message
      requestId
      retryable
      details
    }
    lab {
      oclId
      shortname
      labAccountAddress
      labNftTokenId
    }
  }
}
```

**Prerequisites:**

1. **LabNFT Ownership**: You must own the LabNFT for the `oclId` or be an authorized signer for it
   * For individual wallets: You must be the owner
   * For multisig/Safe wallets: You must be one of the Safe owners
   * For ERC-4337 accounts: You must be an authorized account owner
2. **Authentication**: One of the following:
   * **Service Token** (recommended for automation): [issue one yourself](service-tokens.md#obtaining-a-token) by signing a message with the owner wallet
   * **Privy Token** (for user-initiated requests): Use your authenticated Privy session
3. **LabNFT Must Be Minted**: The onchain lab (LabNFT / `oclId`) must already exist onchain before registering the lab

**Authentication Options:**

**Option 1: Service Token (Recommended for Automation)**

```bash
Authorization: YOUR_CONSUMER_CREDENTIAL
X-Service-Token: YOUR_SERVICE_TOKEN
```

**Option 2: Privy Token (User-Initiated)**

```bash
Authorization: Bearer YOUR_PRIVY_TOKEN
x-wallet-address: YOUR_WALLET_ADDRESS
```

**Example Request (Service Token):**

```bash
curl -X POST https://production.graphql.api.molecule.xyz/graphql \
  -H 'Content-Type: application/json' \
  -H 'Authorization: YOUR_CONSUMER_CREDENTIAL' \
  -H 'X-Service-Token: YOUR_SERVICE_TOKEN' \
  -d '{
    "query": "mutation CreateLab($oclId: String!) { createLab(input: { oclId: $oclId }) { message error { code message requestId retryable details } lab { oclId shortname labAccountAddress labNftTokenId } } }",
    "variables": {
      "oclId": "0x0101000000000000000000000000000000000000000000000000000000000042"
    }
  }'
```

**Success Response:**

```json
{
  "data": {
    "createLab": {
      "message": "Lab created successfully",
      "error": null,
      "lab": {
        "oclId": "0x0101000000000000000000000000000000000000000000000000000000000042",
        "shortname": "apob-lab",
        "labAccountAddress": "0x1234567890123456789012345678901234567890",
        "labNftTokenId": "42"
      }
    }
  }
}
```

**Error Responses:**

`createLab` reports failures in-band: `error` is `null` on success and a full `ApiError` on failure. Branch on `error.code` (and, where documented, the `reason` key inside `error.details` — read via the tolerant [`parseDetails`](../errors.md#reading-details), since the in-band string is currently doubly encoded) — never on message text. The top-level `message` mirrors `error.message` on failure.

**Not Authenticated (No Token):**

> The `message` below is returned verbatim by the API and its "contact Molecule tech team" wording is out of date: service tokens are self-issued. Branch on `error.code` / `details.reason`, never on message text — and [issue your own token](service-tokens.md#obtaining-a-token).

```json
{
  "data": {
    "createLab": {
      "message": "Authentication required. Please provide either a service token (x-service-token header) or Privy authentication token (Authorization header + x-wallet-address header). Contact Molecule tech team to obtain a service token.",
      "error": {
        "code": "UNAUTHENTICATED",
        "message": "Authentication required. Please provide either a service token (x-service-token header) or Privy authentication token (Authorization header + x-wallet-address header). Contact Molecule tech team to obtain a service token.",
        "requestId": "8f1e4c9a-2b7d-4e10-9c3a-5d6f7a8b9c0d",
        "retryable": false,
        "details": "{\"reason\":\"NO_AUTH\"}"
      },
      "lab": null
    }
  }
}
```

**Not the LabNFT Owner (Privy user token):**

```json
{
  "data": {
    "createLab": {
      "message": "You are not allowed to perform this operation.",
      "error": {
        "code": "UNAUTHORIZED",
        "message": "You are not allowed to perform this operation.",
        "requestId": "2b9c11d0-6f3e-4a71-8d52-c4e9b0a1f7d3",
        "retryable": false,
        "details": "{\"reason\":\"UNAUTHORIZED\"}"
      },
      "lab": null
    }
  }
}
```

**Lab Already Exists:**

```json
{
  "data": {
    "createLab": {
      "message": "Project already exists",
      "error": {
        "code": "CONFLICT",
        "message": "Project already exists",
        "requestId": "5c7d2e81-9a4b-4f06-b3e8-1d0f6a2c8e94",
        "retryable": false,
        "details": "{\"reason\":\"PROJECT_CONFLICT\"}"
      },
      "lab": null
    }
  }
}
```

**How It Works:**

1. **Authentication Check**: Validates service token or Privy token
2. **Onchain Verification**: Verifies you own or are an authorized signer for the LabNFT (`oclId`)
3. **Lab Creation**: Registers the Kamu-backed lab and its data room for the `oclId`
4. **Whitelist Update**: Automatically adds your wallet address to the lab whitelist
5. **Returns Result**: Lab details if successful, error details if failed

**Use Cases:**

* **Automate Lab Creation**: Register labs programmatically after minting LabNFTs from your own wallet
* **CI/CD Integration**: Automatically set up data rooms for new research labs
* **Batch Operations**: Register multiple labs for a portfolio of onchain labs
* **User Self-Service**: Allow users to create their own lab data rooms

**Getting a service token:**

Issue it yourself — no request, no waiting. Two calls with the owner wallet:

1. `getServiceSignInMessage(walletAddress, serviceName)` — public query, returns the message to sign.
2. Sign it verbatim (EIP-191 `personal_sign`), then `generateServiceToken(serviceName, walletAddress, messageSignature)` — returns the JWT for `X-Service-Token`.

Full parameters and bounds: [Service Tokens](service-tokens.md#obtaining-a-token). Runnable: [Step 1 of Create a lab and upload a public file](../getting-started/create-lab-and-upload-file.md#step-1-get-a-service-token).

The other credential you need is the **consumer credential**, created on the **API credentials** page of the Labs app — see [Getting Started](../getting-started/README.md#a-consumer-credential).

***

## Get Single Project with Files

Retrieve complete details for a specific lab including all files. This is a **public endpoint** - no authentication required. Look up a lab by its `oclId` or, alternatively, by its human-readable `shortname` — provide exactly one.

> **🔓 Public Endpoint**: The `labWithDataRoomAndFiles` query does not require authentication. You only need a consumer credential — `Authorization: mol_<consumerId>_<secret>`, with **no `Bearer` prefix** — and no Service Token. File-level access control is handled via encryption rather than query-level authentication.

**GraphQL Query:**

```graphql
query GetProject($oclId: String!) {
  labWithDataRoomAndFiles(oclId: $oclId) {
    oclId
    shortname
    trlValue
    trlRationale
    isVerified
    dataRoom {
      id
      alias
      files {
        did
        path
        version
        contentType
        accessLevel
        description
        tags
        categories
        downloadUrl
      }
    }
  }
}
```

**Example Request:**

```bash
curl -X POST https://production.graphql.api.molecule.xyz/graphql \
  -H 'Content-Type: application/json' \
  -H 'Authorization: YOUR_CONSUMER_CREDENTIAL' \
  -d '{
    "query": "query GetProject($oclId: String!) { labWithDataRoomAndFiles(oclId: $oclId) { oclId shortname dataRoom { id files { path contentType accessLevel tags } } } }",
    "variables": {
      "oclId": "0x0101000000000000000000000000000000000000000000000000000000000042"
    }
  }'
```

> The optional CMS-enriched fields `trlValue`, `trlRationale`, and `isVerified` (see [List All Projects](browse-and-search.md#list-all-projects)) are also available on this query and are hydrated only when requested.

***

## LabNFT Metadata

### Update LabNFT Metadata

{% include "../../.gitbook/includes/api/mutation-updatelabnftmetadata.md" %}

> **Authorization**: Restricted to the OCL admin (LabNFT owner + multisig signers).

Use it to name a lab you minted from your own wallet, and to finish a [`mintLab` call that failed at `METADATA`](#when-a-step-after-the-mint-fails).

```graphql
mutation UpdateLabNftMetadata(
  $oclId: String!
  $input: UpdateLabNftMetadataInput!
) {
  updateLabNftMetadata(oclId: $oclId, input: $input) {
    oclId
    message
    error {
      code
      message
      requestId
      retryable
      details
    }
  }
}
```

### Generate LabNFT Image Upload URL

{% include "../../.gitbook/includes/api/mutation-generatelabimageuploadurl.md" %}

The public URL is patched onto the lab asynchronously by the image processor once the uploaded object lands in storage.

> **Authorization**: Restricted to the OCL admin (LabNFT owner + multisig signers).

```graphql
mutation GenerateLabImageUploadUrl($oclId: String!, $contentType: String!) {
  generateLabImageUploadUrl(oclId: $oclId, contentType: $contentType) {
    uploadUrl
    key
    expiresAt
    error {
      code
      message
      requestId
      retryable
      details
    }
  }
}
```

***

***

## Lab Members

### List Lab Members

{% include "../../.gitbook/includes/api/query-listlabmembers.md" %}

> **Public query** — only a consumer credential is required. The same data is also exposed on the public `Lab` / `LabRef.members` field.

```graphql
query ListLabMembers($oclId: String!) {
  listLabMembers(oclId: $oclId) {
    message
    members {
      walletAddress
      role
      source
      expiry
      isAgent
      grantedAt
      agent {
        displayName
        isVerified
        connectedBy
      }
    }
  }
}
```

A member with `isAgent: true` holds a role granted with the agent flag. When someone connects an AI app to the lab through Molecule ([Connect your agent](../../ai-tooling/agent-connect.md)), the app acts from its own wallet, and `agent` says which app it is:

* `displayName`: the app's name, for example `Claude`.
* `isVerified`: `true` when Molecule recognises the app. When `false`, the app chose `displayName` itself, and it may be imitating another app's name.
* `connectedBy`: the lowercased wallet of the person who connected the app. `null` while the connection is pending and after it is disconnected.

`agent` is `null` for people, and for agent wallets granted a role directly rather than connected through Molecule. `displayName` and `isVerified` stay after a disconnect for as long as the role does, because the onchain role outlives the connection. The same `agent` field is on `Lab.members` and `LabRef.members`. `listLabMembers` is cached per lab for up to five minutes, so a new connection can take that long to show there.

Failures throw: they arrive as top-level GraphQL `errors[]` entries with `errorType` set to the catalogue code (an unknown `oclId` throws `NOT_FOUND`). The response carries `"data": null` (the field is non-nullable, so the error propagates to the root) and `errors[0].path` names `listLabMembers`. On a lab with agent members, the agents are looked up whether or not the query selects `agent`, and if that lookup fails, `listLabMembers` fails with a retryable error rather than answering without them; `Lab.members` and `LabRef.members` return the members with `agent: null` instead.

***

***

## DID Linking

### Get DID Link Status

{% include "../../.gitbook/includes/api/query-getdidlinkstatus.md" %}

```graphql
query GetDidLinkStatus($oclId: String!) {
  getDidLinkStatus(oclId: $oclId) {
    message
    didLinkStatus {
      oclId
      status
      userOpHash
      txHash
      accountDid
      dataRoomDid
      linkedDidCount
      attempts
      updatedAt
    }
  }
}
```

Failures throw: they arrive as top-level GraphQL `errors[]` entries with `errorType` set to the catalogue code. The response carries `"data": null` (the field is non-nullable, so the error propagates to the root) and `errors[0].path` names `getDidLinkStatus`.

`status` is `null` before the first linking attempt. `linkedDidCount` reflects the number of active onchain DID links observed by the event indexer.

***

## Related

* [Create a lab and upload a public file](../getting-started/create-lab-and-upload-file.md) — create a lab with `mintLab` end to end
* [Files](files.md) — upload into the lab's data room
* [Roles & Permissions](../../technical-deep-dive/roles-and-permissions.md) — how members are granted roles
* [Data Anchoring (DID Linking)](../../technical-deep-dive/data/data-module.md) — what DID linking anchors

{% include "../../.gitbook/includes/support.md" %}
