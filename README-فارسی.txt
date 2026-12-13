ساخت APK برنامه Fruit Manager
================================

راه اول (بدون کامپیوتر قوی، فقط با GitHub) ← پیشنهادی
1) در سایت github.com ثبت‌نام کنید و یک مخزن (Repository) جدید بسازید.
2) تمام فایل‌های این پوشه را (با پوشه‌ی .github) در مخزن آپلود کنید.
3) به تب Actions بروید ← «Build APK» ← Run workflow.
4) بعد از حدود ۵ دقیقه، پایین صفحه‌ی اجرا در بخش Artifacts فایل fruit-manager-apk را دانلود کنید.
5) فایل APK را روی گوشی بفرستید و نصب کنید (اجازه‌ی «نصب از منبع ناشناس» را بدهید).

راه دوم (روی کامپیوتر خودتان)
1) Node.js 20 و Android Studio را نصب کنید.
2) در پوشه‌ی پروژه این دستورها را بزنید:
   npm install
   npx cap add android
   npx capacitor-assets generate --android
   npx cap sync android
   npx cap open android
3) در Android Studio از منوی Build ← Build APK(s) استفاده کنید.

تغییر نام یا شناسه‌ی برنامه: فایل capacitor.config.json
تغییر ظاهر یا امکانات: فایل www/index.html
یادآوری: داده‌ها روی همان گوشی ذخیره می‌شوند. فونت وزیرمتن برای نمایش بهتر به اینترنت نیاز دارد و بدون اینترنت فونت پیش‌فرض نشان داده می‌شود.
