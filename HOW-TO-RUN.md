# كيفية تشغيل الموقع والعمل على التغييرات

## الأوامر الأساسية

### 1. **لتشغيل الموقع محلياً** (للمعاينة أثناء التطوير)

```powershell
cd 'c:\Users\xdtuf\OneDrive\Desktop\VSCODE\publisher-site'
bundle exec jekyll serve --livereload
```

**ثم افتح المتصفح على:**

- http://localhost:4000/
- أو http://127.0.0.1:4000/

**ملاحظات:**

- `--livereload` تعني أن الصفحة ستُحدّث تلقائياً عند حفظ أي تغيير
- اترك الأمر يعمل في الـ Terminal أثناء التطوير
- لإيقافه: اضغط `Ctrl + C` في الـ Terminal

---

### 2. **لبناء الموقع فقط** (بدون تشغيل السيرفر)

```powershell
bundle exec jekyll build
```

- يُنشئ ملفات HTML في مجلد `_site/`
- استخدم هذا قبل رفع الموقع على GitHub

---

### 3. **لتنظيف الملفات المُنشأة**

```powershell
bundle exec jekyll clean
```

- يحذف مجلد `_site/` والملفات المؤقتة
- مفيد إذا واجهت مشاكل في البناء

---

## سير العمل الموصى به

### عند إضافة كتاب جديد:

1. أنشئ ملف في `_books/` (مثل: `new-book.md`)
2. أضف صورة الغلاف في `assets/images/`
3. احفظ الملفات
4. الموقع سيُحدّث تلقائياً إذا كان `--livereload` مُفعّل

### عند تعديل التصميم (CSS):

1. افتح `assets/css/main.css`
2. عدّل ما تريد
3. احفظ الملف (`Ctrl + S`)
4. الصفحة ستُحدّث تلقائياً

### عند تعديل الصفحات:

1. عدّل الملف المطلوب (مثل: `index.markdown`, `books.html`, إلخ)
2. احفظ
3. تحديث تلقائي

---

## حل المشاكل الشائعة

### الموقع لا يُحدّث؟

```powershell
# أوقف السيرفر (Ctrl + C)
bundle exec jekyll clean
bundle exec jekyll serve --livereload
```

### الصفحة 404 (Page Not Found)?

- تأكد أن السيرفر يعمل
- تحقق من اسم الملف والرابط
- `books.html` يصبح `/books/` في الرابط

### الخلفية أو الصور لا تظهر؟

```powershell
# أعد تشغيل السيرفر
Ctrl + C
bundle exec jekyll serve --livereload
```

- امسح الكاش في المتصفح (`Ctrl + Shift + R`)

### خطأ في بناء الموقع (Build Error)?

- اقرأ رسالة الخطأ في الـ Terminal
- عادةً تكون مشكلة في صيغة Markdown أو YAML
- تحقق من ملف `_config.yml`

---

## نشر الموقع على GitHub Pages

### 1. **ارفع التغييرات على GitHub:**

```powershell
git add .
git commit -m "تحديث الموقع"
git push origin main
```

### 2. **GitHub Pages ستبني الموقع تلقائياً**

- انتظر 1-2 دقيقة
- الموقع سيكون متاحاً على: `https://YOUR_USERNAME.github.io/publisher-site/`

---

## نصائح إضافية

### لإضافة كتاب جديد بسرعة:

1. انسخ ملف كتاب موجود من `_books/`
2. غيّر المحتوى
3. غيّر صور الغلاف

### لتغيير الألوان:

- افتح `assets/css/main.css`
- ابحث عن `:root` في بداية الملف
- عدّل المتغيرات

### لإضافة صفحة جديدة:

1. أنشئ ملف HTML أو Markdown
2. أضف:

```markdown
---
layout: page
title: عنوان الصفحة
---
```

3. أضف الصفحة للقائمة في `_includes/header.html`

---

## الأوامر المختصرة

| الأمر                                   | الوظيفة                     |
| --------------------------------------- | --------------------------- |
| `bundle exec jekyll serve --livereload` | تشغيل + تحديث تلقائي        |
| `bundle exec jekyll build`              | بناء الموقع فقط             |
| `bundle exec jekyll clean`              | تنظيف الملفات               |
| `Ctrl + C`                              | إيقاف السيرفر               |
| `Ctrl + Shift + R`                      | تحديث الصفحة (مع حذف الكاش) |

---

## روابط مفيدة

- دليل Jekyll: https://jekyllrb.com/docs/
- دليل Liquid (لغة القوالب): https://shopify.github.io/liquid/
- دليل GitHub Pages: https://docs.github.com/pages
