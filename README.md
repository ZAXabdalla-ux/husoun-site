# Husoun by ZAX website

موقع عربي ثابت وجاهز لـ GitHub Pages. لا يحتوي على بيانات ترخيص أو أسرار.

## نشر الموقع
1. أنشئ مستودع GitHub عامًا باسم `husoun-site`.
2. ارفع **محتويات** هذا المجلد إلى جذر المستودع: `index.html`, `style.css`, `script.js`, `releases.json`, `.nojekyll`.
3. من `Settings > Pages > Build and deployment` اختر `Deploy from a branch` ثم `main` و `/(root)` واضغط `Save`.
4. سيكون الرابط عادة `https://USERNAME.github.io/husoun-site/` بعد النشر.

## إضافة إصدار جديد
افتح `releases.json` وعدّل:
- `latest.version`: رقم الإصدار.
- `latest.url`: رابط التحميل المباشر أو صفحة MediaFire أو GitHub Releases.
- `latest.date`: تاريخ الإصدار اختياري.
- `latest.notes`: قائمة التغييرات.
- `history`: إصدارات سابقة اختيارية.

**مهم:** الموقع لا يرفع ملفات EXE تلقائيًا. ارفع النسخة إلى MediaFire أو GitHub Releases أولًا، ثم ضع رابطها في `releases.json`.

يمكن معاينة التصميم بفتح `index.html`، لكن تحميل بيانات `releases.json` يحتاج تشغيل الموقع عبر خادم HTTP أو GitHub Pages؛ عند فتح الملف مباشرة يستخدم رابط التحميل الافتراضي.

## تحديث رابط التحميل بدون إعادة بناء الموقع
افتح مستودع GitHub ثم ملف `releases.json` واضغط رمز القلم **Edit this file**. غيّر قيمة `latest.url` إلى رابط النسخة الجديدة، ويمكنك تغيير `latest.version` و`latest.notes`، ثم اضغط **Commit changes**. موقع GitHub Pages يقرأ الملف عند فتح الصفحة أو تحديثها. **لا تحتاج لإعادة رفع HTML أو CSS أو إعادة بناء الموقع بنفسك.**

الصورة المعروضة في الرئيسية محفوظة باسم `zax-cover.png`. رابط المطور في التذييل يفتح Discord.
