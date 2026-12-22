# مصروفاتي — مشروع Android

هذا مشروع Android Studio يغلّف نسخة HTML الحالية داخل WebView مع تفعيل JavaScript وDOM Storage، حتى تظل بيانات التطبيق المحلية محفوظة على الجهاز.

## البناء
1. فك ضغط الملف.
2. افتح مجلد `MasrofatiAndroid` من Android Studio.
3. وافق على تثبيت Android SDK Platform 35 وAndroid Gradle Plugin عند الطلب.
4. انتظر Gradle Sync.
5. من Build اختر Build Bundle(s) / APK(s) ثم Build APK(s).
6. ستجد الناتج عادةً في `app/build/outputs/apk/debug/app-debug.apk`.

## ملاحظات مهمة
- ملف HTML الأصلي مضمّن كما هو داخل `app/src/main/assets/index.html`؛ لم يتم حذف وظائفه أو إعادة كتابة منطق الحسابات.
- التخزين المحلي يعتمد على WebView DOM Storage.
- بعض الموارد الحالية تُحمّل من الإنترنت (خط IBM Plex Sans Arabic ومكتبة XLSX)، لذلك قد تحتاج الشبكة لهذه الموارد. يلزم اختبار التصدير والاستيراد على الجهاز بعد البناء.
- هذا مشروع مصدر جاهز للبناء، وليس APK مبنياً؛ بيئة الإنشاء الحالية لا تحتوي Android SDK/Gradle.
- قبل استخدامه كنسخة أساسية، صدّر نسخة احتياطية JSON من التطبيق القديم واحتفظ بها في مكان آمن.
