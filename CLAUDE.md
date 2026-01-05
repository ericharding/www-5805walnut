# 5805 Walnut Cove Drive - Rental Property Website

## Project Overview
Static website for rental property at 5805 Walnut Cove Drive, Durham NC 27713. Converted from an Angular template (Aurick) to a pure static HTML/CSS site.

**Total Website Size:** ~15MB (optimized from 500MB+)
**Gallery:** 26 WebP images, 4.9MB total (optimized from 486MB)

## Project Structure
```
/
├── index.html              # Main static page (all sections in one file)
├── assets/
│   ├── css/
│   │   ├── styles.css      # Compiled from styles.scss
│   │   ├── responsive.css  # Compiled from responsive.scss
│   │   ├── styles.scss     # Source SCSS (edit this)
│   │   ├── responsive.scss # Source SCSS (edit this)
│   │   └── swiper-bundle.min.css
│   ├── js/
│   │   ├── main.js         # Custom JS (carousel, scroll, etc)
│   │   └── swiper-bundle.min.js
│   └── img/
│       ├── gallery/        # 26 optimized property photos (webp)
│       ├── hero.webp       # Hero banner background (384KB)
│       ├── walnut_cove_logo.png      # Resized logo (78KB, 1104x896)
│       ├── walnut_cove_logo_orig.png # Original logo backup
│       ├── favicon.png     # Site favicon
│       └── layer.png       # Decorative layer image
├── Dockerfile              # nginx:alpine deployment
├── .dockerignore
├── package.json            # pnpm config for SASS compilation
├── pnpm-lock.yaml
└── about.md                # Source property information
```

## Setup & Development

### Requirements
- pnpm (package manager)
- ImageMagick (for image processing, if creating new images)

### Install Dependencies
```bash
pnpm install
```

### Rebuild CSS (after editing SCSS)
```bash
pnpm run build:css
```

### Local Development Server
```bash
# Simple HTTP server
python3 -m http.server 8000
# Visit http://localhost:8000

# Or with Docker
docker build -t walnut-property .
docker run -p 8080:80 walnut-property
# Visit http://localhost:8080
```

## Customization Status

### ✅ Completed
- Converted Angular template to static HTML
- Customized all property details from about.md
- Optimized 26 property photos (486MB → 4.9MB as WebP)
- Configured FormSpree contact form (https://formspree.io/f/xgovbped)
- Set rental price to $2,250/month
- Added custom logo (walnut_cove_logo.png)
- Fixed all CSS background image paths
- Fixed favicon reference
- Fixed video-image section to display property photos
- Migrated from npm to pnpm
- Created Dockerfile for deployment
- Cleaned up all unused template files
- Consolidated all images under assets/img/

### ⚠️ Needs Attention
1. **Google Maps Embed** - Verify the embedded map works correctly for the address (index.html:373)
2. **Thank You Page** - Optionally create thank-you.html and uncomment `_next` field in contact form (index.html:391)
3. **Test Contact Form** - Submit a test to verify FormSpree is working (first submission requires email confirmation)

### 📝 Optional Future Enhancements
- Add reCAPTCHA/Turnstile to contact form
- Migrate to custom Discord webhook for form submissions
- Add analytics (Google Analytics, Plausible, etc)
- Add Open Graph meta tags for social sharing
- Create custom 404 page
- Add schema.org structured data for SEO
- Create automated image optimization pipeline

## Key Sections in index.html

1. **Navbar** - Smooth scrolling navigation with custom logo
2. **Hero Carousel** - 3 slides with property highlights (uses `assets/img/hero.webp`)
3. **About Section** - Property overview with 8 feature boxes
4. **Property Details** - Comprehensive property information with photo
5. **Photo Gallery** - 26 optimized images from `assets/img/gallery/` with lightbox
6. **Map** - Google Maps embed
7. **Contact Form** - Posts to FormSpree (xgovbped)
8. **Footer** - Simple footer with address

## Contact Form Details

**Endpoint**: https://formspree.io/f/xgovbped
**Fields**: name, email, phone, message
**Subject**: "New Inquiry - 5805 Walnut Cove Drive"
**Behavior**: Redirects to FormSpree thank you page (or custom page if `_next` uncommented)
**Spam Protection**: FormSpree built-in (free tier: 50 submissions/month)

To enable custom thank you page:
1. Create `thank-you.html`
2. Uncomment line 391 in `index.html`
3. Update URL to your domain

## Property Information

From `about.md`:
- **Address:** 5805 Walnut Cove Drive, Durham NC 27713
- **Size:** 3 beds, 2.5 baths, 1,550 sqft
- **Built:** 1995
- **Rent:** $2,250/month
- **Neighborhood:** Woodlake community (pool, lake, trails, playground)
- **Pet Policy:** Cats and dogs allowed (2 max) with deposits ($200 cat, $300 small dog, $400 large dog)
- **Features:** Solar panels, fireplace, hardwood/LVT floors, detached garage
- **Schools:** Durham - Parkwood (Elementary), Lowes Grove (Middle), Hillside (High)
- **Requirements:**
  - 12-month lease preferred
  - Credit score 650+ required
  - Positive rental history
  - Monthly income 3x rent minimum
  - Renter's insurance policy required
  - Tenant responsible for lawn maintenance

## Image Optimization

All property photos have been optimized:
- **Original:** 26 JPG images, 486MB total
- **Optimized:** 26 WebP images, 4.9MB total (99% reduction)
- **Format:** WebP
- **Max Dimensions:** 1920x1920px
- **Quality:** 85%
- **Location:** `assets/img/gallery/`

To add new images:
```bash
# Optimize and convert to webp
convert original.jpg -resize 1920x1920\> -quality 85 -strip assets/img/gallery/filename.webp

# Batch convert multiple images
for img in *.jpg; do
    filename=$(basename "$img" .jpg)
    convert "$img" -resize 1920x1920\> -quality 85 -strip "assets/img/gallery/${filename}.webp"
done
```

## Deployment

### Docker (Recommended)
```bash
docker build -t walnut-property .
docker run -d -p 80:80 walnut-property
```

The Dockerfile uses nginx:alpine and only copies:
- index.html
- assets/ (all CSS, JS, images)

### Static Host (Netlify, Vercel, GitHub Pages)
Deploy these files:
- index.html
- assets/

Build command: `pnpm run build:css` (if deploying from source)

## Template Source

Original template: Aurick - Single Property Real Estate Angular 17 Template
**Status:** Template files have been removed after extracting all needed assets

## Dependencies

### CDN (loaded from HTML)
- Bootstrap 5.3.2
- Font Awesome 6.5.1
- Animate.css 4.1.1
- Magnific Popup 1.1.0
- jQuery 3.7.1
- Swiper JS (local copy in assets/js)

### Development Dependencies (package.json)
- sass ^1.97.1 (for compiling SCSS)

## File Changes & Cleanup

### Deleted Files (saved ~499MB)
- `themeforest/` - Original Angular template (7.7MB)
- `assets/video/` - Unused video directory (5MB)
- `img/walnut_house/` - Unoptimized originals (486MB)
- 26 unused template images from `assets/img/`
- Template logos (logo.png, logo2.png)
- Template backgrounds (main-banner1-4.jpg, video-bg.jpg, background.jpg, black-bg.jpg)
- Template graphics (preloader.gif, client*.jpg, floor-img*.png, gallery-img*.jpg, etc)

### Consolidated Structure
- All images moved from `img/` to `assets/img/`
- Gallery at `assets/img/gallery/`
- Hero banner at `assets/img/hero.webp`
- Logo at `assets/img/walnut_cove_logo.png`

## Notes for Future Sessions

1. **CSS Changes:** Edit `assets/css/styles.scss` then run `pnpm run build:css`
2. **Image Paths:** All images now under `assets/img/` - use relative paths in HTML
3. **FormSpree Free Tier:** 50 submissions/month - monitor usage
4. **Map Embed:** Uses placeholder embed code - verify it displays correctly
5. **Git History:** .git directory is 492MB due to deleted file history - run `git gc --aggressive --prune=now` to clean if needed
6. **Property Details Section:** Fixed to display property photo (was showing background image with hidden img tag)

## Quick Reference Commands

```bash
# Rebuild CSS from SCSS
pnpm run build:css

# Test locally
python3 -m http.server 8000

# Build Docker image
docker build -t walnut-property .

# Run Docker container
docker run -p 8080:80 walnut-property

# Optimize new image
convert input.jpg -resize 1920x1920\> -quality 85 -strip assets/img/gallery/output.webp

# Create hero banner
convert input.jpg -resize 1920x -quality 85 -strip assets/img/hero.webp

# Clean git history (optional)
git gc --aggressive --prune=now
```

## Git Ignored Files
- node_modules/
- package-lock.json
- pnpm-lock.yaml
- .pnpm-store/
- .npm/

## Troubleshooting

### Images not loading
- Check paths in HTML are `assets/img/...`
- Verify CSS paths use `../img/...` (relative to assets/css/)
- Ensure files exist in `assets/img/` directory

### CSS not updating
- Run `pnpm run build:css` after editing SCSS files
- Clear browser cache
- Check for SCSS syntax errors

### Form not submitting
- Verify FormSpree endpoint: https://formspree.io/f/xgovbped
- Check browser console for errors
- First submission requires email confirmation from FormSpree

### Docker build fails
- Ensure index.html exists in root
- Ensure assets/ directory exists
- Check Dockerfile syntax
