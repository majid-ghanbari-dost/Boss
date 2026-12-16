# Execution Log — Kandoo

## 2026-12-14 — ایجاد دفتر handoff و Technical Challenge ویندوز
- PO مخزن `kandoo-executive-handoff` را ایجاد کرد.
- دسترسی مخزن تأیید شد؛ public، default branch=main، دسترسی push موجود.
- فایل‌های پایه README.md، LIVE-HANDOFF.md و EXECUTION-LOG.md ثبت شدند.
- main محصول در زمان بررسی: `2ec36de35c1760b4ddf279d5ee753175600b09e3`.
- PR #165 بررسی شد: open، merged=false، head `0708b2d493db9cfa48f57e19eb0a75b6b854972b`؛ 10 commit ahead و 16 behind نسبت به main فعلی.
- CI PR #165 موفق است (runs: 49234790819 و 49234790812)، ولی smoke موجود visible HWND/window را assert نمی‌کند.
- Release main-latest Setup.exe: 92,593,451 bytes؛ SHA-256 `99adaa13bfa6ca5bd19391a53eff82191b919dcbf61e23f8104af88605d54888`; build source طبق release body برابر `08e9699336b96bba23b99ba00f253cf76bd9bb41` و عقب‌تر از main فعلی است.
- کدهای Program.cs، App.xaml.cs، MauiProgram.cs، WinUI App.xaml.cs، App.xaml، HubRuntime.cs، HubSupervisor.cs، SetupWizardPage.xaml.cs و AppCrashReports.cs بررسی شدند.
- نتیجه: Hub supervisor race در PR #165 واقعی است؛ اما startup واقعی WinUI و قابل‌مشاهده بودن پنجره هنوز تست نشده. ثبت crash handler نیز بعد از بخشی از startup انجام می‌شود.
- پیشنهاد فنی: branch تازه از main، انتقال اصلاح ownership، early-startup diagnostics و smoke test برای process + HWND visible + crash evidence، سپس Setup.exe تازه و manifest/SHA.
- هیچ کدی تغییر نکرده و هیچ PR ادغام نشده؛ اجرای patch منتظر تأیید PO است.

## 2026-12-14 — اجرای patch تأییدشده برای Windows startup
- PO اجرای patch و تست‌ها را تأیید کرد.
- شاخه تازه از main ایجاد شد: `fix/windows-startup-diagnostics-visible-window-20261214`.
- PR #167 ایجاد شد: https://github.com/majid-ghanbari-dost/Kandoo/pull/167
- تغییرات 8 فایل: App.xaml.cs، HubRuntime.cs، SetupWizardPage.xaml.cs، Program.cs، MauiProgram.cs، WindowsStartupDiagnostics.cs جدید، تست WindowsStartupDiagnosticsTests.cs جدید و CI workflow.
- Smoke قبلی فقط process alive را PASS می‌کرد؛ اکنون Win32 EnumWindows/GetWindowThreadProcessId/IsWindowVisible را به کار می‌گیرد و پنجره قابل‌مشاهده را در launch، first launch و reopen assert می‌کند.
- early startup logs از Program.Main تا WinUI/MAUI/window chrome ثبت می‌شوند.
- آخرین head: `692a8fe02b47a065b3df677f54196377e2c148a2`.
- CI runs: 49276450128 (CI) و 49276450077 (Kandoo App)، pending در زمان ثبت.
- هنوز هیچ Merge، Release یا ادعای رفع قطعی نشده است؛ نتیجه Windows installer smoke معیار بعدی است.

- پیگیری CI: run `49276381479`، job `Build (windows-latest)` با موفقیت تکمیل شد. Windows tests و Hub/installer smoke در زمان بررسی در حال اجرا بودند. این run روی SHA `8d1aa71466ed8d0c6af4c18c2ff8b40f89b4b056` بود؛ head جدیدتر `d05e0607...` هنوز CI pending دارد.
- تست‌های مستقل ownership از PR #165 نیز به branch #167 منتقل و به‌صورت `M025HubSetupOwnershipTests.cs` اضافه شدند.

- پس از اولین PR، تست regression مستقل `M025HubSetupOwnershipTests.cs` نیز به branch اضافه شد؛ head جدید `d05e0607cfc4f34e15483bfdf585279b63912665`.
- Run قبلی CI: Ubuntu build/test success، Windows build success، Hub publish smoke success؛ Windows tests و Windows app/screenshots هنوز in_progress در آخرین بررسی.

- CI روی head نهایی `d05e0607cfc4f34e15483bfdf585279b63912665`: Ubuntu build/test success، Windows build success، design evidence success؛ Windows tests و Hub smoke در حال اجرا.
- Kandoo App workflow روی همان head هنوز در مرحله نصب MAUI workloads است؛ نتیجه Windows/Android app test نهایی نیست.

## 2026-12-14 — نتیجه جدید CI برای PR #167
- CI run 49276639231: Ubuntu build/test PASS، Windows build PASS، Windows tests PASS، Hub publish/C-14/C-22 smokes PASS، design evidence PASS.
- هنوز job Windows app and screenshots در مرحله capture تصاویر Setup wizard light+dark اجرا می‌شود؛ installer smoke هنوز نتیجه قابل‌تأیید ندارد.
- Kandoo App run 49276639225 روی head d05e0607 با conclusion=success (App tests + Windows + Android).
- اجرای جدیدتر 49276649740 هنوز در مرحله Build Android Release APK است.
- PR همچنان باز و merge نشده است. هیچ ادعای رفع کامل یا Setup نهایی صادر نشده.

- پیگیری مجدد: Windows app/screenshots اکنون در مرحله Capture app screens light+dark (M-017) است؛ هنوز installer-smoke job در حال اجرا نیست/نتیجه‌ای ندارد.
- Kandoo App run 49276649740 در Build Android Release APK؛ run 49276639225 همان head قبلاً success شده است.


## 2026-12-14 — شواهد موفق visible-window در Installer smoke برای PR #167
- GitHub CI run `49276639231` روی head `d05e0607cfc4f34e15483bfdf585279b63912665` با conclusion=success تکمیل شد.
- تمام jobهای اصلی شامل Windows build/tests، Ubuntu build/test، Hub publish smokes، Windows app/screenshots، Installer و Installer smoke موفق شدند؛ Stage-2 evidence به‌صورت skipped بود.
- Kandoo App run `49276649740` نیز با conclusion=success تکمیل شد (App tests + Windows + Android).
- لاگ Installer smoke job `151619704067`:
  - `SMOKE_MAUI_WINDOW_PASS hwnd=524822`
  - `M025_WINDOW_FIRST_LAUNCH_PASS hwnd=2884116`
  - `M025_WINDOW_REOPEN_PASS hwnd=2949652`
  - installer/layout/data folder/Hub/upgrade/uninstall همگی PASS؛ خروجی نهایی `SMOKE_ALL_HARD_CHECKS_PASSED`.
- Windows app/screenshots job `151611907586` موفق؛ build و capture تصاویر light/dark تکمیل شد.
- Artifactهای مهم run موفق: `kando-install-smoke`، `kando-hub-c87-setup-exe` (92,080,215 bytes)، `kando-app-win-x64` و شواهد تصویری.
- Run دیگری از CI روی همان SHA با شناسه `49276649622` هنگام بررسی هنوز in_progress بود؛ آن را با run موفق کامل اشتباه نگیریم.
- وضعیت انتشار: PR #167 همچنان open و merged=false؛ Setup از CI تولید شده ولی Release نهایی و SHA-256 مستقل خود فایل هنوز ثبت نشده‌اند. هیچ merge/release انجام نشده.
- نتیجه: تست CI اکنون اثبات می‌کند پنجره Win32 قابل‌مشاهده در نصب، first launch و reopen ایجاد شده؛ تست محلی روی دستگاه PO هنوز انجام نشده و از PO درخواست نصب مجدد نمی‌شود مگر بعداً ضروری شود.


## 2026-12-14 — استخراج و SHA-256 واقعی Setup.exe از artifact موفق PR #167
- دانلود artifact `kandoo-hub-c87-setup-exe` (ID `16748388295`) از CI run `49276639231`.
- ZIP بررسی شد؛ دقیقاً شامل `Kandoo-Setup-x64.exe` به حجم 92,558,485 bytes.
- SHA-256 فایل EXE: `61234151bddb9ff7bcc450c0619d834f05ce5b96a89dc0a2e437187a19ba8462`.
- SHA-256 ZIP: `7474a5a9ae5bb0b0704d71972b38c2fb9bc279db29a7a578e63c2a7aaf898321`.
- این artifact به head `d05e0607cfc4f34e15483bfdf585279b63912665` تعلق دارد و installer smoke همین run تمام hard checks، visible HWND در launch/first launch/reopen، upgrade و uninstall را PASS کرده است.
- Setup هنوز Release عمومی نیست؛ PR #167 open و merged=false. Merge بدون تأیید PO انجام نمی‌شود.


- Artifact شواهد نصب `kandoo-install-smoke` (ID `16747993721`) دانلود و بازبینی شد: `smoke-outcome.txt` تأیید می‌کند تمام hard checks موفق بوده‌اند؛ `setup-inno.log` نیز اجرای Inno Setup برای فایل Kandoo-Setup-x64.exe را ثبت کرده است.
- CI run دوم `49276649622` هنگام آخرین poll هنوز Windows tests و Windows app/screenshots را اجرا می‌کرد؛ مرجع نتیجه کامل موفق، run `49276639231` است.


## PO local installer test + remaining acceptance scope — 2026-12-14

### Local PO test result
- PO confirmed that the Windows installer downloaded from the GitHub Actions artifact, installed successfully, and the Kandoo application launched successfully on the PO's desktop.
- This is the first successful PO-side install-and-launch confirmation for the PR #167 candidate.
- The previous ChatGPT sandbox attachment links did not trigger a download in the desktop browser. GitHub Actions artifact link worked: the browser directly downloaded the ZIP; no page navigation was expected. PO extracted the ZIP and ran `Kandoo-Setup-x64.exe`.
- Installer identity remains: CI run `49276639231`, artifact `16748388295`, PR #167 head `d05e0607cfc4f34e15483bfdf585279b63912665`, EXE SHA-256 `61234151bddb9ff7bcc450c0619d834f05ce5b96a89dc0a2e437187a19ba8462`.
- PR #167 remains open and unmerged. No release or merge is authorized by this test result alone.

### Remaining acceptance scope (PO-provided assessment; still requires evidence)
**Not complete / needs further work or real acceptance:**
- PO-01: finish contrast/accessibility corrections on remaining screens: product edit, invoices, settings, receivables, returns, review queue, home, and customer screens.
- PO-06: identify and fix the root cause of the customer panel rendering only partially; current mitigation is temporary.
- PO-09: perform real session-renewal/401 validation, including a 60-minute test.
- PO-10: exercise cascading group/subgroup controls end-to-end: typed search, scrolling, selection, editing, and deletion.
- PO-12: inspect all screens and remove inappropriate technical terms shown to users (HUB/هاب, port, URL).

**Implemented but not yet PO-accepted in real UI:**
- PO-02 direct navigation between tabs.
- PO-03 back/theme control placement.
- PO-05 backup destination selection.
- PO-07 create group/subgroup dialog placement.
- PO-08 devices-page guidance.

**Out of Cloud scope / already recorded separately:**
- PO-04 Windows SmartScreen remains PO-owned.
- PO-11 mission/history tracking is recorded in the handoff and execution records.

### Remaining joint delivery checks
1. Complete real UI acceptance across all pages in light and dark themes.
2. Verify PO-09 session renewal/401 behavior and PO-10 group/subgroup behavior.
3. Review Android build/app behavior on a real target device or supported emulator; existing CI success is not a substitute for full PO acceptance.
4. Record final SHA-256 for the approved Windows Setup and Android APK artifacts, and publish a manifest tied to the exact release commit.
5. Keep PR #167 unmerged until the PO approves the merge gate. SmartScreen is excluded from this workstream.

### CI follow-up
- The second CI run `49276649622` on the same PR #167 head has now completed with `conclusion=success` (in addition to successful run `49276639231` and Kandoo App run `49276649740`).


## GitHub PR inventory / reclassification — 2026-12-14

Direct GitHub API review confirms the following additional work already landed after the earlier PO estimate:

### Merged implementation PRs (code landed; runtime acceptance still separate)
- #155 PO-07 group popover placement — merged; PR explicitly says runtime RTL placement/screenshots still pending.
- #158 PO-10 stale group selection reset — merged; code clears committed selection when a new non-empty search query is typed.
- #160 native backup folder picker Windows + Android — merged; includes Android SAF persisted URI grant.
- #161 dynamic light/dark theme resolution — merged; fixes helper to use KandooTheme.Current() rather than OS RequestedTheme.
- #162 PO-07 group/subgroup popovers anchored to their triggering fields — merged; addresses fixed RTL offsets.
- #163 PO-09 owner-session renewal + retry-on-401 — merged; addresses missing HTTP client integration, proactively renews and retries owner requests once.
- #164 customer detail card clipping — merged; fixed-width 320px detail column and minimum width.
- #166 settings safe Persian error copy — merged; removes raw exception.Message from user-facing Settings error states.

### Earlier merged PRs confirmed
- #148 PO-09 base owner-session renewal.
- #149 PO-02/03 direct navigation and top-bar placement.
- #150 PO-01 products contrast.
- #151 PO-01/08/12 devices theme, guide, and wording.
- #152 PO-01/05 setup wizard theme and backup-folder picker.
- #153 PO-01 accounting theme.
- #154 PO-01/06 customer theme and responsive fallback.

### Not merged / open / superseded
- #156 and #157 are closed but unmerged stacked drafts; do not treat them as landed. Their relevant behavior was superseded/rebased into #158 and other follow-ups.
- #159 remains OPEN: Windows native back-tab visibility after page re-presentation; its own description requires exact-head Windows navigation journey evidence.
- #165 remains OPEN: proof-bearing Hub supervisor ownership transfer. Its startup behavior was ported into #167; do not merge both blindly. Reconcile #165 against #167 and current main before any merge decision.
- #167 remains OPEN: startup diagnostics + hard visible-window smoke; PO has now installed and launched its Setup successfully. Merge remains PO-gated.

### Updated acceptance matrix
- PO-01: partially implemented across #150–154 and #161; the remaining screen list from PO (product edit, invoices, settings, receivables, returns, review queue, home, customers) still needs screen-by-screen contrast audit and actual UI evidence. Settings copy also improved in #166.
- PO-02/03: implementation merged in #149; PO runtime acceptance remains.
- PO-05: implementation merged in #152 and generalized to Windows+Android in #160; PO runtime acceptance remains.
- PO-06: two merged layout mitigations (#154 and #164). PR #154 states root-cause analysis was still pending; #164 changes column sizing. Do not mark root cause resolved without reproducing/validating at target widths.
- PO-07: implementation merged in #155/#162; runtime RTL placement acceptance remains.
- PO-08: devices guide merged in #151; runtime acceptance remains.
- PO-09: implementation substantially strengthened by #148/#163; the requested real 60-minute/session-expiry validation remains outstanding.
- PO-10: searchable cascading dropdown implementation is present from #155 and stale-selection fix #158; runtime test still required for typed search, scroll, long lists, selection, editing and deletion. PR #156 was not merged.
- PO-12: wording improvements landed in #151 and #166, but a full nine-page user-visible terminology audit remains outstanding.
- PO-04 SmartScreen remains PO-owned.
- PO-11 mission/history remains recorded.

### Next execution order
1. Reconcile open startup PR #165 against #167; keep PO merge gate.
2. Resolve/verify open Windows navigation/back-tab PR #159 with exact-head journey evidence.
3. Run targeted screen audit for remaining PO-01 contrast and PO-12 terminology; patch only demonstrated gaps.
4. Prepare reproducible runtime acceptance scripts/checklists for PO-05/07/08/09/10 and PO-02/03.
5. Verify Android app/artifact and create final artifact manifest/checksums only against an approved release commit.


## Sequential execution mode — 2026-12-14

PO instruction: work strictly one mission at a time to conserve the current chat's context/limits. Keep this handoff updated at every meaningful checkpoint. Do not start the next mission until the current one is verified complete or explicitly blocked and documented. No PR merge without PO approval. PO owns Windows SmartScreen (#PO-04).

### Current active task: Task 1 — PO navigation/back-tab defect (#159)
- PR: https://github.com/majid-ghanbari-dost/Kandoo/pull/159
- Branch: `fix/windows-backtab-native-rebind-20261214`
- Head: `ccd3bc0dcc8d5c6fe641aef2d4ad092aac43a302`
- Status: OPEN, unmerged.
- Purpose: restore native Windows back-tab visibility after a page is re-presented; exact regression was UIA reporting the back tab as offscreen / infinite bounds after returning from ProductEditor to Products.
- PR adds a Windows-only delayed false→computed visibility transition in `KandooTopBar.Attach` on page Appearing and a real Windows UI Automation navigation journey script in CI.
- Existing runs on the PR head: CI `49234463267` success; Kandoo App `49234463238` success. These are historical head runs, not yet proof against current main.
- Critical integration finding: branch is DIVERGED from current main: 11 commits ahead, 20 behind. It must be reconciled/rebased onto current main and the exact rebased head must pass CI before acceptance. Do not merge this stale branch as-is.
- Main's current `KandooTopBar.cs` still has only `page.Appearing += (_, _) => Update(page);`; it does not contain the delayed Windows false→computed native visibility rebind. Therefore the core fix is not already in main.
- The PR's `App.xaml.cs` and CI script also introduce isolated CI navigation harness flags (`KANDOO_START_PAGE=dashboard`, `KANDOO_SKIP_HUB_AUTOSTART=1`). Preserve only if required by the journey and verify they cannot alter normal installed launches when unset.
- Acceptance gate: exact-head Windows navigation journey passes, including Products→ProductEditor→Back→Products, filter preservation, then Back→Home, plus unsaved-change prompt and Stay behavior; Windows and Android builds/tests pass; inspect artifacts/logs, not just green status.
- No merge until PO explicitly approves.

### Work sequence after Task 1
Task 2: reconcile open startup ownership PR #165 against merged startup fix #167 (avoid duplicate/conflicting changes).
Task 3: remaining PO-01 contrast audit and fixes.
Task 4: PO-12 full terminology audit and fixes.
Task 5: PO-06 customer panel root-cause verification (merged #154/#164 are mitigations; don't overclaim root cause resolved).
Task 6: runtime acceptance batch PO-02/03/05/07/08/10 (only after their code is stable).
Task 7: PO-09 60-minute/session-expiry acceptance.
Task 8: Android runtime/artifact verification, final Setup/APK hashes and manifest.
This ordering is provisional; update only after each task is closed or blocked.

### Current checkpoint
- PO confirmed PR #167 installer installs and Kandoo launches successfully on the PO's desktop.
- Task 1 is active; no new product code has been changed by this checkpoint.


## PO correction and mission reclassification — 2026-12-14

- PO explicitly confirmed that the Windows app top-bar Back button works correctly in the candidate installer they downloaded and installed. #159 is therefore removed from the assistant's active queue; no rebase, code changes, extra retest request, or merge action will be performed on #159 unless PO reports a new regression.
- #165's Hub-supervisor ownership change was carried into #167. #165 is treated as superseded/duplicate, not an independent assistant task.
- #167 passed the recorded CI visible-window/installer checks and PO confirmed successful install and launch. It is Cloud-completed work awaiting PO's merge/release decision; the assistant will not rewrite or merge it.
- PO's clarified execution rule: preserve all completed Cloud work; work only on unfinished or near-complete missions; inspect current implementation/evidence before editing; make minimal additive changes; avoid duplicate work or discarding Cloud changes.
- Sequential queue reset: current assistant mission is PO-06 customer-detail-panel root-cause investigation (investigation only; no code change until a focused technical challenge and PO approval). Subsequent candidates: remaining PO-01 contrast, PO-12 terminology, PO-10 end-to-end dropdown acceptance, PO-09 session-expiry validation, then remaining runtime acceptance and Android artifact validation.
- PO-04 SmartScreen remains PO-owned. No PR merge without explicit PO approval.


## PO-06 customer detail panel — source audit — 2026-12-14

- Reviewed merged PR #154 and #164 diffs and current main files `CustomersPage.xaml`, `CustomersPage.xaml.cs`, plus `docs/design/Customers.dc.html`.
- Confirmed Cloud's work is present and preserved: #154's 1500px stacking breakpoint/theme-aware rows and #164's 320px detail column/minimum width.
- The current layout decision uses `CustomersPage.Width`, not the measured width of `MasterDetailGrid`; the main content is also capped at 1080px and has sidebar/padding constraints. This makes the breakpoint an indirect measure of the actual available content width.
- The canonical design preview is 1280px and shows the customer table and detail card side-by-side (minimum master 380px, detail 280px), whereas current code stacks below 1500px. This establishes a responsive design mismatch, not a proven clipping root cause.
- Existing tests are source assertions only; there is no rendered Windows layout/overflow regression test. PR #154 itself leaves root-cause/runtime evidence pending.
- No product code changed. Technical recommendation: make the smallest additive change to base layout on measured `MasterDetailGrid.Width` and explicit minimum widths, preserving #154/#164's work, and add Windows layout evidence at representative widths. PO approval is required before implementation. PO-06 remains active pending that decision.


## PO-06 implementation checkpoint — PR #168 — 2026-12-14

- PO approved the narrow implementation. Created branch `fix/po06-customer-panel-measured-width-20261214` from current main `2ec36de35c1760b4ddf279d5ee753175600b09e3`.
- PR #168 opened: https://github.com/majid-ghanbari-dost/Kandoo/pull/168
- Exact head: `5afadcf5577446c2f7277293daf1192395da1520`.
- Changed only `CustomersPage.xaml.cs` and existing `PO01CustomerDetailLayoutTests.cs`.
- The responsive layout now uses `MasterDetailGrid.Width`; the side-by-side threshold is 720px (380 master + 320 detail + 20 gap). Side-by-side uses fixed 320px detail width; narrow layout stacks.
- Preserved merged #154/#164 changes and all unrelated customer logic. No merge performed.
- CI runs queued: `49286985861` (CI), `49286985870` (Kandoo App). Visual Windows layout evidence still pending; exact-head runs/artifacts must be reviewed before closing the mission.


## PO-06 regression-gate correction — 2026-12-14

- First app workflow run on the initial #168 head failed in the pre-existing source-pinned test `PO01ThemeGateCustomersTests.CustomersPage_PO06_DetailCardIsStackedUnlessTheWindowIsWide`: it expected `SideBySideMinWidth = 1500` and `Width < SideBySideMinWidth`. 605 tests passed, 1 failed.
- Kept the test (did not remove it) and updated its PO-06 assertions to require measured `MasterDetailGrid.Width`, the 380px/320px/20px layout minimums, and the grid size-change handler.
- Restored `PO01CustomerDetailLayoutTests.cs` to its original state; the pre-existing XAML 320px minimum-width test remains.
- New branch head: `38a3722f14cc870457e220eab757cec834a2dc47`; still based on main `2ec36de35c1760b4ddf279d5ee753175600b09e3`; exact diff remains two files.
- Updated exact-head runs pending: CI `49287658841` / `49287647394`; Kandoo App `49287659014` / `49287647354`. Older failed run `49286985870` is superseded.
- PO-06 remains active until latest checks and installer evidence are reviewed. Runtime visual capture of CustomersPage still needs verification; do not claim visual acceptance from source tests or design-board renders alone.


## PO-06 exact-head CI progress — 2026-12-14

- Current branch head: `38a3722f14cc870457e220eab757cec834a2dc47`.
- Latest CI run `49287647394`: Ubuntu build/tests, all-screen design evidence, design-board render, Changed paths, and Windows solution build have passed. Windows Hub publish/smokes and Windows tests remain in progress.
- Latest Kandoo App run `49287659014` remains in MAUI workload installation; app tests and Windows/Android app publishing have not begun. Duplicate push run `49287647354` is at the same step.
- Prior failure on head `5afadcf...` was a stale source-pinned test expecting the old 1500px outer-page breakpoint; corrected in existing test gate on current head. Await exact-head rerun.
- PR #168 open, unmerged, mergeable. No merge performed.
- PO-06 remains active; do not begin the next mission until exact-head checks and customer-directory runtime layout evidence are reviewed.


## PO-06 exact-head validation checkpoint — 2026-12-14

- Current PR #168 head: `38a3722f14cc870457e220eab757cec834a2dc47`.
- Kandoo App run `49287659014` succeeded: app tests `605/605`; Windows self-contained app artifact built/uploaded (ID `16751474740`, SHA256 `f4dc1e3726866017f7b2fb0db32125cf5df7d33ab4776f9727b8032b28d7db81)); Android Debug artifact ID `16751546546`; Android Release APK+certificate artifact ID `16751891296`; branch release rehearsal passed.
- CI run `49287647394`: Linux build/tests, Windows solution build, design rendering/evidence, Hub publish and C-14/C-22 smokes, and Windows test job passed. Windows test suite counts: Core 150, Cloud 59, Hub 154, Capture 24, HolooConnector 64 — all passed (451 total).
- Windows app/screenshots job `151649101342` remains in window-chrome capture step. Installer job/artifact not yet confirmed.
- Existing app screen capture script expressly does not navigate the app and deletes identical frames; therefore it cannot prove the CustomersPage layout. PO-06 visual runtime check remains outstanding.
- No merge performed; PR #168 open. Mission remains active until Windows app/installer jobs complete and the customer panel's runtime layout is verified. Do not begin the next mission.


## 2026-12-14 16:22 +03:30 — direct GitHub refresh for PO-06 / PR #168
- Re-read LIVE-HANDOFF and EXECUTION-LOG, then independently queried the product PR, exact-head workflow runs, jobs, steps, and artifacts.
- PR #168 remains OPEN, merged=false, mergeable=true; exact head `38a3722f14cc870457e220eab757cec834a2dc47`; base main `2ec36de35c1760b4ddf279d5ee753175600b09e3`; 4 commits / 2 changed files.
- Kandoo App run `49287659014` completed SUCCESS: 605/605 app tests, Windows self-contained app publish, Android Debug/Release APK builds, and release-publish rehearsal all passed.
- CI run `49287647394`: Windows tests 451/451; Ubuntu build/tests, Windows solution build, Hub publish/C-14/C-22 smokes, design evidence/boards, and Windows app/screenshots all succeeded.
- Windows app/screenshots job `151649101342` completed successfully, including chrome, Setup wizard, Windows screen, app design-evidence, and customer invoice captures. The generic capture script does not navigate to CustomersPage, so this is not PO-06 visual acceptance.
- Windows app artifact ID `16751992127`, 94,909,170 bytes; archive digest SHA256 `46c0fbf309830e684ab6bf8c00421059af790abd7273492f7d8b8982e924af20`. Android Release artifact ID `16751891296`; Debug artifact ID `16751546546`.
- Installer job `151656334920` is in progress; staging and runtime diagnosis succeeded, and Inno Setup is building `Kandoo-Setup-x64.exe`. No installer artifact or installer-smoke result has yet been confirmed.
- Duplicate same-head CI run `49287658841` remains in progress; keep distinct from `49287647394`.
- Remaining acceptance: inspect completed exact-head installer + smoke + manifest/hash, then verify CustomersPage at real runtime widths (1280px and minimum 1024px). Do not merge #168 or begin another mission before PO-06 closes and PO explicitly approves merge.
- Updated LIVE-HANDOFF.md first with the above correction; no product repository files or code were changed in this status refresh.


## 2026-12-14 — PR #168 Setup artifact produced and hash verified
- Installer job `151656334920` completed SUCCESS; Inno Setup generated and uploaded the Setup EXE. Branch release-publish rehearsal passed; main release and Stage-2 publish steps were skipped as expected.
- Artifact `kando-hub-c87-setup-exe`, ID `16753038030`, ZIP 92,107,728 bytes; ZIP SHA256 `a7ce058a65a9eb19e8ad6df5996da0741388185ad0ec2d71ffb0c17e6a148866`.
- Independently downloaded/extracted ZIP; exactly one member `Kandoo-Setup-x64.exe`, 92,585,994 bytes; EXE SHA256 `b6a07f0a44851630293a8b50dfa32c04fa61d5c4b4f80307e368187bde2869a6`.
- Artifact URL: https://github.com/majid-ghanbari-dost/Kandoo/actions/runs/49287647394/artifacts/16753038030 ; expiration 2026-12-21.
- No dedicated installer-smoke job/step is present in this run's observed installer job. Do not claim installer smoke, upgrade, or uninstall success.
- Workflow-level CI run `49287647394` still reports in_progress although installer job succeeded; verify remaining jobs/final conclusion. Duplicate PR CI `49287658841` also remains in progress.
- PO-06 acceptance still requires PO runtime inspection of CustomersPage at 1280px and minimum 1024px. No merge or release; SmartScreen remains PO-owned.


## 2026-12-14 — PR #168 installer smoke verified SUCCESS
- Refreshed CI jobs after installer artifact upload and discovered installer smoke job `151657195149`, which completed SUCCESS.
- Primary CI run `49287647394` completed SUCCESS. Windows app/screenshots, installer, and installer smoke jobs all passed. Windows tests 451/451; Kandoo App run `49287659014` passed 605/605 app tests plus Windows and Android builds.
- Installer smoke annotations confirmed: installer PASS; layout PASS; LocalAppData data folder PASS; Hub PASS; MAUI process remained running after 15s; first-launch Hub health HTTP 200 within 15s; Hub closed on app close and reopened on same port; upgrade PASS; uninstall PASS; final `SMOKE_ALL_HARD_CHECKS_PASSED`.
- Smoke artifact `kandoo-install-smoke`, ID `16753272137`, size 25,212 bytes, ZIP SHA256 `4acb0eff867bb7681551afe4f73d52cf1f26b621c06d8c76a32934a391356ed8`; ZIP inspected and `smoke-outcome.txt` read: all hard checks passed.
- Limitation: this smoke does not assert visible HWND/window. It tests app process survival and Hub health/reopen, plus installer/layout/data folder/upgrade/uninstall. Do not claim visible-window proof for PR #168.
- Setup artifact ID `16753038030`; extracted EXE 92,585,994 bytes; EXE SHA256 `b6a07f0a44851630293a8b50dfa32c04fa61d5c4b4f80307e368187bde2869a6`.
- Remaining PO-06 acceptance is real visual check of CustomersPage at 1280px and minimum 1024px. No merge or release; PR #168 remains open. SmartScreen remains PO-owned.


## 2026-12-14 — PO reports PR #168 installed app does not open
- PO installed exact candidate artifact `16753038030` from PR #168 head `38a3722f14cc870457e220eab757cec834a2dc47` and reports Kandoo does not open after installation.
- Re-inspected installer smoke job `151657195149`: MAUI check only accepts process survival after 15 seconds; it does not assert visible HWND/window or usable UI. M-025 checks Hub /health HTTP 200 and Hub close/reopen, not UI visibility. Thus green smoke was insufficient and prior statement that it proved app launch was overstated. User report is authoritative; candidate is not accepted.
- PR #168 changes only CustomersPage.xaml.cs and PO01ThemeGateCustomersTests.cs; no startup/installer bootstrap source is changed. Do not assume PO-06 code is causal; inspect packaging/entrypoint and local logs.
- No merge, no broad revert, no next mission. Preserve PO-06 work. Next: reproduce on clean Windows, compare exact installed payload/shortcut to last user-confirmed working version, collect local symptom/logs, add visible-window hard gate, then rebuild and ask PO to retest.


## 2026-12-14 — PO no-window symptom and startup source audit
- PO clarified: after clicking Kandoo, nothing happens—no window and no error dialog. Process state remains unknown.
- Tested artifact identity: PR #168 head `38a3722f14cc870457e220eab757cec834a2dc47`, artifact `16753038030`, Setup.exe SHA-256 `b6a07f0a44851630293a8b50dfa32c04fa61d5c4b4f80307e368187bde2869a6`. Do not ask PO to reinstall this same file.
- Read exact-head `Program.cs`, `App.xaml.cs`, `MauiProgram.cs`, `Kandoo.App.csproj`, and `HubRuntime.cs`. Custom Windows entry point calls `Microsoft.UI.Xaml.Application.Start`; `App.xaml.cs` synchronously starts Hub (15-second budget) before `InitializeComponent()` and root-page setup. Both are investigation points, not yet proven causes.
- Installer smoke's MAUI launch check is SOFT and only checks that process survives 15 seconds. The M-025 checks validate Hub HTTP health/reopen, not visible HWND. Shortcut check validates existence/target only; it does not activate the shortcut or verify window creation.
- This confirms CI's previous green result did not establish that the user's desktop window would appear. No root cause established; no product code changed; no merge or broad revert.
- Next: inspect installer shortcut/publish definition, locate early crash-report implementation, instrument startup from Program.Main onward, and add interactive Windows visible-window hard gate. Preserve PR #168 customer-layout changes and all Cloud-completed work. SmartScreen remains PO-owned.


## 2026-12-14 — PR #167/#168 exact startup comparison
- Compared exact startup files from previously PO-confirmed PR #167 head `d05e0607cfc4f34e15483bfdf585279b63912665` and failing PR #168 head `38a3722f14cc870457e220eab757cec834a2dc47`.
- #168 is based on main `2ec36de35c1760b4ddf279d5ee753175600b09e3`, not #167; it omits #167's startup correction.
- #167's `Program.cs` registers early Windows startup diagnostics and wraps COM/WinUI Application.Start/callback in guarded logging. #168's Program.cs has neither.
- #167's `App.xaml.cs` moves Hub startup from the App constructor to CreateWindow and skips app-wide startup for SetupWizardPage, preserving the Setup wizard's proof-bearing supervisor. #168 starts Hub synchronously in the App constructor before InitializeComponent and before determining root page, reintroducing the exact ownership/startup race addressed by #167.
- #167's `MauiProgram.cs` also logs MAUI creation, window creation, and WindowChrome stages; #168 omits these diagnostics.
- This is a concrete regression from the earlier PO-confirmed working candidate and the leading likely explanation for the no-window symptom; still not a local reproduction, so not stated as absolute proof.
- Recommended scoped fix: retain #168 customer-layout changes and integrate the reviewed #167 startup correction into a new exact-head candidate; add/retain hard visible-HWND installer smoke; generate a new Setup artifact. No merge or broad revert. Await explicit PO approval before making this integration patch.


## 2026-12-14 — PO-approved combined startup recovery PR #169
- PO approved integration of the previously PO-confirmed startup fix with PO-06 customer layout.
- Created branch `fix/po06-restore-windows-startup-20261214` at `5220423a19a98f561b03dcc28f0ca912d4cbdcc0`. Integration commit has parents #168 head `38a3722f14cc870457e220eab757cec834a2dc47` and #167 startup head `d05e0607cfc4f34e15483bfdf585279b63912665`.
- Restored #167's nine startup/CI/test files while retaining #168's two PO-06 files. Compare to main: 11 files changed. No product files outside the approved #167/#168 scope were changed.
- Opened PR #169: https://github.com/majid-ghanbari-dost/Kandoo/pull/169 (open, unmerged, mergeable). It restores early Windows diagnostics, the WinUI guarded startup, deferred HubRuntime startup in CreateWindow, SetupWizard Hub supervisor transfer, and ownership/startup regression tests.
- Confirmed .github/workflows/ci.yml now has a HARD installed MAUI visible-window check: EnumWindows + GetWindowThreadProcessId + IsWindowVisible, requiring a visible HWND within 30 seconds; M-025 first launch and reopen also require HWND. Process survival/Hub health alone is no longer sufficient.
- Closed PR #168 as superseded after commenting that its PO-06 changes are retained in #169. #168 was not merged. No PR was merged.
- Exact-head workflows in progress: CI push `49336839609`; Kandoo App push `49336839949`; Kandoo App PR `49336953261`. Results pending; no Setup artifact has been offered to PO.
- Acceptance remains blocked until exact-head CI and installer visible-window smoke pass, the new Setup artifact is verified, and PO confirms visible launch on their PC.


## 2026-12-14 16:52 UTC — PR #169 CI/Installer checkpoint
- Refreshed PR #169 and exact-head GitHub Actions for `5220423a19a98f561b03dcc28f0ca912d4cbdcc0`.
- PR remains OPEN, unmerged, mergeable=true; base `2ec36de35c1760b4ddf279d5ee753175600b09e3`.
- Kandoo App PR run `49336953261` and push run `49336839949`: SUCCESS.
- CI PR run `49336953085`: all prerequisite jobs SUCCESS, including Windows app/screenshots; Installer job `151833677808` QUEUED.
- CI push run `49336839609`: all prerequisite jobs SUCCESS; Installer job `151832793528` IN_PROGRESS at “Build Kandoo-Setup-x64.exe with Inno Setup”.
- Hard visible-window smoke is present in workflow source: visible HWND required within 30 seconds; M-025 first launch and reopen each require HWND. It has not yet run on this head because installer build is still pending/in progress.
- No new Setup artifact/SHA and no installer-smoke result verified yet. Do not merge or claim launch fix accepted until the installer smoke passes and exact artifact identity is recorded.


## 2026-12-14 16:53 UTC — Installer build complete; visible-window smoke running
- Push CI run `49336839609`: Installer job `151832793528` SUCCESS; Setup.exe/fallback artifacts uploaded.
- Dependent Installer smoke job `151833989921` is IN_PROGRESS at “Install and smoke-test the installer (C-87-fix-12)”. This job contains the hard visible HWND assertion and M-025 launch/reopen checks.
- PR CI run `49336953085`: all prerequisite jobs SUCCESS; Installer job `151833677808` currently building Setup.exe.
- Kandoo App push and PR runs both SUCCESS. No failure observed. No final Setup SHA or smoke PASS yet.
- Do not merge until PR-triggered exact-head installer smoke also passes; continue to refresh this handoff as results change.


## 2026-12-14 17:01 UTC — PR #169 passed visible-window gate and merged
- Exact PR head: `5220423a19a98f561b03dcc28f0ca912d4cbdcc0`. PR CI run `49336953085` completed SUCCESS; Kandoo App PR run `49336953261` completed SUCCESS. Push counterparts `49336839609` and `49336839949` also completed SUCCESS.
- Installer smoke job on the PR run: `151834838979` SUCCESS. Its actual logs prove `SMOKE_MAUI_WINDOW_PASS hwnd=197154`, `M025_WINDOW_FIRST_LAUNCH_PASS hwnd=1901078`, `M025_WINDOW_REOPEN_PASS hwnd=1966614`, `SMOKE_STEP=4b_upgrade PASS`, `SMOKE_STEP=4c_uninstall PASS`, and `SMOKE_ALL_HARD_CHECKS_PASSED`. This is the required visible top-level HWND evidence, not merely process survival.
- PR #169 was merged under the PO's explicit conditional authorization after the checks and visible-window smoke passed. Merge commit: `16bff5090c58ef882304485cd7a1408420872de0`. GitHub confirms PR closed/merged and `main` points to that exact merge commit.
- Main push workflows have started: CI run `49342147768` and Kandoo App run `49342147506` (both queued at initial post-merge check). Monitor these before releasing the main-latest Setup.
- PR-run Setup artifact `kandoo-hub-c87-setup-exe`: artifact ID `16785075455`, 92,131,244 bytes ZIP, artifact digest `sha256:2d802a4acbbbfa46ddbdccc07df87d9e701d417968a4613ed4b54b695fa24824`. This is the artifact archive digest, NOT yet the extracted Setup.exe SHA-256. Do not represent it as the executable hash.
- PR-run smoke artifact ID `16784206846`; artifact archive digest `sha256:7e23aaadb10fcff58e3335043be4f76943fb7743c154fef19b25a9233c0f3645`.
- PO must still install and confirm visible launch on their own PC before marking the original no-window defect accepted. Do not touch Windows SmartScreen; it remains PO-owned.
- Next: monitor main workflows on merge commit, verify the published main-latest Setup artifact and compute/record the actual Setup.exe SHA-256; then provide PO the exact new installer link and concise test instructions.


## 2026-12-14 17:02 UTC — Post-merge main CI started
- Verified main is exactly merge commit `16bff5090c58ef882304485cd7a1408420872de0` (PR #169 merged/closed).
- Main CI run `49342147768` and Kandoo App run `49342147506` are now IN_PROGRESS on the merge commit. At latest poll, design evidence, board rendering, Linux build/tests, Windows build, and App tests + Windows + Android job are running; no failure reported.
- Keep delivery gated on these post-merge workflows, then retrieve the main-latest Setup artifact, verify its actual EXE SHA-256/manifest, and share the new installer to PO. Do not treat PR artifact ZIP digest as the EXE hash.


## 2026-12-14 17:18 UTC — Main workflows: App green; installer smoke still running
- On merge commit `16bff5090c58ef882304485cd7a1408420872de0`, Kandoo App workflow `49342147506` completed SUCCESS.
- Main CI `49342147768`: all jobs through Windows app/screenshots and Installer build completed SUCCESS; only Installer smoke job `151852858083` remains IN_PROGRESS at `Install and smoke-test the installer (C-87-fix-12)`. No failure reported. Smoke log endpoint is not yet available while the step is running.
- Main Setup artifact ID `16788591778` (`kandoo-hub-c87-setup-exe`) is present; archive size 92,097,857 bytes; archive digest `sha256:258aaa72891a1027a36c8c183e87bc060aad67123980e7112d925713ea02ffbe`. This is the ZIP artifact digest, not the inner Setup.exe SHA-256. Do not send as verified installer hash until extracted and checked.
- Next: wait for installer smoke completion and verify visible HWND/first launch/reopen markers, download the main artifact, inspect manifest and compute the exact Setup.exe SHA-256, then provide the PO the verified installer link. Do not mark user-PC acceptance before PO's own test.


## 2026-12-14 17:52 UTC — Verified main Setup delivery
- Main CI `49342147768` and Kandoo App `49342147506` on merge commit `16bff5090c58ef882304485cd7a1408420872de0`: SUCCESS.
- Installer smoke job `151852858083`: SUCCESS. Log evidence: visible HWND `393608`; first launch HWND `328086`; reopen HWND `393566`; Hub health 200 and same port on reopen; upgrade PASS; uninstall PASS; `SMOKE_ALL_HARD_CHECKS_PASSED`.
- Artifact `16788591778` ZIP SHA256 `258aaa72891a1027a36c8c183e87bc060aad67123980e7112d925713ea02ffbe`. ZIP contains only `Kandoo-Setup-x64.exe`, 92,576,123 bytes; extracted EXE SHA256 independently computed as `b128a5c23e859016ba4ae92185647894f62c069629929f6c5ac047fbaa65e54f`.
- Published `main-latest` release EXE has the same 92,576,123-byte size and GitHub asset digest; version 1.1.0.1921 from `16bff50`. Release URL: https://github.com/majid-ghanbari-dost/Kandoo/releases/download/main-latest/Kandoo-Setup-x64.exe . Unsigned moving build.
- PO PC acceptance pending; SmartScreen is PO-owned and untouched.

## 2026-12-14 21:29 +03:30 — GitHub status audit
- Verified product `main` HEAD `5dc49c0e7ab67fc283036d0264b074155b8dc6f9`; code merge #169 is `16bff5090c58ef882304485cd7a1408420872de0`; two later commits only refresh `docs/STATUS.md`.
- PR #169, main CI `49342147768`, Kandoo App `49342147506`, and installer smoke `151852858083` are successful. Visible HWND checks passed for normal launch, first launch and reopen; upgrade/uninstall passed. Published main-latest Setup artifact `16788591778`, EXE SHA-256 `b128a5c23e859016ba4ae92185647894f62c069629929f6c5ac047fbaa65e54f`. PO machine acceptance remains pending.
- Eight open PRs compared with current main: #165 (10/35 ahead/behind, superseded by #169); #159 (11/39, prior PO-confirmed Back behavior; do not redo); #146 (1/66, M-031 guard; runtime journeys/screenshots absent); #143 (3/72); #141 (36/76); #129 (80/66); #127 (1/205, mergeable=false); #88 (16/222, draft and owner visual gate pending). No stale branch is safe for direct merge.
- Issue #120 remains open for real customer-invoice light/dark audit; no current PR; old branch is 673 commits behind per last recorded issue evidence.
- Next recommended Technical Challenge is #146 only after source/diff comparison against current main and current navigation contracts. Governance unchanged: no code/rebase/merge until written challenge and PO approval. SmartScreen remains PO-owned.

## 2026-12-14 21:35 +03:30 — Technical Challenge prepared: M-031 unsaved invoice guard

### Exact current-main source comparison
- On current product main `5dc49c0`, `src/Kandoo.App/CreateInvoicePage.xaml.cs` does NOT capture a form baseline, register `KandooTopBar.SetLeaveGuard`, or override `OnBackButtonPressed`. This confirms the unsaved-invoice protection is not yet implemented on main.
- Current `KandooTopBar.cs` already exposes `SetLeaveGuard` and `NavigateBackAsync`; the shared navigation path already invokes the guard before popping. This keeps the required production scope narrow.
- PR #146's exact patch adds snapshot comparison for operation ID, customer phone, phone switch, print option, input fields and added invoice rows; it prompts before leaving dirty forms and routes system back through `NavigateBackAsync`. Successful issue continues to use its existing direct `Navigation.PopAsync()` path.
- PR #146 adds `InvoiceLeaveGuardTests.cs`, but these are source-text assertions plus pure snapshot comparison; they do not prove real Windows keyboard/mouse navigation or dialog behavior. Its PR description explicitly says real journeys/screenshots are not verified.

### Proposed bounded acceptance (no implementation started)
1. Rebase/port only the CreateInvoicePage guard and the necessary tests onto a fresh branch from current main; do not merge the 66-commit-old branch wholesale.
2. Verify clean form back has no prompt; any changed field/toggle/added row triggers prompt; “stay” preserves values; “leave without saving” returns to the correct parent.
3. Exercise top-bar Back and Windows system/Esc/Alt+Left back through the same guard; verify successful invoice issue still returns without a discard prompt.
4. Capture real Windows app evidence at the exact tested head; add behavioral tests where practical, not source-text-only acceptance. Run exact-head CI and App workflows.
5. Keep amount/status work explicitly blocked until the current C-PLAT invoice-list response contract is present; do not expand this guard patch to that item.

**Gate:** this is a Technical Challenge only. No branch, code, rebase, PR, or merge has been created. Await PO approval before implementation, consistent with standing governance.

## PO confirmation and Cloud mission queue correction — 2026-12-14 (latest PO statement)

### Windows startup defect — CLOSED by PO confirmation
- PO explicitly confirmed the Windows app was installed and tested on the PO's own computer and the no-window/startup failure is resolved.
- PR #169 is already merged into main (merge commit `16bff5090c58ef882304485cd7a1408420872de0`). Its visible-window CI smoke also passed. Mark the startup/no-window mission CLOSED; no further startup work or retest request unless PO reports a new regression. SmartScreen remains PO-owned.

### Active Cloud Desktop mission queue (preserve this order; one mission at a time)
1. **PO-06 customer detail panel root-cause investigation** — still the active mission. Merged #154/#164 and the PO-06 customer layout changes carried through #169 are preserved. Need actual customer-page runtime/layout evidence and establish whether any clipping/partial-render root cause remains. Do not infer completion from source assertions or generic screenshots. Investigation first; any code change requires a focused Technical Challenge and PO approval.
2. **PO-01 remaining contrast/accessibility audit** — product edit, invoices, settings, receivables, returns, review queue, home, and customers. Audit actual screens in light/dark; change only demonstrated defects.
3. **PO-12 full user-facing terminology audit** — nine-page audit; remove inappropriate technical terms such as HUB/هاب, port, URL where exposed to store users. Existing #151/#166 work is preserved.
4. **PO-10 cascading group/subgroup runtime acceptance** — typed search, scrolling, long lists, selection, editing and deletion. Existing #155/#158 implementation is preserved; validate before considering code changes.
5. **PO-09 session renewal acceptance** — real session expiry/401 behavior including the requested 60-minute test. Existing #148/#163 implementation is preserved.
6. **Runtime acceptance of already implemented work** — PO-02/03 navigation and top-bar placement; PO-05 backup destination picker; PO-07 RTL group/subgroup popover placement; PO-08 devices guidance. Do not rewrite completed code merely because runtime acceptance remains.
7. **Android delivery acceptance** — review app behavior on a real device/supported emulator, verify APK identity/hash and produce final Setup/APK manifest against an approved release commit.
8. **PO-04 Windows SmartScreen** remains PO-owned and excluded from assistant/Cloud execution.

### Explicitly not active / do not duplicate
- #159 back-tab: PO has confirmed the Back behavior works; no work unless a new regression is reported.
- #165 startup ownership: superseded by startup work carried into #169.
- #167 startup visible-window correction: its work is integrated in #169; #169 is merged and PO has now confirmed the installed Windows app launches. Closed.
- PR #146 M-031 unsaved-invoice guard is NOT the next Cloud Desktop mission in the agreed queue. A previous assistant status incorrectly promoted it; disregard that recommendation unless PO separately reprioritizes it.
- Open/stale PR inventory is not the Cloud mission queue. Preserve completed Cloud work and do not merge stale PRs without explicit PO approval.

### Execution discipline
- This addendum supersedes older queue statements in this file that still describe #159/#165/#167 as pending or put them ahead of PO-06.
- Work one mission at a time; update LIVE-HANDOFF and EXECUTION-LOG at every meaningful checkpoint. Verify current GitHub state and exact-head evidence before claims. No code, PR merge, or scope change without the applicable PO approval.


## 2026-12-14 — PO-06 runtime-evidence checkpoint (no reimplementation)

### Verified current implementation
- Product main is `5dc49c0e7ab67fc283036d0264b074155b8dc6f9`; the PO-06 responsive-layout change is present in `src/Kandoo.App/CustomersPage.xaml.cs` (commit `4d64781c226478d5352d1c4a9a2d736e383009c4`, included in the merged #169 line of work).
- PR #154 and PR #164 are already merged. Preserve their existing customer theme/layout work; do not recreate or port it again.
- Current code measures `MasterDetailGrid.Width` and uses a 720px threshold (380px master + 320px detail + 20px gap), rather than using the outer page width.
- Main CI run `49342147768`, Kandoo App run `49342147506`, and installer smoke job `151852858083` are SUCCESS. These establish build/CI/installer health, not customer-panel visual acceptance.

### Evidence audit — customer detail panel is NOT runtime-accepted yet
- Main run artifact `kandoo-design-evidence-app-screens` (ID `16786072500`) says only Setup light/dark were captured; Customers light/dark were explicitly skipped because the capture flow did not navigate to that page.
- `kandoo-windows-screens-c96` (ID `16785977654`) contains only Setup.
- `kandoo-customer-screens-c-and-cust` (ID `16786322013`) contains CustomerInvoices / CustomerInvoiceDetail and OTP screenshots, not the CustomersPage master/detail panel.
- Therefore do not claim PO-06 complete based on these artifacts or source-pinned tests. No valid real-app screenshot of the customer detail panel has been found.

### Next Cloud action — finish acceptance of existing work only
1. Use the existing current-main build and existing customer page; do NOT reimplement PR #154/#164/#169 changes and do NOT start a product-code patch.
2. Drive the real Windows app through its actual navigation to Customers. Use the existing synthetic-preview control only if live Hub data is unavailable, and label that data synthetic in evidence.
3. Capture the selected-customer detail card in both light and dark themes at the supported minimum window size and one wider size. Record exact window/content dimensions, DPI, selected customer state, and whether the detail card, labels, and invoice rows are fully visible without clipping or horizontal overflow.
4. Specifically validate the 720px breakpoint assumption: the customer table rows have fixed columns 130+130+120px, 32px horizontal padding and 24px column gaps (436px before the customer-name column). Confirm the master column really has enough width when the 720px side-by-side threshold is crossed; treat any mismatch as a finding, not permission to change product code.
5. Attach the actual screenshot files plus a truthful manifest and exact tested commit. If the page cannot be reached through current automation, report the precise navigation/capture blocker and the smallest automation-only remedy. Do not substitute Setup screenshots, synthetic compositions, or source assertions.
6. If a genuine product defect is demonstrated, stop at a focused Technical Challenge with reproduction and evidence; wait for PO approval before product code changes.

**Status:** PO-06 remains ACTIVE — implementation preserved; runtime visual acceptance pending. This checkpoint supersedes any implication that the merged layout code alone closes the mission.


## Standing PO directive — assistant owns completion of unfinished missions (2026-12-14)

- The assistant is the accountable PM/technical execution owner for the remaining Kandoo mission queue and must actively complete missions one by one; do not routinely hand unfinished work back to Cloud Desktop or ask the PO to trigger Cloud.
- Cloud Desktop is an executor/evidence source when useful, not the default owner or a required intermediary. The assistant must inspect the repository, implement permitted non-product automation/documentation fixes, run available checks, review evidence, and update this handoff directly.
- Preserve all completed/merged work. Never redo a closed mission, re-port an already merged implementation, or reopen a completed task without a demonstrated regression.
- Continue from the exact unfinished point left by prior Cloud work; close the gap rather than restarting the mission.
- For product-code changes, retain the existing governance: focused Technical Challenge first and explicit PO approval before implementation; no PR merge without PO approval.
- When a task genuinely requires access to the PO's local Windows device, a real account/device, or a decision only the PO can make, perform all preparatory work first and ask only for that specific unavoidable action. Do not use this exception to delegate ordinary repository work.
- Work sequentially through the corrected mission queue; update LIVE-HANDOFF and EXECUTION-LOG at meaningful checkpoints. Treat repository evidence as authoritative over agent status claims.
- This directive supersedes any older wording that frames the PO or Cloud Desktop as responsible for carrying out the assistant's remaining mission queue.


## PO-06 — assistant-led runtime verification in progress (2026-12-14)

- Assistant created isolated branch `assistant/po06-runtime-acceptance` from current product main `5dc49c0e7ab67fc283036d0264b074155b8dc6f9`; only the CI workflow's Stage-2 evidence branch condition was extended on this isolated branch. No product code or main branch was changed.
- CI run: `49358744283` — https://github.com/majid-ghanbari-dost/Kandoo/actions/runs/49358744283. The purpose is to run the existing installed-app Windows UI Automation evidence pipeline against current main-derived product code.
- Source-level PO-06 finding: customer row grid has fixed columns 130+130+120px, ColumnSpacing 8px across 3 gaps (24px), and horizontal padding 16px each side (32px): minimum row width = 436px. Detail card minimum = 320px; MasterDetailGrid spacing = 20px. Therefore side-by-side content threshold must be at least 436+320+20 = 776px, while current code uses 720px based on an incorrect 380px master width. This is a demonstrated source-level sizing mismatch; runtime evidence is still being collected.
- Do not change product code yet. First inspect actual Page-Customers screenshot and observed window bounds from the current-main-derived Windows run. If it confirms overflow in the 720–776px content-width band, prepare the focused Technical Challenge and obtain PO approval before changing the layout threshold.
- Existing PR #154/#164/#169 implementation remains preserved; no reimplementation and no merge.


## 2026-12-14 — Mission transition: PO-06/PO-01 closed; PO-12 audit started

- PO directly confirmed the Customers page issue is resolved in the newly installed Windows app. PO-06 closed; stop the pending visual evidence effort and preserve merged work.
- PO directly confirmed the contrast/readability issue is resolved in the newly installed Windows app. PO-01 closed; no further work unless a regression is reported.
- Current product main inspected for PO-12. Existing test `tests/Kandoo.App.Tests/PO12TechnicalWordsTests.cs` covers SetupWizard and Devices page only (Persian «هاب» string literal checks and exception leakage in wizard); it does not provide a complete nine-page terminology audit.
- `docs/questions/Q-C-HOLOO-09.md` is a historical open question, not current proof. It explicitly says authoritative wording for save failure, duplicate, name clash, and permission-refused messages needs PO/designer approval. Revalidate each cited leak on current main before proposing changes.
- Current-main spot checks still identify candidate visible-copy leaks requiring confirmation: Settings XAML labels mention «سرویس کندو»/Hub in status/support areas and contains a developer diagnostics panel; ReviewQueue status text says «اتصال مستقیم به Hub»/«اتصال هاب»; InvoiceDetails contains «ثبت ... در هاب»; Devices has a user-facing error path and a hidden/internal technical implementation; InvoicesList fallback says «تنظیمات هاب فراهم نشده است»; customer/returns data-source messages include HTTP 404 and «هاب». Need distinguish visible release surfaces from comments, logs, internal identifiers, and dev-only UI.
- No product code changed. Next step is to finish the current-main page-by-page visibility audit and prepare a focused PO-12 Technical Challenge with exact file/line, release visibility, proposed plain-Persian replacement, and any copy decision requiring PO ruling. Preserve #151/#166 and existing tests; no merge without approval.

**Status:** PO-06 CLOSED; PO-01 CLOSED; PO-12 ACTIVE.


## 2026-12-14 — PO-12 current-main audit checkpoint

Product main verified at `5dc49c0e7ab67fc283036d0264b074155b8dc6f9`. No product files changed.

Confirmed current release-visible copy issues:
1. Review queue action handlers expose raw HTTP status numbers in Persian messages (`ReviewQueuePage.xaml.cs` around 267, 323, 360, 402). The page also displays a review ID and a technical field-path placeholder (`customer.phone`).
2. Invoice detail void status exposes internal Hub architecture wording (`InvoiceDetailsPage.xaml.cs` around 115).
3. Customer directory fallback exposes Hub endpoint and HTTP 404 implementation details (`Logic/HubCustomersDataSource.cs` around 109).
4. Return outcomes expose Hub, API route `/returns`, and HTTP 404 (`Logic/HubReturnsDataSource.cs` around 287–291). Copy must preserve whether a return is only local or actually synchronized.
5. Settings release version check exposes numeric HTTP status and redacted exception detail; update-launch feedback exposes a raw URL (`SettingsPage.xaml.cs` around 760–804).
6. Devices pairing UI labels the address clearly but shows a raw IP:port URL placeholder; this may be needed for phone pairing and requires PO ruling before removal.

Explicitly excluded: Settings DiagnosticsCard and ReviewQueue DataSourceDevSection are hidden by default and developer-gated; their raw Hub/URL/token labels are not treated as release leaks without contrary runtime evidence. Existing PO12TechnicalWordsTests and #151/#166 changes are preserved. Historical Q-C-HOLOO-09 leak counts are not assumed current; stale items (Setup internal path, product agent question ID, etc.) need fresh confirmation before being called defects.

Existing approved text: `سرویس کندو در دسترس نیست` and `تلاش دوباره`. Open wording decisions remain for action failures, duplicate/name clash, permission refusal, customer-route unavailable, local-only return, and whether Store ID/version/LAN address remain visible. Prepare focused PO challenge; no product-code change or merge before explicit approval.

PO-06 and PO-01 closed by direct PO confirmation on installed Windows build.

**Status:** PO-12 ACTIVE — evidence collection done for first pass; PO approval required before copy/code changes.


## 2026-12-14 — PO-12 Technical Challenge approved in principle; execution gate pending

- PO agreed with the proposed terminology policy and user-facing copy direction.
- Created `challenges/PO-12-USER-FACING-TERMINOLOGY.md` (commit `a33694a775a12a581a1d8407d9dcf323ea5afc09`).
- The challenge records exact proposed copy for review queue, invoice void status, customer list fallback, three distinct return outcomes, update/download states, and the operational LAN endpoint.
- Important semantic finding: the current invoice-void click path only changes the status label; it does not persist or send a void event. The proposed copy explicitly avoids a false success claim.
- Return outcome copy preserves the exact distinction between synced return, local-only return with successful server stock adjustment, and local-only return without server stock adjustment.
- Review ID should be hidden from ordinary seller UI but retained internally/in support diagnostics. Friendly field-name mapping is conditional on preserving the API contract; no misleading placeholder-only change.
- No Kandoo product files were changed. PO's policy approval is recorded, but implementation is gated on explicit approval of the technical challenge. Merge remains a separate PO decision.
- Next: after challenge approval, implement on a focused branch, add/extend `PO12TechnicalWordsTests`, run CI, and present the unmerged PR for PO review.

**Status:** PO-12 audit complete; technical challenge published; implementation approval pending.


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
