# 📚 Electronic Library Management System

**نظام إدارة مكتبة إلكتروني متقدم** - A modern CLI and web-based library management system.

![Status](https://img.shields.io/badge/status-production%20ready-brightgreen)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Tests](https://img.shields.io/badge/tests-44-green)
![Coverage](https://img.shields.io/badge/coverage-85%25-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## ⚡ المميزات الرئيسية

### 📖 إدارة الكتب
- ✅ إضافة وتحديث وحذف الكتب
- ✅ تتبع حالة الكتب (متاح/مختار/مستعار)
- ✅ دعم معايير ISBN والمعرفات

### 👥 إدارة المستخدمين  
- ✅ تسجيل المستخدمين برولات مختلفة
- ✅ نظام التحكم بالصلاحيات (RBAC)
- ✅ ملفات تعريف المستخدمين

### 🔄 نظام الاستعارة
- ✅ اختيار الكتب للاستعارة
- ✅ موافقة الأمناء على الاستعارات
- ✅ إرجاع الكتب المستعارة
- ✅ سجل الاستعارات الكامل

### 💾 حفظ البيانات
- ✅ دعم JSON مع نسخ احتياطية تلقائية
- ✅ تكامل قاعدة بيانات MongoDB
- ✅ استراتيجيات تخزين مرنة

---

## 🚀 البدء السريع

### المتطلبات الأساسية
- **Python** 3.8+
- **Poetry** - مدير الاعتماديات
- **Docker** (اختياري) - للحاويات

### التثبيت

#### الطريقة الأولى: Python مباشرة
```bash
git clone https://github.com/yourusername/school-library-app.git
cd school-library-app

# تثبيت الاعتماديات
poetry install

# تشغيل التطبيق
poetry run python main.py --help
```

#### الطريقة الثانية: Docker
```bash
# بناء الصورة
docker-compose build

# تشغيل الخدمات
docker-compose up -d

# الوصول للتطبيق
curl http://localhost:8000
```

---

## 📖 الاستخدام - Usage

### أوامر CLI الرئيسية

#### إضافة كتاب (أمين فقط)
```bash
poetry run python main.py add-book \
  --id 1 \
  --title "Python 101" \
  --author "John Doe" \
  --librarian
```

#### عرض جميع الكتب
```bash
poetry run python main.py list-books --librarian
```

#### اختيار كتاب للاستعارة
```bash
poetry run python main.py pick-book \
  --id 1 \
  --username "ahmed"
```

#### الموافقة على الاستعارة (أمين)
```bash
poetry run python main.py approve-borrow \
  --id 1 \
  --librarian
```

---

## 🏗️ البنية المعمارية

```
school-library-app/
├── cli/                 # واجهة سطر الأوامر
├── core/                # المنطق الأساسي (Patterns)
├── services/            # خدمات الأعمال
├── storage/             # طبقة البيانات
├── validation/          # التحقق من الصحة
├── models/              # نماذج البيانات
├── web/                 # واجهة الويب
├── tests/               # اختبارات شاملة
├── docs/                # التوثيق الكامل
└── docker-compose.yml   # تكوين الحاويات
```

📖 [عرض البنية المعمارية الكاملة](docs/ARCHITECTURE.md)

---

## 🧪 الاختبارات

### تشغيل الاختبارات
```bash
# تشغيل جميع الاختبارات
poetry run pytest -v

# اختبارات محددة
poetry run pytest tests/test_models.py -v

# مع تقرير coverage
poetry run pytest --cov=. --cov-report=html
```

### إحصائيات الاختبارات
- ✅ **44 اختبار** شامل
- ✅ **Coverage**: 85%+
- ✅ **Unit + Integration Tests**
- ✅ **CI/CD Integration**

---

## ✅ جودة الكود

### فحوصات الجودة
```bash
# تنسيق موحد
poetry run black .

# فحص الأخطاء
poetry run flake8

# فحص النوع
poetry run mypy cli core services

# فحص شامل
python scripts/check_quality.py
```

### معايير المشروع
- ✅ SOLID Principles
- ✅ Design Patterns (Factory, Strategy, Repository)
- ✅ Type Hints الكاملة
- ✅ Documentation Strings
- ✅ Pre-commit Hooks

📚 [التفاصيل الكاملة](docs/BEST_PRACTICES.md)

---

## 🐳 Docker الحاويات

### الخدمات المتوفرة
```yaml
services:
  mongodb:      # قاعدة البيانات
    port: 27017
    
  app:          # التطبيق الرئيسي
    port: 8000
    
  test:         # بيئة الاختبار
    port: N/A
```

### الأوامر الشائعة
```bash
# بناء وتشغيل جميع الخدمات
docker-compose up -d

# تشغيل التطبيق فقط (باستخدام قاعدة بيانات خارجية)
# ضع URI الخاص بـ MongoDB في متغير البيئة MONGODB_URI أو في ملف .env، ثم شغّل:
# export MONGODB_URI="mongodb://user:pass@host:27017/school_library"
# أو على ويندوز (PowerShell): $env:MONGODB_URI = "mongodb://user:pass@host:27017/school_library"
# ثم شغّل الحاوية التي تحتوي التطبيق فقط:
# docker-compose -f docker-compose.app.yml up -d

# عرض السجلات
docker-compose logs -f app

# إيقاف الخدمات
docker-compose down

# تنظيف الحجوم
docker-compose down -v

# تهيئة قاعدة البيانات (ملئ بيانات تجريبية)
# يمكنك استخدام Makefile لتشغيل أمر ملئ البيانات داخل حاوية MongoDB:
make docker-seed
```

📖 [دليل Docker الكامل](docs/DOCKER_SETUP.md)

---

## 📊 CI/CD Pipeline

### GitHub Actions
- ✅ تشغيل الاختبارات التلقائية
- ✅ فحص جودة الكود
- ✅ بناء صور Docker
- ✅ نشر آلي
- 🔐 لتشغيل اختبارات الاندماج وبناء الصور في CI يجب إضافة Secret باسم `MONGODB_URI` في إعدادات المستودع (Settings → Secrets → Actions).
- 🔐 لتمكين دفع صور Docker من CI إلى سجل الحاويات (مثل Docker Hub) أضف Secrets باسمَي `DOCKER_USERNAME` و`DOCKER_PASSWORD` في إعدادات المستودع.

📖 [تفاصيل الـ CI/CD](docs/CI_CD_PIPELINES.md)

---

## 🔧 التكوين والإعدادات

### ملف `.env`
```bash
# قاعدة البيانات
DATABASE_TYPE=mongodb
MONGODB_HOST=mongodb
MONGODB_USERNAME=admin
MONGODB_PASSWORD=secret123

# التطبيق
PORT=8000
LOG_LEVEL=INFO
ENVIRONMENT=development
```

📖 [إدارة البيئات والسرية](docs/ENVIRONMENTS_AND_SECRETS.md)

---

## 📚 التوثيق الكاملة

| المستند | الوصف |
|---------|--------|
| [README](docs/README.md) | نظرة عامة شاملة |
| [QUICK_START](docs/QUICK_START.md) | خطوات البدء السريع |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | البنية المعمارية |
| [BEST_PRACTICES](docs/BEST_PRACTICES.md) | أفضل الممارسات |
| [CONTRIBUTING](docs/CONTRIBUTING.md) | دليل المساهمة |
| [API Documentation](docs/INDEX.md) | الـ API الكامل |

📖 [عرض جميع المستندات](docs/)

---

## 🤝 المساهمة

نرحب بمساهماتك! 🤗

1. **اقرأ** [دليل المساهمة](docs/CONTRIBUTING.md)
2. **أنشئ** فرع جديد من `main`
3. **طور** ميزتك مع الاختبارات
4. **اختبر** بـ `poetry run pytest`
5. **ادفع** وأنشئ Pull Request

---

## 📋 الترخيص

هذا المشروع مرخص تحت **MIT License** - شاهد [LICENSE](LICENSE) للتفاصيل.

---

## 👨‍💻 الفريق والمساهمون

- **المطورون الأساسيون**: Reeman و Team
- **المساهمون**: شكراً لجميع المساهمين! 🙏

---

## 📞 الدعم والمساعدة

- 📖 **التوثيق**: [docs/](docs/)
- 🐛 **إبلاغ عن خطأ**: [GitHub Issues](https://github.com/yourusername/school-library-app/issues)
- 💬 **مناقشات**: [GitHub Discussions](https://github.com/yourusername/school-library-app/discussions)
- 📧 **البريد الإلكتروني**: support@example.com

---

## 🎯 الخارطة الطريق المستقبلية

- [ ] إضافة نظام التقييمات والمراجعات
- [ ] واجهة ويب متقدمة
- [ ] تطبيق mobile
- [ ] نظام الإشعارات البريدية
- [ ] تحليلات متقدمة
- [ ] Service Mesh Orchestra

---

## 🙏 شكر وتقدير

شكراً لاستخدام هذا المشروع! إذا كان مفيداً، فضلاً:
- ⭐ **نجم المستودع** (Star)
- 📢 **شارك مع الآخرين**
- 💬 **أرسل رأيك وملاحظاتك**

---

**آخر تحديث**: 9 فبراير 2026 ✨

