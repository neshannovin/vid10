# اصلاحات نسخه 2.1.1 — رفع کرش Native در شروع WPF

## تحلیل خطای GitHub Actions

کد خروج `-1073740791` معادل `0xC0000409` است؛ این یک Fail-Fast بومی ویندوز است و لزوماً خطای قابل‌گرفتن C# نیست. از روی کد خروج به‌تنهایی نمی‌توان ماژول مقصر را قطعی تعیین کرد.

## اصلاحات هدفمند

- غیرفعال‌کردن CET compatibility در apphost با `<CETCompat>false</CETCompat>` برای سازگاری با مسیرهای native/WPF ویندوز که از context restoration استفاده می‌کنند. این گزینه shadow-stack CET را برای apphost خاموش می‌کند؛ سایر محافظت‌های ویندوز مانند ASLR و DEP همچنان فعال می‌مانند.
- اجبار WPF به SoftwareOnly rendering؛ رابط برنامه فقط thumbnail و overlay دوبعدی نمایش می‌دهد و پردازش ویدیو همچنان توسط FFmpeg و در صورت پشتیبانی با encoder سخت‌افزاری انجام می‌شود.
- جداکردن WPF UI smoke test از اجرای FFmpeg؛ تست فقط ساخت پنجره، اتصال به PresentationSource و رندر اولیه را بررسی می‌کند. FFmpeg/FFprobe در مرحله مستقل قبلی اعتبارسنجی می‌شوند.
- افزودن Windows Error Reporting LocalDumps و ثبت Application Error/.NET Runtime در صورت شکست تست؛ در صورت کرش native فایل dump به‌عنوان Artifact تشخیصی منتشر می‌شود.
- اجرای smoke test با WorkingDirectory پوشه publish و مهلت 45 ثانیه.

## محدودیت تأیید

این پچ براساس سورس 2.1.0 و خطای ارائه‌شده آماده شده است. در محیط فعلی Windows/.NET SDK وجود ندارد؛ بنابراین کامپایل و اجرای واقعی WPF را از اینجا تأیید نمی‌کنم. Workflow روی Windows runner این کار را انجام می‌دهد و فقط پس از موفقیت تست پنجره، ZIP پورتابل را منتشر می‌کند. اگر هنوز Fail-Fast رخ دهد، Artifact تشخیصی dump و Event Log برای تعیین ماژول مقصر فراهم می‌شود.
