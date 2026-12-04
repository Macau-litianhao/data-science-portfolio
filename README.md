# data-science-portfolio

Source of my data science portfolio site, published with GitHub Pages.

**Live site:** https://macau-litianhao.github.io/data-science-portfolio/

## How this works

- `index.md` — the homepage. GitHub Pages renders it as the site's entry page.
- `_config.yml` — page title, description and the `jekyll-theme-minimal` theme. Without this
  file Jekyll serves the page with no CSS at all.
- `images/` — every figure referenced by `index.md`, using relative paths so the site works
  under the `/data-science-portfolio/` sub-path.

## What the site contains

| Section | Purpose |
|:--|:--|
| Introduction | One paragraph: who I am and what the site is for |
| Technical skills | Table of languages, analysis, visualisation and engineering skills |
| Projects | Two project entries, each with title, research question, approach, figures, findings, limitation, status and repository link |
| Peer feedback and revision | What a classmate tested, what they found, and the commit that fixed it |
| How this site is built | Hosting, structure and the rule that every figure comes from the notebook |
| Coursework | The two courses the work belongs to |
| Contact | GitHub profile and email |

## Linked projects

1. [data-science-project](https://github.com/Macau-litianhao/data-science-project) — an analysis
   of stroke mortality in China, 2000–2021: why total stroke deaths rose while the
   age-standardised death rate fell. Individual project.
2. [CISC7204 Assignment 02 — US domestic flight delay drivers](https://github.com/Macau-litianhao/CISC7204-MC663312-2026GitHub/tree/main/cisc7204-Assgn02-2026-MC663312)
   — 7.08 million flights, delay attribution, factor ranking and a Dash dashboard. Pair project
   with LI Yingfang (MC661599).

## Images

| File | Source |
|:--|:--|
| `01_stroke_paradox.png` | `figures/01_stroke_paradox.png` in data-science-project |
| `02_ageing_mechanism.png` | `figures/02_ageing_mechanism.png` in data-science-project |
| `02b_stroke_decomposition.png` | `figures/03_decomposition.png` in data-science-project |
| `03_flight_delay_causes.png` | `figures/fig01_cause_waffle.png` in the Assignment 02 analysis |
| `04_flight_delay_dashboard.png` | `figures/fig15_dashboard_full.png` in the Assignment 02 analysis |

## Deployment

Settings → Pages → Deploy from a branch → `main` / `(root)`. Any commit to `main` is
republished automatically within about a minute.
