# فريم موبايل: ملفات التحديث

- `version.json`: التطبيق (بند "فحص تحديث" في قايمة الترس) بيقراه، ولو فيه نسخة أحدث بيسألك قبل ما يفتح صفحة التنزيل. مفيش تنزيل ولا تركيب تلقائي.
- `FrameMobile-1.5.1.apk`: النسخة الحالية، موقّعة بنفس مفتاح 1.4 و1.5 (بتتحدّث فوقهم من غير ما تمسح).
- `FrameMobile-1.5.1.apk.sha256`: بصمة الملف. قارنها بالمعروضة في رسالة التحديث قبل التركيب.

رابط الفحص (جاهز كقيمة افتراضية من 1.5.1):
`https://raw.githubusercontent.com/gehadgelanomar-oss/frame-home/main/mobile-app/version.json`

لتحديث نسخة جديدة: ارفع الـAPK والـ.sha256 هنا، وعدّل `versionCode` و`versionName` و`url` و`sha256` و`notes` في `version.json`.
