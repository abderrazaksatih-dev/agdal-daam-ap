# بناء ملف APK لتطبيق الدعم الممتد — مدرسة لأكدال الرائدة

يحتوي هذا المجلد على النسخة المحدثة من التطبيق (`www/index.html`) مهيأة للتحويل الفوري إلى تطبيق أندرويد (`.apk`) عبر **Capacitor**.

## الطريقة 1: البناء السحابي التلقائي بدون تثبيت أي برنامج (GitHub Actions)
1. أنشئ مستودعاً جديداً على [GitHub](https://github.com) وارفع جميع ملفات هذا المجلد إليه.
2. انتقل إلى تبويب **Actions** في المستودع، ثم شغّل **Build Android APK**.
3. بعد انتهاء البناء (دقيقتان تقريباً)، قم بتحميل ملف `agdal-daam-app-debug.apk` وتثبيته مباشرة على الهاتف.

## الطريقة 2: البناء محلياً عبر Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
ثم من قائمة Android Studio اختر: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
