# Staffing Planner: project website

**Live site:** https://omkar-kulkarni-purdue.github.io/staffing-planner/

A one-page portfolio site that explains how the Staffing Planner works:
the problem, the six-step pipeline (data validation → quantile forecasting →
staff requirement → shift optimisation → review/export → rolling weekly
updates), per-site configuration and extension points, an interactive demo
where visitors set their own constraints, the desktop app architecture,
engineering practices, scope and team.

**Confidentiality:** the project was built with an industry partner under NDA.
This site deliberately contains no partner names, locations, data, field names
or business rules. Every number and setting is synthetic or an example. Keep
it that way when editing.

Plain HTML, CSS and JavaScript: no framework, no build step, no dependencies.
Light and dark themes, responsive down to phone width.

## Preview locally

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>. (Opening `index.html` directly also works.)

## Deployment

The site is published with GitHub Pages. `.github/workflows/deploy-pages.yml`
redeploys it automatically on every push to `main`; it can also be run manually
from the **Actions** tab. (Repository setting: **Settings → Pages → Source:
GitHub Actions**.)

## Editing

| What | Where |
| --- | --- |
| All text and sections | `index.html` (each section is marked with a comment banner) |
| Team names / roles | `index.html` → `TEAM` section |
| Colours, spacing, dark mode | `assets/css/styles.css` (tokens at the top under `:root`) |
| Interactive chart data / default rules | `assets/js/main.js` → `MEDIAN`, `Z`, `rules` (slider defaults are in `index.html`) |
| Example site configuration | `index.html` → `CONFIGURATION` section |
| Favicon / logo | `assets/img/favicon.svg` |

All chart numbers are **synthetic** and illustrate the method only. Keep real
partner, customer and financial data out of this site.

## Structure

```
index.html                 the page
404.html                   not-found page
assets/css/styles.css      styles (light + dark)
assets/js/main.js          theme toggle, hero chart, interactive demo
assets/img/favicon.svg     icon
.github/workflows/deploy-pages.yml   GitHub Pages deployment
.nojekyll                  serve files as-is (no Jekyll processing)
```
