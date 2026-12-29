# My Project — APK / بناء ملف APK

App name on the phone / اسم التطبيق على الهاتف: My Project
Package id / معرف الحزمة: com.orvex.myproject

This folder was exported from ORVEX CODE. A browser cannot compile an APK,
so GitHub builds it for free with GitHub Actions (Capacitor wraps your web
project in a real Android app). The result is a **debug APK**: perfect for
installing and testing on your own phone, but not for the Play Store.

## Steps (English)
1. Create a new empty repository on github.com (any name, public or private).
2. Unzip this download, then upload ALL of its contents to the repository
   (Add file → Upload files). Make sure the folders www and .github are
   included — .github is hidden on some systems, so enable "show hidden
   files" if you cannot see it.
3. Open the repository's "Actions" tab. The "Build APK" workflow starts
   automatically (or press "Run workflow"). Wait a few minutes.
4. Open the finished run and download the "app-debug-apk" artifact.
5. Unzip it, copy app-debug.apk to your phone, and tap it to install.
   Android may ask you to allow installing from your browser/files app
   ("install unknown apps") — allow it for this install.

To update the app later: export again from ORVEX CODE, replace the www
folder in the repository, and push — a new APK builds automatically.

## الخطوات (بالعربية)
١. أنشئ مستودعاً جديداً فارغاً في github.com (أي اسم، عام أو خاص).
٢. فك ضغط هذا الملف، ثم ارفع كل محتوياته إلى المستودع
   (Add file ثم Upload files). تأكد من رفع مجلدي www و .github —
   مجلد .github مخفي في بعض الأنظمة، ففعّل "إظهار الملفات المخفية"
   إذا لم تره.
٣. افتح تبويب "Actions" في المستودع. ستبدأ عملية "Build APK" تلقائياً
   (أو اضغط "Run workflow"). انتظر بضع دقائق.
٤. افتح العملية المنتهية ونزّل ملف "app-debug-apk" من قسم Artifacts.
٥. فك ضغطه، انسخ app-debug.apk إلى هاتفك، واضغط عليه للتثبيت.
   قد يطلب أندرويد السماح بالتثبيت من المتصفح أو مدير الملفات
   ("تثبيت تطبيقات غير معروفة") — اسمح بذلك لهذا التثبيت.

لتحديث التطبيق لاحقاً: صدّر من جديد من ORVEX CODE، واستبدل مجلد www
في المستودع، وادفع التغيير — وسيُبنى APK جديد تلقائياً.

ملاحظة: هذا APK تجريبي (debug) للتجربة الشخصية على هاتفك، وليس للنشر
في متجر Play.
