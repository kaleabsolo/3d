# Mont-Fort Website Clone

A static clone of [mont-fort.com](https://mont-fort.com/) — a global commodity trading and asset investment company website. This clone includes all HTML pages, CSS, JavaScript, images, fonts, 3D models, and textures.

## Quick Start

Open `index.html` in a browser, or serve locally:

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .
```

Then visit `http://localhost:8080`.

---

## File Structure

```
├── index.html                  # Homepage
├── trading/index.html          # Montfort Trading page
├── capital/index.html          # Montfort Capital page
├── maritime/index.html         # Montfort Maritime page
├── fort-energy/index.html      # Fort Energy page
├── who-we-are/index.html       # Who We Are page
├── contact/index.html          # Contact page
├── news/                       # News articles (multiple pages)
├── privacy-policy/index.html   # Privacy policy
├── terms-of-use/index.html     # Terms of use
├── global-helpline.html        # Global helpline page
│
├── _astro/                     # Built assets (CSS, JS, images)
│   ├── _slug_.B97dlsMJ.css     # Main stylesheet
│   ├── *.js                    # JavaScript modules
│   ├── m_*.png                 # Page images
│   ├── favicon_*.webp          # Favicon images
│   └── GlobalApp.*.js          # WebGL/3D engine (Three.js + GSAP)
│
├── assets/
│   ├── fonts/                  # Custom fonts (Josefin Sans, Century Gothic)
│   ├── models/                 # 3D GLB models (mountains, ships, etc.)
│   └── textures/               # WebGL textures (lightmaps, noise, etc.)
│
├── libs/basis/                 # KTX2/Basis texture transcoder (for WebGL)
├── cdn-cgi/                    # Cloudflare scripts (email protection)
├── robots.txt
└── sitemap-index.xml
```

---

## How to Edit

All HTML files are **formatted and commented** with `<!-- EDITABLE: ... -->` markers so you can easily find what to change. Search for `EDITABLE` in any HTML file to jump to editable sections.

### 1. Change the Page Title & SEO

In each HTML file's `<head>`:

```html
<!-- EDITABLE: Page title - change the text below -->
<title>Your Company Name</title>

<!-- EDITABLE: SEO - description -->
<meta name="description" content="Your company description here" />

<!-- EDITABLE: SEO - og:title -->
<meta property="og:title" content="Your Company Name" />

<!-- EDITABLE: SEO - keywords -->
<meta name="keywords" content="your, keywords, here" />
```

### 2. Replace the Logo

The logo is an **SVG element** in the header of each page. Search for:

```html
<!-- EDITABLE: Header SVG Logo - replace this SVG with your own logo -->
```

You can replace the entire `<svg>` block with your own SVG, or replace it with an `<img>` tag:

```html
<img src="path/to/your-logo.png" alt="Your Company" height="40" />
```

The **favicon** is in the `<head>`:

```html
<link rel="icon" href="_astro/favicon_R1w72.webp" type="image/x-icon" />
```

Replace `_astro/favicon_R1w72.webp` with your own favicon file.

### 3. Change Navigation Links

Search for:

```html
<!-- EDITABLE: Navigation - change link text and URLs below -->
```

Edit the `<a>` tags inside `<nav>` to change page names and links.

### 4. Edit Page Content

Each content section is marked:

```html
<!-- EDITABLE: Section (...) - modify text and images below -->
<!-- EDITABLE: H2 heading -->
```

Simply change the text between the HTML tags. For headings that use letter-by-letter animation, each letter is in a separate `<span>` — edit each letter individually or replace the entire `<h2>` with plain text.

### 5. Replace Images

Images are marked:

```html
<!-- EDITABLE: Image (alt="...") - replace src to change image -->
```

Replace the `src` attribute with your own image path. Place your images in the `_astro/` folder or create your own `images/` folder.

For images with `srcset` (responsive), update all the image paths:

```html
<img src="your-image-large.png"
     srcset="your-image-small.png 260w, your-image-medium.png 400w, your-image-large.png 682w"
     alt="Your description" />
```

### 6. Edit Footer / Contact Info

Search for:

```html
<!-- EDITABLE: Footer - change contact info, links, and addresses below -->
```

Update addresses, phone numbers, and email addresses. The footer appears in every page.

### 7. Change Colors

The main brand color is `#2d628c` (Montfort blue). To change it globally:

1. Open `_astro/_slug_.B97dlsMJ.css`
2. Search and replace `#2d628c` or `rgb(45, 98, 140)` with your brand color
3. Also check inline styles in HTML files

### 8. Change Fonts

Fonts are defined in `_astro/_slug_.B97dlsMJ.css` using `@font-face` rules pointing to `assets/fonts/`. To use different fonts:

1. Add your font files to `assets/fonts/`
2. Update the `@font-face` declarations in the CSS
3. Update `font-family` references throughout the CSS

---

## Important Notes

- **WebGL/3D Scene**: The site uses Three.js for 3D mountain/cloud/ship animations. The 3D assets are in `assets/models/` and `assets/textures/`. These are loaded by `_astro/GlobalApp.*.js`.
- **Animations**: Page transitions and scroll animations use GSAP (bundled in `GlobalApp.*.js`).
- **Cookies**: The Cookiebot banner will not work on localhost. Remove the Cookiebot script tag if not needed.
- **Google Analytics**: GTM tracking code is present. Replace `GTM-5F3SQM6J` with your own GTM ID, or remove the GTM script tags.
- **Email Protection**: Cloudflare email protection scripts are in `cdn-cgi/`. Email addresses may appear encoded — update them in the HTML directly.

---

## Pages Overview

| Page | File | Description |
|------|------|-------------|
| Homepage | `index.html` | Hero with 3D mountains, company intro, divisions, ESG |
| Trading | `trading/index.html` | Montfort Trading division |
| Capital | `capital/index.html` | Montfort Capital division |
| Maritime | `maritime/index.html` | Montfort Maritime division |
| Fort Energy | `fort-energy/index.html` | Fort Energy division |
| Who We Are | `who-we-are/index.html` | Company overview and team |
| Contact | `contact/index.html` | Contact form and office locations |
| News | `news/index.html` | News listing page |
| News Articles | `news/*/index.html` | Individual news articles (17 articles) |
| Privacy Policy | `privacy-policy/index.html` | Privacy policy page |
| Terms of Use | `terms-of-use/index.html` | Terms of use page |
| Global Helpline | `global-helpline.html` | Global helpline information |
