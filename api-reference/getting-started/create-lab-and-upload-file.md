---
description: >-
  The default path: self-issue a token, create a lab with one mutation, upload
  a public file, and verify it landed. No ETH needed.
icon: file-arrow-up
---

# Create a lab and upload a public file

The default path, and the one to run first. Five steps: get a token, create the lab, finish it if it is still pending, upload the file, verify. Molecule pays the gas for the lab's mint, so your wallet needs no ETH. A public file is stored as-is — no key management, no access conditions.

> **Want the file to be confidential instead?** Steps 1–3 are identical; branch at Step 4 into [Upload an encrypted file](upload-encrypted-file.md).

{% hint style="info" %}
**Before you start:** you need the [two prerequisites](README.md#prerequisites) — a `mol_` consumer credential and a keypair — plus the [shared setup block](shared-setup.md), which defines the config constants and the `graphql()` / `assertOk()` helpers every snippet below uses. The [complete script](#complete-script) at the end of this page carries all of it inline and runs standalone. Unfamiliar with a term used here? See the [Glossary](../../references/glossary.md).
{% endhint %}

## Step 1: Get a service token

Prove control of the wallet instead of waiting on a manually issued token — the self-service path for agents, bots and CI/CD. Fetch a sign-in message, sign it as a plain wallet message (EIP-191 `personal_sign` — **not** typed data), then exchange the signature for a token. Full reference: [Service Tokens](../labs-api/service-tokens.md#obtaining-a-token).

The message carries a server-issued single-use nonce and is valid for **10 minutes**, so these two calls belong together: fetch, sign, redeem. Neither the message nor the signature can be cached or reused.

```javascript
import { privateKeyToAccount } from "viem/accounts";

const SERVICE_NAME = "tutorial-agent";

// The keypair only signs messages offline. It never sends a transaction, so it
// needs no ETH and no RPC connection.
const account = privateKeyToAccount(WALLET_PRIVATE_KEY);

// Fetch this immediately before signing: the message embeds a single-use
// nonce that expires 10 minutes after issuance, and requesting a new one
// invalidates any previous message for this wallet + service.
const signInMessage = await graphql(
  `query GetServiceSignInMessage($walletAddress: String!, $serviceName: String!) {
    getServiceSignInMessage(walletAddress: $walletAddress, serviceName: $serviceName) {
      message
      expiresAt
    }
  }`,
  { walletAddress: account.address, serviceName: SERVICE_NAME },
);

// Sign the message VERBATIM — the backend recomposes the same string from the
// stored nonce and verifies it, so re-wording, re-formatting or rebuilding it
// client-side breaks verification.
const messageSignature = await account.signMessage({
  message: signInMessage.getServiceSignInMessage.message,
});

const tokenResult = await graphql(
  `mutation GenerateServiceToken(
    $serviceName: String!
    $walletAddress: String!
    $messageSignature: String!
  ) {
    generateServiceToken(
      serviceName: $serviceName
      walletAddress: $walletAddress
      messageSignature: $messageSignature
    ) {
      token
      tokenId
      expiresAt
      message
      error { code message requestId retryable details }
    }
  }`,
  { serviceName: SERVICE_NAME, walletAddress: account.address, messageSignature },
);
assertOk(tokenResult.generateServiceToken, "generateServiceToken");
serviceToken = tokenResult.generateServiceToken.token;
```

**Expected response:**

```json
{
  "data": {
    "generateServiceToken": {
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9…",
      "tokenId": "b3f1c0de-…",
      "expiresAt": "2027-02-23T10:31:07.000Z",
      "message": "Service token generated successfully for tutorial-agent",
      "error": null
    }
  }
}
```

**If it fails:**

| `error.code` | What happened | Fix |
| ------------ | ------------- | --- |
| `UNAUTHENTICATED`, `reason: INVALID_SIGNATURE` | The signed bytes are not the message the backend recomposes — altered text, a message superseded by a later `getServiceSignInMessage` call, or a `walletAddress` that is not the address that produced the signature | Sign the most recent `message` byte-for-byte, and send the signing address as `walletAddress`. Use `personal_sign` / viem's `signMessage`, not `signTypedData` |
| `UNAUTHENTICATED`, `reason: NONCE_NOT_FOUND` | No nonce on file — never requested for this wallet + service, or already redeemed by an earlier token | Re-run the query and sign the new `message`. Retrying the same signature never works |
| `UNAUTHENTICATED`, `reason: NONCE_EXPIRED` | More than 10 minutes passed between fetching the message and redeeming it | Re-run the query and sign the new `message` |
| `VALIDATION_FAILED` | Malformed `walletAddress` | Send a checksummed or lowercase `0x`-prefixed 20-byte address |
| `INTERNAL_ERROR`, `reason: TOKEN_GENERATION_FAILED` | Bad `expiresIn` — the value is not validated before use, so a malformed or out-of-bounds one surfaces as a masked server error | Validate before sending: format is `<int><unit>`, unit one of `s m h d w M y`, between 1 hour and 2 years. Despite `retryable: true` on `INTERNAL_ERROR`, retrying will not fix it |
| HTTP `401` before GraphQL runs | Consumer credential missing or malformed | Check `Authorization` — no `Bearer` prefix. See [Authentication](../authentication.md) |

`expiresIn` defaults to **`180d`** when omitted. The returned token is **wallet-bound, not lab-bound**: it carries this wallet's identity, and authorisation is resolved per request from that wallet's onchain role on whichever lab you name.

## Step 2: Create the lab

One mutation creates the whole lab: `mintLab` mints the LabNFT to the wallet behind your service token, with Molecule paying the gas, creates the lab's data room and applies its name. Full reference: [Mint Lab](../labs-api/lab-management.md#mint-lab).

Every call carries an `idempotencyKey` that you choose. It names the one lab you mean to create: repeating a call with the same key and the same input never mints a second lab, it picks up the first one where it stopped. Generate the key once and store it before the first call, so that a script that dies half-way can finish the same lab rather than start a new one.

```javascript
import { randomUUID } from "node:crypto";

// One key per lab you mean to create. Keep it until the lab is finished:
// to finish an earlier run's lab, set IDEMPOTENCY_KEY to the key it printed.
const idempotencyKey = process.env.IDEMPOTENCY_KEY ?? randomUUID();
console.log("idempotency key:", idempotencyKey);
const labInput = {
  idempotencyKey,
  name: `Tutorial lab ${idempotencyKey.slice(0, 8)}`, // 2-100 characters; the page slug is derived from it
};

const MINT_LAB = `mutation MintLab($input: MintLabInput!) {
  mintLab(input: $input) {
    oclId
    shortname
    accountAddress
    failedStep
    error { code message requestId retryable details }
  }
}`;

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
// A spent mint limit is retryable too, but frees up only after hours. Stop
// rather than wait that long.
const MAX_WAIT_SECONDS = 60;

// Calls mintLab with the same input until the lab is finished or the answer
// is one that repeating cannot change. Never changes the key.
async function mintLabUntilDone(input, { attempts = 20 } = {}) {
  for (let attempt = 1; ; attempt++) {
    let result;
    try {
      result = (await graphql(MINT_LAB, { input })).mintLab;
    } catch (err) {
      // A dropped connection, a gateway error page or a timeout: the call may
      // still be running on the server, so repeat it with the same input.
      // Anything else thrown (a bad credential, a typo in the query) is
      // permanent, so stop at once.
      const transient =
        err instanceof TypeError || err instanceof SyntaxError || /timeout|timed out/i.test(String(err));
      if (!transient || attempt >= attempts) throw err;
      await sleep(5000);
      continue;
    }
    if (!result.error) return result;
    // `retryable: true` means the same call can still finish the lab: pending,
    // another call holding the request, a failed DATA_ROOM step, an
    // unexpected server error, the limits not being checkable.
    const { reason, retryAfterSeconds = 5 } = parseDetails(result.error.details);
    if (!result.error.retryable || retryAfterSeconds > MAX_WAIT_SECONDS || attempt >= attempts) return result;
    console.warn(`mintLab: ${reason ?? result.error.code}, calling again in ${retryAfterSeconds}s`);
    await sleep(retryAfterSeconds * 1000);
  }
}

const lab = await mintLabUntilDone(labInput);
// A failed METADATA step still leaves a usable lab, under its default name:
// see Step 3. Anything else that is not a success stops here.
if (lab.failedStep !== "METADATA") assertOk(lab, "mintLab");
// The upload-encrypted-file tutorial picks up from here with labAccountAddress.
const { oclId, accountAddress: labAccountAddress } = lab;
```

**Expected response** (the last call):

```json
{
  "data": {
    "mintLab": {
      "oclId": "0x01010000000000000000002a1234567890123456789012345678901234567890",
      "shortname": "tutorial-lab-8b0f9a52",
      "accountAddress": "0x1234567890123456789012345678901234567890",
      "failedStep": null,
      "error": null
    }
  }
}
```

`oclId` identifies the lab in every later call. `shortname` is its page slug, and `accountAddress` is the lab's ERC-6551 account (Token Bound Account). The first call often comes back pending while the mint confirms; `mintLabUntilDone` repeats it, and [Step 3](#step-3-finish-a-pending-or-unfinished-lab) shows what those answers look like.

**If it fails:**

| `error.code` | What happened | Fix |
| ------------ | ------------- | --- |
| `CONFLICT`, `reason: SHORTNAME_TAKEN`, no `failedStep` | Another lab already has the slug derived from `name`. Nothing was minted | Send another `name` with a new key |
| `CONFLICT`, `reason: LAB_MINT_IDEMPOTENCY_KEY_REUSED` | The key was used before with different input | Send the original input, or use a new key for a new lab |
| `RATE_LIMITED`, `reason: LAB_MINT_OWNER_LIMIT` | You reached your cap of sponsored labs per rolling 24 hours: 10 per person, or 100 per partner credential unless agreed otherwise | Wait `details.retryAfterSeconds`, or [mint from your own wallet](../labs-api/lab-management.md#mint-the-labnft). See [Sponsored mint limits](../labs-api/lab-management.md#sponsored-mint-limits) |
| `RATE_LIMITED`, `reason: LAB_MINT_GLOBAL_LIMIT` | All callers together reached the cap of sponsored mints | Wait `details.retryAfterSeconds` |
| `FAILED_PRECONDITION`, `reason: LAB_MINT_FEE_ABOVE_ZERO` | Sponsored mints are paused. Nothing was minted | Try again later, or mint from your own wallet |
| `UNAUTHORIZED`, `reason: LAB_MINT_CREDENTIAL_REQUIRED` | The request has a service token but no consumer credential that identifies you | Send your `mol_` credential in `Authorization` as well |
| `UNAUTHENTICATED`, `reason: NO_AUTH` | No `X-Service-Token` and no Privy session | Step 1 didn't set `serviceToken` |
| `VALIDATION_FAILED` | A field is not valid, for example a name shorter than 2 characters, or a key with spaces | Fix the field named in `details.field`. Nothing was minted |

Every reason, with what to do about it: [Error reasons](../labs-api/lab-management.md#error-reasons).

## Step 3: Finish a pending or unfinished lab

`mintLabUntilDone` above already does this. This step shows the answers it handles, so you know what you are looking at in a log.

### The lab is still being created

A mint takes some seconds to confirm onchain, and a call stops waiting before the API would time out. Until the lab is finished, the call returns `LAB_MINT_PENDING`:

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

**Call again with the same key and the same input** after `details.retryAfterSeconds`, until `error` is `null`. Do the same after a timeout or a dropped connection, when you don't know whether the call arrived. A repeat never mints a second lab: it returns the state of the first one, and finishes it where it stopped. `oclId` and `accountAddress` are set on every answer once the mint is confirmed, a pending one included.

Never switch to a new key while a lab is unfinished. A new key starts a new lab, and a lab cannot be deleted.

### A step after the mint failed

After the mint, `mintLab` creates the data room and then applies the name. If one of those steps fails, the lab already exists. The answer carries its `oclId`, names the step in `failedStep`, and gives the failure in `error`. Until the name is applied, the lab is called `Lab #<tokenId>` and its slug is `lab-<tokenId>`:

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

* **`failedStep: "DATA_ROOM"`**: call `mintLab` again with the same input. That is the only way to finish this step, and `mintLabUntilDone` does it while the error is retryable.
* **`failedStep: "METADATA"`**: call `mintLab` again with the same input, or set the name yourself with `updateLabNftMetadata`. With `reason: SHORTNAME_TAKEN`, as above, another lab took the name after your mint, so only `updateLabNftMetadata` with a different name finishes it:

```javascript
const renamed = await graphql(
  `mutation UpdateLabNftMetadata($oclId: String!, $input: UpdateLabNftMetadataInput!) {
    updateLabNftMetadata(oclId: $oclId, input: $input) {
      oclId
      error { code message requestId retryable details }
      lab { shortname }
    }
  }`,
  { oclId: lab.oclId, input: { name: `Tutorial lab ${idempotencyKey.slice(0, 13)}` } },
);
assertOk(renamed.updateLabNftMetadata, "updateLabNftMetadata");
```

Once you have finished the lab with `updateLabNftMetadata`, don't call `mintLab` again with that key: the repeat would apply the original input again, over your change. Full reference: [When a step after the mint fails](../labs-api/lab-management.md#when-a-step-after-the-mint-fails).

## Step 4: Upload the file

This section is for uploading public files, if you are interested in uploading an encrypted file, please jump to this tutorial instead [uploading an encrypted file](./upload-encrypted-file.md).

Three calls: get a presigned URL, `PUT` the bytes, finalise with metadata. Full reference: [Files](../labs-api/files.md).

{% hint style="info" %}
**Why the first call is wrapped in a retry.** Molecule runs onchain and offchain systems side by side, and the offchain side learns about onchain events through an indexer. `mintLab` returns the lab only once the API has recorded it, so the first upload normally works straight away. The [`withIndexerLagRetry`](shared-setup.md) wrapper is a safety net for labs created another way: on a lab you [minted from your own wallet](../labs-api/lab-management.md#mint-the-labnft), the file mutations can return `NOT_FOUND` for a few seconds until the indexer catches up.
{% endhint %}

```javascript
import { readFileSync } from "node:fs";
import { basename } from "node:path";

const filePath = "./research-data.csv";
const bytes = readFileSync(filePath);

// 4a. Get a presigned URL. Retried in case the lab is not indexed yet; after
// mintLab it normally is.
const initiateResult = await withIndexerLagRetry(async () => {
  const result = await graphql(
    `mutation Initiate($oclId: String!, $contentType: String!, $contentLength: Int!) {
      initiateCreateOrUpdateFile(oclId: $oclId, contentType: $contentType, contentLength: $contentLength) {
        uploadToken
        uploadUrl
        uploadUrlExpiry
        method
        headers { key value }
        error { code message requestId retryable details }
      }
    }`,
    { oclId, contentType: "text/csv", contentLength: bytes.length },
  );
  return assertOk(result.initiateCreateOrUpdateFile, "initiateCreateOrUpdateFile");
});
const { uploadToken, uploadUrl, method, headers } = initiateResult;

// 4b. PUT the bytes with EXACTLY the returned headers
const uploadHeaders = {};
headers.forEach((h) => (uploadHeaders[h.key] = h.value));
const putResponse = await fetch(uploadUrl, {
  method: method || "PUT",
  headers: uploadHeaders,
  body: bytes,
});
if (!putResponse.ok) throw new Error(`Upload failed: ${putResponse.status} ${putResponse.statusText}`);

// 4c. Finalise
const finishResult = await graphql(
  `mutation Finish(
    $oclId: String!
    $uploadToken: String!
    $path: String!
    $accessLevel: String!
    $description: String
    $tags: [String!]
    $categories: [String!]
    $contentText: String
  ) {
    finishCreateOrUpdateFile(
      oclId: $oclId
      uploadToken: $uploadToken
      path: $path
      accessLevel: $accessLevel
      description: $description
      tags: $tags
      categories: $categories
      contentText: $contentText
    ) {
      datasetId
      contentHash
      version
      message
      error { code message requestId retryable details }
    }
  }`,
  {
    oclId,
    uploadToken,
    path: basename(filePath),
    accessLevel: "PUBLIC", // DataRoomAccessLevel: PUBLIC | HOLDERS | ADMIN
    description: "Baseline assay results",
    tags: ["preliminary"],
    categories: ["raw-data"],
    contentText: "assay,replicate,value",
  },
);
assertOk(finishResult.finishCreateOrUpdateFile, "finishCreateOrUpdateFile");
const { datasetId } = finishResult.finishCreateOrUpdateFile;
```

**Expected responses:**

```json
{
  "data": {
    "initiateCreateOrUpdateFile": {
      "uploadToken": "eyJ…",
      "uploadUrl": "https://…s3….amazonaws.com/…?X-Amz-Signature=…",
      "uploadUrlExpiry": "2026-08-27T14:05:00.000Z",
      "method": "PUT",
      "headers": [{ "key": "Content-Type", "value": "text/csv" }],
      "error": null
    }
  }
}
```

The `PUT` returns HTTP `200` with an empty body. Then:

```json
{
  "data": {
    "finishCreateOrUpdateFile": {
      "datasetId": "did:odf:fed01…",
      "contentHash": "f162…",
      "version": 1,
      "message": "…",
      "error": null
    }
  }
}
```

`message` on this result is passed through from the storage layer, so its exact wording varies and is deliberately not shown here — it is **not part of the contract**. Assert on `error == null`, never on `message`.

Keep `datasetId` — it is the file's stable identifier for later reads and updates.

**If it fails:**

| Symptom | Cause | Fix |
| ------- | ----- | --- |
| `initiate` → `NOT_FOUND`, "Project 0x… does not exist" | The lab is not finished, or not indexed yet. After a `mintLab` that returned `error: null` this should not happen; on a lab you minted from your own wallet it can, for a few seconds | Check that Step 2 ended with `error: null`. Otherwise retry with backoff — `withIndexerLagRetry` above. Usually seconds; observed up to ~4 minutes under indexer backlog |
| `initiate` → `UNAUTHORIZED` | The wallet behind the token has no write role on this lab | You must be Owner or Contributor. See the [Capability Matrix](../../technical-deep-dive/roles-and-permissions.md#capability-matrix) |
| `PUT` → `403` | URL expired (~15 min), or headers altered | Re-run `initiate`; send the returned `headers` verbatim |
| `PUT` → `400`/`411` | Body wasn't sent as raw bytes | Send the buffer, not a JSON wrapper. In curl: `--data-binary` |
| `finish` → `VALIDATION_FAILED`, `details.field: "path"` | `path` contains an underscore, or both `path` and `ref` were sent | Underscores are not allowed in `path`; use `path` for a new file **or** `ref` for a new version, never both |
| `finish` → `VALIDATION_FAILED`, `reason: INVALID_TAGS_OR_CATEGORIES` | Unknown tag or category | Valid values come from the public `fileCategoriesAndTags` query |
| `finish` → `VALIDATION_FAILED`, `reason: INVALID_ACCESS_LEVEL` | Bad `accessLevel` | One of `PUBLIC`, `HOLDERS`, `ADMIN` |
| `finish` → `UPSTREAM_UNAVAILABLE`, "Path is occupied" | A file already lives at that `path` — the usual cause is re-running this tutorial against the same lab | **Not retryable despite the code**: retrying sends the identical request and fails identically. Either pick a new `path`, or send `ref` (the previous `datasetId`) instead of `path` to add a version to the existing file |

## Step 5: Verify it worked

Two checks. The first needs nothing but your consumer credential:

```javascript
// The file list can trail a finished upload by a few seconds, so poll briefly.
let verifiedLab, file;
for (let attempt = 1; attempt <= 10 && !file; attempt++) {
  if (attempt > 1) await new Promise((r) => setTimeout(r, 3000));
  const verify = await graphql(
    `query Verify($oclId: String!) {
      labWithDataRoomAndFiles(oclId: $oclId) {
        oclId
        shortname
        name
        dataRoom {
          id
          files { path contentType accessLevel version createdBy downloadUrl }
        }
      }
    }`,
    { oclId },
  );
  verifiedLab = verify.labWithDataRoomAndFiles;
  file = verifiedLab?.dataRoom.files.find((f) => f.path.endsWith(basename(filePath)));
}
if (!file) throw new Error("File not found in the data room");
console.log("Verified:", file.path, file.accessLevel, "v" + file.version);
```

Your file is in `dataRoom.files` with `accessLevel: "PUBLIC"` and `version: 1`, and `path` has a leading `/`, such as `/research-data.csv`. The list can trail a finished upload by a few seconds, which is why the check polls. Because the file is public, `downloadUrl` is a fetchable presigned URL — `fetch` it and compare the bytes to what you uploaded for an end-to-end check.

`labWithDataRoomAndFiles` comes back `null` for an unknown lab, a lab whose data room does not exist yet, or a data room that cannot be reached, so the check polls on `null` too. If it stays `null` and Step 2 may not have finished, call `mintLab` again with the same input: it returns the lab once it is finished. Like `lab`, `dataRoomFile` and `dataRoomFileVersions`, it answers `null` instead of throwing when what it looks up does not exist.

The second check is visual. The lab has a page at `${LAB_APP_URL}/labs/<shortname>`, using the `shortname` from the query above. For the lab in Step 2 that is `https://sandbox.app.molecule.xyz/labs/tutorial-lab-8b0f9a52` on the sandbox. Sign in to the sandbox Labs app to open it. If the name was never applied (a `METADATA` failure in [Step 3](#a-step-after-the-mint-failed)), the slug is still `lab-<tokenId>`. Whenever the owner renames the lab, the slug becomes the `shortname` derived from the new name. `oclId` does not work here.

## Complete script

All five steps in one file, against the sandbox. No pre-issued service token and no ETH needed.

```javascript
#!/usr/bin/env node
import { randomUUID } from "node:crypto";
import { readFileSync } from "node:fs";
import { basename } from "node:path";
import { privateKeyToAccount } from "viem/accounts";

// ---- Sandbox config — see "Running in Production" to swap ----
const GRAPHQL_URL = "https://sandbox.graphql.api.molecule.xyz/graphql";
const LAB_APP_URL = "https://sandbox.app.molecule.xyz";
const SERVICE_NAME = "tutorial-agent";

const CONSUMER_CREDENTIAL = process.env.CONSUMER_CREDENTIAL; // mol_<id>_<secret> — no "Bearer" prefix
const WALLET_PRIVATE_KEY = process.env.WALLET_PRIVATE_KEY; // signs messages only; needs no ETH
// Set IDEMPOTENCY_KEY to the key a previous run printed to finish that run's lab.
const IDEMPOTENCY_KEY = process.env.IDEMPOTENCY_KEY ?? randomUUID();

let serviceToken;

async function graphql(query, variables) {
  const headers = { "Content-Type": "application/json", Authorization: CONSUMER_CREDENTIAL };
  if (serviceToken) headers["X-Service-Token"] = serviceToken;
  const res = await fetch(GRAPHQL_URL, {
    method: "POST",
    headers,
    body: JSON.stringify({ query, variables }),
  });
  const { data, errors } = await res.json();
  if (errors) throw new Error(JSON.stringify(errors));
  return data;
}

// `details` arrives as an object (thrown queries), a JSON string (in-band), or
// a doubly-encoded JSON string (in-band today) — parse until it is not a string.
function parseDetails(details) {
  let value = details;
  for (let i = 0; i < 3 && typeof value === "string"; i++) {
    try {
      value = JSON.parse(value);
    } catch {
      break;
    }
  }
  return value && typeof value === "object" ? value : {};
}

function assertOk(result, op) {
  if (result.error) {
    const { code, message, requestId } = result.error;
    const { reason } = parseDetails(result.error.details);
    throw new Error(
      `${op} failed: ${code}${reason ? `/${reason}` : ""}: ${message} (requestId ${requestId})`,
    );
  }
  return result;
}

// A lab's first write can return NOT_FOUND for a few seconds while the indexer
// catches up. After mintLab it normally doesn't; the retry is a safety net.
async function withIndexerLagRetry(
  fn,
  { codes = ["NOT_FOUND"], attempts = 12, baseMs = 2000, capMs = 30000 } = {},
) {
  const laggy = new RegExp(codes.join("|"));
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (!laggy.test(String(err)) || i === attempts - 1) throw err;
      const delay = Math.min(baseMs * 2 ** i, capMs); // 2s, 4s, 8s, 16s, then 30s
      console.warn(`indexer not caught up (attempt ${i + 1}/${attempts}); retrying in ${delay / 1000}s`);
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}

const MINT_LAB = `mutation MintLab($input: MintLabInput!) {
  mintLab(input: $input) {
    oclId
    shortname
    accountAddress
    failedStep
    error { code message requestId retryable details }
  }
}`;

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
// A spent mint limit is retryable too, but frees up only after hours. Stop
// rather than wait that long.
const MAX_WAIT_SECONDS = 60;

// Calls mintLab with the same input until the lab is finished or the answer
// is one that repeating cannot change. Never changes the key.
async function mintLabUntilDone(input, { attempts = 20 } = {}) {
  for (let attempt = 1; ; attempt++) {
    let result;
    try {
      result = (await graphql(MINT_LAB, { input })).mintLab;
    } catch (err) {
      // A dropped connection, a gateway error page or a timeout: the call may
      // still be running on the server, so repeat it with the same input.
      // Anything else thrown (a bad credential, a typo in the query) is
      // permanent, so stop at once.
      const transient =
        err instanceof TypeError || err instanceof SyntaxError || /timeout|timed out/i.test(String(err));
      if (!transient || attempt >= attempts) throw err;
      await sleep(5000);
      continue;
    }
    if (!result.error) return result;
    // `retryable: true` means the same call can still finish the lab: pending,
    // another call holding the request, a failed DATA_ROOM step, an
    // unexpected server error, the limits not being checkable.
    const { reason, retryAfterSeconds = 5 } = parseDetails(result.error.details);
    if (!result.error.retryable || retryAfterSeconds > MAX_WAIT_SECONDS || attempt >= attempts) return result;
    console.warn(`mintLab: ${reason ?? result.error.code}, calling again in ${retryAfterSeconds}s`);
    await sleep(retryAfterSeconds * 1000);
  }
}

async function main() {
  const filePath = process.argv[2];
  if (!filePath) throw new Error("Usage: node create-lab-and-upload-file.js <file-to-upload>");

  const account = privateKeyToAccount(WALLET_PRIVATE_KEY);

  // ---- Step 1: service token ----
  // Fetch → sign → redeem, back to back: the message holds a single-use nonce
  // that expires 10 minutes after issuance.
  const signInMessage = await graphql(
    `query GetServiceSignInMessage($walletAddress: String!, $serviceName: String!) {
      getServiceSignInMessage(walletAddress: $walletAddress, serviceName: $serviceName) { message expiresAt }
    }`,
    { walletAddress: account.address, serviceName: SERVICE_NAME },
  );
  const messageSignature = await account.signMessage({
    message: signInMessage.getServiceSignInMessage.message,
  });
  const tokenResult = await graphql(
    `mutation GenerateServiceToken($serviceName: String!, $walletAddress: String!, $messageSignature: String!) {
      generateServiceToken(serviceName: $serviceName, walletAddress: $walletAddress, messageSignature: $messageSignature) {
        token
        error { code message requestId retryable details }
      }
    }`,
    { serviceName: SERVICE_NAME, walletAddress: account.address, messageSignature },
  );
  assertOk(tokenResult.generateServiceToken, "generateServiceToken");
  serviceToken = tokenResult.generateServiceToken.token;
  console.log("1/5 Got service token");

  // ---- Steps 2 & 3: create the lab, repeating the call until it is finished ----
  // The name is derived from the key, so a re-run with the same key sends the
  // same input.
  console.log("2/5 Creating the lab — idempotency key:", IDEMPOTENCY_KEY);
  const lab = await mintLabUntilDone({
    idempotencyKey: IDEMPOTENCY_KEY,
    name: `Tutorial lab ${IDEMPOTENCY_KEY.slice(0, 8)}`,
  });
  if (lab.failedStep === "METADATA") {
    // The lab exists under its default name. Name it with updateLabNftMetadata.
    console.warn(`3/5 Lab ${lab.oclId} exists, but its name was not applied: ${lab.error.code}`);
  } else {
    assertOk(lab, "mintLab");
    console.log("3/5 Lab created — oclId:", lab.oclId, "account:", lab.accountAddress);
  }
  const { oclId } = lab;

  // ---- Step 4: upload the file ----
  const bytes = readFileSync(filePath);
  const { uploadToken, uploadUrl, method, headers } = await withIndexerLagRetry(async () => {
    const result = await graphql(
      `mutation Initiate($oclId: String!, $contentType: String!, $contentLength: Int!) {
        initiateCreateOrUpdateFile(oclId: $oclId, contentType: $contentType, contentLength: $contentLength) {
          uploadToken uploadUrl method headers { key value }
          error { code message requestId retryable details }
        }
      }`,
      { oclId, contentType: "application/octet-stream", contentLength: bytes.length },
    );
    return assertOk(result.initiateCreateOrUpdateFile, "initiateCreateOrUpdateFile");
  });

  const uploadHeaders = {};
  headers.forEach((h) => (uploadHeaders[h.key] = h.value));
  const putResponse = await fetch(uploadUrl, {
    method: method || "PUT",
    headers: uploadHeaders,
    body: bytes,
  });
  if (!putResponse.ok) throw new Error(`Upload failed: ${putResponse.status} ${putResponse.statusText}`);

  const finishResult = await graphql(
    `mutation Finish($oclId: String!, $uploadToken: String!, $path: String!, $accessLevel: String!) {
      finishCreateOrUpdateFile(oclId: $oclId, uploadToken: $uploadToken, path: $path, accessLevel: $accessLevel) {
        datasetId version
        error { code message requestId retryable details }
      }
    }`,
    {
      oclId,
      uploadToken,
      path: basename(filePath),
      accessLevel: "PUBLIC",
    },
  );
  assertOk(finishResult.finishCreateOrUpdateFile, "finishCreateOrUpdateFile");
  const { datasetId } = finishResult.finishCreateOrUpdateFile;
  console.log("4/5 Uploaded — datasetId:", datasetId);

  // ---- Step 5: verify ----
  // The file list can trail a finished upload by a few seconds, so poll briefly.
  let found, file;
  for (let attempt = 1; attempt <= 10 && !file; attempt++) {
    if (attempt > 1) await sleep(3000);
    const verify = await graphql(
      `query Verify($oclId: String!) {
        labWithDataRoomAndFiles(oclId: $oclId) {
          shortname
          dataRoom { files { path accessLevel version } }
        }
      }`,
      { oclId },
    );
    // Null can also mean the data room could not be reached for a moment: poll on.
    found = verify.labWithDataRoomAndFiles;
    file = found?.dataRoom.files.find((f) => f.path.endsWith(basename(filePath)));
  }
  if (!found) throw new Error("Lab or data room not reachable; try the verify query again later");
  if (!file) throw new Error("File not found in the data room");
  console.log("5/5 Verified:", file.path, file.accessLevel, "v" + file.version);
  console.log("Lab page:", `${LAB_APP_URL}/labs/${found.shortname}`);
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

**Usage:**

```bash
WALLET_PRIVATE_KEY="0x..." \
CONSUMER_CREDENTIAL="mol_your-consumer-id_your-secret" \
node create-lab-and-upload-file.js ./research-data.csv
```

If a run stops before the lab is finished, run it again with `IDEMPOTENCY_KEY` set to the key it printed in step 2. It finishes the same lab instead of creating a new one.

***

## Next

| | |
| --- | --- |
| Make the next file confidential | [Upload an encrypted file](upload-encrypted-file.md) |
| Let another wallet write into this lab | [Roles & Permissions](../../technical-deep-dive/roles-and-permissions.md#onchain-interface) |
| Run it against mainnet | [Running in Production](README.md#running-in-production) |
| Per-operation reference | [Files](../labs-api/files.md) · [Lab Management](../labs-api/lab-management.md) |

{% include "../../.gitbook/includes/support.md" %}
