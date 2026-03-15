# دليل البداية السريعة 🚀

<div dir="rtl">

## خطوات بسيطة لتشغيل الموقع محلياً

### 1. تأكد من تثبيت المتطلبات ✅

تحتاج إلى:

- Ruby (إصدار 2.7 أو أحدث)
- Jekyll
- Bundler

#### تثبيت على Windows:

1. حمّل [RubyInstaller](https://rubyinstaller.org/) واختر الإصدار WITH DEVKIT
2. بعد التثبيت، افتح Command Prompt أو PowerShell وشغّل:

```bash
gem install jekyll bundler
```

#### تثبيت على Mac:

Ruby مثبّت مسبقاً. فقط شغّل:

```bash
gem install jekyll bundler
```

#### تثبيت على Linux:

```bash
sudo apt-get install ruby-full build-essential
gem install jekyll bundler
```

### 2. تثبيت حزم المشروع 📦

افتح Terminal/PowerShell في مجلد المشروع وشغّل:

```bash
bundle install
```

### 3. تشغيل الموقع 🌐

```bash
bundle exec jekyll serve
```

أو للتشغيل مع إعادة التحميل التلقائي:

```bash
bundle exec jekyll serve --livereload
```

### 4. افتح المتصفح 🌍

اذهب إلى: **http://localhost:4000**

---

## تعديلات سريعة 📝

### تغيير معلومات الدار

عدّل ملف `_config.yml`:

```yaml
title: اسم دار النشر
email: your-email@example.com
facebook_url: "رابط فيسبوك"
whatsapp_number: "رابط واتساب"
```

**مهم:** أعد تشغيل الخادم بعد تعديل هذا الملف!

### إضافة كتاب جديد

1. أنشئ ملف في `_books/` باسم `my-book.md`
2. أضف المحتوى:

```markdown
---
title: عنوان الكتاب
author: اسم المؤلف
layout: book
status: available
price: ١٢٩ ج.م
date: 2026-03-15
excerpt: وصف قصير
---

## عن الكتاب

تفاصيل الكتاب هنا...
```

3. احفظ الملف وسترى الكتاب يظهر تلقائياً!

### إضافة مقال في المدونة

1. أنشئ ملف في `_posts/` باسم `2026-03-15-my-post.md`
2. أضف:

```markdown
---
layout: post
title: "عنوان المقال"
date: 2026-03-15
---

محتوى المقال...
```

---

## نشر على GitHub Pages 🚀

### الطريقة السهلة:

1. **أنشئ مستودع على GitHub**

2. **ارفع الملفات:**

```bash
git init
git add .
git commit -m "أول إصدار"
git branch -M main
git remote add origin https://github.com/username/publisher-site.git
git push -u origin main
```

3. **فعّل GitHub Pages:**
   - Settings → Pages
   - Source: Branch: `main`, Folder: `/ (root)`
   - Save

4. **انتظر دقائق قليلة**

موقعك سيكون على: `https://username.github.io/publisher-site/`

---

## نصائح مهمة 💡

### إذا واجهت مشاكل:

**المشكلة:** `bundle command not found`
**الحل:** شغّل `gem install bundler`

**المشكلة:** الصفحة لا تظهر بشكل صحيح
**الحل:** تأكد من رفع كل الملفات، خاصة مجلد `assets/`

**المشكلة:** التغييرات لا تظهر
**الحل:** امسح الكاش `rm -rf _site .jekyll-cache` وأعد التشغيل

**المشكلة:** خطأ في `_config.yml`
**الحل:** تأكد من صحة بناء YAML (المسافات مهمة!)

### تحسين الأداء:

- احذف مجلد `_site/` قبل الرفع على GitHub (سيُبنى تلقائياً)
- ضغط الصور قبل رفعها
- استخدم صيغ الصور المناسبة (JPEG للصور، PNG للشعارات)

---

## للمساعدة 🆘

- اقرأ الـ [README.md](README.md) للتفاصيل الكاملة
- راجع [Jekyll Docs](https://jekyllrb.com/docs/)
- ابحث على [Stack Overflow](https://stackoverflow.com/questions/tagged/jekyll)

---

**صُنع بحب لدعم المحتوى العربي ❤️**

</div>
