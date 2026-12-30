<div dir="rtl">

# DeLinks

[English](README.md) | **اردو** | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | [Español](README.es.md)

ایک URL شارٹنر جس میں مختصر نام (alias) آپ خود چنتے ہیں۔ اکاؤنٹ بنانے کی ضرورت نہیں۔

**لائیو ڈیمو:** https://delink.netlify.app/

## خصوصیات

- لمبا لنک پیسٹ کریں، alias چنیں اور اس پر لے جانے والا چھوٹا لنک حاصل کریں
- alias میں حروف، ہندسے، `-` اور `_` چلتے ہیں، زیادہ سے زیادہ 50۔ ایپ کے اپنے صفحات والے نام محفوظ ہیں
- صرف ویب پتے قبول کیے جاتے ہیں
- چھوٹے لنک اسی ڈومین پر بنتے ہیں جہاں ایپ چل رہی ہو، اس لیے ہوسٹ کی کوئی سیٹنگ نہیں کرنی پڑتی

## کن چیزوں سے بنا ہے

Next.js 16، React 19، MongoDB Atlas اور Tailwind CSS 3، Netlify پر ہوسٹ کیا گیا۔

## اپنے کمپیوٹر پر چلائیں

<div dir="ltr">

```bash
git clone https://github.com/Abudora-0/DeLinks.git
cd DeLinks
npm install
cp .env.example .env.local   # then set MONGODB_URI
npm run dev
```

</div>

پھر http://localhost:3000 کھولیں۔ صرف ایک انوائرنمنٹ ویری ایبل چاہیے: `MONGODB_URI`، یعنی آپ کی MongoDB کنکشن سٹرنگ۔

## مفت ڈیٹابیس کو جاگتا رکھنا

ایک [مقررہ وقت پر چلنے والا GitHub Action](.github/workflows/keep-alive.yml) ہفتے میں ایک بار ڈیٹابیس کو پنگ کرتا ہے تاکہ مفت Atlas کلسٹر رک نہ جائے۔ اس کے لیے ریپازٹری میں `MONGODB_URI` نام کا سیکرٹ چاہیے۔

## تعاون اور سیکیورٹی

پل ریکویسٹ کھولنے سے پہلے [CONTRIBUTING.md](CONTRIBUTING.md) اور [ضابطۂ اخلاق](CODE_OF_CONDUCT.md) پڑھ لیں۔ سیکیورٹی کے مسائل نجی طور پر بتائیں، طریقہ [SECURITY.md](SECURITY.md) میں لکھا ہے۔

## لائسنس

جملہ حقوق محفوظ ہیں۔ کوڈ پڑھنے کے لیے عوامی ہے، لیکن تحریری اجازت کے بغیر آپ اسے کاپی، تبدیل، دوبارہ تقسیم یا فروخت نہیں کر سکتے۔ دیکھیں [LICENSE](LICENSE)۔

</div>
