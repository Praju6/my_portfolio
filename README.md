# Prajwal R — Data Analyst Portfolio

A modern, dark-themed, glassmorphism personal portfolio website built with **pure HTML5, CSS3, and vanilla JavaScript** — no frameworks, no build tools.

## 🚀 How to run

**Option 1 — Just open it**
Double-click `index.html` (or right-click → Open with your browser). Everything works with no server, no install, no dependencies.

**Option 2 — Local server (recommended for the best experience)**
Some browsers restrict certain features (like `fetch`/module imports) when opened directly as a file. A simple local server avoids that:

```bash
# Python 3
cd portfolio
python3 -m http.server 8000
# then open http://localhost:8000

# Or with Node.js
npx serve .
```

## 📁 Project structure

```
portfolio/
│── index.html          # Single-page site: all sections (Hero → Contact)
│
├── css/
│     style.css         # Core styles, design tokens, layout, animations
│     responsive.css    # Breakpoints for laptop / tablet / mobile
│
├── js/
│     script.js         # All interactivity (vanilla JS, no libraries)
│
├── images/
│     profile.jpg       # Hero/about profile placeholder
│     project1.png      # Project card image placeholder
│     project2.png      # Project card image placeholder
│     icons/            # Reserved for custom icon assets
│
├── assets/
│     resume.pdf         # Auto-generated resume PDF (from resume content)
│
└── README.md
```

> The site uses [Font Awesome](https://cdnjs.cloudflare.com) (via CDN) for icons and Google Fonts (Sora / Space Grotesk / JetBrains Mono) for typography. Both are loaded through `<link>` tags in `index.html` — no npm install required.

## ✏️ Customizing

- **Content**: all text lives directly in `index.html`, organized by section with HTML comments (`<!-- ============ SECTION ============ -->`).
- **Colors**: edit the CSS custom properties at the top of `css/style.css` under `:root`.
- **Images**: replace `images/profile.jpg`, `images/project1.png`, `images/project2.png` with your own (keep the same filenames, or update the `src` attributes in `index.html`).
- **Resume**: replace `assets/resume.pdf` with your own PDF (keep the filename, or update the `href` attributes on the "Download Resume" buttons).
- **Social links**: update the `href`s in the `.hero-socials` and footer blocks (LinkedIn, email, phone, GitHub).
- **Contact form**: the form validates on the client side only (no backend). To make it functional, wire the `#contactForm` submit handler in `js/script.js` to your own backend, or a service like Formspree / EmailJS.

## ✨ Features included

- Loading screen with animated bar-chart motif
- Scroll progress indicator + back-to-top button
- Custom cursor (desktop only — disabled automatically on touch devices)
- Sticky navbar with scroll-spy active-link highlighting
- Responsive hamburger menu for mobile
- Animated typing effect in the hero
- Particle + connecting-line canvas background in the hero
- Scroll-triggered fade/slide reveal animations
- Animated skill progress bars
- Animated stat counters
- Timeline layouts for Experience & Education
- Filterable project grid
- Client-side contact form validation (including email format check)
- Fully responsive: desktop, laptop, tablet, mobile — no horizontal scroll
- Respects `prefers-reduced-motion` for accessibility

## 🛠️ Built with

Pure HTML5 · CSS3 (custom properties, Grid, Flexbox) · Vanilla JavaScript (IntersectionObserver, Canvas API) — zero frameworks, zero build step.
