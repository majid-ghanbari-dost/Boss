# Technical Challenge — مأموریت ابطال فاکتور

# Invoice Revocation — Technical Challenge

**Status:** PO policy and implementation authorization granted on 2026-12-15.  
**Product base:** `majid-ghanbari-dost/Kandoo` main at `e2e12025af62630efc6271611fc9bcc482ce0a45`.  
**Scope:** Implement actual revocation of an issued invoice as an independent, audited, store-scoped Hub operation. Do not merge without PO approval.

## Approved product rules
1. Only an `ISSUED` invoice can transition to `REVOKED`; revocation is terminal and cannot be repeated.
2. Never delete or rewrite the original invoice, its issued payload, content hash, items, display number, or issue timestamp.
3. Persist revocation reason, actor/device, timestamp, operation ID and store attribution. Actor must be derived from authenticated Hub session/device, never trusted from request payload.
4. Use the existing operation pipeline and SQLite transaction/outbox boundary. A repeated identical operation ID/request must replay idempotently; reuse with a different payload must conflict. A second distinct revoke operation against an already revoked invoice must be rejected without additional state/audit mutation.
5. Revocation does not automatically refund money, return goods, restore stock, or create a replacement invoice. Those remain independent future operations.
6. No cross-store access; all invoice lookup and persistence are store-scoped. No draft lock is required for an already issued invoice.
7. UI must collect a non-empty reason, require explicit confirmation, submit a unique operation ID, and display success only after Hub reports success. Do not claim refund or stock restoration.

## Current architecture findings
- `Invoice.Revoke()` currently only changes status and stores no audit metadata.
- `HubOperationService` has no `invoice.revoke`; `invoice.cancel` is draft-only and must remain so.
- `HubInvoiceApiEndpoints` exposes draft/item/issue but no revoke route.
- Existing `IHubStore.Execute` is the atomic operation/idempotency/operation-log/replication-outbox boundary.
- SQLite invoice table and row mapper currently need extension for revocation audit fields; issued snapshot and item immutability triggers must remain intact while permitting the single ISSUED→REVOKED terminal transition.
- Existing issue/replay and immutable-snapshot tests provide a base; revoke-specific tests are missing.

## Implementation contract
- Domain: add immutable revocation metadata to `Invoice`; validate reason length and required values; enforce ISSUED-only transition and no mutation of issued content.
- Persistence: add backward-compatible SQLite columns via `EnsureColumn`; map read/write fields; preserve store-scoped primary keys and immutable-history guarantees. Migration must work on an existing user database without reset.
- Hub operation: add `invoice.revoke` to `ExecuteDomain`; require invoice ID and reason; use authenticated request DeviceId as actor; save invoice within `IHubTransaction`; return a projection with status and audit metadata. Do not require draft lock.
- API: add authenticated `POST /v1/stores/{store_id}/invoices/{invoice_id}/revoke`; require `operation_id` and non-blank `reason`; route invoice ID into canonical operation payload; use existing `Submit` and standard operation response semantics.
- Projection: include status and revocation metadata in invoice details/list only where appropriate; do not expose internal implementation details.
- UI: replace fake local success with actual API call; require reason and confirmation; use unique operation ID; refresh details after successful response; show clear Persian messages for success, already revoked, not found, offline/server failure. Never say payment refunded or stock restored.
- Security: authenticate session, enforce store match, actor from session device, prevent cross-store IDOR, reject blank/oversized reason, preserve operation replay/conflict behavior.
- Tests: domain transition and metadata validation; immutable snapshot/items/hash; SQLite migration from pre-change schema; durable reload; API success; same-operation replay; operation-ID payload conflict; second distinct revoke rejection; cross-store isolation; authorization; invalid reason; no stock/payment mutation; transaction rollback and replication outbox entry.
- CI: run targeted Core + Hub + App tests and full solution CI; fix regressions before opening PR. Record exact commands/results and commit SHA.

## Non-goals
- Refund/payment execution.
- Inventory return/restoration.
- Replacement invoice generation/linking (unless existing domain has a safe, minimal reference contract; do not add speculative schema).
- SmartScreen.
- Broad PO-12 terminology sweep.

## Acceptance criteria
- A real issued invoice becomes `REVOKED` in persisted Hub state after a successful operation.
- The original issued payload/hash/items/display number remain byte-for-byte/value-identical.
- Audit metadata survives restart and is visible in invoice detail response.
- Operation replay is idempotent and duplicate revocation is safely rejected.
- No payment or stock side effects occur.
- Existing stores migrate without data loss.
- UI never reports success before Hub success.
- CI green; PR opened against main; no merge until PO review.


## Authorization decision added during implementation review (2026-12-15)

- Revocation is a manager-level operation. The endpoint reuses `HubLevelGuard`; owner Hub sessions map to MANAGER, while companion devices below MANAGER receive `403 INSUFFICIENT_LEVEL`.
- The API regression test verifies an ordinary OPERATOR cannot revoke and the issued invoice remains `ISSUED`. Positive revocation coverage uses a MANAGER-paired device.
- This threshold is intentionally conservative because revocation changes the legal/financial state of an issued document.
