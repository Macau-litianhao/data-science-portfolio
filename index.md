---
layout: default
title: Li Tianhao — Data Science Portfolio
description: Reproducible data analyses with open data, by Li Tianhao (University of Macau).
---

# Li Tianhao — Data Science Portfolio

MSc student in Data Science (Precision Medicine) at the University of Macau. Background in
bioengineering, now moving into medical image analysis and applied data science.

This site collects data analysis projects with their code, data sources, and findings, so that
each claim can be traced back to a reproducible notebook. Nothing here is a screenshot of a
result I cannot regenerate.

**[Projects](#projects)** · **[Peer feedback and revision](#peer-feedback-and-revision)** ·
**[Technical skills](#technical-skills)** · **[How this site is built](#how-this-site-is-built)** ·
**[Contact](#contact)**

---

## Technical skills

| Area | What I can do |
|:--|:--|
| Languages | Python (`pandas`, `NumPy`, `matplotlib`), SQL (basic), Java and C (coursework) |
| Analysis | Exploratory data analysis, cleaning and validation, derived-indicator construction, rate standardisation, OLS and logistic modelling |
| Visualisation | Chart design for a stated audience, waffle / dual-axis / small-multiple figures, critical reading of misleading charts |
| Engineering | Jupyter, Git and GitHub, virtual environments, reproducible project layout, a Dash dashboard |
| In progress | Medical image processing, machine learning for imaging |

---

## Projects

Two projects. Both are public, both start from data anybody can download, and both can be
re-run from a fresh clone.

### 1. The Chinese Stroke Paradox: More Deaths Despite Lower Risk

> **In one line.** China's age-standardised stroke *rate* fell by 37% between 2000 and 2021,
> while the *number* of stroke deaths rose by 34% — the gap is population ageing, not a
> contradiction in the data.

**Research question.** China's age-standardised stroke death rate fell by 37.2% between 2000 and
2021, yet the total number of stroke deaths rose by 33.6% over the same period. Can this apparent
contradiction be resolved using only public country-level data, and what demographic mechanism
explains it?

![China's stroke deaths rising while the age-standardised rate falls](images/01_stroke_paradox.png)

**What the first chart shows.** The bars are total stroke deaths; the line is the age-standardised
death rate. The two move in opposite directions, and both are correct — the rate measures
individual risk under a fixed age structure, while the count measures burden across the real
population.

![Growth in China's 65+ population versus every younger age band](images/02_ageing_mechanism.png)

**What the second chart shows.** The 65+ population more than doubled (+111.4%) while every
younger band shrank. That is the mechanism connecting the two headline figures: deaths grew by
33.6%, which is *above* total population growth of 12.4% but *below* growth of the 65+ group,
so the rise is consistent with ageing pushing deaths up while genuine age-specific risk pushed
them down.

**Status.** Completed. The main open limitation is that the ageing explanation is an indirect
comparison rather than a formal demographic decomposition, because age-specific death counts are
not included in the public files used here. Fixing that needs WHO age-disaggregated deaths, and
it is the first thing I would do next.

**Repository.** [Macau-litianhao/data-science-project](https://github.com/Macau-litianhao/data-science-project)
— the executed notebook, four public CSV files under CC BY 4.0 with a column dictionary, both
figures, an MIT licence for the code, and a reproducibility check listing the exact values a
re-run must produce.

### 2. US Domestic Flight Delay Drivers

> **In one line.** Across 7.08 million US domestic flights in 2024, 75% of attributable delay
> minutes came from causes an airline controls — and the hour you fly explains more than the
> carrier you fly.

**Research question.** Which factors — distance, month, reporting carrier, origin airport and
scheduled departure time — most strongly influence the length and frequency of US domestic
flight delays, and how can an interactive dashboard communicate those patterns to a
non-specialist?

![Waffle chart: 75% of attributed delay minutes come from airline-controlled causes](images/03_flight_delay_causes.png)

**What the first chart shows.** One cell is 1% of all attributed delay minutes. Late-arriving
aircraft alone accounts for 40.4%, carrier operations a further 34.5%; air traffic, weather and
security together make up the remaining 25.0%.

![Screenshot of the six-panel interactive flight delay dashboard](images/04_flight_delay_dashboard.png)

**What the dashboard shows.** Six linked views over the full year: delay by month, cause
composition, delay generated per carrier, the evening departure cascade, trip length, and the
worst destination states — each recomputed live from the month, carrier and departure-window
filters at the top.

**Findings.** Timing dominates the carrier label: in the five-factor comparison, departure hour
contributes 41.1% of explained variance and month 38.6%, against 17.1% for carrier, 3.0% for
origin airport and 0.3% for distance. Distance turns out to be almost irrelevant once time,
month and carrier are controlled — the distance pattern visible in an earlier scatter plot was a
confounding artefact. And the average is not the passenger experience: the median flight arrives
six minutes early while the mean is 7.1 minutes late, with the worst 1% of flights generating
25.1% of all delay minutes.

**Status.** Completed, as a **pair project** — CISC7204 Assignment 02, Pair 14, built jointly
with LI Yingfang (MC661599). The pipeline, the figures and the dashboard were our shared work.

**Limitation.** The models are presented as ranking evidence, not a flight-level predictor: the
five-factor OLS reaches R-squared 0.029 and the 60-minute logistic model reaches AUC 0.679 on
held-out flights. Those numbers are enough to order the factors and not enough to promise
anyone an arrival time. A proposed "mean-versus-tail paradox" also failed to hold (r = 0.998
between mean delay and the severe-delay share), and the report says so rather than dropping it.

**Repository.** [cisc7204-Assgn02-2026-MC663312](https://github.com/Macau-litianhao/CISC7204-MC663312-2026GitHub/tree/main/cisc7204-Assgn02-2026-MC663312)
— four notebooks, `src/` pipeline, 16 publication-ready figures, a Dash dashboard and a README
with the full results table.

---

## Peer feedback and revision

A classmate tested the site the way a marker would: open the homepage, then try to state the
purpose, the main finding and the limitation without opening the repository. Everything below
came out of that test, and each change is a separate commit.

| What was tested | What the reviewer found | What changed | Commit |
|:--|:--|:--|:--|
| Can a reader state the finding after reading the page? | Purpose and limitation came through, but the finding was paraphrased as "stroke is declining in China" — the opposite of the paradox. The chart appeared before any statement of the result. | A bolded one-line takeaway now precedes the chart, so the reader holds the finding while looking at a dual-axis figure that could be read backwards. | `93be76d` |
| Is the introduction doing work? | The process-engineering sentence competed with the project and connected to nothing else on the page. | The introduction was cut to one claim: bioengineering background, moving into medical image analysis. | `d530a49` |
| Does the site actually render? | Published successfully, but with no CSS at all — a repository without `_config.yml` gets no theme from Jekyll. | Added `_config.yml` with `jekyll-theme-minimal`, title and description, plus an explicit layout in `index.md`. | `434d246` |

The full history is visible in the [repository commits](https://github.com/Macau-litianhao/data-science-portfolio/commits/main).
None of these revisions touched the analysis or the data; they changed how the work is read.

---

## How this site is built

- **Hosting.** GitHub Pages, deployed from `main` / root. Any commit is live in about a minute.
- **Structure.** `index.md` is the homepage, `images/` holds every figure referenced here, and
  `_config.yml` sets the theme. No build step, no JavaScript, no tracking.
- **Images.** Every figure on this page was produced by the notebook in the linked repository,
  not drawn by hand. Captions state what to look at, not what the picture supposedly proves.

---

## Coursework

CISC7204 *Data Analysis and Visualisation* (2026): pandas data wrangling, exploratory analysis,
matplotlib visual design, and critique of misleading charts. Two assignments and this portfolio.
CISC7201 *Programming for Data Science* (2026).

---

## Contact

- GitHub: [Macau-litianhao](https://github.com/Macau-litianhao)
- Email: mc66331@um.edu.mo
