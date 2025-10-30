<<<<<<< HEAD
# Arab Chat - تطبيق دردشة عربي

تطبيق دردشة جماعي ورسائل خاصة مبني على Django مع دعم التسجيل عبر WhatsApp.

## الميزات الرئيسية

- 💬 **غرف الدردشة العامة**: إنشاء مشاركة في غرف محادثة
- 🔒 **الرسائل الخاصة**: محادثات خاصة بين المستخدمين
- 📱 **تسجيل دخول عبر WhatsApp**: توثيق باستخدام OTP عبر WhatsApp
- 🌐 **تدعم العربية**: واجهة كاملة بالعربية و RTL
- 📲 **PWA**: يمكن تثبيته كتطبيق على الجوال
- 🌐 **يدعم الشبكة الداخلية**: اتصال من الأجهزة على نفس الشبكة

## التقنيات المستخدمة

- Django 5.2.7
- SQLite (قاعدة البيانات)
- Twilio (للرسائل الواردة)
- PWA (Progressive Web App)

## التثبيت والإعداد

### 1. استنساخ المشروع

```bash
cd "e:\project arab chat"
```

### 2. إنشاء البيئة الافتراضية وتفعيلها

```bash
# Windows
my_env\Scripts\activate

# أو على PowerShell
.\my_env\Scripts\Activate.ps1
```

### 3. تثبيت المتطلبات

```bash
pip install -r mysite\requirements.txt
```

### 4. إعداد ملف البيئة

قم بإنشاء ملف `.env` في المجلد الرئيسي للمشروع وأضف المتغيرات التالية:

```env
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
TWILIO_ACCOUNT_SID=your-sid
TWILIO_AUTH_TOKEN=your-token
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
USE_STATIC_OTP=True
```

> ملاحظة: في وضع التطوير، يمكنك استخدام `USE_STATIC_OTP=True` لاستخدام OTP ثابت (`123456`) بدون الحاجة إلى Twilio.

### 5. تشغيل Migrations

```bash
cd mysite
python manage.py migrate
```

### 6. إنشاء مستخدم مسؤول

```bash
python manage.py createsuperuser
```

### 7. تشغيل الخادم

```bash
python manage.py runserver
```

ثم افتح المتصفح على: `http://127.0.0.1:8000`

## المسارات الرئيسية

- `/` - الصفحة الرئيسية
- `/rooms/` أو `/chat/` - قائمة الغرف
- `/r/<slug>/` - غرفة دردشة محددة
- `/dm/` - قائمة الرسائل الخاصة
- `/dm/<user_id>/` - محادثة خاصة مع مستخدم
- `/accounts/signup/` - إنشاء حساب
- `/accounts/verify/` - التحقق من رقم الهاتف
- `/connect/` - صفحة الاتصال من الهاتف
- `/admin/` - لوحة التحكم (ي requires superuser)

## النماذج (Models)

### Core App

- **Room**: غرف الدردشة العامة
- **Message**: رسائل غرف الدردشة
- **DirectThread**: محادثة خاصة بين مستخدمين
- **DirectMessage**: رسائل المحادثة الخاصة

### Accounts App

- **Profile**: ملف المستخدم (الهاتف والاسم)
- **OTP**: رموز التحقق للهاتف

## الميزات المتقدمة

### PWA Support

التطبيق يدعم PWA ويمكن تثبيته كتطبيق جوال:
- Manifest file موجود
- Service Worker للعمل offline
- أيقونات متعددة الأحجام

### اتصال الشبكة الداخلية

يمكن للأجهزة على نفس الشبكة الداخلية الوصول للتطبيق:
- صفحة `/connect/` تعرض عناوين IP المحلية
- يدعم اتصال من الهاتف بالكمبيوتر

## الأمان

⚠️ **هذا المشروع في وضع التطوير**
- لا يستخدم في الإنتاج
- يحتاج إلى إعدادات أمان إضافية
- اقرأ قسم "الأمان" أدناه

### توصيات للأمان

1. **نقل SECRET_KEY إلى متغيرات البيئة**
2. **تعطيل DEBUG في الإنتاج**
3. **استخدام HTTPS**
4. **إزالة @csrf_exempt من وظائف المصادقة**
5. **إضافة Rate Limiting**

## إنتاج

لتشغيل المشروع في وضع الإنتاج:

1. إنشاء ملف `.env` للمنتج
2. تعطيل DEBUG
3. تغيير SECRET_KEY
4. استخدام قاعدة بيانات أقوى (PostgreSQL)
5. إعداد خادم ويب (Nginx + Gunicorn)
6. إعداد HTTPS

## المتطلبات

- Python 3.8+
- Django 5.2.7
- Twilio Account (للرسائل الحقيقية)
- Navigate

## الترخيص

غير محدد حالياً

## الدعم

لأي استفسار أو مساعدة، افتح issue في المستودع.

=======
# Welcome to GitHub Desktop!

This is your README. READMEs are where you can communicate what your project is and how to use it.

Write your name on line 6, save it, and then head back to GitHub Desktop.
>>>>>>> 575c0975165d67915b9ab9a93049688e595a9f26
