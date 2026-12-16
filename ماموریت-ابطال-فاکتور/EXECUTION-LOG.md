# EXECUTION LOG — مأموریت ابطال فاکتور

> این سند فقط رویدادهای اجرایی مأموریت ابطال فاکتور را نگه می‌دارد.

## 2026-12-15 02:14 +03:30 — GitHub reconciliation and invoice revocation gate

- Directly verified product main HEAD e2e12025af62630efc6271611fc9bcc482ce0a45 (M-042 documentation/status refresh); latest main-latest Windows release remains tied to #169 merge commit 16bff5090c58ef882304485cd7a1408420872de0. Setup asset 92,576,123 bytes; recorded SHA-256 b128a5c23e859016ba4ae92185647894f62c069629929f6c5ac047fbaa65e54f. Do not claim it was rebuilt from the later docs-only HEAD.
- Release lists an Android APK (43,970,817 bytes); device acceptance and artifact-to-approved-commit identity remain separate gates.
- Eight open PRs observed: #165, #159, #146, #143, #141, #129, #127, #88. Preserve existing stale/superseded triage; do not treat count as progress or merge stale branches.
- PO-06, PO-01 and Windows startup are closed by PO confirmation; SmartScreen remains PO-owned.
- Invoice revocation recommendation: separate audited/idempotent terminal transition to REVOKED, preserve immutable invoice/snapshot, record reason/actor/time/operation/device attribution; refund and inventory return are separate operations. invoice.cancel remains draft-only.
- PO has not yet explicitly approved this permanent policy. No product branch/code/PR created. Continue contract investigation only; after policy approval prepare a focused Technical Challenge, then obtain separate implementation approval. No merge without PO approval.
- LIVE-HANDOFF updated in commit ba3cb5e4f563837bb4b4bd7413dcf74855a70201.

## 2026-12-15 — Invoice revocation architecture inspected (read-only)

- On current product main e2e12025, Invoice.Revoke() exists but only transitions ISSUED to REVOKED; it stores no reason/actor/time/operation metadata.
- HubOperationService has no invoice.revoke operation. invoice.cancel requires an active owned draft lock and retires a draft, so it cannot be reused for issued invoices.
- HubInvoiceApiEndpoints has draft/item/issue routes but no revoke route.
- Existing IHubTransaction.GetInvoice/SaveInvoice and IHubStore.Execute provide the required transaction seam: operation idempotency/replay/conflict, domain writes, operation record, replication outbox, and SQLite commit are performed atomically.
- Invoice projection already exposes status and immutable issued payload/hash; tests must prove revoke changes status only and preserves snapshot/hash/items.
- Existing issue/idempotency and immutability tests exist, but no revoke API/idempotency/audit tests were found in the inspected current test files.
- Conclusion: implementation is feasible without a new persistence subsystem, but requires metadata contract + Hub operation + authenticated API + projection + UI + regression tests. No code, branch, or PR created; policy approval and then separate implementation approval remain required.
- LIVE-HANDOFF architecture checkpoint commit: 7fd3e7da98629d4ed02167442903b9fb52fc2e78.

## 2026-12-15 — PO approved invoice revocation; implementation PR opened

- PO approved the policy and explicitly instructed implementation. Published focused challenge at challenges/INVOICE-REVOCATION.md, commit 10413923d240ea67f07f0eb1b247185980f29a76.
- Created product branch feature/invoice-revocation-audited from main e2e12025af62630efc6271611fc9bcc482ce0a45 and opened draft PR #170: https://github.com/majid-ghanbari-dost/Kandoo/pull/170.
- Implemented aggregate audit metadata, SQLite migration/read/write/hydration, atomic Hub invoice.revoke operation, authenticated endpoint, 409 mapping for invalid/duplicate revokes, invoice-list audit fields, UI reason capture/confirmation/Hub request, deterministic per-invoice operation ID for retry replay, and integration test coverage.
- SaveInvoice now leaves issued/terminal invoice item rows untouched during status-only terminal transitions. No refund or inventory changes.
- Current branch head f52bb14968efc40897a1d144247a61da1b7182b5. CI was in progress for the initial PR head; latest head CI must be confirmed. Existing-database migration test and Windows runtime acceptance remain open. No merge.
- LIVE-HANDOFF update commit: d2084d35372fe55699e1c16ca20385ca14cd6399.


## 2026-12-15 02:22 +03:30 — PR #170 verification refinements

- Latest product branch head f4c17f88d93ea86b5e0986d401edf9f77135d705.
- Added same-operation-ID/different-payload conflict test and corrected expected log behavior: exact replay does not duplicate log entry; a new rejected duplicate attempt is logged as an immutable rejected operation while invoice audit state remains unchanged.
- Confirmed row mapper extension is on InvoiceRow (not DraftLock) and migration metadata comment updated.
- App uses stable per-invoice operation ID for retry replay after lost response.
- CI for latest head queued/pending at checkpoint (run 49413261135); no green result yet. PR #170 remains draft/unmerged.
- LIVE-HANDOFF updated in commit ebcf6298f40c02982dbabda91da44a65eb160bb3.

## 2026-12-15 02:24 +03:30 — CI compile feedback addressed

- Initial Windows Build job (run 49413047846, old head 5d888f3) exposed three compile errors: missing SqliteHubStore.GetInventoryEvents test accessor and stale no-argument Invoice.Revoke call in ManagementAccountingTests.
- Added transaction-backed inventory ledger read accessor and updated the accounting test to use audited revoke metadata.
- Latest PR head 88202b7da112d1e44dd6d9ffebf06e9f15cc0e08. New runs 49413408914, 49413412500, 49413412627 queued/in progress; latest verdict pending. PR remains draft/unmerged.
- LIVE-HANDOFF updated in commit 9a9be1b6a372e263dd35afcbe129f75065f3454f.

## 2026-12-15 02:31 +03:30 — Restore regression found and corrected

- Latest checked PR #170 head before fix: 88202b7da112d1e44dd6d9ffebf06e9f15cc0e08. CI run 49413412500: Windows Build passed; C12 cloud restore round-trip failed on both Windows and Linux with CONSISTENCY_MISMATCH (Core passed 150/150; Cloud 58/59; Hub tests skipped due test-chain failure). App workflow 49413412627 was still in progress at inspection.
- Root cause: terminal invoice SaveInvoice path skipped item writes unconditionally. The restore workflow rehydrates ISSUED invoices into a fresh database through SaveInvoice; because there were no pre-existing item rows, the invoice was restored without its immutable items and canonical state hash changed.
- Corrective commit on product branch: 62a0b348fbcdbb7852c6682fc4188696209e1e9b. SaveInvoice now checks whether terminal invoice item rows already exist: it inserts once when restoring into an empty target, and never rewrites existing terminal rows. Draft/non-terminal replacement behavior remains unchanged.
- LIVE-HANDOFF appended and committed as fe2103d44769ddf783b19a2d9b69c6a8451f9263. Await CI on corrected head; PR #170 remains draft/open/unmerged. Do not mark complete or merge until all required checks and review pass.


## 2026-12-15 02:36 +03:30 — Backup/restore audit preservation added

- Follow-up review found that HubInvoiceRestore did not yet include the new revocation audit fields. That would silently drop the reason, actor, timestamp and operation ID when a revoked invoice is restored.
- Product commit f08fc6f163135731e4da618a7db82918c3075b58 extends restore projection and hydration for all four fields. Null fields are omitted to preserve canonical projection compatibility for invoices that were not revoked.
- Product commit 45249534a3ce26d2f20cd3a36943145df5559fbd adds a regression assertion for FromInvoice/ToInvoice audit round-trip.
- Latest expected product head 45249534a3ce26d2f20cd3a36943145df5559fbd; CI status for this head pending. Earlier head 62a0b348fbcdbb7852c6682fc4188696209e1e9b has been superseded. PR #170 remains draft/open/unmerged.
- LIVE-HANDOFF appended in commit eba647bbf7d49f42c356f0d52faec586c1ae256a.


## 2026-12-15 02:45 +03:30 — Latest-head CI milestone

- Product head 45249534a3ce26d2f20cd3a36943145df5559fbd, PR #170 still draft/open/unmerged.
- CI run 49415737357 exact-head results: Windows Build PASS; Linux Build and all chained Core/Cloud/Hub/Capture/Holoo tests PASS; design board render PASS; all-screen design evidence PASS. Windows Hub publish/C-14/C-22 smoke and Windows test jobs still running.
- App workflow 49415737384 still installing MAUI workloads; app tests, self-contained Windows publish, Android debug/release builds not yet confirmed.
- Review gap: no dedicated test yet found that opens a real pre-revocation SQLite database and proves all four new audit columns migrate without reset/data loss. Also need direct revocation authorization coverage; endpoint currently authenticates and binds store/session/device, but challenge does not name a role threshold. Do not silently impose an unapproved role policy.
- LIVE-HANDOFF update commit f690929f54c12a0ff7d5a0a0d083798a21b3578b. Keep PR unmerged pending final CI and remaining acceptance checks.


## 2026-12-15 02:53 +03:30 — Revocation authorization and legacy migration coverage

- Chose the conservative authorization rule for this destructive financial-document action: MANAGER or above only, reusing HubLevelGuard (Hub owner sessions map to MANAGER). Non-manager devices receive 403 INSUFFICIENT_LEVEL.
- Product commits: d2468942cf12f929bf8064e1adcc83c02a2c9180 (endpoint gate), 562f481c43bbbc3332144c93b5daa8303e68b02b (positive test uses manager device), 30b9bb7ad17df2018017dd87b3cd4ba44da9833d (operator denied, invoice remains ISSUED), 3383a7eca43a6e026a3ffc9c08365106e23edf6c (legacy schema migration test), 4680e5a60ddc0792ae2ab64c20e8e601e7eeb5d3 (strengthens migration test to preserve existing issued status/display number/payload/hash while adding four audit columns).
- Prior exact-head CI run 49415737357 had Windows Build and Linux full test chain green, but later Windows Hub smokes/tests and App workflow were still running. All new commits require fresh CI.
- Latest expected product head 4680e5a60ddc0792ae2ab64c20e8e601e7eeb5d3; PR #170 remains draft/open/unmerged. LIVE-HANDOFF appended in commit df33229a6376d5b4e9dcb2452bd7c8ce31905c3c.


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
