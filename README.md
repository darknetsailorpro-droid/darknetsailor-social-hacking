<div align="center">
  
# 🛡️  — Darknetsailor Edition
  
**منصة متقدمة لمحاكاة التصيد الأخلاقي واختبار الاختراق (Red Teaming & Ethical Phishing Simulation)**

[![YouTube Channel](https://img.shields.io/badge/YouTube-Subscribe-red?style=for-the-badge&logo=youtube)](https://youtube.com/@DarkNetSailorPRO-o1l)
[![Telegram](https://img.shields.io/badge/Telegram-Join-blue?style=for-the-badge&logo=telegram)](https://t.me/Darknetsailor)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)](https://python.org)

</div>

---

## 📖 نبذة عن الأداة
**Social-Hacking** هي أداة متكاملة (All-in-One) صُممت خصيصاً لمختصي الأمن السيبراني (Red Teamers) والباحثين الأمنيين لاختبار الوعي الأمني للمستخدمين. توفر الأداة بيئة محاكاة احترافية لاختبار مدى استجابة المستهدفين لسيناريوهات التصيد، مع دعم كامل للغات (العربية، الفرنسية، الإنجليزية) وإمكانية العمل محلياً أو عبر الإنترنت.

---

## ⚠️ إخلاء المسؤولية

> **هذه الأداة مخصصة للأغراض التعليمية واختبار الاختراق الأخلاقي المصرح به فقط.**
> يُمنع استخدامها لأي أغراض غير قانونية أو دون تصريح كتابي من مالك النظام.
> المستخدم يتحمل كامل المسؤولية القانونية عن أي سوء استخدام، والمطورون غير مسؤولين عن أي أضرار ناتجة.
> باستخدامك للأداة فإنك توافق على هذه الشروط.

---

## ✨ أبرز المميزات
- ✅ **قوالب محاكاة جاهزة:** تحاكي واجهات تسجيل الدخول لأكبر المنصات (Google, Facebook, Instagram, YouTube, X, TikTok) بدقة عالية.
- ✅ **مرونة مطلقة في التعديل:** إمكانية تعديل أي قالب افتراضي بسهولة، أو كتابة رسالة مخصصة (Custom Message) تظهر داخل الإيميل.
- ✅ **دعم متعدد اللغات:** واجهة وقوالب ورسائل تدعم العربية، الفرنسية، والإنجليزية، وتتغير تلقائياً بضغطة زر.
- ✅ **نفق آمن (Ngrok Ready):** اختبار داخلي وخارجي من خلال دعم الروابط الخارجية (Ngrok).
- ✅ **إرسال جماعي (Bulk):** إدارة حملات الاختبار بسرعة عن طريق لصق قائمة المستهدفين دفعة واحدة.
- ✅ **استخراج السجلات:** لوحة تحكم متكاملة لتصدير البيانات بصيغة CSV لسهولة تحليلها ورفع التقارير الأمنية.
- ✅ **معالجة دقيقة للأخطاء:** الكود متكامل ويعمل بسلاسة من أول ضغطة.

---

## 📸 معاينة الأداة

<div align="center">
  
### 1. لوحة التحكم الرئيسية (Dark Cyber UI)
<img src="assets/main-dashboard.png" alt="Main Dashboard" width="800" style="border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">

### 2. إعداد وإرسال الحملة
<img src="assets/send-campaign.png" alt="Send Campaign" width="800" style="border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">

### 3. استخراج النتائج
<img src="assets/results.png" alt="Results" width="800" style="border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">

</div>

---

## ⚙️ التثبيت والتشغيل

اتبع هذه الخطوات لتشغيل الأداة على نظامك (Linux / Windows / macOS):

```bash
# 1. استنساخ المستودع
git clone https://github.com/darknetsailorpro-droid/darknetsailor-social-hacking.git
cd darknetsailor-social-hacking

# 2. إنشاء بيئة افتراضية وتفعيلها
python -m venv venv
source venv/bin/activate      # على Linux/Mac
# venv\Scripts\activate       # على Windows

# 3. تثبيت المكتبات المطلوبة
pip install -r requirements.txt

# 4. إعدادات SMTP
# افتح ملف app.py وضع بيانات الإيميل الخاصة بك (SMTP_USER & SMTP_PASS)
# ⚠️ تنبيه: البيانات الموجودة حالياً هي بيانات وهمية للعرض فقط — استبدلها ببياناتك الحقيقية

# 5. تشغيل السيرفر
python app.py

# 6. (اختياري) للاختبار الخارجي
ngrok http 5000
