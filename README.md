# Sports Popularity Over Time

An interactive chart comparing the rise and fall of 17 individual (non-team) sports across two lenses — modeled search interest and estimated US participation — with an animated "play" mode, head-to-head pairings, and four school-branded color themes.

**File:** `sports-popularity.html`
**Type:** Single self-contained HTML file — no build step, no server, no external requests at runtime.

---

## What it does

- **Trends tab** — select any combination of 17 sports and watch their lines draw left-to-right across time, year by year.
- **Pairs tab** — five preset head-to-head comparisons (Skateboarding vs. Rollerblading, Tennis vs. Pickleball, BMX vs. Mountain Bike, Golf vs. Disc Golf, Skiing vs. Snowboarding) with peak values, current values, and the crossover year where one overtakes the other.
- **Two data modes:**
  - **Search Interest** (2004–2024) — relative search volume, indexed so golf's ~2000 Tiger Woods–era peak = 100. Limited to the Google Trends era.
  - **Estimated Participants** (1980–2024) — millions of US participants per year. This is the one that captures the pre-internet history search data can't: rollerblading's 1998 peak, racquetball's long slide, mountain biking's 1990s boom.
- **Play controls** — Play/Pause, Reset, three speeds (Slow/Med/Fast), and a scrubber bar you can tap or drag to jump to any year directly.
- **Four color themes**, switchable via buttons at the top:

  | Theme | Colors |
  |---|---|
  | St Mark's | Blue with gold highlights |
  | St Phil's | Maroon and gold |
  | St Bernard's | White, light grey, navy |
  | St Thomas | White base with maroon trim and lettering |

  The two light themes (St Bernard's, St Thomas) automatically swap in a darker, more saturated line palette so all 17 sports stay readable against a white background. The two dark themes use a brighter palette tuned for contrast against navy/maroon.

### Current defaults on load
Opens in the **St Thomas** theme, **Estimated Participants** mode, with **Pickleball, Mountain Bike, Disc Golf, and Racquetball** selected, and **auto-plays at medium speed** from 1980.

---

## Data sources and methodology

Values are curated estimates, not a live data feed — the tool has no network calls of any kind. They're built by interpolating between a set of "anchor years" pulled from published sources:

- **SGMA Superstudy of Sports Participation**, 1987–2005 (SGMA later became SFIA)
- **SFIA (Sports & Fitness Industry Association) Topline Participation Reports**, 2007 on
- Google Trends benchmarks (search interest mode only)

### Participation sources (checked December 2026)

**The rule:** a point is a count of Americans **aged 6 and older who took part at least once** in the year. Surveys that count differently are not mixed in: NSGA counts people 7 and older who took part at least twice, and older tennis and golf industry counts start at age 5 or 12.

Millions. *Italics* are estimates: no matching survey was found.

| Sport | 1980 | 1985 | 1987 | 1990 | 1993 | 1998 | 2000 | 2005 | 2010 | 2015 | 2020 | 2024 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Golf (on a course) | *18* | *22* | 26.3 | 28.9 | 28.6 | 30.0 | 30.4 | 25.7 | 26.1 | 24.1 | 24.8 | 28.1 |
| Tennis | *30* | *22* | 21.1 | 21.7 | 19.3 | 16.9 | 16.6 | 18.3 | 18.7 | 18.0 | 21.6 | 25.7 |
| Racquetball | *12* | *12* | 10.4 | 9.2 | 7.4 | 5.9 | 5.2 | 4.9 | 4.6 | 3.9 | 3.4 | 3.6 |
| Squash | *0.3* | *0.4* | *0.4* | *0.5* | *0.4* | 0.3 | 0.4 | 0.3 (2004) | 1.0 | 1.7 | 1.2 | 1.4 |
| Pickleball | *0* | *0* | *0* | *0* | *0* | *0* | *0* | *0.05* | *0.1* | 2.5 | 4.2 | 19.8 |
| Skateboarding | *6* | *10* | 10.9 | 9.3 | 5.4 | 7.2 | 11.6 | 11.4 | 7.1 | 6.4 | 8.9 | 9.3 |
| Rollerblading | *0* | *0.5* | *2.2* | 4.7 | 13.7 | 32.0 | 29.0 | 16.5 | 8.1 | 6.0 | 4.9 | 5.6 |
| BMX | *3* | *7* | *5.8* | *4* | *4* | *4* | 4.0 | 2.5 | 2.1 | 2.7 | 3.9 | 4.7 |
| Mountain bike | *0.2* | *1.5* | 1.5 | 4.1 | 7.4 | 8.6 | 7.9 | 6.5 | 7.2 | 8.3 | 9.0 | 9.2 |
| Snowboarding | *0* | *0.1* | *0.9* | 2.1 | 2.6 | 5.5 | 7.2 | 7.3 | 7.8 | 7.7 | 7.9 | 9.8 |
| Skiing | *15* | *17* | 17.7 | 18.2 | 17.6 | 14.8 | 14.7 | 12.0 | 12.7 | 15.3 | 14.3 | 13.3 |
| Trail running | *0.5* | *0.8* | *0.9* | *1* | *2.6* | 5.2 | 5.2 | 6.2 | 5.0 | 8.1 | 11.9 | 16.2 |
| Rock climbing | *0.2* | *0.4* | *0.6* | *0.8* | *2.3* | 4.7 | 6.1 | 8.9 | 4.5 | 4.7 | 5.5 | 6.3 |
| Padel, disc golf, gravel, cyclocross | | | | | | | | | | | | *all estimates* |

**Where each column comes from**

- **1987–2005:** Superstudy trend table, reprinted in [Sports Participation and Attendance](https://www.encyclopedia.com/sports/news-wires-white-papers-and-books/sports-participation-and-attendance) (Encyclopedia.com).
- **2010:** [SGMA 2012 Topline report](https://s3.amazonaws.com/ustaassets/assets/1/15/sgma_research_2012_participation_topline_report.pdf). Skiing and snowboarding are the 2009/10 season.
- **2015:** SFIA 2016 figures reprinted in the [City of Ithaca trends report](https://cityofithacany.gov/DocumentCenter/View/7563/Demographics--Trends-Technical-Report). Skiing and snowboarding: [Outdoor Foundation 2022 report](https://outdoorindustry.org/wp-content/uploads/2015/03/2022-Outdoor-Participation-Trends-Report.pdf).
- **2020:** [SFIA 2022 Topline report](https://www.usta.com/content/dam/usta/sections/intermountain/districts/colorado/pdfs/sfia-reports/2022-sfia-topline.pdf).
- **2024:** SFIA 2025 figures reprinted in the [Clark County, Nevada parks plan](https://www.clarkcountynv.gov/adobe/assets/urn:aaid:aem:2e3b196e-0b2c-4607-bd18-bacc163a0054/original/as/Clark-County-Parks-and-Recreation-Strategic-Plan-Final-Draft-with-Appendix-A-and-CIP-Lists-10_8_25.pdf). Skiing and snowboarding are SIA's 2023/24 season, as reported by the [Colorado Sun](https://coloradosun.com/2024/10/03/outsider-20241003/).

**What to watch for**

- **The survey changed in 2007**, from the Superstudy to an online panel, so part of any jump between 2005 and 2010 can come from the change. Climbing (8.9M to 4.5M) and rollerblading (16.5M to 8.1M) show it most.
- **Skiing** is downhill only through 2005, and downhill, freeski and telemark together from 2010.
- **Climbing** is artificial-wall climbing through 2005, indoor, sport and bouldering together in 2010 and 2015, and indoor only from 2020, when the survey split them.
- **Trail running in 2024** is SFIA's 16.2M. The Outdoor Foundation's 2025 report says 15.1M.
- **Padel:** SFIA first counted it in 2025, at 1.07M. The 1.0M for 2024 is an estimate just under that.
- **Disc golf:** no national survey found. One 2024 estimate puts it at 5.0 to 6.7M, below the 9.5M drawn here.
- **Cyclocross and gravel:** no national survey found. CrossResults logged about 187,000 US cyclocross race results in 2015, its peak, so the 1.1M drawn here looks high unless most people never raced.
- **Snowboarding:** 8.2M, often quoted as the peak, is the 2010–11 season as first published by the Outdoor Foundation and SIA. The SFIA edition gives 7.9M for that season, and this chart follows SFIA. The record is 10.6M in 2025–26, past the end of the chart.

Treat all values as **directionally accurate trend shapes**, not precise annual counts — especially for years before ~2000, where published year-by-year data is thinner. The "About the data" button inside the tool (ℹ️ icon, top right) shows this same summary to anyone viewing the page.

A **Facility Count** mode (tracking skatepark, bike park, and court construction over time) is stubbed in as a disabled "soon" button — a natural next step if useful for advocacy purposes, since it would show infrastructure investment against participation demand.

---

## Why it's one big HTML file

This tool bundles React, ReactDOM, and Recharts directly into the file (via esbuild) rather than loading them from a CDN like unpkg or jsDelivr. That's a deliberate tradeoff:

- **Pro:** Works completely offline, on flaky mobile connections, inside a Pinkbike iframe, or anywhere a CDN request might be blocked, rate-limited, or slow. There is nothing for the browser to fetch after the page itself loads.
- **Con:** The file is ~540KB instead of ~35KB, because the libraries live inside it. Code editors and file viewers may show a "syntax highlighting disabled due to code size" notice when you open the raw file — that's cosmetic only and has no effect on the tool running correctly.

This matches the deployment pattern used across the other Post Millennium Renaissance tools: single-file, zero external dependencies, GitHub Pages–ready.

---

## Deployment

Drop `sports-popularity.html` directly into a GitHub Pages repo, or embed it via an iframe wrapper page, same as the other tools in the [postmillennium-MTB](https://github.com/postmillennium-MTB) suite. No build step is required at deploy time — the bundling already happened when this file was generated.

---

## Editing this tool

Because the shipped file is minified and bundled, it isn't meant to be hand-edited directly. Changes should be made to the pre-bundle React source (`entry.jsx` — sport catalog, data arrays, theme definitions, and component logic) and re-bundled with esbuild:

```bash
npx esbuild entry.jsx --bundle --minify --loader:.jsx=jsx --jsx=automatic --outfile=bundle.js
```

The resulting `bundle.js` is then wrapped in a minimal HTML shell (a `<div id="root">` plus one inline `<script>` tag) to produce the final single-file output.

If you don't have the `entry.jsx` source file, ask Claude to reconstruct it from the shipped HTML, or request that changes be made and rebundled in a fresh session — provide the specific change and reference this README for context on the project's structure and conventions.

## License

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Code, data, studies and images by others stay with their owners, under their own licenses. See [LICENSE](LICENSE).
