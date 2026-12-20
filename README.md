# ريان ERP — لوحة الأعمال الذكية

محاسبة عربية لمصر: فاتورة ضريبية بض.ق.م ١٤٪ على مستوى البند، مخزون، حسابات، مساعد ذكي، وربط ERPNext والمتاجر (شوبيفاي / سلة / زد).

الإصدار الحالي: **1.0.3** — نسخة محمولة لويندوز 7 / 8 / 10 / 11 (64 بت).

## التحميل

الملف مقسّم 5 أجزاء (كل جزء ~24 ميجا). نزّل الأجزاء الخمسة + ملف الدمج في نفس الفولدر، وشغّل `JOIN-AND-RUN.bat`:

- [RayanERP-1.0.3-part1.zip](https://github.com/DaftarElDakkan/rayan-erp/releases/download/rayan-1.0.3/RayanERP-1.0.3-part1.zip)
- [RayanERP-1.0.3-part2.zip](https://github.com/DaftarElDakkan/rayan-erp/releases/download/rayan-1.0.3/RayanERP-1.0.3-part2.zip)
- [RayanERP-1.0.3-part3.zip](https://github.com/DaftarElDakkan/rayan-erp/releases/download/rayan-1.0.3/RayanERP-1.0.3-part3.zip)
- [RayanERP-1.0.3-part4.zip](https://github.com/DaftarElDakkan/rayan-erp/releases/download/rayan-1.0.3/RayanERP-1.0.3-part4.zip)
- [RayanERP-1.0.3-part5.zip](https://github.com/DaftarElDakkan/rayan-erp/releases/download/rayan-1.0.3/RayanERP-1.0.3-part5.zip)
- [JOIN-AND-RUN.bat](https://github.com/DaftarElDakkan/rayan-erp/releases/download/rayan-1.0.3/JOIN-AND-RUN.bat)
- [دليل المشتري (PDF)](https://github.com/DaftarElDakkan/rayan-erp/releases/download/rayan-1.0.3/Rayan-ERP-Buyer-Guide-1.0.3.pdf)

بعد الدمج: فك ضغط `rayan-erp-1.0.3-portable.zip` وشغّل `Rayan ERP.exe`. مش محتاج تثبيت.

## الترخيص

البرنامج **تجاري — كل الحقوق محفوظة**. رخصة استخدام واحدة لكل جهاز، والتفاصيل في [LICENSE](LICENSE).

- من غير ملف ترخيص: تجربة كاملة **7 أيام** من أول تشغيل.
- بعد التجربة: القراءة والتقارير وتصدير CSV وطباعة PDF شغالة، والكتابة تتقفل (فواتير، قيود، تعديل مخزون، دفع للمتجر، مزامنة).
- التفعيل: شاشة «الترخيص» ← انسخ كود الجهاز ← استلم ملف الترخيص الموقّع ← «اختر ملف الترخيص». الترخيص مربوط بكود الجهاز (مفيش ترخيص ANY)، وموقّع بـ Ed25519 فمش قابل للتعديل.

## المميزات

- فاتورة ضريبية عربية RTL جاهزة للطباعة PDF: ض.ق.م ١٤٪ لكل بند، الرقم الضريبي، وقيمة الضريبة بالحروف.
- مخزون وحركات، حسابات وأستاذ عام، تقارير ومبيعات، وحسابات بالقرش بدون فروق تقريب.
- مساعد ذكي: أي موديل متوافق مع OpenAI، ومن غير مفتاح يشتغل بمحرك محلي على بيانات النظام.
- ربط ERPNext (API Key/Secret) — مزامنة أصناف ومخزون وطلبات ومصروفات من دفتر الأستاذ.
- ربط شوبيفاي / سلة (OAuth2) / زد، مع دفع المخزون للمتجر.
- المفاتيح مشفّرة (DPAPI على ويندوز) في ملف منفصل، ونسخ احتياطي/استرجاع، وسجل تدقيق كامل.

## ملاحظات

- ربط سلة وزد مبني على الـAPI الرسمي لكنه **لم يُختبر على حساب حقيقي** بعد؛ شوبيفاي هو المُختبر.
- الفاتورة الحالية PDF/طباعة، وليست إرسالًا لمنظومة الضرائب الإلكترونية (ETA).
- البيانات والإعدادات على جهازك فقط.

للتواصل والترخيص: Mohamed Aboalkheer
