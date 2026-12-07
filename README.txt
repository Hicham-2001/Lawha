بناء تطبيق APK لـ "لوحة الدرس" (بدون Android Studio)

1) أنشئ حساباً مجانياً في github.com ثم مستودعاً جديداً (New repository) باسم lawha.
2) ارفع كل محتويات هذا المجلد إلى المستودع (Add file > Upload files).
   تأكد أن المجلد المخفي .github/workflows/build-apk.yml وصل؛ وإن لم يصل:
   Add file > Create new file واكتب المسار .github/workflows/build-apk.yml والصق محتواه.
3) افتح تبويب Actions > Build APK > Run workflow. انتظر نحو 5 دقائق.
4) افتح عملية البناء الناجحة، ونزّل lawhat-aldars-apk من قسم Artifacts، فك الضغط، وانقل app-debug.apk إلى هاتفك وثبّته
   (فعّل "التثبيت من مصادر غير معروفة").

ملاحظة: حفظ الفيديو والصور داخل التطبيق يفتح نافذة المشاركة لاختيار "حفظ في الملفات" أو غيره.
