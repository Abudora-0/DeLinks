<div dir="rtl">

# DeLinks

[English](README.md) | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | **العربية** | [Español](README.es.md)

أداة لتقصير الروابط تختار فيها الاسم المختصر بنفسك. لا حاجة إلى حساب.

**العرض المباشر:** https://delink.netlify.app/

## المزايا

- الصق رابطًا طويلًا واختر اسمًا مختصرًا لتحصل على رابط قصير يعيد التوجيه إليه
- يقبل الاسم المختصر الحروف والأرقام و`-` و`_` حتى 50 حرفًا، وأسماء صفحات التطبيق محجوزة
- لا تُقبل إلا عناوين الويب
- تستخدم الروابط القصيرة النطاق الذي يعمل عليه التطبيق، فلا يلزم ضبط اسم المضيف

## التقنيات

Next.js 16 وReact 19 وMongoDB Atlas وTailwind CSS 3، مستضاف على Netlify.

## التشغيل محليًا

<div dir="ltr">

```bash
git clone https://github.com/Abudora-0/DeLinks.git
cd DeLinks
npm install
cp .env.example .env.local   # then set MONGODB_URI
npm run dev
```

</div>

ثم افتح http://localhost:3000. متغير البيئة الوحيد هو `MONGODB_URI`، أي سلسلة الاتصال بقاعدة MongoDB.

## إبقاء قاعدة البيانات المجانية نشطة

يرسل [GitHub Action مجدول](.github/workflows/keep-alive.yml) طلبًا إلى قاعدة البيانات مرة في الأسبوع حتى لا يتوقف عنقود Atlas المجاني. يحتاج إلى سر في المستودع باسم `MONGODB_URI`.

## المساهمة والأمان

اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) و[مدونة السلوك](CODE_OF_CONDUCT.md) قبل فتح طلب دمج. أبلغ عن مشكلات الأمان بشكل خاص كما هو موضح في [SECURITY.md](SECURITY.md).

## الترخيص

جميع الحقوق محفوظة. الشيفرة متاحة للقراءة، لكن لا يجوز نسخها أو تعديلها أو إعادة توزيعها أو بيعها دون إذن مكتوب. انظر [LICENSE](LICENSE).

</div>
