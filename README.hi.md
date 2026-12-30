# DeLinks

[English](README.md) | [اردو](README.ur.md) | **हिन्दी** | [العربية](README.ar.md) | [Español](README.es.md)

एक URL शॉर्टनर जिसमें छोटा नाम (alias) आप ख़ुद चुनते हैं। खाता बनाने की ज़रूरत नहीं।

**लाइव डेमो:** https://delink.netlify.app/

## सुविधाएँ

- लंबा लिंक चिपकाएँ, alias चुनें और उस पर भेजने वाला छोटा लिंक पाएँ
- alias में अक्षर, अंक, `-` और `_` चल सकते हैं, ज़्यादा से ज़्यादा 50। ऐप के अपने पन्नों वाले नाम आरक्षित हैं
- सिर्फ़ वेब पते स्वीकार होते हैं
- छोटे लिंक उसी डोमेन पर बनते हैं जहाँ ऐप चल रहा है, इसलिए होस्ट की कोई सेटिंग नहीं करनी पड़ती

## किससे बना है

Next.js 16, React 19, MongoDB Atlas और Tailwind CSS 3, Netlify पर होस्ट किया गया।

## अपने कंप्यूटर पर चलाएँ

```bash
git clone https://github.com/Abudora-0/DeLinks.git
cd DeLinks
npm install
cp .env.example .env.local   # then set MONGODB_URI
npm run dev
```

फिर http://localhost:3000 खोलें। केवल एक एनवायरनमेंट वेरिएबल चाहिए: `MONGODB_URI`, यानी आपकी MongoDB कनेक्शन स्ट्रिंग।

## मुफ़्त डेटाबेस को जागता रखना

एक [तय समय पर चलने वाला GitHub Action](.github/workflows/keep-alive.yml) हफ़्ते में एक बार डेटाबेस को पिंग करता है ताकि मुफ़्त Atlas क्लस्टर रुक न जाए। इसके लिए रिपॉज़िटरी में `MONGODB_URI` नाम का सीक्रेट चाहिए।

## योगदान और सुरक्षा

पुल रिक्वेस्ट खोलने से पहले [CONTRIBUTING.md](CONTRIBUTING.md) और [आचार संहिता](CODE_OF_CONDUCT.md) पढ़ लें। सुरक्षा से जुड़ी समस्याएँ निजी तौर पर बताएँ, तरीका [SECURITY.md](SECURITY.md) में लिखा है।

## लाइसेंस

सर्वाधिकार सुरक्षित। कोड पढ़ने के लिए सार्वजनिक है, लेकिन लिखित अनुमति के बिना आप इसे कॉपी, बदल, दोबारा वितरित या बेच नहीं सकते। देखें [LICENSE](LICENSE)।
