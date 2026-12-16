# LIVE HANDOFF — مأموریت ابطال فاکتور

> این سند فقط سوابق مأموریت ابطال فاکتور را نگه می‌دارد. سایر مأموریت‌های اجرایی در این آرشیو وارد نشده‌اند.

## 2026-12-15 02:14 +03:30 — GitHub status reconciliation and invoice revocation gate

- Product main HEAD directly verified: e2e12025af62630efc6271611fc9bcc482ce0a45 (M-042 documentation/status refresh). This is not a new product-code release.
- Product-code baseline of the current main-latest Windows release remains PR #169 merge commit 16bff5090c58ef882304485cd7a1408420872de0. Setup asset: 92,576,123 bytes; recorded EXE SHA-256 b128a5c23e859016ba4ae92185647894f62c069629929f6c5ac047fbaa65e54f; version 1.1.0.1921. This recorded hash is for the #169 build and has not been independently tied to the later docs-only main HEAD.
- Latest release asset listing also contains Android APK (43,970,817 bytes); presence alone does not establish real-device acceptance or exact approved-commit identity.
- Direct API inventory: 8 open PRs (#165, #159, #146, #143, #141, #129, #127, #88). Several are stale or superseded; open PR count is not progress. #165 superseded by #169; #159 previously PO-accepted. Preserve prior per-PR triage; do not merge/port stale branches wholesale.
- PO-06 and PO-01 are CLOSED by direct PO confirmation. Windows startup is CLOSED by PO confirmation and merged #169. SmartScreen remains PO-owned.
- Invoice void is not a real revocation: current UI only displays a status/intention message. Frozen D10 requires issued invoices to remain immutable and permits terminal REVOKED or SUPERSEDED + replacement; inventory is append-only; each mutation carries operation_id and device_id. invoice.cancel is draft cancellation only and must not be reused for issued invoice revocation.
- Recommended but NOT YET PO-approved policy: a separate audited/idempotent issued-invoice revocation operation; preserve original invoice/snapshot; record reason, actor, time, operation/device attribution; do not automatically refund money or restore inventory; replacement invoice is separate and linked to original.
- No product code, branch, or PR has been created for revocation. Await explicit PO policy approval; then prepare a focused Technical Challenge and obtain separate implementation approval before coding. No merge without PO approval.
- Continue inspecting current-main domain/API/store persistence contracts without code changes. Keep PO-12 terminology implementation separately gated; do not bundle it into revocation.
- This checkpoint supersedes older statements that PO-06 remains active and updates the recorded product main baseline from 5dc49c0 to e2e12025.

**Current status:** main e2e12025; #169 delivery/startup closed; PO-06/PO-01 closed; PO-12 implementation gate pending; invoice-revocation policy awaiting explicit PO approval.

## 2026-12-15 — Invoice revocation architecture inspection (current main; read-only)

Direct source inspection on product main e2e12025:
- Core aggregate already exposes Invoice.Revoke(), but it only checks Status == Issued and sets Status = Revoked. It does not accept or persist a reason, actor, timestamp, or operation attribution.
- HubOperationService.ExecuteDomain currently supports invoice.draft_create, invoice.item_add, invoice.issue, and invoice.cancel. There is no invoice.revoke operation. The existing Cancel() requires an active owned draft lock, retires the draft, releases the lock, and is therefore strictly pre-issue cancellation.
- HubInvoiceApiEndpoints maps draft/item/issue endpoints; no issued-invoice revoke endpoint is currently mapped.
- IHubTransaction already supports GetInvoice/SaveInvoice; IHubStore.Execute is documented and implemented as the durable idempotency/atomicity boundary: it validates store/device/operation identity, checks replay/conflict, runs the domain callback, appends the operation record and replication outbox entry, then commits in one SQLite transaction. This is the natural existing seam for a new invoice.revoke operation, subject to verifying authorization and replication contracts.
- Invoice projection includes status, issued payload and issued_content_sha256; the aggregate method does not alter the issued snapshot or hash. A revoke operation should preserve and test that invariant.
- Current API tests cover issue replay and immutable issued snapshot/items; no revoke API/idempotency/audit tests were found in the inspected ApiFirstInvoiceTests and InvoiceTests.
- Existing D10 frozen rules support a separate terminal transition, immutable issued content, append-only inventory, store-scoped idempotency, and device attribution. No need to invent a new persistence architecture, but audit metadata and API/UI wiring are missing.

### Technical conclusion (not implementation authorization)
A real revoke is feasible using the existing Hub operation transaction and replication outbox. The smallest safe scope is not merely calling Invoice.Revoke(): it must define and persist revocation metadata, expose an authenticated store-scoped API operation, project the new state, connect the UI, preserve the original snapshot, and test replay/conflict, duplicate revocation, cross-store isolation, offline/retry behavior, and replication. Refund and inventory restoration remain independent, unless PO explicitly changes that policy. No product files changed and no branch/PR was created.


## 2026-12-15 — Invoice revocation implementation started (PO-approved)

- PO explicitly approved the permanent policy and instructed implementation. Technical Challenge published: challenges/INVOICE-REVOCATION.md (commit 10413923d240ea67f07f0eb1b247185980f29a76).
- Product branch: feature/invoice-revocation-audited, based directly on main e2e12025af62630efc6271611fc9bcc482ce0a45.
- Draft PR #170 opened: https://github.com/majid-ghanbari-dost/Kandoo/pull/170. Current branch head f52bb14968efc40897a1d144247a61da1b7182b5; 8 files changed, 342 additions / 43 deletions at initial PR snapshot (branch has since received an additional retry-idempotency commit). Do not merge; PO review required.
- Implemented: domain audit metadata (reason/time/device/operation), SQLite backward-compatible column migration and hydration, atomic Hub invoice.revoke operation, authenticated POST route, status/error mapping, invoice-list audit fields, UI reason prompt + confirmation + success-only Hub call, stable per-invoice operation ID for retry replay, and API integration test for audit persistence/replay/duplicate rejection/immutable snapshot/items/no inventory mutation/cross-store denial.
- Important persistence safeguard: SaveInvoice no longer deletes/reinserts invoice_items for ISSUED/REVOKED/SUPERSEDED invoices; terminal transition updates status/audit columns only. Original issued payload/hash/display number/items remain unchanged.
- Refund and stock return remain NOT_PERFORMED and separate operations. No payment/inventory mutation is implemented.
- CI was observed queued/in progress on the initial PR head; latest branch head checks have not yet been confirmed. Do not mark implementation complete until CI is green and code review/static inspection is complete.
- Next: inspect latest Actions results; fix compile/test failures; add missing coverage if needed; verify migration against an existing pre-revocation database; inspect replication outbox semantics; then move PR from draft only when ready. No merge without PO approval.

**Status:** implementation in progress on PR #170; CI pending; no merge; Windows runtime acceptance still pending after a tested installer build.


## 2026-12-15 02:22 +03:30 — PR #170 verification refinements

- Latest product branch head: f4c17f88d93ea86b5e0986d401edf9f77135d705.
- Added explicit same-operation-ID/different-payload conflict coverage. Corrected the expected operation-log behavior: a distinct rejected duplicate attempt is itself retained as an immutable rejected operation/outbox entry, while invoice audit state remains unchanged. Exact replay does not add a second operation record.
- Updated SQLite migration comment and confirmed the invoice row mapper (not the draft-lock mapper) receives the four new revocation fields.
- Stable per-invoice operation ID is used by the app so a retry after a lost response replays the original successful result instead of submitting a second revoke attempt.
- Latest CI workflow run for this branch is queued/pending at checkpoint (run 49413261135); prior head runs are pending/in progress. No green result yet.
- PR #170 remains draft and unmerged. Do not mark complete until latest-head CI is green and full review passes.


## 2026-12-15 02:24 +03:30 — First CI compile feedback and fixes

- Inspected failed Windows Build job from initial PR head 5d888f3 (run 49413047846). It exposed three compile errors: test referenced SqliteHubStore.GetInventoryEvents() which did not exist; ManagementAccountingTests still called the former no-argument Invoice.Revoke(); and the new test expected direct inventory read access.
- Fixed by adding a short transaction-backed public inventory-ledger read accessor to SqliteHubStore for integrity assertions, and updating the accounting fixture to call the audited Revoke(reason, device, operationId, timestamp) contract.
- Latest PR head is 88202b7da112d1e44dd6d9ffebf06e9f15cc0e08. New CI runs 49413408914/49413412500/49413412627 are queued or in progress; latest result not yet known. Older failed run is superseded and must not be used as current verdict.
- PR #170 remains draft and unmerged. Continue until latest-head Build + Core/Hub/App tests pass.


## 2026-12-15 02:31 +03:30 — Restore regression found and corrected on PR #170

- Verified PR #170 head 88202b7da112d1e44dd6d9ffebf06e9f15cc0e08 and CI run 49413412500. Windows Build passed; Linux and Windows test jobs both failed in the pre-existing cloud restore round-trip test C12_PopulatedHubCloudExportFreshHubRoundTripPreservesHashAndContinuesAtNextSequence with RESTORED expected / CONSISTENCY_MISMATCH actual. Core tests passed (150/150); Cloud tests passed 58/59. Hub tests were skipped after Cloud failure. Windows app build reached screenshot capture; a separate App workflow was still in progress.
- Root cause isolated in the PR change: SaveInvoice had been changed to skip all invoice_items writes for terminal invoices to protect issued rows. Restore imports terminal ISSUED invoices into a fresh database through the same SaveInvoice method, so their item rows were never inserted; the restore state hash then mismatched.
- Fixed on product branch in commit 62a0b348fbcdbb7852c6682fc4188696209e1e9b: terminal invoice items are now inserted once when restoring into a fresh DB (no existing item rows), while already-present terminal rows remain immutable on subsequent status/audit updates. Non-terminal invoices retain the previous replace behavior.
- This is a genuine regression fix, not a test suppression. Awaiting CI on the new head; do not mark complete until C12, Hub, App, Windows build/publish and remaining checks are green. PR #170 remains draft and unmerged; no PO merge approval has been requested or assumed.


## 2026-12-15 02:36 +03:30 — Preserve revocation audit through backup/restore

- Follow-up review found a second restore-integrity requirement: HubInvoiceRestore previously projected only legacy invoice fields. Without extending that DTO, a revoked invoice's audit metadata would be omitted from backup/restore even after the terminal-item insertion fix.
- Product commit f08fc6f163135731e4da618a7db82918c3075b58 extends HubInvoiceRestore mapping and ToInvoice hydration with revoked_at, reason, actor device and operation ID. Null audit fields are omitted with JsonIgnore so legacy non-revoked restore projections/canonical hashes remain byte-compatible.
- Product commit 45249534a3ce26d2f20cd3a36943145df5559fbd adds a regression assertion that the revoked invoice audit metadata survives HubInvoiceRestore FromInvoice/ToInvoice round-trip.
- Latest expected branch head is 45249534a3ce26d2f20cd3a36943145df5559fbd; CI for prior fix head 62a0b348fbcdbb7852c6682fc4188696209e1e9b was queued at last check and is superseded by this newer head. Await latest-head CI. PR #170 remains draft/unmerged.


## 2026-12-15 02:45 +03:30 — Latest-head CI milestone and remaining acceptance gaps

- Product head remains 45249534a3ce26d2f20cd3a36943145df5559fbd; PR #170 remains open/draft/unmerged.
- CI run 49415737357 on this exact head: Windows Build SUCCESS; Linux Build + Core/Cloud/Hub/Capture/Holoo test chain SUCCESS; Render design boards SUCCESS; Design evidence all screens SUCCESS. Additional Windows Hub publish/C-14/C-22 smoke and Windows tests jobs have started and are still in progress at this checkpoint.
- App workflow 49415737384 remains in progress at MAUI workload installation; app tests, Windows self-contained publish and Android builds are not yet confirmed.
- Code review found two explicit acceptance items still needing direct coverage before completion: migration test against a real pre-revocation SQLite schema (current runtime migration adds missing columns transactionally, but no dedicated old-schema test was found); and an authorization test for invoice revocation. Current endpoint authenticates and enforces store/session/device binding; role-level policy is not yet explicitly defined in the challenge, so do not silently invent a role restriction. Resolve authorization coverage within the already approved security requirement.
- Continue polling current workflow jobs, then add focused legacy-schema migration and authorization tests as appropriate. Do not mark done until all required CI, publish/smoke checks and evidence are green. No merge without PO approval.


## 2026-12-15 02:53 +03:30 — Authorization and legacy-schema acceptance tests added

- Security review resolved the open authorization threshold conservatively: revocation of an issued financial document now requires MANAGER level or above (Hub owner sessions are treated as MANAGER by existing HubLevelGuard). Authenticated SELLER/OPERATOR sessions receive 403 INSUFFICIENT_LEVEL; the invoice remains ISSUED.
- Product commit d2468942cf12f929bf8064e1adcc83c02a2c9180 adds the manager-level guard to the revoke endpoint.
- Product commit 562f481c43bbbc3332144c93b5daa8303e68b02b updates the positive revoke integration test to use a MANAGER-paired device.
- Product commit 30b9bb7ad17df2018017dd87b3cd4ba44da9833d adds a negative API test proving an ordinary paired OPERATOR cannot revoke and cannot change invoice state.
- Product commit 3383a7eca43a6e026a3ffc9c08365106e23edf6c adds an old-schema migration test; commit 4680e5a60ddc0792ae2ab64c20e8e601e7eeb5d3 strengthens it to migrate an existing ISSUED invoice and assert display number, issued payload/hash, status and legacy row survive while all four audit columns are added.
- These commits supersede the earlier green Linux test result; latest-head CI must run again. Prior run 49415737357 had Windows Build, Linux build/test chain, and design evidence all green, while Windows Hub smoke/test jobs remained in progress. App workflow 49415737384 remained at MAUI workload installation.
- Latest expected product head 4680e5a60ddc0792ae2ab64c20e8e601e7eeb5d. PR #170 remains draft/open/unmerged. Re-run all CI and inspect failures before calling this done.


## 2026-12-15 03:02 +03:30 — PR #170 latest-head CI and Windows evidence checkpoint

- Product PR #170 remains OPEN, DRAFT, unmerged; exact head verified as `4680e5a60ddc0792ae2ab64c20e8e601e7eeb5d3` (25 commits; 11 files changed). No merge was performed or requested.
- CI run `49417523142` targets that exact head and is currently `pending`; GitHub returned no jobs yet. Its head SHA matches the PR head.
- App workflow run `49417514350` targets the same exact head and has a single job `App tests + Windows + Android` currently `in_progress`; no final conclusion yet.
- Prior exact-head run `49415737357` has now completed Windows Build SUCCESS, Linux Build + Core/Cloud/Hub/Capture/Holoo test chain SUCCESS, design board render SUCCESS, all-screen design evidence SUCCESS, Hub publish/C-14/C-22 smoke SUCCESS, and Windows tests SUCCESS. Its Windows app/screenshots job is still in progress at step 11 (capture window-chrome screens); later screenshot/upload and Windows app publish steps are pending. This run predates the final manager-authorization and strengthened legacy migration test commits, so it is supporting evidence only, not the latest-head verdict.
- Prior App workflow run `49415737384` completed SUCCESS for its combined App tests + Windows + Android job, but it too predates the latest commits and is not the final exact-head verdict.
- Current implementation scope remains audited issued-invoice revocation, MANAGER+ authorization, replay/idempotency, immutable issued content, backup/restore audit preservation, legacy SQLite migration, and explicit no-refund/no-inventory-return behavior.
- Next actions: poll latest-head CI and App workflow; finish/inspect Windows screenshots and publish artifacts; fix any failures; then verify the actual Windows installer pipeline and update this handoff again. PR stays draft and unmerged pending PO review. SmartScreen remains PO-owned and excluded.


## 2026-12-15 03:08 +03:30 — Security guard placement defect found and fixed

- Independent line-by-line PR patch review found the MANAGER-level guard had been inserted in the invoice item-add endpoint instead of the issued-invoice revoke endpoint. This would have blocked ordinary operators from adding draft items while leaving the revoke endpoint insufficiently restricted. Treat this as a release-blocking defect.
- Corrected in product commit `3df0cbdb37ca6e834419838e086cc909d1b46662`: removed the misplaced guard from `POST .../invoices/{invoice_id}/items` and placed it immediately after authentication in `POST .../invoices/{invoice_id}/revoke`. The existing operator-denial integration test should now exercise the intended route; ordinary operator item-add behavior is restored.
- PR #170 remains open/Draft/unmerged. Latest head at this checkpoint: `3df0cbdb37ca6e834419838e086cc909d1b46662`.
- All CI results previously reported are now superseded by this correction. New CI must verify both manager success and operator 403 denial on the exact new head, as well as ordinary invoice item creation.
- Latest-head CI run 49417523142 had been pending with no jobs; App workflow 49417514350 was installing MAUI workloads. Prior app workflow run 49415737384 passed but predates this fix. Prior CI run 49415737357 passed its Windows/Linux test chain and build/smokes, while Windows screenshot/publish job was still in progress; these are not final-head evidence.
- Continue polling new CI/App workflows and update this handoff after every material change. No merge without PO approval; SmartScreen remains PO-owned.

## 2026-12-15 03:16 +03:30 — Failed CI diagnosis and migration-test correction

- Inspected failed CI run 49417504337 on earlier product head 4680e5a. Windows and Linux Hub test jobs exposed widespread HTTP 403 failures; the cause was the misplaced MANAGER guard on invoice item-add (corrected in 3df0cbdb37ca6e834419838e086cc909d1b46662). The operator-denial test also returned OK on that bad head because the revoke endpoint had no guard. The C-98 smoke failed at invoice issue with 403, consistent with the misplaced guard breaking normal operator invoice flow.
- The same run found a separate migration-test defect: the test opened the old database and called GetInvoice, but SqliteHubTransaction applies schema DDL inside its transaction; a read-only transaction is rolled back on dispose. The test therefore observed no durable columns. Corrected in product commit 3844d7c8015b81166afa3367e31d50da29d1db50 by performing a normal SaveInvoice write after loading the existing issued invoice, committing the migration, then checking all four columns and preserved legacy values. This tests the real durable migration boundary without changing production transaction semantics.
- Product head now 3844d7c8015b81166afa3367e31d50da29d1db50; PR #170 remains open/Draft/unmerged. The earlier failed CI is superseded; exact-head CI must rerun the operator/manager, ordinary invoice flow, C-98 smoke, and durable legacy migration tests.
- CI run 49418937594 was in progress at last poll (jobs queued after path detection); duplicate CI run 49418947765 and App run 49418947757 were pending. Continue polling all workflows against current head; Windows installer/publish evidence is still outstanding.
- No merge without PO approval. SmartScreen remains PO-owned and excluded.

## 2026-12-15 03:24 +03:30 — Ensure Hub changes rebuild the actual Windows installer

- Further inspection of CI path filtering found a delivery gap: scripts/Get-CiChangeSet.ps1 explicitly says the installer embeds both app and Hub, but its installer trigger only considered src/Kandoo.App, packaging, scripts and workflow paths. A Hub-only product change (including this invoice revocation feature) would run tests but skip the installer, leaving the delivered Setup.exe without the new Hub endpoint.
- Fixed in product commit c00c89bd48d89be03c0663761f40c270574c1363: include src/Kandoo.Hub/ in the installer-trigger path filter and update its explanatory comment. This is necessary to ensure the actual Setup.exe packages the changed Hub.
- Product branch head at checkpoint: c00c89bd48d89be03c0663761f40c270574c1363. PR #170 remains open/Draft/unmerged.
- CI run 49419056420 on the prior head 3844d7c was progressing through build/test jobs; its installer lane would have been skipped under the old path filter. New runs must confirm Changed paths reports installer=true and that the Windows app + Installer + Installer smoke jobs actually execute.
- The earlier CI failures from head 4680e5a were diagnosed: misplaced MANAGER guard (fixed in 3df0cbdb37ca6e834419838e086cc909d1b46662) and non-committed migration test (fixed in 3844d7c8015b81166afa3367e31d50da29d1db50). Latest exact-head CI remains pending after the successive fixes.
- Keep PR Draft and unmerged; PO approval is still required. SmartScreen remains PO-owned and excluded.

## 2026-12-15 03:27 +03:30 — Installer lane trigger verified on latest PR head

- Latest product head remains c00c89bd48d89be03c0663761f40c270574c1363; PR #170 remains Draft/open/unmerged.
- Changed-path job 152115026757 completed SUCCESS on CI run 49419228108. Its actual log lists all 12 changed files, including src/Kandoo.Hub, and confirms `CI_FLAGS build=true installer=true`. This verifies the path-filter correction: the Windows app + real Inno Setup installer + installer smoke lanes will now run for the Hub revocation change.
- Downstream jobs Build (Windows), Build/test (Linux), design render and design evidence are queued. Latest App workflow 49419235597 is still pending with no jobs. No latest-head test verdict yet.
- Keep polling exact-head runs. Do not mark the feature complete until the manager/operator tests, legacy migration, full test chains, Windows installer build and installer smoke are green. No merge without PO approval.

## 2026-12-15 03:34 +03:30 — Hub migration test failure isolated and corrected

- CI run 49419228108 on head c00c89bd48d89be03c0663761f40c270574c1363: Windows Build SUCCESS; Hub publish + C-14/C-22 smoke SUCCESS; design board render and all-screen evidence SUCCESS. Linux build/tests failed only one Hub test; Core 150/150 and Cloud 59/59 passed, Hub 156/157 passed.
- Exact failing test: ExistingPreRevocationDatabaseMigratesAuditColumnsWithoutResetOrDataLoss. It attempted `SaveInvoice(invoice)` merely to commit the migration, but production correctly rejects rewriting an issued invoice with ISSUED_INVOICE_IMMUTABLE. The production immutability rule is correct; the test was wrong.
- Corrected in product commit 3666a62df468ede02b05e7417f82e16b3604b5b6: after reading and verifying the legacy issued invoice, commit the migration through an unrelated legitimate `SaveProduct` write, then inspect the four audit columns. This preserves issued invoice immutability and tests durable migration. No production behavior weakened.
- PR #170 remains OPEN/DRAFT/UNMERGED. New head: 3666a62df468ede02b05e7417f82e16b3604b5b6. The failed CI run targets prior head c00c89b and is superseded by this test-only correction.
- At checkpoint, Windows test job and Windows app/screenshots job were still running on c00c89b. App workflow 49419235597 and overlapping CI runs 49419235625 were still running on c00c89b. Their results are not the verdict for new head 3666a62. Poll newly triggered exact-head workflows, inspect Windows publish/screenshots, and ensure the Installer + Installer smoke lanes run after the latest commit.
- No merge without PO approval. SmartScreen remains PO-owned and excluded.

## 2026-12-15 03:36 +03:30 — Latest-head CI rerun confirmed

- Latest product head: 3666a62df468ede02b05e7417f82e16b3604b5b6. PR #170 remains open/Draft/unmerged.
- New CI run 49420332784 has completed Changed paths SUCCESS. Its job log confirms 12 changed files and `CI_FLAGS build=true installer=true`; Windows app/installer lanes are therefore expected to run in this exact-head CI. Build (Windows), Linux build/test, design render and design evidence jobs are queued.
- New CI run 49420340735 and App run 49420340759 were pending with no jobs at this poll; continue polling. Previous CI run 49419228108 exposed one test-only issue (attempt to SaveInvoice on an immutable issued invoice) and is superseded by commit 3666a62, which commits the schema migration using an unrelated SaveProduct write.
- Prior evidence on c00c89b remains supporting only: Windows Build SUCCESS; Hub publish/C-14/C-22 smoke SUCCESS; design render/evidence SUCCESS; Core 150/150 and Cloud 59/59 passed; Hub 156/157 with the one migration test failure now corrected. Windows tests and app/screenshots were still running on that superseded head.
- Required acceptance still pending on exact latest head: all Hub tests including manager-only revoke/operator 403 and legacy DB migration; Windows full tests; app publish/screenshots; real Setup.exe build and installer smoke. No merge without PO approval. SmartScreen remains PO-owned.

## 2026-12-15 10:34 +03:30 — Latest-head invoice revocation CI and deliverable evidence GREEN

- Verified exact product head 3666a62df468ede02b05e7417f82e16b3604b5b6; PR #170 remains OPEN, DRAFT, UNMERGED. CI run 49420340735 and App run 49420340759 both completed SUCCESS on this exact head.
- CI jobs all SUCCESS: Changed paths; Windows Build; Linux Build + tests; Windows tests; Hub publish + C-14/C-22 smokes; Windows app and screenshots; design render; all-screen design evidence; actual Installer build; Installer smoke. Stage-2 evidence captures were SKIPPED (not required by this workflow).
- Windows test logs: Core 150/150, Cloud 59/59, Hub 157/157, Capture 24/24, HolooConnector 64/64; no failures. Linux build/test chain also SUCCESS.
- Actual Inno Setup compile succeeded: `packaging/HubPilot/Output/Kandoo-Setup-x64.exe`, size 92,129,439 bytes. Uploaded artifact `kandoo-hub-c87-setup-exe`, artifact ID 16826896798; download: https://github.com/majid-ghanbari-dost/Kandoo/actions/runs/49420340735/artifacts/16826896798. This is the actual Setup.exe packaged in GitHub's artifact ZIP wrapper.
- Installer smoke all hard checks passed: setup install, layout, data folder, Hub start, MAUI window, first launch/reopen, upgrade in-place (DLL count 334→334), uninstall. Evidence artifact `kandoo-install-smoke`, ID 16825517563: https://github.com/majid-ghanbari-dost/Kandoo/actions/runs/49420340735/artifacts/16825517563.
- App workflow SUCCESS. Android Release APK generated: 43,987,201 bytes, SHA256 ca8f82fa2bb61b0774790939cb746de8d5ccdb420ded90744f054749e2125299; artifact `kandoo-app-c59-android-release-apk`, ID 16825394406: https://github.com/majid-ghanbari-dost/Kandoo/actions/runs/49420340759/artifacts/16825394406. Windows app artifact `kandoo-app-win-x64`, ID 16827715166, size 94,921,271 bytes.
- IMPORTANT publication distinction: both Windows Setup.exe and Android APK were built and uploaded as workflow artifacts, but the release publisher ran with `-Rehearse`. Logs say PUBLISH_REHEARSAL_OK and describe what would be uploaded; no live `main-latest` release/tag update was performed. Do not call these publicly published releases.
- Android build emitted existing warnings (MAUI implicit package reference validation, malformed XML docs in OwnerSessionRenewal, nullability/obsolete APIs, etc.); build succeeded. These warnings are not blockers for this invoice revocation PR but should be tracked separately if the user requests cleanup.
- All required code/CI/installer checks for this PR now pass on latest head. Remaining human/PO acceptance: user should install and verify the Setup.exe on their own Windows machine and inspect revocation UX/permissions; PO approval is required before merge. SmartScreen remains PO-owned and excluded. Do not merge automatically.


## 2026-12-16 15:53 +03:30 — PO-approved merge of audited invoice revocation PR #170

- PO explicitly authorized merge, conditional on no harm to the overall project and reversibility of any later-discovered defect.
- Before merge, rechecked PR #170: open, draft, mergeable=true, exact head `3666a62df468ede02b05e7417f82e16b3604b5b6`; both exact-head GitHub Actions workflows (`CI` run `49420340735` and `Kandoo App` run `49420340759`) completed SUCCESS.
- Marked PR ready for review, then squash-merged with expected head SHA guard. GitHub returned `merged=true`; PR #170 is now closed/merged.
- Merge commit on `main`: `c8a9415577e88480cf209e0c8933fb356b682cfd`.
- Feature delivered to main: audited/idempotent issued-invoice revocation, manager-level authorization, immutable invoice history/items/hash, SQLite audit migration and restore mapping, API/UI integration, and explicit no-automatic-refund/no-inventory-return behavior.
- Merge is reversible through a normal corrective/revert commit if a defect is found; no force-push or history rewrite was used. No evidence currently indicates regression, but post-merge CI on `main` remains to be checked.
- The previously built Setup.exe/APK remain workflow artifacts from the pre-merge PR head; no public release/tag was published. Do not describe the merged commit as a newly released installer.
- SmartScreen/signing remains PO-owned and excluded.


### Post-merge verification checkpoint — 2026-12-16 15:53 +03:30
- GitHub `main` branch now points exactly to merge commit `c8a9415577e88480cf209e0c8933fb356b682cfd`; PR #170 is merged and closed.
- Post-merge push workflows have started on the exact main commit: CI run `49796163112` and Kandoo App run `49796163268`.
- At this checkpoint, Changed paths, design render and all-screen design evidence are SUCCESS; Ubuntu build/test and Windows build are IN_PROGRESS; App tests + Windows + Android are IN_PROGRESS. No post-merge failure observed yet; final green verdict is pending.
- The exact-head pre-merge CI/App runs `49420340735` and `49420340759` were both SUCCESS. Do not confuse those with the newly running post-merge workflows.
