---
description: Consumer-visible changes to the Labs API, newest first.
icon: flask
---

# Labs API release notes

Changes to the [Labs API](../api-reference/labs-api/README.md) that affect integrations. Versions not
listed shipped nothing consumer-visible.

## 16.0.0

_Released 2026-12-14_

### Added

#### Create a lab in one call with `mintLab`, with no ETH

`mintLab` mints a lab's LabNFT to your wallet with Molecule paying the gas, creates its data room and applies its name and other metadata, in one call. It is idempotent on `input.idempotencyKey`: on `LAB_MINT_PENDING`, a timeout or another retryable error, call again with the same key and input, and it never mints a second lab. Sponsored mints are capped per rolling 24 hours: 10 per person, 100 per partner credential and 500 for all callers together. `mintLab` is not available through the x402 gateway. See [Mint Lab](../api-reference/labs-api/lab-management.md#mint-lab) and [API Changelog & Migration](../api-reference/changelog.md#create-a-lab-in-one-call-with-mintlab-with-no-eth).

**Migration:** No action required. Minting from your own wallet and then calling `createLab` still works.

## 13.2.1

_Released 2026-10-28_

### Added

#### Agent Connect: connect a chat app to a Lab

Claude, ChatGPT, Codex, Grok and Cursor can connect to a Lab through `https://mcp.molecule.xyz`. The scientist approves the connection in the browser, and the app's agent then lists and reads the Lab's files and, with the Contributor role, uploads new ones. No consumer credential or service token is involved. Scientists can connect since 2026-10-30, when the Molecule app's approval page went live. See [Connect your agent](../ai-tooling/agent-connect.md) and [API Changelog & Migration](../api-reference/changelog.md#agent-connect).

## 3.0.1

_Released 2026-08-25_

### Changed

#### Assignment Agreement no longer required before data-room writes

Data-room write mutations — `initiateCreateOrUpdateFile`, `finishCreateOrUpdateFile`,
`deleteDataRoomFile`, `updateFileMetadata`, `moveEntry`, and `createAnnouncement` (see
[Files](../api-reference/labs-api/files.md)) — used to fail with `ASSIGNMENT_AGREEMENT_NOT_SIGNED`
(`FAILED_PRECONDITION`) until a lab's Assignment Agreement was signed via `signLegalAgreement`. That
gate is now disabled: these mutations succeed regardless of the agreement's sign state.
[Sign Legal Agreement and Check Legal Agreement Status](../api-reference/labs-api/legal-agreements.md)
are unchanged and remain fully functional — signing is now optional rather than a write precondition.

**Migration:** No action required. Integrations that retried after handling
`ASSIGNMENT_AGREEMENT_NOT_SIGNED` can drop that handling; it is safe to leave in place, since the
error is simply no longer emitted for this type.

## 2.0.1

_Released 2026-08-18_

### Breaking changes

#### GraphQL introspection disabled and query depth capped in production

The production endpoint no longer serves `__schema` / `__type` introspection queries — they return a validation error. `__typename` still resolves. Selection-set depth is also capped at 10 in production; a query beyond that fails at execution time with `errorType: "QueryDepthLimitReached"` rather than the usual error shape. See [API Changelog & Migration](../api-reference/changelog.md#graphql-introspection-disabled-and-query-depth-capped-in-production) for details and migration steps.

## 1.0.14

_Released 2026-08-04_

### Breaking changes

#### `isSuccess` removed (unified error contract)

Every Labs API result type lost its `isSuccess` flag, and mutation results now carry a nullable `error: ApiError` instead of the previous error type; a document that still selects `isSuccess` fails GraphQL validation. Queries throw: a failed query surfaces as a top-level GraphQL `errors[]` entry whose `errorType` is a catalogue code such as `UNAUTHENTICATED` or `NOT_FOUND`. Mutations return errors in-band, and success means `error == null`. Authentication denials, legacy error codes, service-token result fields and `InitiateFileUploadResult.method` changed alongside the envelope. The Tokenization API is unaffected and keeps its previous result envelope.

**Migration:** Drop `isSuccess` (and, except on `legalAgreementStatus`, any `error { … }` selection) from query documents and handle the top-level `errors[]` array keyed on `errorType`; on mutations select `error { code message requestId retryable details }` and branch on `error.code` instead of `message`. See [API Changelog & Migration](../api-reference/changelog.md#issuccess-removed-unified-error-contract) for the before/after examples, the `ApiError` shape, the full code table and the field-level changes.

For migrations off the removed `isSuccess` envelope, the pre-OCL naming and the `*V2`
operations, see [API Changelog & Migration](../api-reference/changelog.md).

{% include "../.gitbook/includes/support.md" %}
