# Prachurjya Bose | SQL Database Developer

My portfolio focuses on Oracle PL/SQL, batch processing, and database design. It brings together my work experience, technical skills, projects, writing, and education.

The site is a single static page built with HTML, CSS, and vanilla JavaScript. It opens with a SQL query that presents my background as a result set. The navigation highlights the section in view, and the layout adapts to smaller screens and reduced-motion preferences.

## Featured project

**Tazora** is a grocery storefront demo. Enter a delivery pincode to check local availability, browse products, and try checkout with a sample shopper. You can track or cancel a simulated cash-on-delivery order. The portfolio includes an HTML and CSS diagram showing how the React storefront connects to the Express API and SQL Server Express.

[Open the live demo](https://tazora-hybrid-demo.pages.dev) · [View Tazora on GitHub](https://github.com/prachurjyabose-arch/Quick-E-Commerce-Web-App)

## Run locally

Open [index.html](index.html) directly in a browser. The portfolio requires no build step or package installation.

To preview it over HTTP with Python 3, run these commands from the directory where you want to clone the project.

```sh
git clone https://github.com/prachurjyabose-arch/portfolio.git
cd portfolio
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local portfolio](http://127.0.0.1:8000/) and press `Ctrl+C` in the terminal when you finish.

## Editing the portfolio

| File | What to edit |
| --- | --- |
| [index.html](index.html) | Page content, project links, architecture diagram, and technology table |
| [style.css](style.css) | Colors, typography, layout, diagram connectors, and responsive rules |
| [script.js](script.js) | Mobile menu, active navigation, portrait fallback, and footer year |
| [favicon.svg](favicon.svg) | PB monogram shown in the browser tab |
| [image/pb.jpeg](image/pb.jpeg) | Portrait in the About section |

When adding a section to the navigation, match the link’s `href` to the section’s `id` so the active link updates as you scroll.
