مشروع Cyber Bullying Detector - Backend

الملفات:
app.py: خادم التطبيق.
requirements.txt: المكتبات المطلوبة.
Procfile: أمر التشغيل.
templates/index.html: واجهة التطبيق.

إعداد Render:
Runtime: Python
Build Command: pip install -r requirements.txt
Start Command: gunicorn app:app

متغيرات البيئة:
DATABASE_URL
SECRET_KEY

ملاحظة: هذا إصدار أولي يحتاج اختبارات ومراجعة أمنية قبل الاستخدام الفعلي.
