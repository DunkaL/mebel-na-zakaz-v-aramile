# Custom Furniture in Aramil

A single-page responsive landing page for a furniture workshop, built with vanilla
HTML, CSS, and JavaScript without any bundler.

**Live demo:** https://dunkal.github.io/mebel-na-zakaz-v-aramile/

## Screenshots

![Home page](screenshot.png)

## Architecture

```text
.
├── index.html          # landing page markup: header, intro slider, sections, footer
├── css/
│   ├── style.css       # source styles: normalize.css + BEM components
│   └── style.min.css   # minified version (linked in index.html)
├── js/
│   ├── script.js       # Swiper 6.3.3 + custom logic
│   └── script.min.js   # minified version (linked in index.html)
├── fonts/              # Alice and Gilroy fonts (woff / woff2)
├── img/                # images (jpg + webp), social media SVG icons, logo
├── screenshot.png      # full-page screenshot
└── README.md
```

## Technologies

- **HTML5** — semantic markup, `<picture>` with WebP/JPEG fallback
- **CSS3** — Flexbox, BEM methodology, `normalize.css` 8.0.1
- **JavaScript** — vanilla JS, Swiper 6.3.3
- **Fonts** — Alice and Gilroy, self-hosted from `fonts/` (woff / woff2)
- **Optimization** — CSS and JS minification
