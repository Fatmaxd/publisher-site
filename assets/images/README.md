# Placeholder Images Guide

This folder should contain images for your website. Here's the recommended structure:

## Folder Structure

```
assets/images/
├── books/              # Book covers
│   ├── book1.jpg
│   ├── book2.jpg
│   └── ...
├── authors/            # Author photos
│   ├── author1.jpg
│   ├── author2.jpg
│   └── ...
├── logo.png           # Your publishing house logo
├── hero-bg.jpg        # Optional: Hero section background
└── placeholder-*.jpg  # Placeholder images
```

## Image Specifications

### Book Covers

- **Size:** 600x900px (2:3 ratio)
- **Format:** JPEG (for photographs) or PNG (for graphics)
- **File size:** < 200KB (optimized for web)
- **Naming:** Use descriptive names like `shadows-and-light-cover.jpg`

### Author Photos

- **Size:** 400x400px (square)
- **Format:** JPEG
- **File size:** < 150KB
- **Naming:** Use author name like `sarah-ahmed.jpg`

### Logo

- **Size:** 300x100px or similar (maintain aspect ratio)
- **Format:** PNG (transparent background recommended)
- **File size:** < 50KB

## Creating Placeholder Images

Until you have real images, you can:

1. **Use image placeholder services:**
   - https://placeholder.com/
   - https://via.placeholder.com/
   - https://picsum.photos/

2. **Create simple colored backgrounds** using CSS gradients (already implemented in the site)

3. **Use free stock photos:**
   - https://unsplash.com/
   - https://pexels.com/
   - https://pixabay.com/

## Optimization Tips

Before uploading images:

1. **Resize** to the recommended dimensions
2. **Compress** using tools like:
   - TinyPNG (https://tinypng.com/)
   - ImageOptim (Mac)
   - RIOT (Windows)
3. **Use appropriate format:**
   - JPEG for photos
   - PNG for graphics with transparency
   - WebP for modern browsers (optional)

## Adding Images to Content

### In Markdown files:

```markdown
![Alt text](/assets/images/books/my-book.jpg)
```

### In book/author YAML frontmatter:

```yaml
cover: /assets/images/books/my-book.jpg
photo: /assets/images/authors/author-name.jpg
```

## Copyright Notice

⚠️ **Important:** Make sure you have the rights to use any images you add to the website. Use only:

- Your own photos
- Royalty-free stock photos
- Photos with proper licenses
- Commissioned artwork

---

**Note:** The current site uses CSS gradients as placeholders. Replace these with actual images when available.
