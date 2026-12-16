# LIVE HANDOFF — Kandoo Executive

آخرین به‌روزرسانی: 2026-12-16
وضعیت: PR #170 (ابطال فاکتور) با تأیید PO ادغام شد؛ commit `c8a9415577e88480cf209e0c8933fb356b682cfd`؛ CI و App روی head پیش از ادغام سبز؛ بررسی CI پس از ادغام در انتظار.
وضعیت: PR #169 ادغام شده؛ CI اصلی و Installer smoke سبز؛ Setup نهایی منتشر شده؛ پذیرش روی رایانه PO در انتظار.

## نقش‌ها و قواعد
- PO: کاربر؛ اختیار نهایی تصمیم‌ها و تأیید Merge.
- مدیر اجرایی/فنی: دستیار؛ ثبت تصمیم‌ها، بررسی مستقل شواهد GitHub، طراحی challenge و نظارت بر تحویل.
- Executor: Cloud Desktop/Agent در صورت ارجاع.
- ادعای Agent بدون بررسی GitHub و تست مستقل پذیرفته نیست.
- هیچ PR بدون تأیید صریح PO merge نمی‌شود.
- پیش از کدنویسی مرحله جدید: Technical Challenge + تأیید PO.
- هدف جاری: تشخیص و رفع قطعی بالا نیامدن Windows App؛ SmartScreen/signing با PO است و خارج از این مأموریت است.

## مخازن
- محصول: https://github.com/majid-ghanbari-dost/Kandoo
- دفتر handoff: https://github.com/majid-ghanbari-dost/kandoo-executive-handoff

## Technical Challenge — Windows startup (2026-12-14)

### وضعیت فعلی GitHub و خروجی‌ها
- main فعلی: `2ec36de35c1760b4ddf279d5ee753175600b09e3` (در زمان بررسی).
- PR #165: https://github.com/majid-ghanbari-dost/Kandoo/pull/165 — باز، merged=false، mergeable=true؛ head `0708b2d493db9cfa48f57e19eb0a75b6b854972b`.
- PR #165 نسبت به main فعلی diverged است: 10 commit جلو، 16 commit عقب؛ merge مستقیم یا استفاده از آن به‌عنوان branch آماده تحویل توصیه نمی‌شود.
- CI PR #165 سبز است: runهای 49234790819 و 49234790812؛ تمام jobهای اجراشده success هستند.
- این CI سبز بودن، نمایش واقعی پنجره را اثبات نمی‌کند: smoke فعلی عمدتاً ماندن process و پاسخ Hub health را بررسی می‌کند؛ بررسی معتبر `MainWindowHandle`/قابل‌مشاهده بودن HWND در آن دیده نشد.
- Release `main-latest` شامل Setup.exe با حجم 92,593,451 bytes و SHA-256 برابر `99adaa13bfa6ca5bd19391a53eff82191b919dcbf61e23f8104af88605d54888` است. متن Release می‌گوید Windows build از commit `08e9699336b96bba23b99ba00f253cf76bd9bb41` ساخته شده؛ این commit از main فعلی عقب‌تر است و PR #165 را شامل نمی‌شود.
- لینک Setup فعلی: https://github.com/majid-ghanbari-dost/Kandoo/releases/download/main-latest/Kandoo-Setup-x64.exe

### یافته‌های کد
1. `Program.cs` در Windows مسیر entry point سفارشی دارد: `DISABLE_XAML_GENERATED_MAIN` فعال است و `Program.Main` خودش `Microsoft.UI.Xaml.Application.Start(...)` را صدا می‌زند. این مسیر باید به‌صورت واقعی تا ایجاد و نمایش Window بررسی شود.
2. `--self-check` پیش از ساخت هر شیء UI اجرا می‌شود؛ فقط Hub و owner-session را تست می‌کند، نه WinUI/MAUI یا پنجره را.
3. `Kandoo.App.WinUI.App` در سازنده ابتدا `InitializeComponent()` را اجرا می‌کند و سپس WinUI UnhandledException را وصل می‌کند. ثبت AppDomain/TaskScheduler handler در `MauiProgram.CreateMauiApp()` انجام می‌شود؛ بنابراین خطاهای زودهنگام پیش از رسیدن به این مراحل ممکن است در گزارش فعلی ثبت نشوند.
4. `App.xaml.cs` در main فعلی، پیش از `InitializeComponent()` و قبل از تعیین root page، `HubRuntime.EnsureStarted()` و `StartWatchdog()` را اجرا می‌کند. این ترتیب با Setup wizard دو supervisor می‌سازد و می‌تواند مسیر Setup را مختل کند.
5. PR #165 این race را هدف گرفته: شروع Hub را تا تشخیص root page عقب می‌اندازد و supervisor دارای bootstrap proof را بعد از تکمیل Setup به HubRuntime منتقل می‌کند. این اصلاح منطقی و مرتبط است، اما ثابت نمی‌کند مشکل عدم نمایش اولین پنجره را به‌تنهایی حل می‌کند.
6. تست‌های PR #165 برای بخش عمده منطق، source-text assertion هستند؛ برای اثبات startup واقعی WinUI کافی نیستند.

### نتیجه و پیشنهاد فنی
- علت قطعی «پنجره اصلاً بالا نمی‌آید» هنوز از شواهد موجود قابل اعلام نیست.
- دو مسئله قطعی و مرتبط داریم: (الف) race در مالکیت Hub در Setup؛ (ب) فقدان تست قابل‌مشاهده بودن پنجره و ثبت crash در مراحل بسیار ابتدایی startup.
- پیشنهاد: branch تازه از آخرین main ساخته شود؛ اصلاح ownership از PR #165 به‌صورت کنترل‌شده منتقل/بازبینی شود؛ instrumentation مرحله‌ای از ابتدای `Program.Main` اضافه شود؛ smoke ویندوزی process exit، crash log، HWND و visible window را صریحاً assert کند؛ سپس Setup.exe جدید از همان SHA تولید و manifest/SHA ثبت شود.
- هیچ کدی در این مرحله تغییر نکرده و PR #165 merge نشده است. تأیید PO برای اجرای patch و تست‌های جدید لازم است.

## وضعیت کاربر/تحویل
- کاربر اعلام کرده نسخه Windows را قبلاً حذف کرده؛ تشخیص از روی کد و CI بدون نصب مجدد ادامه می‌یابد.
- اولویت مطلق فعلی، رفع واقعی مشکل اجرای Windows App است.
- کاربر مسئول SmartScreen است؛ از او برای بررسی SmartScreen درخواست نشود مگر خودش مطرح کند.

## اجرای اصلاح Windows startup — PR #167
- PO در 2026-12-14 اجرای patch و تست را صریحاً تأیید کرد.
- شاخه تازه از آخرین main ساخته شد: `fix/windows-startup-diagnostics-visible-window-20261214`.
- PR مستقل: https://github.com/majid-ghanbari-dost/Kandoo/pull/167
- Head فعلی: `d05e0607cfc4f34e15483bfdf585279b63912665`; base main: `2ec36de35c1760b4ddf279d5ee753175600b09e3`; ahead 9 / behind 0.
- تغییرات: اصلاح رقابت supervisorها (انتقال اصلاحات مرتبط PR #165 روی main جدید)، ثبت early-startup در `%LOCALAPPDATA%\Kandoo\logs\windows-startup.log`، instrumentation در WinUI/MAUI/WindowChrome و تبدیل smoke از process-alive نرم به تست سخت HWND قابل‌مشاهده در launch/relaunch.
- تست‌های منبع برای ترتیب ثبت diagnostics و الزام visible-window اضافه شدند؛ تست‌های اختصاصی ownership نیز در `M025HubSetupOwnershipTests.cs` اضافه شدند.
- CI PR #167: run CI شماره `49276450128` و Kandoo App `49276450077` در وضعیت pending هنگام آخرین بررسی؛ نتیجه هنوز معلوم نیست.
- PR #167 باز است، merged=false، mergeable=true. هیچ Merge انجام نشده است.
- شرط موفقیت: Windows build/test/installer smoke سبز و annotations شامل `SMOKE_MAUI_WINDOW_PASS`, `M025_WINDOW_FIRST_LAUNCH_PASS`, `M025_WINDOW_REOPEN_PASS`.
- اگر CI شکست خورد، failure را از job logs استخراج و همین PR را اصلاح می‌کنیم؛ Setup تازه فقط پس از موفقیت تست‌ها و تأیید نهایی PO تحویل می‌شود.

- آخرین head پس از افزودن تست‌های regression مالکیت Hub: `d05e0607cfc4f34e15483bfdf585279b63912665`.
- آخرین CI مربوط به این head در صف اجرا است؛ runهای 49276639231/49276649622 (CI) و 49276639225/49276649740 (Kandoo App) pending هستند. Run قبلی روی source تقریباً یکسان، Windows build و Ubuntu build/test و Hub publish smoke را با موفقیت گذرانده؛ Windows app/screenshots و Windows tests هنوز در حال اجرا هستند.

## پیگیری نتیجه CI در 2026-12-14 — PR #167
آخرین بررسی مستقیم GitHub:
- PR #167 باز است، merged=false و mergeable=true؛ هیچ Merge انجام نشده.
- head: `d05e0607cfc4f34e15483bfdf585279b63912665`.
- CI run `49276639231`: موفق — Changed paths، Ubuntu build/test، design evidence، render design boards، Windows build، Windows tests و Hub publish/C-14/C-22 smokes.
- همان CI هنوز در job `Windows app and screenshots` و گام `Capture Setup wizard screenshots light+dark (C-DESIGN M-016)` در حال اجراست. Installer smoke هنوز در فهرست jobهای اجراشده گزارش نشده؛ بنابراین نتیجه Setup/installer smoke نهایی نیست.
- Kandoo App run `49276639225` روی همین SHA با موفقیت کامل شده است (App tests + Windows + Android).
- اجرای جدیدتر Kandoo App run `49276649740` هنوز در حال اجراست؛ گام جاری `Build Android Release APK (C-59)`.
- نتیجه فعلی: build و تست‌های Windows و Hub سبز هستند، اما تا پایان screenshots/installer smoke و بررسی artifactها، تحویل Setup.exe جدید و ادعای رفع کامل startup تأیید نمی‌شود.

- به‌روزرسانی بعدی 2026-12-14: CI هنوز in_progress است؛ job Windows app/screenshots از capture تصویر Setup wizard به capture تصاویر App screens light+dark (M-017) رسیده است. این نشان می‌دهد workflow پیش رفته، ولی installer-smoke job هنوز آغاز/گزارش نشده است.
- Kandoo App run 49276649740 همچنان در مرحله Build Android Release APK است؛ اجرای قبلی 49276639225 برای همان SHA با success کامل شده.


## نتیجه قطعی‌تر CI و Installer smoke — 2026-12-14 (بررسی مستقیم GitHub)
- PR #167 همچنان open، merged=false و mergeable=true است؛ PO هنوز Merge را تأیید نکرده و هیچ Merge انجام نشده است.
- Head بررسی‌شده: `d05e0607cfc4f34e15483bfdf585279b63912665`.
- CI run موفق و کامل: `49276639231`؛ همه jobهای اصلی success شده‌اند، شامل Windows build، Windows tests، Ubuntu build/test، Hub publish smokes، Windows app/screenshots، Installer و Installer smoke. فقط Stage-2 evidence captures به‌صورت skipped ثبت شده است.
- Kandoo App run `49276649740`: success؛ job واحد App tests + Windows + Android موفق است.
- مهم‌ترین مدرک: لاگ job Installer smoke شماره `151619704067` صریحاً این سه annotation را ثبت کرده:
  - `SMOKE_MAUI_WINDOW_PASS hwnd=524822`
  - `M025_WINDOW_FIRST_LAUNCH_PASS hwnd=2884116`
  - `M025_WINDOW_REOPEN_PASS hwnd=2949652`
- همان Installer smoke همچنین installer/layout/data-folder/Hub، upgrade و uninstall را PASS کرده و `SMOKE_ALL_HARD_CHECKS_PASSED` ثبت شده است.
- Windows app/screenshots job `151611907586` نیز موفق بوده و تمام مراحل build، chrome screenshots، Setup wizard screenshots، app screens light/dark و publish app را گذرانده است.
- Artifactهای run موفق موجود و منقضی‌نشده‌اند؛ از جمله `kando-install-smoke`، `kando-hub-c87-setup-exe` (92,080,215 bytes)، `kando-app-win-x64` و screenshots/evidence artifacts.
- یک CI اجرای مجدد/جدیدتر روی همین SHA با run `49276649622` در زمان بررسی هنوز in_progress بود؛ در آن، Windows tests و Windows app/screenshots در حال اجرا بودند. این را از run کامل موفق `49276639231` جدا نگه می‌داریم.
- نتیجه فنی: اکنون شواهد CI نشان می‌دهد installer واقعاً برنامه را اجرا کرده و HWND قابل‌مشاهده را در اجرای معمول، first launch و reopen پیدا کرده است. این یک موفقیت مهم و واقعی است؛ اما هنوز تضمین نمی‌کند روی دستگاه PO هم تمام شرایط یکسان باشد.
- تحویل نهایی هنوز بسته نشده: PR #167 Merge نشده؛ Release رسمی از همین SHA منتشر نشده؛ SHA-256 خود فایل Setup.exe این artifact هنوز به‌صورت مستقل ثبت نشده است. هیچ‌یک از این‌ها را ادعای انجام‌شده تلقی نکن.
- گام بعدی: بررسی artifact/manifest و تطبیق installer با head دقیق؛ استخراج SHA-256 و ثبت آن؛ سپس ارائه PR برای تأیید PO. SmartScreen/signing همچنان خارج از scope و مسئول PO است.


## Installer artifact بررسی و هش شد — 2026-12-14
- Artifact رسمی CI از run موفق `49276639231` با شناسه `16748388295` دانلود و محتوای ZIP بررسی شد.
- ZIP دقیقاً یک فایل دارد: `Kandoo-Setup-x64.exe` با اندازه 92,558,485 bytes.
- SHA-256 خود Setup.exe که پس از استخراج مستقل محاسبه شد: `61234151bddb9ff7bcc450c0619d834f05ce5b96a89dc0a2e437187a19ba8462`.
- SHA-256 آرشیو ZIP: `7474a5a9ae5bb0b0704d71972b38c2fb9bc279db29a7a578e63c2a7aaf898321`.
- Artifact به run موفق و head دقیق `d05e0607cfc4f34e15483bfdf585279b63912665` متصل است. این یک Setup واقعی است و Installer smoke موفق آن را نصب، اجرا، upgrade و uninstall کرده است.
- این فایل هنوز Release عمومی جدید نیست؛ PR #167 همچنان open و merged=false است. فایل را به‌عنوان نسخه نهایی/قابل توزیع عمومی معرفی نکن.
- CI run دیگر `49276649622` روی همان head هنوز in_progress است؛ run کامل `49276639231` و Kandoo App `49276649740` موفق‌اند.
- تصمیم Merge همچنان با PO است. گام بعد: بازبینی نهایی diff و manifest، سپس ارائه Merge gate به PO؛ پس از تأیید Merge، انتشار Release و ثبت checksum/manifest نهایی.


- تکمیل بررسی artifact شواهد: `kandoo-install-smoke` (ID `16747993721`) نیز دانلود و بازبینی شد؛ ZIP شامل `smoke-outcome.txt` با متن دقیق `Installer smoke (C-95 layout): all hard checks passed` و لاگ واقعی Inno Setup است. لاگ Setup مسیر `Kandoo-Setup-x64.exe` در CI را تأیید می‌کند.
- CI اجرای دوم `49276649622` هنوز فقط Windows tests و Windows app/screenshots را در حال اجرا نشان می‌دهد؛ run کامل و موفق `49276639231` همچنان مرجع اصلی evidence برای installer smoke است.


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


## PO correction — reclassify completed Cloud work (2026-12-14)

PO clarified that the Windows app top-bar Back button is already fixed and worked correctly in the Setup candidate downloaded and installed by PO. Therefore:
- #159 is **not an active task for the assistant**. Do not rebase, modify, retest, or merge it as part of the assistant's work unless PO later reports a regression.
- The fact that #159 remains open on GitHub does not override PO's successful runtime confirmation for the installed candidate.
- #165's Hub-supervisor ownership change was ported into #167. Treat #165 as superseded/duplicate work; do not merge or rework it independently.
- #167's startup diagnostics/visible-window work has passed CI and PO install-and-launch confirmation. It is Cloud-completed work awaiting PO's merge/release decision; do not rewrite it or take its merge decision away from PO.
- General execution rule: preserve Cloud's completed work. The assistant should select only genuinely unfinished or near-complete missions, inspect the existing implementation and evidence first, and make the smallest safe additive change. Avoid duplicate implementation, branch replacement, or loss of Cloud work.
- Work strictly one mission at a time. At each checkpoint update this handoff and EXECUTION-LOG. Never merge any PR without PO approval.

### Corrected mission queue
1. Do not touch #159, #165, or #167 absent a new PO-reported defect or explicit request. #159 has PO runtime confirmation; #165 is superseded by #167; #167 awaits PO merge/release decision.
2. Next assistant investigation: PO-06 customer detail panel — establish the exact remaining defect/root cause beyond merged mitigations #154/#164. Investigation only first; any code change requires a focused technical challenge and PO approval.
3. Then, one at a time, assess remaining PO-01 contrast and PO-12 terminology gaps using existing merged code and current design references; patch only proven gaps.
4. Then validate PO-10 cascading group/subgroup behavior and PO-09 session renewal using existing merged implementations before considering code changes.
5. Runtime acceptance for merged PO-02/03/05/07/08 and Android artifact/device validation remain separate acceptance tasks, not invitations to rewrite completed code.
6. PO-04 SmartScreen remains PO-owned.

Current active assistant mission: **PO-06 root-cause investigation only**. No product code has been changed for this mission yet.


## PO-06 customer detail panel — source audit checkpoint (2026-12-14)

Reviewed current main after merged PRs #154 and #164, plus the canonical Customers design reference.

### Existing Cloud work preserved
- #154 is merged. It introduced a responsive stack below 1500px and theme-aware customer rows; its own validation explicitly left root-cause analysis/runtime UI evidence pending.
- #164 is merged. It changed the detail column to 320px and added `MinimumWidthRequest=320`; it added a source-level regression assertion, not a rendered-window test.
- Current `CustomersPage.xaml` and `.xaml.cs` contain both changes. No files or product code were modified in this investigation.

### Findings
- The current responsive handler uses `CustomersPage.Width` with a 1500px breakpoint, rather than the actual available width of `MasterDetailGrid`.
- The page content is separately constrained by `MaximumWidthRequest=1080`, and the sidebar/padding consume additional horizontal space. Therefore the page-width breakpoint is only an indirect proxy for the width actually available to the table and detail card.
- The canonical `docs/design/Customers.dc.html` reference shows the master list and detail card side-by-side at a 1280px preview, with a 380px minimum master region and a 280px minimum detail region. Current code instead stacks below 1500px. This is a responsive behavior mismatch, but by itself does not prove the reported clipping root cause.
- Existing tests assert source strings/constant values. They do not measure rendered layout, clipping, horizontal overflow, or visibility at actual Windows window sizes.
- PR #154's own body explicitly says root-cause analysis and runtime evidence remain pending. #164 does not close that evidence gap.

### Technical conclusion
The remaining gap is not a reason to rewrite #154/#164. The smallest safe next step is a focused responsive-layout correction that bases the decision on the measured available width of `MasterDetailGrid` (with the design's minimum widths), plus a Windows UI/layout regression at representative widths. Preserve the 320px detail minimum and existing theme/data behavior. Do not change data loading, selection, or the customer-detail content.

### Current state
- Source audit completed; root cause is not yet proven by runtime reproduction.
- No product code changed; Cloud changes remain intact.
- PO decision required before the focused layout patch/test is implemented.
- Current assistant mission remains PO-06 until approved and verified, or explicitly deferred by PO.


## PO-06 implementation checkpoint — PR #168 (2026-12-14)

PO approved the focused implementation after the source audit. A minimal patch was created on a new branch from current main, preserving Cloud's merged #154/#164 work.

- PR: https://github.com/majid-ghanbari-dost/Kandoo/pull/168
- Branch: `fix/po06-customer-panel-measured-width-20261214`
- Exact head: `5afadcf5577446c2f7277293daf1192395da1520`
- Base: main `2ec36de35c1760b4ddf279d5ee753175600b09e3`
- Only two files changed: `src/Kandoo.App/CustomersPage.xaml.cs` and existing `tests/Kandoo.App.Tests/PO01CustomerDetailLayoutTests.cs`.
- Layout now responds to `MasterDetailGrid.Width`; side-by-side threshold is 380px master + 320px detail + 20px gap = 720px. Side-by-side keeps a fixed 320px detail column; narrow mode stacks the card below the list.
- Existing #154/#164 320px XAML minimum, theme handling, customer selection/data flow, and design files are untouched.
- Regression test extended to verify measured grid width, design minimums, and removal of the outer-page width decision.
- PR created open/unmerged. CI runs queued at checkpoint: CI run `49286985861`; Kandoo App run `49286985870`.
- Runtime visual/layout acceptance is not yet established. Inspect exact-head CI and artifacts before declaring done; do not merge without PO approval.

Current active mission remains PO-06 until exact-head checks and available Windows visual evidence are reviewed. No other mission may start yet.


## PO-06 regression-gate correction — 2026-12-14

- First exact-head app test run on #168 exposed one stale source-pinned assertion in Cloud's existing `PO01ThemeGateCustomersTests`: it still required the superseded 1500px outer-page breakpoint. This was not an app compile failure; the test suite reported 605 passed / 1 failed.
- Preserved the existing test and updated its PO-06 assertion to verify the new measured `MasterDetailGrid.Width` behavior and the 380/320/20 design minimums.
- Removed the redundant new assertion block from `PO01CustomerDetailLayoutTests`; its original XAML 320px minimum-width test is restored unchanged.
- Latest PR head is now `38a3722f14cc870457e220eab757cec834a2dc47`, still based directly on main `2ec36de35c1760b4ddf279d5ee753175600b09e3`. Final diff remains exactly two files: `CustomersPage.xaml.cs` and the existing `PO01ThemeGateCustomersTests.cs`.
- New exact-head CI runs queued/pending: CI `49287658841` (and duplicate push-triggered `49287647394`); Kandoo App `49287659014` (and duplicate `49287647354`). Older failed run `49286985870` is superseded by the updated head.
- Do not close PO-06 yet. Verify the updated app test, exact-head CI, Windows app publish, and installer smoke evidence; then report the remaining runtime visual acceptance gap if CI does not supply a real CustomersPage capture. No merge without PO approval.


## PO-06 exact-head CI progress — 2026-12-14

Latest code head remains `38a3722f14cc870457e220eab757cec834a2dc47`.

- Latest CI run `49287647394` is in progress. Completed successfully: Changed paths, Ubuntu build+tests, all-screen design evidence, design-board rendering, and Windows solution build. Windows Hub publish/smokes and Windows test jobs are still in progress.
- Latest Kandoo App run `49287659014` is in progress at `Install MAUI workloads`; the app-logic test and Windows/Android app publishes have not started yet. Duplicate push-triggered run `49287647354` is at the same step. No result is claimed for either.
- The previous exact-head app test failure was specifically the stale PO-06 assertion and has been corrected on the current head; the new run must confirm it.
- PR #168 remains open, unmerged, and mergeable. No merge or release action has been taken.
- Do not close PO-06 or start the next mission until the latest head's checks finish and the customer-directory runtime layout evidence is reviewed. Design-board renders are not runtime proof.


## PO-06 exact-head validation checkpoint — 2026-12-14

Current PR head: `38a3722f14cc870457e220eab757cec834a2dc47`.

### Exact-head evidence
- Kandoo App workflow `49287659014`: **success**. App tests `605/605` passed; self-contained Windows app publish succeeded; Android Debug and Release APK builds succeeded; branch release-publish rehearsal passed (`PUBLISH_REHEARSAL_OK`).
- Windows app artifact: `kandoo-app-c50-win-x64`, artifact ID `16751474740`, SHA256 `f4dc1e3726866017f7b2fb0db32125cf5df7d33ab4776f9727b8032b28d7db81`.
- Android Debug artifact ID `16751546546`; Android Release APK + certificate artifact ID `16751891296`.
- CI run `49287647394`: Linux build/tests, Windows solution build, design board rendering, all-screen design evidence, Hub publish and C-14/C-22 smokes, and Windows test job all succeeded. Windows test job reports Core 150/150, Cloud 59/59, Hub 154/154, Capture 24/24, HolooConnector 64/64 (451/451 total).
- Remaining CI job: Windows app/screenshots job `151649101342` is still in the advisory window-chrome capture step; Setup captures, app-screen capture and upload, then installer job should follow.
- Current app screenshot scripts explicitly do not navigate to CustomersPage; they only retain distinct frames and therefore cannot be treated as PO-06 runtime layout proof. No customer-directory screenshot is yet proven.
- No installer artifact or installer-smoke result has yet been confirmed for this exact head.

### Acceptance state
Code + unit/source tests + Windows/Android builds are green. PO-06 is not fully closed until the exact-head Windows app/installer jobs complete and the customer-directory layout is visually checked in the resulting candidate. PR #168 remains open/unmerged. Do not start the next mission or merge without PO's explicit approval.


## PO-06 live status correction — direct GitHub verification (2026-12-14 16:22 +03:30)

This section supersedes the earlier checkpoint that still showed the Windows app/screenshots job pending. The exact PR #168 head remains `38a3722f14cc870457e220eab757cec834a2dc47`.

### Verified current state
- PR #168: OPEN, merged=false, mergeable=true; base main `2ec36de35c1760b4ddf279d5ee753175600b09e3`; 4 commits; 2 files changed; no merge performed.
- Kandoo App run `49287659014`: completed SUCCESS. App tests 605/605; Windows self-contained app publish succeeded; Android Debug and Release APK builds succeeded; branch release-publish rehearsal passed.
- CI run `49287647394`: Linux build/tests, Windows solution build, design evidence, board rendering, Windows tests, and Windows app/screenshots job all completed successfully.
- Windows tests: Core 150/150, Cloud 59/59, Hub 154/154, Capture 24/24, HolooConnector 64/64; total 451/451.
- Windows app/screenshots job `151649101342`: SUCCESS. Window chrome light/dark, Setup wizard light/dark, Windows screen captures, app design-evidence captures, customer invoice captures, and app publish upload all completed. These captures do NOT establish that the CustomersPage was navigated to or that PO-06 layout was visually verified.
- Exact-head Windows app artifact: `kando-app-win-x64`, ID `16751992127`, size 94,909,170 bytes; artifact digest SHA256 `46c0fbf309830e684ab6bf8c00421059af790abd7273492f7d8b8982e924af20` (digest is for the artifact archive, not a separately verified extracted EXE).
- Exact-head Android Release APK artifact ID `16751891296`; Android Debug APK artifact ID `16751546546`.
- Installer job `151656334920` is now running. Its staging/runtime diagnosis completed; current step is building `Kandoo-Setup-x64.exe`. No Setup artifact, installer smoke result, extracted EXE hash, or release link is confirmed yet.
- A second CI run `49287658841` for the same head is also in progress; it is a duplicate push-triggered run and must not be confused with the largely completed run `49287647394`.

### PO-06 acceptance decision
- Code and automated checks are green on the exact head.
- The remaining gates are: (1) finish installer build and inspect any candidate artifact/smoke; (2) obtain real CustomersPage runtime visual evidence at representative widths (1280px and minimum 1024px), or have PO inspect the exact-head installable candidate.
- Design boards and generic app captures are not substitutes for the customer-directory runtime check.
- Do not merge PR #168 or start another mission until PO-06 acceptance is closed and PO explicitly authorizes any merge.

### Active next actions
1. Poll CI run `49287647394`, installer job `151656334920`, and the same-head duplicate CI run `49287658841`.
2. When installer completes, inspect smoke outcome, exact artifact ID/name/size, manifest and hashes; provide only a verified GitHub Actions artifact URL.
3. Keep this handoff synchronized with each material status change. Preserve all merged Cloud work; do not touch the user's SmartScreen task.


## PO-06 installer artifact produced and independently hashed — 2026-12-14

Follow-up to the previous status checkpoint; exact PR #168 head is unchanged: `38a3722f14cc870457e220eab757cec834a2dc47`.

- Installer job `151656334920` completed SUCCESS. Inno Setup build succeeded; branch release-publish rehearsal succeeded. Main release publish and Stage-2 candidate publish/verification were correctly skipped by workflow conditions; no release was published.
- Setup artifact: `kando-hub-c87-setup-exe`, artifact ID `16753038030`, ZIP size 92,107,728 bytes, archive SHA256 `a7ce058a65a9eb19e8ad6df5996da0741388185ad0ec2d71ffb0c17e6a148866`.
- Downloaded and inspected the exact artifact ZIP. It contains exactly one file: `Kandoo-Setup-x64.exe`, size 92,585,994 bytes. Independently computed EXE SHA256: `b6a07f0a44851630293a8b50dfa32c04fa61d5c4b4f80307e368187bde2869a6`.
- Verified artifact URL: https://github.com/majid-ghanbari-dost/Kandoo/actions/runs/49287647394/artifacts/16753038030 (GitHub Actions ZIP download; artifact expires 2026-12-21 unless retained by GitHub).
- This workflow's Installer job builds and uploads the Setup, but no dedicated installer-smoke job/result is present in the observed job/step list for this run. Do NOT claim install/upgrade/uninstall smoke passed for PR #168.
- CI run `49287647394` still reports workflow-level in_progress despite the Installer job and Windows app/screenshots job completing successfully; check remaining jobs and final run conclusion before treating the entire workflow as green. Same-head PR-triggered run `49287658841` is also still in progress.

### Immediate PO acceptance gate
The candidate is now available for PO installation. PO-06 is not closed until the customer directory is inspected at 1280px and at the app's minimum 1024px width (side-by-side/stacked behavior, clipping, horizontal overflow, detail card visibility). PO owns SmartScreen; do not make SmartScreen part of this acceptance request. No PR merge or public release has been made.


## PO-06 final CI + installer-smoke result — 2026-12-14

This update supersedes the earlier note that installer smoke was not yet present. The job was discovered on a subsequent job-list refresh and independently inspected.

- CI run `49287647394` is now completed with conclusion SUCCESS. All listed jobs succeeded; Stage-2 evidence captures were skipped by condition.
- Installer smoke job `151657195149` completed SUCCESS. Steps: download exact Setup artifact, install, run installer smoke, publish smoke annotations, upload smoke artifact.
- Verified smoke log annotations:
  - `SMOKE_STEP=1_installer PASS`
  - `SMOKE_STEP=2_layout PASS`
  - `SMOKE_STEP=2b_data_folder PASS` (data folder under LocalAppData\\Kandoo)
  - `SMOKE_STEP=3_hub PASS`
  - `SMOKE_STEP=4_maui PASS` (process remained running after 15s)
  - `M025_LAUNCH1 ... health=200 within15s`
  - `SMOKE_STEP=4a_app_hub PASS` (Hub closed on app close and reopened on the same port)
  - `SMOKE_STEP=4b_upgrade PASS`
  - `SMOKE_STEP=4c_uninstall PASS`
  - `SMOKE_OUTCOME=Installer smoke (C-95 layout): all hard checks passed`
  - `SMOKE_ALL_HARD_CHECKS_PASSED`
- Smoke artifact `kandoo-install-smoke`, ID `16753272137`, 25,212 bytes, SHA256 `4acb0eff867bb7681551afe4f73d52cf1f26b621c06d8c76a32934a391356ed8`; downloaded ZIP contains `setup-inno.log` and `smoke-outcome.txt`; outcome text independently read and confirms all hard checks passed.
- Important limitation: this PR #168 smoke asserts installer/layout/data-folder/Hub health, app process survival, Hub restart/reopen, upgrade and uninstall. It does NOT assert a visible Win32 HWND/window; do not conflate it with PR #167's stronger visible-window smoke.
- Setup artifact remains ID `16753038030`, with extracted EXE SHA256 `b6a07f0a44851630293a8b50dfa32c04fa61d5c4b4f80307e368187bde2869a6` and size 92,585,994 bytes.
- Kandoo App run `49287659014` is SUCCESS (605/605 app tests, Windows app publish, Android Debug/Release builds). CI run `49287647394` SUCCESS (451/451 Windows tests plus all other CI jobs and installer smoke).
- Duplicate PR-triggered CI run `49287658841` was still in progress at last poll; primary run `49287647394` is the completed passing evidence set.

### Remaining PO-06 gate
Automated CI and installer smoke are green. The only remaining acceptance for this focused mission is PO visual confirmation of the customer directory at 1280px and minimum 1024px, including panel visibility/clipping and responsive transition. Generic app captures do not navigate to CustomersPage. PR #168 remains OPEN and unmerged; no release was published. Do not start the next mission until PO-06 is accepted. No SmartScreen work is assigned to the assistant.


## BLOCKER — PO reports PR #168 Setup installs but Kandoo does not open (2026-12-14)

PO manually downloaded and installed the exact candidate Setup artifact `kandoo-hub-c87-setup-exe` (artifact ID `16753038030`; PR #168 head `38a3722f14cc870457e220eab757cec834a2dc47`) and reports that Kandoo still does not launch after installation. Treat this as a real user-machine launch failure; the candidate is NOT accepted and must NOT be recommended as a working release.

### Correction to earlier confidence
- Installer smoke job `151657195149` was green, but inspection of its script/log shows a false-positive gap: the first MAUI check starts `Kandoo.App.exe` and accepts the process remaining alive after 15 seconds (`SMOKE_MAUI_PASS`) without checking that a visible desktop window/usable UI was created.
- The later M-025 checks verify Hub `/health` (HTTP 200), Hub shutdown/reopen and same-port behavior. They do not prove the user can see or interact with the app window.
- Therefore previous wording that the installer smoke proved the app launched was too strong. The smoke proves installer/layout/data-folder/Hub health and process survival only. User's report overrides this incomplete CI proxy.

### PR scope / isolation facts
- PR #168 changes only `src/Kandoo.App/CustomersPage.xaml.cs` and `tests/Kandoo.App.Tests/PO01ThemeGateCustomersTests.cs`. No installer/startup/bootstrap source file is changed in this PR. Do not assume PO-06 layout code is the root cause; investigate packaging/entrypoint/startup and exact installed logs first.
- Do not merge PR #168, do not call this Setup a successful candidate, and do not start another mission until the launch regression is diagnosed and a corrected exact-head installer passes a stronger visible-window smoke and PO confirmation.
- Preserve the PO-06 changes and all completed Cloud work. No broad revert or unrelated rewrite.

### Next diagnostic actions
1. Reproduce the same candidate install on a clean Windows runner and assert an actual visible top-level window for `Kandoo.App.exe` (not merely process existence or Hub health); capture process exit code, HWND/window title, stdout/stderr, app logs, Hub logs, and Windows Application event errors.
2. Compare installed payload and launch shortcut/command against the last user-confirmed working installer; verify exact artifact provenance and entrypoint.
3. Obtain the user's observed symptom (no window/no response vs an error dialog) and relevant local app logs before changing production code.
4. Add a hard CI gate that fails if the app process stays alive but no visible usable window is created within a bounded interval; keep Hub checks separate.
5. Update this handoff with the diagnosis, minimal fix, exact-head CI evidence, new installer artifact + SHA, and PO retest result.


## PO symptom clarification + startup source inspection — 2026-12-14

- PO clarified the exact local symptom for PR #168 Setup artifact: clicking Kandoo produces no visible window and no error message/dialog. This does not yet establish whether the app process never starts, exits immediately, or remains hidden; do not infer process state from the symptom alone.
- Reconfirmed PR #168 candidate identity: artifact ID `16753038030`, Setup.exe SHA-256 `b6a07f0a44851630293a8b50dfa32c04fa61d5c4b4f80307e368187bde2869a6`, built from head `38a3722f14cc870457e220eab757cec834a2dc47`. User has already installed/tested this exact artifact; do not ask them to reinstall it.
- Inspected exact-head source `Program.cs`, `App.xaml.cs`, `MauiProgram.cs`, `Kandoo.App.csproj`, and `HubRuntime.cs`. Windows uses a custom `Program.Main` because `DISABLE_XAML_GENERATED_MAIN` is set; it explicitly calls `Microsoft.UI.Xaml.Application.Start(... new Kandoo.App.WinUI.App())`. This is a high-priority startup boundary to validate end-to-end, but source inspection alone does not prove it is defective.
- `App.xaml.cs` runs `HubRuntime.EnsureStarted()` and `StartWatchdog()` before `InitializeComponent()` and before assigning `MainPage`. EnsureStarted has a 15-second synchronous launch budget. This is another high-priority stage to instrument, but no causal conclusion yet.
- `MauiProgram.CreateMauiApp()` registers global crash handlers and lifecycle callbacks; `Platforms/Windows/App.xaml.cs` subscribes to WinUI UnhandledException after its `InitializeComponent()`. The crash-report implementation path has not yet been located/read, so early-startup exception coverage remains unverified.
- Installer smoke source `scripts/Invoke-InstallerSmoke.ps1` explicitly describes MAUI launch as SOFT and checks only process survival for 15 seconds. The workflow's later M-025 process launch checks Hub health/reopen, not HWND visibility. Shortcut test only checks that Start Menu shortcut exists and its target file exists; it does not activate the shortcut or verify arguments/working directory/window.
- These gaps explain why CI could pass while PO sees no window. They do not yet identify the root cause. PR #168 only changes customer-layout code/tests; preserve it and do not broadly revert or blame it without evidence.
- Active mission remains Windows no-window diagnosis. Next: inspect the exact installer/shortcut definition and publish layout; add earliest possible startup-stage/crash breadcrumbs and a hard visible-window assertion in an interactive Windows runner; compare with the previously PO-confirmed working build if its artifact/run can be identified. No merge, no new mission, no SmartScreen work.


## Exact comparison: previously PO-confirmed PR #167 vs failing PR #168 — 2026-12-14

- Compared the same startup files at PR #167 head `d05e0607cfc4f34e15483bfdf585279b63912665` (the earlier candidate PO confirmed opened) and failing PR #168 head `38a3722f14cc870457e220eab757cec834a2dc47`.
- Confirmed PR #168 was branched from main `2ec36de35c1760b4ddf279d5ee753175600b09e3`, not from PR #167, and therefore omitted the startup work present in #167.
- Material `Program.cs` difference: #167 registers `WindowsStartupDiagnostics` at the very beginning of Main and wraps COM initialization / WinUI Application.Start / callback in diagnostic try/catch, logging stage names and returning failure code on exception. #168 has none of this early-startup instrumentation or guarded startup path.
- Material `App.xaml.cs` difference: #167 removes synchronous Hub start from the App constructor and moves it into `CreateWindow`, only for non-Setup roots; the Setup wizard retains its proof-bearing Hub supervisor and stops it if not adopted. #168 instead calls `HubRuntime.EnsureStarted()` and `StartWatchdog()` in the App constructor BEFORE `InitializeComponent()` and before deciding whether the root page is Setup. This reintroduces the startup/Setup supervisor ownership race that #167 explicitly corrected.
- Material `MauiProgram.cs` difference: #167 adds stage diagnostics around MAUI creation, window creation, and WindowChrome configuration; #168 omits them.
- This is a concrete regression relative to the earlier PO-confirmed working candidate and a strong likely explanation for the no-window behavior, especially the restored early synchronous Hub startup before UI initialization. It is not yet a local reproduction, so describe it as the leading root-cause candidate rather than absolute proof.
- Proposed minimal recovery: preserve PR #168's two-file customer layout change, but rebuild its candidate on top of the exact PR #167 startup correction (or cherry-pick only the reviewed startup commits with conflict review), then run the hard visible-HWND installer smoke and produce a new artifact. Do NOT merge either PR or discard Cloud work. Requires explicit PO approval for this integration patch.


## PO-approved Windows startup recovery branch — 2026-12-14

- PO explicitly approved integrating the earlier PO-confirmed Windows startup correction into the PR #168 PO-06 customer-layout change.
- Created combined branch `fix/po06-restore-windows-startup-20261214`, head `5220423a19a98f561b03dcc28f0ca912d4cbdcc0`. It is a two-parent integration commit retaining PR #168 head `38a3722f14cc870457e220eab757cec834a2dc47` and PR #167 startup head `d05e0607cfc4f34e15483bfdf585279b63912665`.
- Combined tree restores nine files from #167: `.github/workflows/ci.yml`, `App.xaml.cs`, `HubRuntime.cs`, `MauiProgram.cs`, `Program.cs`, `SetupWizardPage.xaml.cs`, `WindowsStartupDiagnostics.cs`, and the two startup/Hub ownership regression tests. It retains #168's two customer-layout files unchanged. Compare against main shows 11 changed files total; no unrelated customer work was discarded.
- New PR #169: https://github.com/majid-ghanbari-dost/Kandoo/pull/169 . Open, unmerged, currently mergeable. It includes a HARD installed-app visible-HWND check in CI (visible top-level window within 30 seconds; first launch and reopen HWND assertions), in addition to the startup diagnostics and ownership tests. This is stronger than the old process-survival/Hub-only smoke.
- PR #168 was closed as superseded by #169 after leaving a comment explaining that all its PO-06 changes are retained in #169. It was NOT merged. PR #167 remains historical/source reference; no merge was performed.
- Exact-head runs currently in progress: CI push run `49336839609`; Kandoo App push run `49336839949`; Kandoo App PR run `49336953261`. Do not claim green until results are fetched. Do not provide another Setup to PO until installer workflow passes visible-window gate and artifact identity is verified.
- Next: monitor all exact-head workflows, inspect installer smoke evidence including `SMOKE_MAUI_WINDOW_PASS` and HWND reopen evidence, then provide the new Setup artifact for PO retest. No merge or next mission until PO confirms visible launch.


## 2026-12-14 — PR #169 تازه‌سازی زنده CI و Installer
- بازخوانی مستقیم GitHub در ساعت 16:52 UTC: PR #169 هنوز OPEN، merged=false، mergeable=true؛ head دقیق همچنان `5220423a19a98f561b03dcc28f0ca912d4cbdcc0` و base `2ec36de35c1760b4ddf279d5ee753175600b09e3` است.
- Kandoo App در هر دو رویداد Push و Pull Request با موفقیت کامل شده است: runهای `49336839949` و `49336953261`.
- CI اصلی هر دو رویداد به مرحله Windows Installer رسیده است. Push run `49336839609`: job Installer با شناسه `151832793528` در حال ساخت Setup.exe است؛ تمام مراحل قبلی از جمله Windows app/screenshots و build/testها موفق‌اند.
- Pull Request run `49336953085`: همه jobهای قبلی از جمله Windows app/screenshots موفق‌اند؛ job Installer با شناسه `151833677808` در صف اجراست.
- گام بعدی پس از پایان Installer: بررسی job وابسته `Installer smoke` و الزام واقعی HWND قابل‌مشاهده در launch و reopen؛ همچنین استخراج artifact و ثبت SHA-256 فایل EXE. صرف سبز بودن App workflow یا زنده ماندن process برای پذیرش کافی نیست.
- هیچ Merge انجام نشده؛ PR #169 تا عبور smoke نصب/پنجره و بررسی هویت Setup باز می‌ماند. مجوز مشروط PO برای Merge فقط پس از اثبات موفقیت کامل معتبر است.


## 2026-12-14 — PR #169 Installer smoke آغاز شد
- به‌روزرسانی مستقیم GitHub در 16:53 UTC: Push CI run `49336839609`، job ساخت Installer شماره `151832793528` با SUCCESS تمام شد؛ Setup.exe و fallback ZIP به‌عنوان artifact آپلود شدند.
- Installer smoke همین اجرا با job شناسه `151833989921` اکنون IN_PROGRESS است؛ گام جاری `Install and smoke-test the installer (C-87-fix-12)` است. این همان آزمون نصب/اجرای برنامه و بررسی HWND است.
- PR CI run `49336953085` نیز به مرحله ساخت Setup.exe رسیده؛ job Installer شماره `151833677808` هنوز در گام Build Kandoo-Setup-x64.exe است.
- Kandoo App هر دو run موفق است. هیچ شکست گزارش نشده، اما smoke هنوز نتیجه نداده و هیچ SHA نهایی برای Setup ثبت نشده است.
- LIVE-HANDOFF و EXECUTION-LOG در این نوبت دوباره از آخرین نسخه main خوانده و به‌روز شدند. Merge تا PASS شدن smoke روی اجرای PR و بررسی artifact متوقف می‌ماند.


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


## 2026-12-14 17:52 UTC — Main CI and final Setup verified
- Main CI run `49342147768` on merge commit `16bff5090c58ef882304485cd7a1408420872de0` completed SUCCESS; main Kandoo App run `49342147506` also SUCCESS.
- Installer smoke job `151852858083` completed SUCCESS. Actual log markers: `SMOKE_MAUI_WINDOW_PASS hwnd=393608`, `M025_WINDOW_FIRST_LAUNCH_PASS hwnd=328086`, `M025_WINDOW_REOPEN_PASS hwnd=393566`, Hub health HTTP 200 on same port after reopen, `SMOKE_STEP=4b_upgrade PASS`, `SMOKE_STEP=4c_uninstall PASS`, and `SMOKE_ALL_HARD_CHECKS_PASSED`.
- Main Setup artifact ID `16788591778`; downloaded ZIP SHA256 `258aaa72891a1027a36c8c183e87bc060aad67123980e7112d925713ea02ffbe`. ZIP contains exactly `Kandoo-Setup-x64.exe` (92,576,123 bytes). Independently extracted and computed EXE SHA256: `b128a5c23e859016ba4ae92185647894f62c069629929f6c5ac047fbaa65e54f`.
- Release `main-latest` asset `Kandoo-Setup-x64.exe` (92,576,123 bytes) reports the same SHA256; version 1.1.0.1921, built from merge commit `16bff50`. Download: https://github.com/majid-ghanbari-dost/Kandoo/releases/download/main-latest/Kandoo-Setup-x64.exe . This is an unsigned moving build, not a signed stable release.
- The actual EXE was extracted to the working delivery path `/mnt/data/Kandoo-Setup-x64.exe` and independently hashed to the same value.
- PO must install and confirm visible launch on their own PC. Windows SmartScreen remains PO-owned; do not touch it. Do not mark user-PC acceptance before that confirmation.

## 2026-12-14 21:29 +03:30 — Executive refresh: main verified, backlog re-triaged

- Current product main HEAD: `5dc49c0e7ab67fc283036d0264b074155b8dc6f9`; its two latest commits after PR #169 are CI-generated `docs/STATUS.md` refreshes. Product code remains at merge commit `16bff5090c58ef882304485cd7a1408420872de0`.
- PR #169 is merged and closed. Main CI `49342147768`, Kandoo App `49342147506`, and Installer smoke `151852858083` are SUCCESS. Smoke verified visible HWND on normal launch, first launch and reopen, plus upgrade/uninstall. Main-latest Setup artifact `16788591778`; extracted EXE SHA-256 `b128a5c23e859016ba4ae92185647894f62c069629929f6c5ac047fbaa65e54f`; version 1.1.0.1921, unsigned moving build. PO local acceptance remains unconfirmed.

### Open PRs compared against current main `5dc49c0`
- #165: 10 ahead / 35 behind. Hub ownership fix already included by merged #169; superseded, do not merge/re-port.
- #159: 11 ahead / 39 behind. Back-tab re-presentation fix; do not reopen without fresh PO evidence because PO previously confirmed top Back works in downloaded build.
- #146: 1 ahead / 66 behind; 2 files / +68 lines. M-031 unsaved-invoice discard guard exists on old branch; real keyboard/mouse journeys and screenshots unverified. Amount/status item blocked on C-PLAT list-response fields. Best candidate for next narrow Technical Challenge, not direct merge.
- #143: 3 ahead / 72 behind; customer invoice product-row parity. Stale; no direct merge.
- #141: 36 ahead / 76 behind; navigation journey/parent-based back. Broad stale branch; no direct merge and do not disturb PO-accepted Back behavior.
- #129: 80 ahead / 66 behind; audit/capture gate. Broad stale branch; no direct merge.
- #127: 1 ahead / 205 behind; Android no-customer-number invoice flow; mergeable=false and stale. Do not merge or port wholesale.
- #88: 16 ahead / 222 behind; DEF-05 backup schedule display. Draft; owner visual acceptance remains required; no direct merge.

### Open standalone issue
- #120 remains OPEN/Backlog: customer invoice pages dark-mode audit. Last recorded branch evidence says 0 ahead / 673 behind; no current C-AND-CUST PR. Required evidence is real app light/dark screenshots of CustomerInvoicesPage and CustomerInvoiceDetailPage; synthetic captures do not count.

### Executive next steps
- Do not use open PR count as a completion percentage; several PRs are stale or superseded.
- #169 is CI/artifact complete; only PO's own install/visible-launch confirmation remains. SmartScreen/signing stays PO-owned.
- Recommended next technical focus: #146 M-031 unsaved-invoice guard. First compare its two-file diff against current main and current navigation contracts, verify whether behavior already exists, and define the smallest exact-head Windows journey test. No code, rebase, merge, or scope expansion before a written Technical Challenge and PO approval.
- Keep #165 flagged as superseded by #169 and #159 as previously PO-accepted behavior; do not spend executor cycles on either.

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


## 2026-12-14 — PO confirmation: PO-06 and PO-01 closed; PO-12 active

- PO confirms the customer detail page issue (PO-06) is resolved in the newly installed Windows build and reports no remaining problem. Close PO-06; do not spend more time on the isolated screenshot run or re-open it absent a new regression. Preserve all merged implementation.
- PO confirms the contrast/readability issue (PO-01) is also resolved in the newly installed Windows build. Close PO-01; do not reopen absent a new regression.
- The isolated assistant branch `assistant/po06-runtime-acceptance` and run `49358744283` were investigation-only; no product code or main branch changes were made. Their unfinished visual evidence is no longer a blocker because the PO has accepted the installed build.
- **Current active mission: PO-12 — store-facing terminology audit.** Inspect current main and merged work only; preserve completed PO-12 work from #151/#166 and existing `PO12TechnicalWordsTests`. Identify actual visible strings still exposing internal terms (Hub/هاب, HTTP status, ports, URL/localhost, raw IDs/tokens, internal paths, build hashes, agent question IDs). Distinguish user-visible release UI from developer-only diagnostics gated off in production.
- The existing `docs/questions/Q-C-HOLOO-09.md` records unresolved wording ownership and asks for an authoritative string set; it is dated 2026-12-07 and must be reconciled against current main before treating its leak counts as current.
- Existing approved language includes `سرویس کندو در دسترس نیست` and `تلاش دوباره`. Do not invent final product copy for other message categories or change product code without a focused Technical Challenge and explicit PO approval. No PR merge without PO approval.
- After PO-12, continue with PO-10, PO-09, runtime acceptance of existing implementations, then Android delivery acceptance, per corrected queue. SmartScreen remains PO-owned and excluded.

**Current status:** PO-06 CLOSED by PO confirmation; PO-01 CLOSED by PO confirmation; PO-12 ACTIVE — repository audit in progress, no product code changed.


## PO-12 — current-main visibility audit checkpoint (2026-12-14)

**Product baseline:** `majid-ghanbari-dost/Kandoo` main `5dc49c0e7ab67fc283036d0264b074155b8dc6f9`. No product files changed.

### Confirmed candidate leaks in release-visible flows
- **Review queue:** `ReviewQueuePage.xaml.cs` writes raw HTTP status numbers into `IssueStatusLabel` on action failures (around lines 267, 323, 360, 402). The XAML also exposes the review ID, asks for a technical field path (placeholder `customer.phone`), and exposes a hidden-by-default developer section; only the first three are visible candidate issues, while dev-only fields are not a release defect.
- **Invoice details:** `InvoiceDetailsPage.xaml.cs` says `درخواست ابطال ثبت شد (ساختن رخداد ابطال در هاب).` (around line 115); replace internal architecture wording with truthful store language after PO copy approval.
- **Customers:** `HubCustomersDataSource.cs` returns the literal `مسیر خواندن مشتری‌ها در هاب ... (HTTP 404)` to the page (around line 109). This is a visible endpoint-implementation detail, not appropriate store copy.
- **Returns:** `HubReturnsDataSource.cs` returns messages exposing `هاب`, `/returns`, and `HTTP 404` (around lines 287–291). Preserve the distinction between local recording and server synchronization; do not mask this behavior or claim synchronization that did not occur.
- **Settings / update:** release-visible version check writes numeric HTTP codes and redacted exception text into `AppVersionStatusLabel` (around lines 760–774); release update-launch status prints the raw release URL (around lines 789–804). The displayed app version and Store ID need an explicit product decision on whether they remain visible or move into copied diagnostics.
- **Devices:** the release UI has a friendly label for the local network address but its placeholder is a raw URL with IP and port (around line 140). This value may be operationally necessary for phone pairing, so retain only if PO confirms the manager is expected to copy/enter it.
- **Developer-only UI excluded from release findings:** Settings `DiagnosticsCard` is explicitly `IsVisible=False` and documented as visible only under `DevToolsGate`; ReviewQueue's `DataSourceDevSection` is also `IsVisible=False`. Do not count those internal Hub/URL/token fields as store-visible unless a release capture disproves the gate.

### Prior work preserved / findings not repeated as current
- Existing `PO12TechnicalWordsTests.cs` covers SetupWizard and Devices page Persian-Hub literals plus Setup exception text; it does not cover the visible action/error copy above.
- The historical `Q-C-HOLOO-09.md` is not treated as current evidence. Product #151/#166 work remains preserved. Earlier audit claims about Setup path, product agent question ID, and other strings must be rechecked before inclusion; they were not promoted to confirmed current findings in this checkpoint.

### Governance / next action
- Existing approved service-unavailable wording remains `سرویس کندو در دسترس نیست` / `تلاش دوباره`.
- Do not invent final copy for failed save, duplicate/name clash, permission denied, local-only return, or unsupported customer route. Prepare one focused PO-12 Technical Challenge with exact replacement proposals and ask for approval. No product code changes until explicit PO approval; no PR merge without approval.
- PO-06 and PO-01 are CLOSED by direct PO confirmation from the newly installed Windows build. The isolated PO-06 screenshot run is no longer a blocker.

**Status:** PO-12 ACTIVE — audit evidence gathered, product-code changes blocked pending PO copy/scope ruling.


## PO-12 — Technical Challenge نهایی شد؛ منتظر تأیید اجرایی PO (2026-12-14)

- PO سیاست پیشنهادی اصطلاحات را تأیید کرد؛ این تأیید به‌معنای مجوز Merge نیست.
- سند چالش فنی با متن‌های دقیق و معیارهای پذیرش ساخته شد: [PO-12 Technical Challenge](https://github.com/majid-ghanbari-dost/kandoo-executive-handoff/blob/main/challenges/PO-12-USER-FACING-TERMINOLOGY.md).
- ممیزی کد نشان داد پیام ابطال فعلی صرفاً برچسب موفقیت تنظیم می‌کند و رخداد ابطال را ذخیره/ارسال نمی‌کند؛ بنابراین متن صادقانه پیشنهادی «امکان ابطال فاکتور در این نسخه هنوز فعال نیست.» است. پیاده‌سازی قابلیت ابطال خارج از این مأموریت است.
- سه وضعیت برگشت از هم تفکیک شده‌اند: همگام‌سازی موفق، ثبت محلی همراه با به‌روزرسانی واقعی موجودی سرویس، و ثبت محلی بدون تغییر موجودی سرویس. متن هر وضعیت نباید ادعای همگام‌سازی کاذب داشته باشد.
- شناسه داخلی بازبینی از UI عادی پنهان می‌شود؛ داده و گزارش پشتیبانی حفظ می‌شود. نگاشت فارسی فیلدهای شناخته‌شده فقط در صورت حفظ قرارداد API و امکان تست وارد scope خواهد شد.
- URL خام دانلود و کدهای HTTP/Exception از پیام عادی حذف می‌شوند؛ نشانی شبکه محلی دستگاه برای جفت‌سازی گوشی باقی می‌ماند.
- هیچ فایل محصولی تغییر نکرده است. گام بعدی فقط پس از تأیید اجرایی PO: شاخه مستقل، patch محدود، تست‌های PO12 و CI. PR بدون تأیید جداگانه PO ادغام نمی‌شود.

**وضعیت:** PO-12 — سیاست واژگانی تأیید شد؛ Technical Challenge آماده است؛ اجرای کد در انتظار تأیید اجرایی سند.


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
