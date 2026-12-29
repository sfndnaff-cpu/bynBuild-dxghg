# تطبيق الجوال — سيد القرار: محاكاة الدول الواقعية

هذه الحزمة جاهزة لتحويل اللعبة إلى **تطبيق أندرويد (APK)** أو تثبيتها كتطبيق ويب (PWA).

## المحتويات
- `www/index.html`: أحدث نسخة كاملة من اللعبة (44 دولة، 14 مادة خام، موسيقى، قوائم مستقلة، خريطة قابلة للتقريب والتوسيع، وحفظ تلقائي).
- `www/manifest.json`: إعدادات تثبيت التطبيق على الجوال (PWA).
- `capacitor.config.json` و `package.json`: إعدادات مشروع أندرويد (Capacitor).
- `.github/workflows/build-apk.yml`: ملف بناء **APK تلقائي** عبر GitHub Actions بدون الحاجة لتثبيت Android Studio.

## أسهل طريقة للحصول على ملف APK (بدون كمبيوتر قوي)
1. فك ضغط هذا الملف على جهازك.
2. أنشئ مستودعاً جديداً (Repository) على حسابك في **GitHub** وارفع كل الملفات داخله (بما فيها مجلد `.github`).
3. ادخل إلى تبويب **Actions** في المستودع، وانتظر انتهاء مهمة **Build Android APK** (حوالي 3-5 دقائق).
4. اضغط على المهمة المكتملة ثم نزّل ملف **`SayedAlQirar-APK`**، فك ضغطه، وثبّت ملف **`app-debug.apk`** على جوالك الأندرويد.

## أو بالطريقة المحلية (Android Studio)
```bash
npm install
npx cap add android
npx cap open android
```
ثم من Android Studio اختر: `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
