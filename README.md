# Fitness Center Website

A **complete, responsive fitness center website** built with **HTML5, CSS3, JavaScript, and Bootstrap 5**. Features bilingual support (Serbian/English), class scheduling, trainer profiles, gallery, and booking system. Fully self-contained — no build step, no external CDN dependencies.

## 🌟 Features

| Feature | Description |
|---------|-------------|
| **Bilingual** | Serbian (default) + English (`-en.html` pages) |
| **Responsive Design** | Mobile-first, works on all devices |
| **Class Catalog** | Cardio, Core, Pilates, Yoga, Massage, Nutritionist |
| **Trainer Profiles** | Photo, bio, specialties |
| **Gallery** | Facility photos, equipment, awards |
| **Booking System** | Class scheduling & appointment booking (`zakazivanje.html`) |
| **User Account** | Login/registration (`nalog.html`) |
| **PDF Generation** | jsPDF for receipts/confirmations |
| **Bootstrap 5 Local** | Works offline — no CDN required |
| **Custom Styling** | `css.css` + `java.js` for theme & interactions |

## 📁 Project Structure

```
fitnes-center-web-site/
├── index.html                  # Homepage
├── about.html / about-en.html  # About us
├── booking.html                # Class booking
├── zakazivanje.html / -en.html # Appointment scheduling
├── nalog.html / -en.html       # User account
├── sport.html / -en.html       # Sports programs overview
├── treninzi.html / -en.html    # Training programs
│
├── cardio.html / -en.html      # Cardio classes
├── cardio1.html / -en.html     # Cardio level 1
├── cardio2.html / -en.html     # Cardio level 2
├── cardio3.html / -en.html     # Cardio level 3
│
├── core.html / -en.html        # Core training
├── core1.html / -en.html       # Core level 1
├── core2.html / -en.html       # Core level 2
├── core3.html / -en.html       # Core level 3
│
├── pilates.html / -en.html     # Pilates classes
├── pilates1.html / -en.html    # Pilates level 1
├── pilates2.html / -en.html    # Pilates level 2
├── pilates3.html / -en.html    # Pilates level 3
│
├── yoga.html / -en.html        # Yoga classes
├── yoga1.html / -en.html       # Yoga level 1
├── yoga2.html / -en.html       # Yoga level 2
├── yoga3.html / -en.html       # Yoga level 3
│
├── masaze.html / -en.html      # Massage services
├── nutricionista.html / -en.html # Nutritionist
│
├── css.css                     # Custom stylesheet
├── java.js                     # Main JavaScript
├── js/                         # Additional JS modules
│
├── bootstrap.min.css           # Bootstrap 5 CSS (local)
├── bootstrap.min.js            # Bootstrap 5 JS (local)
├── jspdf.min.js                # PDF generation
│
├── *.jpg / *.png / *.jpeg      # Images (trainers, facility, equipment)
├── fitnes.zip                  # Project archive / backup
└── README.md
```

## 🚀 Quick Start

### Option 1: Direct Open (Simplest)

```bash
# Just open in browser
xdg-open index.html          # Linux
open index.html              # macOS
start index.html             # Windows
```

### Option 2: Local Server (Recommended)

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Markup** | HTML5 (semantic) |
| **Styling** | CSS3 + Bootstrap 5.3 (local) |
| **Scripting** | Vanilla ES6 JavaScript |
| **PDF** | jsPDF 2.x |
| **Icons** | Bootstrap Icons (via Bootstrap) |
| **Images** | Optimized JPEG/PNG/WebP |
| **Hosting** | Any static host (GitHub Pages, Netlify, Vercel, Apache, Nginx) |

## 🌐 Pages Overview

### Public Pages
| Page | Purpose |
|------|---------|
| `index.html` | Hero, featured classes, trainers, testimonials |
| `about.html` | Club history, mission, awards |
| `sport.html` | All sports programs grid |
| `treninzi.html` | Training methodology |

### Class Categories (each has 3 levels + main)
| Category | Main | Level 1 | Level 2 | Level 3 |
|----------|------|---------|---------|---------|
| **Cardio** | `cardio.html` | `cardio1.html` | `cardio2.html` | `cardio3.html` |
| **Core** | `core.html` | `core1.html` | `core2.html` | `core3.html` |
| **Pilates** | `pilates.html` | `pilates1.html` | `pilates2.html` | `pilates3.html` |
| **Yoga** | `yoga.html` | `yoga1.html` | `yoga2.html` | `yoga3.html` |

### Services
| Page | Description |
|------|-------------|
| `masaze.html` | Massage therapy types & pricing |
| `nutricionista.html` | Nutrition counseling, meal plans |

### User Features
| Page | Description |
|------|-------------|
| `booking.html` | Class schedule & booking |
| `zakazivanje.html` | Personal appointment booking |
| `nalog.html` | Login / Register / Profile |

### English Versions
Every page has a `-en.html` counterpart (e.g., `about-en.html`, `cardio1-en.html`).

## 🎨 Customization

### Colors & Theme

Edit `css.css` — key CSS variables:

```css
:root {
  --primary: #e94560;      /* Brand pink/red */
  --secondary: #1a1a2e;    /* Dark navy */
  --accent: #0f3460;       /* Deep blue */
  --light: #eaeaea;        /* Light gray */
  --dark: #16213e;         /* Darker navy */
}
```

### Bootstrap Override

The local `bootstrap.min.css` can be replaced with a custom build from [Bootstrap Customize](https://getbootstrap.com/docs/5.3/customize/color/).

### Images

Replace images in root:
- `teretana*.jpg` — Facility photos
- `trainer*.jpg` — Trainer portraits
- `cardio.jpg`, `pilates.jpg`, `yoga.jpg`, etc. — Class hero images
- `award*.jpg` — Certifications

**Recommended**: Compress to WebP (`cwebp`) for performance.

### Language

To add a new language:
1. Copy `page.html` → `page-[lang].html`
2. Translate text content
3. Add language switcher in `java.js`

## 📱 Responsive Breakpoints

| Breakpoint | Class | Target |
|------------|-------|--------|
| `≥1200px` | `.container-xl` | Desktop HD |
| `≥992px` | `.container-lg` | Desktop |
| `≥768px` | `.container-md` | Tablet |
| `≥576px` | `.container-sm` | Mobile landscape |
| `<576px` | `.container` | Mobile portrait |

## ⚡ Performance

- **No external requests** — all assets local
- **Bootstrap minified** — ~160 KB CSS + 60 KB JS
- **Images** — Consider converting to WebP + lazy loading
- **jsPDF** — Only loaded on booking pages

## 📦 Deployment

### GitHub Pages
1. Push to `main` branch
2. Settings → Pages → Source: `Deploy from branch` → `main` / `/root`
3. Available at `https://username.github.io/fitnes-center-web-site/`

### Netlify / Vercel
```bash
# Drag & drop folder, or:
netlify deploy --prod --dir .
vercel --prod .
```

### Apache / Nginx
```nginx
# Nginx example
server {
    listen 80;
    server_name fitness.example.com;
    root /var/www/fitnes-center-web-site;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
```

## 📄 License

MIT — Free to use, modify, and distribute.

## 🙋 Author

**Dobrosav Vlašković** — Backend & Full-Stack Engineer  
[GitHub](https://github.com/Dobrosav) • [LinkedIn](https://linkedin.com/in/dobrosav-vlaskovic-239965212)

---

*Comprehensive fitness center web presence — ready to deploy, fully offline-capable.*