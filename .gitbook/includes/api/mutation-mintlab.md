---
title: mutation-mintlab
---

Creates a lab in one call: mints its LabNft to the caller's proven wallet with gas paid by Molecule, creates the data room and applies the metadata. Requires a service token or a signed-in session; the wallet is the one that credential proves and cannot be chosen. Repeating a call with the same `idempotencyKey` and input resumes that request and never mints twice; keys are per caller. On `LAB_MINT_PENDING`, a timeout or an unexpected error, call again with the same input, never a new key.

Returns [`MintLabResult!`](../../../api-reference/types.md#mintlabresult).

| Name | Type | Description |
| --- | --- | --- |
| `input` | [`MintLabInput!`](../../../api-reference/types.md#mintlabinput) | Metadata of the new lab and the idempotency key. |
