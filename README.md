# دار النشر - موقع دار نشر احترافي

<div dir="rtl">

موقع إلكتروني احترافي لدار نشر، مصمم بتقنية Jekyll ليعمل على GitHub Pages. يتميز بتصميم دافئ مستوحى من الأجواء الغامضة للمكتبات القديمة مع لمسات عصرية.

## ✨ المميزات

- **تصميم احترافي** مستوحى من الجمالية الغامضة والدافئة للمخطوطات القديمة
- **استجابة كاملة** يعمل بشكل مثالي على جميع الأجهزة
- **5 أقسام رئيسية:**
  - الصفحة الرئيسية مع أقسام متنوعة
  - صفحة الكتب والإصدارات (حالية وقادمة)
  - ركن المؤلفين
  - خدمات النشر والتواصل
  - أخبار الدار (مدونة)
- **نظام إدارة محتوى** سهل باستخدام ملفات Markdown
- **متوافق مع GitHub Pages** بدون تكاليف استضافة
- **تحسين محركات البحث** SEO-friendly
- **سرعة تحميل عالية** optimized performance

## 🎨 لوحة الألوان

الموقع يستخدم لوحة ألوان دافئة ومريحة:

- **البني الداكن** `#3C2F2F` - اللون الأساسي
- **الذهبي** `#D4A017` - للعناصر المميزة
- **الكريمي** `#F5F0E1` - للنصوص
- **الأزرق الغامق** `#2A4D69` - للعناصر السحرية
- **الأحمر الداكن** `#8B2635` - للأزرار والدعوات للعمل

## 📁 هيكل المشروع

```
publisher-site/
├── _config.yml              # إعدادات الموقع الرئيسية
├── _layouts/                # قوالب الصفحات
│   ├── default.html
│   ├── home.html
│   ├── page.html
│   ├── book.html
│   ├── author.html
│   └── post.html
├── _includes/               # العناصر المشتركة
│   ├── header.html
│   └── footer.html
├── _books/                  # مجموعة الكتب
│   ├── shadows-and-light.md
│   └── blue-moon.md
├── _authors/                # مجموعة المؤلفين
│   ├── sarah-ahmed.md
│   └── layla-ibrahim.md
├── _posts/                  # مقالات المدونة
│   └── 2026-03-09-welcome-to-jekyll.markdown
├── assets/
│   ├── css/
│   │   └── main.css        # ملف CSS الرئيسي
│   ├── js/
│   │   └── main.js         # JavaScript للتفاعلات
│   └── images/             # الصور
├── index.markdown           # الصفحة الرئيسية
├── books.html              # صفحة الكتب
├── authors.html            # صفحة المؤلفين
├── services.html           # صفحة الخدمات
├── news.html               # صفحة الأخبار
└── README.md               # هذا الملف
```

## 🚀 البداية السريعة

### المتطلبات

- Git
- Ruby (إصدار 2.7 أو أحدث)
- Jekyll
- Bundler

### التثبيت المحلي

1. **استنساخ المستودع أو تحميل المشروع**

2. **تثبيت Jekyll و Bundler** (إذا لم يكونا مثبتين):

```bash
gem install jekyll bundler
```

3. **تثبيت الحزم المطلوبة**:

```bash
bundle install
```

4. **تشغيل الموقع محلياً**:

```bash
bundle exec jekyll serve
```

5. **افتح المتصفح** وانتقل إلى: `http://localhost:4000`

### النشر على GitHub Pages

1. **إنشاء مستودع جديد على GitHub** باسم `publisher-site` (أو أي اسم تريده)

2. **رفع الملفات إلى GitHub**:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/publisher-site.git
git push -u origin main
```

3. **تفعيل GitHub Pages**:
   - اذهب إلى Settings في المستودع
   - انتقل إلى قسم Pages
   - في Source، اختر branch: `main` و folder: `/ (root)`
   - احفظ التغييرات

4. **انتظر بضع دقائق** وسيكون موقعك متاحاً على:
   `https://YOUR-USERNAME.github.io/publisher-site/`

## ⚙️ التخصيص

### 1. تحديث معلومات الموقع

عدّل ملف `_config.yml`:

```yaml
title: دار النشر # اسم دار النشر
email: contact@publisher.com # البريد الإلكتروني
description: >-
  وصف دار النشر

# روابط السوشيال ميديا
facebook_url: "رابط صفحة الفيسبوك"
whatsapp_number: "رابط واتساب"
instagram_url: "رابط إنستغرام"
twitter_url: "رابط تويتر"
```

**مهم:** بعد تعديل `_config.yml`، يجب إعادة تشغيل الخادم المحلي.

### 2. إضافة كتاب جديد

أنشئ ملف جديد في مجلد `_books/` باسم مثل `my-new-book.md`:

```markdown
---
title: عنوان الكتاب
author: اسم المؤلف
layout: book
status: available # أو upcoming للكتب القادمة
price: ١٢٩ ج.م
date: 2026-03-15
excerpt: وصف قصير عن الكتاب
cover: /assets/images/books/cover.jpg # مسار صورة الغلاف
video: https://youtube.com/embed/VIDEO_ID # اختياري
reviews: # اختياري
  - name: اسم القارئ
    rating: 5
    text: رأي القارئ
---

## عن الكتاب

محتوى تفصيلي عن الكتاب...
```

### 3. إضافة مؤلف جديد

أنشئ ملف في مجلد `_authors/` باسم مثل `author-name.md`:

```markdown
---
title: اسم المؤلف
layout: author
photo: /assets/images/authors/photo.jpg
bio: نبذة قصيرة عن المؤلف
---

## السيرة الذاتية

محتوى تفصيلي عن المؤلف...
```

### 4. إضافة مقال جديد (أخبار الدار)

أنشئ ملف في مجلد `_posts/` باسم `YYYY-MM-DD-title.markdown`:

```markdown
---
layout: post
title: "عنوان المقال"
date: 2026-03-09 10:00:00 +0200
categories: أخبار
author: اسم الكاتب
---

محتوى المقال هنا...
```

### 5. إضافة الصور

ضع الصور في المجلدات التالية:

- `assets/images/books/` - أغلفة الكتب
- `assets/images/authors/` - صور المؤلفين
- `assets/images/` - صور عامة

**نصيحة:** استخدم صوراً محسّنة للويب (JPEG للصور الفوتوغرافية، PNG للشعارات) بحجم مناسب لتسريع التحميل.

### 6. تخصيص الألوان

عدّل ملف `assets/css/main.css` في قسم المتغيرات (`:root`):

```css
:root {
  --color-primary: #3c2f2f;
  --color-accent: #d4a017;
  /* ... المزيد من الألوان */
}
```

### 7. تفعيل نموذج الاتصال

نموذج الاتصال في صفحة الخدمات يستخدم Formspree. لتفعيله:

1. سجّل حساباً مجانياً على [Formspree.io](https://formspree.io)
2. أنشئ نموذجاً جديداً واحصل على الـ Form ID
3. عدّل ملف `services.html` واستبدل `YOUR_FORM_ID` بالمعرّف الخاص بك:

```html
<form
  class="contact-form"
  action="https://formspree.io/f/YOUR_FORM_ID"
  method="POST"
></form>
```

## 📱 الاستجابة والتوافق

الموقع متجاوب بالكامل ويعمل على:

- 📱 الهواتف المحمولة (375px وأكبر)
- 📲 الأجهزة اللوحية (768px وأكبر)
- 💻 الحواسيب المحمولة (1024px وأكبر)
- 🖥️ شاشات سطح المكتب (1440px وأكبر)

## 🎥 إضافة الفيديوهات

### YouTube

```html
<iframe src="https://www.youtube.com/embed/VIDEO_ID" allowfullscreen></iframe>
```

### Vimeo

```html
<iframe src="https://player.vimeo.com/video/VIDEO_ID" allowfullscreen></iframe>
```

ضع كود الفيديو في ملف الكتاب:

```yaml
video: "https://www.youtube.com/embed/VIDEO_ID"
```

## 🔧 استكشاف الأخطاء

### الموقع لا يعمل على GitHub Pages

1. تأكد من أن المستودع عام (Public)
2. تأكد من تفعيل GitHub Pages في الإعدادات
3. تأكد من عدم وجود أخطاء في ملف `_config.yml`
4. انتظر 5-10 دقائق بعد الرفع

### الصور لا تظهر

1. تأكد من المسار الصحيح للصورة
2. تأكد من رفع الصور إلى GitHub
3. استخدم مسارات مطلقة تبدأ بـ `/`

### التغييرات في `_config.yml` لا تظهر

أعد تشغيل خادم Jekyll:

```bash
# أوقف الخادم بـ Ctrl+C
bundle exec jekyll serve
```

## 📚 الموارد المفيدة

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Markdown Guide](https://www.markdownguide.org/)
- [Font Awesome Icons](https://fontawesome.com/icons)
- [Google Fonts](https://fonts.google.com/)

## 🎨 تحسينات مستقبلية محتملة

- [ ] إضافة نظام بحث في الموقع
- [ ] إضافة تعليقات على المقالات (Disqus أو Utterances)
- [ ] تكامل مع متجر إلكتروني (مثل Snipcart)
- [ ] نسخة إنجليزية من الموقع
- [ ] تحليلات الزوار (Google Analytics)
- [ ] RSS Feed للمدونة
- [ ] تحسين SEO بإضافة sitemap و robots.txt

## 📄 الترخيص

هذا المشروع مجاني للاستخدام الشخصي والتجاري. يمكنك تعديله حسب احتياجاتك.

## 💬 الدعم

إذا واجهت أي مشاكل أو لديك أسئلة:

1. راجع قسم استكشاف الأخطاء أعلاه
2. تحقق من [Jekyll Documentation](https://jekyllrb.com/docs/)
3. ابحث عن مشاكل مشابهة على [Stack Overflow](https://stackoverflow.com/questions/tagged/jekyll)

---

**صُنع بـ ❤️ لدعم المحتوى العربي**

</div>
