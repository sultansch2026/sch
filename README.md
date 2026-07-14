# منصة تدريب التقييمات المدرسية
## School Training Platform

### 🎯 الأقسام الرئيسية

#### 1️⃣ تدريب اختبارات نافس (NAFS)
- اختبارات محاكاة للغة العربية والرياضيات والعلوم
- كل اختبار يحتوي على **15 سؤال**
- الأسئلة **متجددة وتتغير** في كل اختبار
- عرض الإجابات الصحيحة والتغذية الراجعة
- **شهادة إنجاز** بعد الانتهاء من الاختبار

#### 2️⃣ تدريب الرخصة المهنية للمعلمين
- أسئلة محاكاة لاختبارات الرخصة المهنية
- أسئلة **متجددة ومتغيرة**
- **شهادة إنجاز** بعد استكمال الاختبار

#### 3️⃣ الإحصائيات والتقارير
- إحصائيات المختبرين
- نسبة الإنجاز
- تتبع التقدم والأداء

---

### 🛠️ التكنولوجيا المستخدمة

| الطبقة | التكنولوجيا |
|------|-----------|
| Frontend | React 18 + Vite |
| Backend | Node.js + Express |
| Database | MongoDB |
| Authentication | JWT |
| Styling | CSS3 |

---

### 📦 هيكل المشروع

```
sch/
├── server/              # Backend (Node.js/Express)
│   ├── models/         # Database models
│   │   ├── User.js
│   │   ├── Question.js
│   │   ├── Exam.js
│   │   └── Certificate.js
│   ├── routes/         # API routes
│   │   ├── auth.js
│   │   ├── exams.js
│   │   ├── statistics.js
│   │   └── certificates.js
│   ├── middleware/     # Express middleware
│   └── index.js        # Server entry point
├── client/             # Frontend (React/Vite)
│   ├── src/
│   │   ├── pages/      # Page components
│   │   ├── components/ # Reusable components
│   │   ├── styles/     # CSS files
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
├── package.json        # Project dependencies
└── .env.example        # Environment variables template
```

---

### 🚀 البدء السريع

#### المتطلبات
- Node.js 16+
- MongoDB
- npm أو yarn

#### التثبيت والتشغيل

```bash
# استنساخ المشروع
git clone https://github.com/sultansch2026/sch.git
cd sch

# تثبيت المكتبات
npm install

# إعداد متغيرات البيئة
cp .env.example .env

# تشغيل المشروع (Backend + Frontend)
npm run dev
```

#### الخوادم ستعمل على:
- **Frontend:** http://localhost:5173
- **Backend:** http://localhost:5000

---

### 📝 المميزات الرئيسية

✅ نظام اختبارات ديناميكي مع أسئلة متغيرة  
✅ عرض تفصيلي للإجابات الصحيحة  
✅ شهادات إنجاز قابلة للتحميل والطباعة  
✅ لوحة إحصائيات شاملة  
✅ واجهة عربية ودية وسهلة الاستخدام  
✅ نظام مصادقة آمن  

---

### 🤝 المساهمة

نرحب بمساهماتك! يرجى:
1. Fork المشروع
2. إنشاء فرع جديد (`git checkout -b feature/amazing-feature`)
3. Commit التغييرات (`git commit -m 'Add amazing feature'`)
4. Push للفرع (`git push origin feature/amazing-feature`)
5. فتح Pull Request

---

### 📄 الترخيص

هذا المشروع مرخص تحت MIT License - انظر ملف [LICENSE](LICENSE) للتفاصيل

---

**حالة المشروع:** 🚀 قيد التطوير النشط
