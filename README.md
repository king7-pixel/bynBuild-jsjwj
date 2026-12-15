# Rainbow — reconstructed Android project

مشروع Android Studio أُعيد بناؤه اعتماداً على الموارد النصية الظاهرة في APK المرسل.

## ما تمت استعادته من الملف
- اسم التطبيق الظاهر: Rainbow.
- نصوص شاشة الترحيب: Welcome to Rainbow application / Start.
- رابط WebView: https://anonymsms.com/fake-phone-number/
- معرّف الحزمة المستخرج/المعروف من النسخة الأصلية: `com.abyssalarmy.rainbow`.

## ما لم تتم استعادته
الملف المرسل APK مترجم وليس مشروع المصدر الأصلي. لم يتم فك أو إعادة إنشاء كل منطق DEX أو الخادم الخلفي. لذلك هذا مشروع إعادة بناء آمن للواجهة والوظيفة الظاهرة فقط، وليس نسخة مطابقة أو مضمونة لكل وظائف APK الأصلي.

## الصلاحيات والخصوصية
يطلب المشروع صلاحية الإنترنت فقط لعرض صفحة الويب. لا يطلب SMS أو سجل المكالمات أو جهات الاتصال أو الكاميرا أو Accessibility؛ هذه صلاحيات حساسة ولا يوجد دليل كافٍ من الموارد المتاحة يثبت ضرورة استخدامها لميزة عرض الصفحة. لم تتم إضافة جمع بيانات أو اتصال بالخادم الخلفي الموجود في `connection.json` لأن غرضه غير واضح.

## توافق أندرويد
- minSdk 23 (Android 6.0)
- targetSdk 35
- compileSdk 35
- JDK 17
قد تحتاج إلى تحديث compileSdk عند توفر SDK أحدث في بيئة البناء.

## البناء
افتح المجلد في Android Studio، انتظر Gradle Sync، ثم Build > Build APK(s).
الناتج: `app/build/outputs/apk/debug/app-debug.apk`

## GitHub Actions
ارفع المشروع إلى GitHub. سير العمل في `.github/workflows/android.yml` يبني APK Debug عند Push أو يدوياً من Actions.
