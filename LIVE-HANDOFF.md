# LIVE HANDOFF — Kandoo Executive

آخرین به‌روزرسانی: 2026-12-14 (UTC date)
وضعیت: بررسی فوری مشکل اجرا نشدن Windows App؛ هنوز رفع‌شده اعلام نمی‌شود.

## نقش‌ها و قواعد
- PO: کاربر؛ اختیار نهایی تصمیم‌ها و تأیید Merge.
- مدیر اجرایی/فنی: دستیار؛ ثبت تصمیم‌ها، بررسی مستقل شواهد GitHub، طراحی challenge و نظارت بر تحویل.
- Executor: Cloud Desktop/Agent در صورت ارجاع.
- هرگز ادعای Agent بدون بررسی GitHub و تست مستقل پذیرفته نیست.
- هیچ PR بدون تأیید صریح PO merge نمی‌شود.
- پیش از کدنویسی مرحله جدید: Technical Challenge + تأیید PO.
- هدف جاری: تشخیص و رفع قطعی بالا نیامدن اپ Windows؛ SmartScreen/signing با PO است و خارج از این مأموریت است.

## مخازن
- محصول: https://github.com/majid-ghanbari-dost/Kandoo
- دفتر handoff: https://github.com/majid-ghanbari-dost/kandoo-executive-handoff

## وضعیت فوری Windows startup
### شواهد بررسی‌شده در 2026-12-14
- PR #165 در مخزن Kandoo باز است، merged=false، mergeable=true؛ head: `0708b2d493db9cfa48f57e19eb0a75b6b854972b`; base SHA گزارش‌شده: `7ddf7c5c9f8503ebdcc0e35e822b04388e78f8dd`.
- هدف PR #165 اصلاح رقابت دو HubSupervisor در جریان Setup و انتقال supervisor دارای bootstrap proof به HubRuntime است. این یک نقص واقعی startup/setup است، اما هنوز ثابت نشده علت یگانه «هیچ پنجره‌ای باز نمی‌شود» باشد.
- `src/Kandoo.App/Program.cs` در Windows، `DISABLE_XAML_GENERATED_MAIN` را جایگزین entry point تولیدی SDK کرده و خودش `Microsoft.UI.Xaml.Application.Start(...)` را فراخوانی می‌کند. این مسیر حساس است و باید تا ایجاد WinUI App، MAUI initialization، ساخت Window و نمایش HWND ردیابی شود.
- `src/Kandoo.App/App.xaml.cs` در constructor، قبل از `InitializeComponent()`، `HubRuntime.EnsureStarted()` و `StartWatchdog()` را اجرا می‌کند. این ترتیب ریسک startup دارد و باید در challenge بررسی شود؛ PR #165 ظاهراً همین مسیر را تغییر می‌دهد.
- `Kandoo.App.csproj`: Windows target برابر net8.0-windows10.0.19041.0، OutputType=Exe، WindowsPackageType=None و define سفارشی `DISABLE_XAML_GENERATED_MAIN`.
- `--self-check` فقط Hub و owner-session را بدون UI بررسی می‌کند؛ موفقیت آن اثبات نمایش پنجره نیست.
- هنوز شواهد کافی برای تعیین قطعی crash/exit یا خطای WinUI وجود ندارد.

### مأموریت فنی فعال
1. بازبینی کامل PR #165: diff، تست‌های اضافه‌شده، CI و عقب‌ماندگی branch نسبت به main.
2. بررسی WinUI/Maui entrypoint و startup sequence، XAML App، MauiProgram، Window lifecycle و crash logging.
3. بررسی workflow ساخت Windows و اینکه آیا smoke test واقعاً process launch + visible window را می‌سنجد یا صرفاً self-check.
4. مقایسه commit فعلی main با release asset `main-latest` و تعیین دقیق اینکه Setup منتشرشده از کدام commit ساخته شده.
5. ارائه Technical Challenge مستند و پیشنهاد patch محدود؛ قبل از تأیید PO کد جدید نوشته یا PR merge نشود.
6. پس از تأیید: branch تازه از آخرین main، اصلاح و تست، PR مستقل، CI، Setup.exe واقعی، manifest و SHA-256؛ PO تصمیم‌گیر Merge است.

### لینک‌های کلیدی
- PR #165: https://github.com/majid-ghanbari-dost/Kandoo/pull/165
- مخزن Kandoo: https://github.com/majid-ghanbari-dost/Kandoo
- Release main-latest: https://github.com/majid-ghanbari-dost/Kandoo/releases/tag/main-latest

## وضعیت کاربر/تحویل
- کاربر اعلام کرده نسخه Windows را قبلاً حذف کرده؛ نیازی به درخواست نصب مجدد برای شروع تشخیص کد نیست.
- کاربر نگران بالا نیامدن برنامه است؛ اولویت مطلق فعلی، رفع واقعی این مشکل است.
- کاربر مسئول SmartScreen است؛ از او برای بررسی SmartScreen درخواست نشود مگر خودش مطرح کند.
