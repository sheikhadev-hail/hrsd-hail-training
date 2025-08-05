# دليل نشر موقع منصة التدريب

## 📋 المتطلبات الأساسية

### 1. تثبيت Node.js
```bash
# تحقق من إصدار Node.js
node --version
npm --version
```

### 2. تثبيت Firebase CLI
```bash
npm install -g firebase-tools
```

### 3. تسجيل الدخول إلى Firebase
```bash
firebase login
```

## 🚀 خطوات النشر

### الخطوة 1: إعداد المشروع

1. **استنساخ المشروع:**
```bash
git clone [repository-url]
cd training-website
```

2. **تثبيت التبعيات:**
```bash
npm install
```

### الخطوة 2: إعداد Firebase

1. **إنشاء مشروع Firebase:**
   - اذهب إلى [Firebase Console](https://console.firebase.google.com/)
   - انقر على "إضافة مشروع"
   - أدخل اسم المشروع: `training-website`
   - اتبع الخطوات لإكمال الإعداد

2. **تهيئة Firebase في المشروع:**
```bash
firebase init
```

3. **اختر الخدمات المطلوبة:**
   - ✅ Hosting
   - ✅ Firestore
   - ✅ Storage
   - ✅ Authentication

4. **إعداد Hosting:**
   - Public directory: `.`
   - Configure as single-page app: `No`
   - Set up automatic builds: `No`

5. **إعداد Firestore:**
   - Choose Firestore Rules file: `firestore.rules`
   - Choose Firestore indexes file: `firestore.indexes.json`

6. **إعداد Storage:**
   - Choose Storage Rules file: `storage.rules`

### الخطوة 3: تكوين Firebase

1. **تحديث ملف `js/config.js`:**
```javascript
const firebaseConfig = {
  apiKey: "your-actual-api-key",
  authDomain: "training-website.firebaseapp.com",
  projectId: "training-website",
  storageBucket: "training-website.appspot.com",
  messagingSenderId: "your-sender-id",
  appId: "your-app-id"
};
```

2. **تفعيل Authentication:**
   - اذهب إلى Firebase Console > Authentication
   - انقر على "Get started"
   - تفعيل "Email/Password"
   - تفعيل "Google" (اختياري)
   - تفعيل "Microsoft" (اختياري)

3. **إعداد Firestore:**
   - اذهب إلى Firebase Console > Firestore Database
   - انقر على "Create database"
   - اختر "Start in test mode"
   - اختر موقع قاعدة البيانات (يفضل `europe-west1`)

4. **إعداد Storage:**
   - اذهب إلى Firebase Console > Storage
   - انقر على "Get started"
   - اختر "Start in test mode"

### الخطوة 4: اختبار محلي

1. **تشغيل Firebase Emulator:**
```bash
firebase emulators:start
```

2. **اختبار الموقع محلياً:**
   - افتح `http://localhost:5000`
   - اختبر جميع الوظائف

### الخطوة 5: النشر

1. **بناء المشروع (إذا كان مطلوباً):**
```bash
npm run build
```

2. **نشر القواعد:**
```bash
firebase deploy --only firestore:rules
firebase deploy --only storage
```

3. **نشر الموقع:**
```bash
firebase deploy --only hosting
```

4. **نشر كل شيء:**
```bash
firebase deploy
```

## 🔧 إعدادات إضافية

### إعداد النطاق المخصص

1. **في Firebase Console:**
   - اذهب إلى Hosting
   - انقر على "Add custom domain"
   - أدخل النطاق المطلوب

2. **إعداد DNS:**
   - أضف سجل A يشير إلى `151.101.1.195`
   - أضف سجل CNAME يشير إلى `training-website.web.app`

### إعداد SSL

- Firebase يوفر SSL تلقائياً
- لا حاجة لإعداد إضافي

### إعداد CDN

- Firebase Hosting يستخدم CDN تلقائياً
- المحتوى سيتم توزيعه عالمياً

## 📊 مراقبة الأداء

### Firebase Analytics

1. **تفعيل Analytics:**
   - اذهب إلى Firebase Console > Analytics
   - انقر على "Get started"

2. **إضافة كود التتبع:**
```html
<!-- في head section -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Firebase Performance

1. **تفعيل Performance Monitoring:**
   - اذهب إلى Firebase Console > Performance
   - انقر على "Get started"

## 🔒 الأمان

### قواعد Firestore

- تأكد من تحديث `firestore.rules` قبل النشر
- اختبر القواعد في Emulator أولاً

### قواعد Storage

- تأكد من تحديث `storage.rules` قبل النشر
- اختبر القواعد في Emulator أولاً

### Authentication

- تأكد من تفعيل طرق تسجيل الدخول المطلوبة
- إعداد قواعد الأمان المناسبة

## 🚨 استكشاف الأخطاء

### مشاكل شائعة

1. **خطأ في التكوين:**
   - تحقق من `firebase.json`
   - تحقق من `.firebaserc`

2. **خطأ في القواعد:**
   - اختبر القواعد في Emulator
   - تحقق من صيغة القواعد

3. **خطأ في النشر:**
   - تحقق من اتصال الإنترنت
   - تحقق من صلاحيات المشروع

### أوامر مفيدة

```bash
# عرض حالة المشروع
firebase projects:list

# عرض معلومات المشروع
firebase use

# تنظيف Cache
firebase logout
firebase login

# إعادة تهيئة المشروع
firebase init
```

## 📞 الدعم

للمساعدة في النشر:
- **Firebase Documentation:** https://firebase.google.com/docs
- **Firebase Support:** https://firebase.google.com/support
- **GitHub Issues:** [repository-issues-url]

---

**ملاحظة:** تأكد من تحديث جميع المتغيرات والبيانات الحساسة قبل النشر النهائي. 