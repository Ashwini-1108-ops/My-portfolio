# Aria Bloom — Portfolio Website

A single-page, mobile-responsive portfolio website built with **pure HTML & CSS** (no frameworks, no build tools). Features a vibrant color palette, a full-bleed hero section with a background image, smooth hover interactions, and a clean mobile navigation menu.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

## ✨ Features

- 🎨 **Vibrant, modern design** — warm coral, teal, and sunny yellow palette on a light cream background
- 📱 **Fully mobile responsive** — adapts down to small phone screens with a collapsible hamburger menu
- 🖼️ **Hero section with background image** — layered gradient overlay on a full-bleed photo
- ⚡ **Pure HTML & CSS** — only a few lines of vanilla JS for the mobile menu toggle, no dependencies
- 🖌️ **Custom typography** — Fraunces (display serif) paired with Sora (body sans-serif) via Google Fonts
- 🪄 **Smooth micro-interactions** — hover lifts, image zooms, and animated underlines
- ♿ **Accessible** — respects `prefers-reduced-motion`, semantic HTML structure

## 📂 Project Structure

```
├── index.html   # Page markup and content
├── style.css    # All styling, layout, and responsive rules
└── README.md    # This file
```

## 🖥️ Sections

| Section  | Description                                      |
|----------|---------------------------------------------------|
| Hero     | Intro, headline, profile photo, call-to-action    |
| About    | Three highlight cards on approach and craft       |
| Work     | Responsive project grid with hover captions       |
| Skills   | Tag-style list of tools and skills                |
| Contact  | Gradient call-to-action block with email link     |

## 🚀 Getting Started

No build step or installation required.

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. Open `index.html` directly in your browser, or serve it locally:
   ```bash
   npx serve .
   ```

## 🌐 Deploying

This site is static, so it works out of the box with:

- **GitHub Pages** — Settings → Pages → deploy from the `main` branch
- **Netlify / Vercel** — drag and drop the folder or connect the repo
- Any static file host

## 🎨 Customization

- **Colors** — edit the CSS custom properties at the top of `style.css` (`:root`)
- **Fonts** — swap the Google Fonts `<link>` in `index.html` and update `font-family` values in `style.css`
- **Content** — replace the placeholder name, bio, project images, and email in `index.html`
- **Images** — currently pulled from Unsplash; swap the `src`/`background` URLs for your own photos

## 📄 License

Free to use and adapt for personal or commercial projects.

---

Made with 💛 using HTML & CSS.
