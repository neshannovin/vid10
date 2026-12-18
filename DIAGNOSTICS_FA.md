# عیب‌یابی Batch Video Studio 2.1.1

- فقط ZIP پورتابل منتشر می‌شود. ZIP را کامل Extract کنید و `BatchVideoStudio.exe` را از پوشه استخراج‌شده اجرا کنید.
- گزارش شروع: `%LOCALAPPDATA%\BatchVideoStudio\logs\startup.log`
- اجرای همراه با عیب‌یابی: `Run-With-Diagnostics.cmd`
- اگر برنامه پیش از ایجاد گزارش بسته شود، در Event Viewer بخش Windows Logs > Application خطاهای `Application Error` و `Windows Error Reporting` را بررسی کنید.
- نسخه 2.1.1 برای پایداری WPF از SoftwareOnly rendering استفاده می‌کند؛ این فقط رندر رابط کاربری را تغییر می‌دهد و encoder ویدیویی FFmpeg را مجبور به CPU نمی‌کند.
- CET compatibility برای apphost خاموش شده تا با مسیرهای native ناسازگار با CET سازگار باشد. این تصمیم یک سازگاری‌پذیری هدفمند است و در نسخه‌های بعدی، پس از شناسایی ماژول مقصر، قابل بازبینی خواهد بود.
