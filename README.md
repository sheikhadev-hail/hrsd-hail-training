# موقع المؤسسة العامة للتدريب المهني والتقني – فرع حائل

## 📋 وصف المشروع

موقع إلكتروني احترافي متكامل لإدارة الدورات التدريبية، يخدم المتدربين ويتيح لهم التسجيل في الدورات، متابعة حضورهم، وطباعة شهاداتهم تلقائيًا. كما يحتوي على لوحة تحكم للمشرفين والمديرين، ويعمل بكفاءة وأمان باستخدام أحدث تقنيات الويب.

## 🎯 المميزات الأساسية

### للمتدربين:
- ✅ تسجيل دخول آمن باستخدام البريد الإلكتروني وكلمة المرور
- ✅ عرض أنيق لجميع الدورات (30 دورة) على شكل بطاقات متجاوبة
- ✅ نظام تسجيل في الدورة عبر إدخال رقم الهوية وكود الدخول الخاص
- ✅ تتبع الحضور من خلال QR Code أثناء وقت الدورة
- ✅ توليد شهادات PDF تلقائيًا عند إتمام الدورة
- ✅ نظام تقييم بعد الدورة لقياس رضا المتدربين

### للمشرفين والمديرين:
- ✅ لوحة تحكم شاملة لإدارة:
  - المستخدمين (متدرب، مشرف، مدير، مسؤول التطوع، مطور)
  - الدورات التدريبية
  - الحضور والغياب
  - الشهادات الصادرة
  - التقارير والإحصائيات

### الأمان والحماية:
- ✅ استخدام بروتوكول HTTPS
- ✅ تشفير كلمات المرور باستخدام bcrypt
- ✅ حماية من هجمات XSS و CSRF و SQL Injection
- ✅ التحقق من صلاحيات المستخدمين حسب الدور
- ✅ حماية قواعد البيانات والبيانات الحساسة

## 🛠 التقنيات المستخدمة

### Frontend:
- **HTML5** - هيكل الصفحات
- **CSS3** - التصميم والأنيميشن
- **JavaScript (ES6+)** - التفاعل والوظائف
- **Font Awesome** - الأيقونات
- **Google Fonts (Cairo)** - الخطوط العربية

### Backend & Database:
- **Firebase Authentication** - نظام تسجيل الدخول
- **Firebase Firestore** - قاعدة البيانات
- **Firebase Storage** - تخزين الملفات
- **Firebase Hosting** - استضافة الموقع

### المكتبات الإضافية:
- **jsPDF** - توليد ملفات PDF للشهادات
- **QR Code Scanner** - قراءة QR Code للحضور

## 📁 هيكل المشروع

```
training-website/
├── index.html                 # الصفحة الرئيسية
├── login.html                 # صفحة تسجيل الدخول
├── register.html              # صفحة التسجيل
├── dashboard.html             # لوحة تحكم المتدرب
├── admin/
│   └── dashboard.html         # لوحة تحكم المدير
├── supervisor/
│   └── dashboard.html         # لوحة تحكم المشرف
├── css/
│   ├── style.css              # التصميم الرئيسي
│   ├── login.css              # تصميم صفحة تسجيل الدخول
│   └── register.css           # تصميم صفحة التسجيل
├── js/
│   ├── config.js              # إعدادات Firebase
│   ├── main.js                # الوظائف الرئيسية
│   ├── login.js               # وظائف تسجيل الدخول
│   └── register.js            # وظائف التسجيل
├── images/
│   ├── logo.svg               # شعار المؤسسة
│   └── background.svg         # خلفية الموقع
└── README.md                  # دليل المشروع
```

## 🗄 قاعدة البيانات (Firestore)

### المجموعات (Collections):

1. **users** - معلومات المستخدمين
   ```javascript
   {
     uid: "string",
     firstName: "string",
     lastName: "string",
     fullName: "string",
     nationalId: "string",
     email: "string",
     phone: "string",
     city: "string",
     education: "string",
     role: "trainee|supervisor|admin|volunteer_coordinator|developer",
     newsletter: boolean,
     createdAt: timestamp,
     lastLogin: timestamp,
     isActive: boolean
   }
   ```

2. **courses** - معلومات الدورات
   ```javascript
   {
     id: "number",
     title: "string",
     description: "string",
     duration: "string",
     date: "string",
     icon: "string",
     category: "string",
     maxStudents: number,
     currentStudents: number,
     isActive: boolean
   }
   ```

3. **registrations** - تسجيل المتدربين في الدورات
   ```javascript
   {
     id: "string",
     userId: "string",
     courseId: "number",
     registrationDate: timestamp,
     status: "registered|attending|completed|cancelled",
     attendanceCode: "string"
   }
   ```

4. **attendance** - تتبع الحضور اليومي
   ```javascript
   {
     id: "string",
     registrationId: "string",
     userId: "string",
     courseId: "number",
     date: timestamp,
     checkInTime: timestamp,
     checkOutTime: timestamp,
     status: "present|absent|late"
   }
   ```

5. **certificates** - بيانات الشهادات الصادرة
   ```javascript
   {
     id: "string",
     userId: "string",
     courseId: "number",
     certificateNumber: "string",
     issueDate: timestamp,
     pdfUrl: "string",
     isVerified: boolean
   }
   ```

6. **evaluations** - تقييم المتدربين للدورات
   ```javascript
   {
     id: "string",
     userId: "string",
     courseId: "number",
     rating: number,
     feedback: "string",
     evaluationDate: timestamp
   }
   ```

## 🚀 كيفية التشغيل

### المتطلبات:
- متصفح ويب حديث يدعم JavaScript ES6+
- اتصال بالإنترنت للوصول إلى Firebase

### خطوات التشغيل:

1. **استنساخ المشروع:**
   ```bash
   git clone [repository-url]
   cd training-website
   ```

2. **إعداد Firebase:**
   - إنشاء مشروع جديد في [Firebase Console](https://console.firebase.google.com/)
   - تفعيل Authentication و Firestore
   - نسخ بيانات التكوين إلى `js/config.js`

3. **تشغيل الموقع:**
   - فتح `index.html` في المتصفح
   - أو استخدام خادم محلي:
   ```bash
   python -m http.server 8000
   # أو
   npx serve .
   ```

## 🔧 الإعدادات

### إعداد Firebase:

1. **إنشاء مشروع Firebase:**
   - اذهب إلى [Firebase Console](https://console.firebase.google.com/)
   - انقر على "إضافة مشروع"
   - أدخل اسم المشروع: "training-website"
   - اتبع الخطوات لإكمال الإعداد

2. **تفعيل الخدمات:**
   - **Authentication:** تفعيل تسجيل الدخول بالبريد الإلكتروني
   - **Firestore:** إنشاء قاعدة البيانات
   - **Storage:** تفعيل لتخزين الشهادات
   - **Hosting:** لاستضافة الموقع

3. **تحديث config.js:**
   ```javascript
   const firebaseConfig = {
     apiKey: "your-api-key",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "your-sender-id",
     appId: "your-app-id"
   };
   ```

## 📱 التصميم المتجاوب

الموقع مصمم ليعمل بشكل مثالي على جميع الأجهزة:
- **الكمبيوتر المكتبي** (1200px+)
- **التابلت** (768px - 1199px)
- **الجوال** (320px - 767px)

## 🔒 الأمان

- **تشفير البيانات:** جميع البيانات الحساسة مشفرة
- **التحقق من الصلاحيات:** كل مستخدم يرى فقط ما يسمح له به
- **حماية من الهجمات:** حماية شاملة من XSS و CSRF
- **جلسات آمنة:** استخدام HTTPS و tokens آمنة

## 📊 التقارير والإحصائيات

- عدد المتدربين المسجلين
- معدل الحضور لكل دورة
- تقييمات الدورات
- الشهادات الصادرة
- الإحصائيات التفصيلية

## 🤝 المساهمة

للمساهمة في تطوير المشروع:

1. Fork المشروع
2. إنشاء branch جديد للميزة
3. Commit التغييرات
4. Push إلى Branch
5. إنشاء Pull Request

## 📄 الترخيص

© 2025 تم تصميم وبرمجة الموقع بواسطة شيخة بندر الشمري – جميع الحقوق محفوظة.

موقع تابع لـ المؤسسة العامة للتدريب المهني والتقني – فرع حائل.
لا يُسمح باستخدام أو نسخ هذا الموقع دون إذن رسمي من مالك المشروع.

## 📞 الدعم

للاستفسارات والدعم التقني:
- **البريد الإلكتروني:** sheikhaalbander@gmail.com
- **الهاتف:** +966 53 463 0161
- **العنوان:** حائل، المملكة العربية السعودية

---

**تم التطوير باستخدام أحدث التقنيات وأفضل الممارسات في تطوير المواقع الإلكترونية** 