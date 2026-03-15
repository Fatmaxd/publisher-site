---
layout: home
title: الرئيسية
---

<section class="hero">
    <div class="container">
        <div class="hero-content">
        <div class="hero-word-image">
                <img src="{{ '/assets/images/word.png' | relative_url }}" alt="{{ site.title }}" loading="eager">
            </div>

            <p class="hero-description">
                دار المقال مساحة نشر تضع النص في المقدمة، وتمنح الكتابة العربية حضورها الهادئ والعميق.
            </p>

            <div class="hero-cta">
                <a href="#latest-books" class="btn btn-primary">اكتشف الإصدارات</a>
                <a href="{{ '/books' | relative_url }}" class="btn">تصفح جميع الكتب</a>
            </div>
        </div>
    </div>

</section>

<section class="section" id="latest-books">
    <div class="container">
        <div class="section-header">
            <h2 class="section-title">أحدث الإصدارات</h2>
            <p class="section-subtitle">إصدارات منتقاة تحمل الصوت الأدبي الذي نؤمن به</p>
        </div>

        <div class="books-grid">
            {% assign latest_books = site.books | sort: 'date' | reverse | limit: 2 %}
            {% if latest_books.size > 0 %}
                {% for book in latest_books %}
                <article class="book-item">
                    <a href="{{ book.url | relative_url }}">
                        <div class="book-cover-wrapper">
                            <img src="{{ book.cover_front | default: '/assets/images/logo.jpg' }}" alt="{{ book.title }}" loading="lazy">
                        </div>
                        <div class="book-info">
                            <h3 class="book-title">{{ book.title }}</h3>
                            {% if book.subtitle %}
                            <p class="book-subtitle">{{ book.subtitle }}</p>
                            {% endif %}
                            <p class="book-author">{{ book.author }}</p>
                            <p class="book-excerpt">{{ book.excerpt }}</p>
                        </div>
                    </a>
                </article>
                {% endfor %}
            {% else %}
                <p class="empty-state">لا توجد كتب متاحة حالياً</p>
            {% endif %}
        </div>
    </div>

</section>

<section class="section">
    <div class="container narrow">
        <div class="section-header">
            <h2 class="section-title">عن الدار</h2>
        </div>

        <div class="about-lines">
            <p>نعمل على نشر أعمال أدبية ومسرحية وتاريخية تُكتب بروح صادقة ولغة حيّة.</p>
            <p>نرافق الكاتب من المخطوطة الأولى حتى وصول الكتاب إلى القارئ بتصميم وإخراج يليق بالنص.</p>
            <p>هدفنا ليس كثرة العناوين، بل عناوين تصمد وتترك أثراً.</p>
        </div>
    </div>

</section>

<section class="section contact-info" id="contact">
    <div class="container">
        <div class="section-header">
            <h2 class="section-title">تواصل معنا</h2>
            <p class="section-subtitle">مكتب الدار مفتوح للتعاون والاستفسارات وطلبات النشر</p>
        </div>

        <div class="contact-details">
            <div class="contact-item">
                <h4><i class="fas fa-map-marker-alt"></i> العنوان</h4>
                <p>{{ site.address }}</p>
                {% if site.location_map %}
                <a href="{{ site.location_map }}" target="_blank" rel="noopener">عرض على الخريطة</a>
                {% endif %}
            </div>

            <div class="contact-item">
                <h4><i class="fas fa-phone"></i> الهاتف</h4>
                <p><a href="tel:{{ site.phone1 }}">{{ site.phone1 }}</a></p>
                <p><a href="tel:{{ site.phone2 }}">{{ site.phone2 }}</a></p>
            </div>

            <div class="contact-item">
                <h4><i class="fas fa-envelope"></i> البريد الإلكتروني</h4>
                <p><a href="mailto:{{ site.email }}">{{ site.email }}</a></p>
            </div>

            <div class="contact-item">
                <h4><i class="fas fa-share-alt"></i> وسائل التواصل</h4>
                <div class="social-links social-inline">
                    <a href="{{ site.youtube_url }}" class="social-link" target="_blank" rel="noopener"><i class="fab fa-youtube"></i></a>
                    <a href="{{ site.whatsapp_number }}" class="social-link" target="_blank" rel="noopener"><i class="fab fa-whatsapp"></i></a>
                    <a href="{{ site.instagram_url }}" class="social-link" target="_blank" rel="noopener"><i class="fab fa-instagram"></i></a>
                    <a href="{{ site.pinterest_url }}" class="social-link" target="_blank" rel="noopener"><i class="fab fa-pinterest"></i></a>
                </div>
                <p>{{ site.instagram_handle }}</p>
            </div>
        </div>
    </div>

</section>
