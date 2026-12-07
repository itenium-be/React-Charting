# React-Charting

[Github Pages](https://itenium-be.github.io/React-Charting/)

[itenium blog post](https://itenium.be/blog/javascript/what-chart-library-to-use-in-react/)

Sample project showcasing popular react charting libraries.

## Library comparison

<!-- metrics-date:start -->

Data collected on **2026-12-07**.

<!-- metrics-date:end -->

Setup time is no longer measured. The 2023 figures recorded a developer timing
themselves learning each library; this refresh was agent-implemented, so the
number is no longer comparable. Package size is now npm's unpacked tarball size,
which is not the metric the 2023 table used either.

### Overview

<!-- metrics-overview:start -->

| Library | Version | Package size | Weekly downloads | Rendering type | License | Documentation |
|---------|---------|--------------|------------------|----------------|---------|---------------|
| Recharts | 3.11.3 | 8.95 MB | 72,663,222 | Svg | MIT | Examples |
| Visx | 4.0.0 | 431 kB | 536,404 | Svg | MIT | Somewhat Interactive |
| Nivo | 0.99.0 + @nivo/core 0.99.0 | 371 kB + 254 kB | 1,365,508 + 2,232,574 | Svg / HTML / Canvas | MIT | Very Interactive |
| Victory | 38.1.1 | 30 kB | 959,172 | Svg | MIT | Gallery |
| React-chartjs-2 | 6.0.0 + chart.js 4.6.3 | 31 kB + 6.60 MB | 6,562,101 + 18,961,470 | Canvas | MIT | Gallery |
| ECharts | 3.1.0 + echarts 6.1.0 | 99 kB + 60.30 MB | 2,317,622 + 11,779,159 | Canvas / Svg | MIT | Very Interactive |
| Observable Plot | 0.6.19 | 1.74 MB | 1,450,557 | Svg | ISC | Gallery |
| Unovis | 1.8.1 | 231 kB | 27,102 | Svg / Canvas | Apache-2.0 | Gallery |
| React-vis | 1.12.1 | 2.18 MB | 111,948 | Svg / Canvas | MIT | Gallery |

`a + b` = React wrapper + underlying charting engine, for the three libraries that are wrappers around a separately published engine: ECharts, React-chartjs-2, Nivo.

<!-- metrics-overview:end -->

### Development activity

<!-- metrics-development:start -->

| Library | Stars | Last commit (total) | Issues open / closed | Charts | Storybook |
|---------|-------|---------------------|----------------------|--------|-----------|
| Recharts | 27,895 | 2026-12-07 (5,462) | 496 / 3,401 | 11 | WIP |
| Visx | 21,133 | 2026-06-22 (3,381) | 170 / 716 | 20+ | CodeSandbox |
| Nivo | 14,149 | 2026-07-21 (2,334) | 76 / 1,718 | 20 | YES |
| Victory | 11,279 | 2026-12-04 (8,713) | 96 / 1,846 | 10 | NO |
| React-chartjs-2 | 6,939 + 67,863 | 2026-12-07 (666) + 2026-12-06 (4,798) | 7 / 770 + 503 / 6,908 | 15 | CodeSandbox |
| ECharts | 5,012 + 67,894 | 2026-11-17 (42) + 2026-12-05 (10,458) | 44 / 489 + 1,480 / 18,190 | 20+ | NO |
| Observable Plot | 5,452 | 2026-12-05 (2,144) | 358 / 760 | 30+ | NO |
| Unovis | 2,875 | 2026-12-02 (1,550) | 104 / 198 | 20+ | NO |
| React-vis | 8,779 | 2024-12-18 (899) | 343 / 514 | 10 | Yes |

`a + b` = React wrapper + underlying charting engine repo, for ECharts and React-chartjs-2. Nivo's engine lives in the same repo as its wrapper, so it has no combined values here.

<!-- metrics-development:end -->


## Install

```sh
bun install
bun run dev
```

## Refresh the comparison data

```sh
GITHUB_TOKEN=$(gh auth token) bun run metrics
```

Rewrites `src/data/libraries.json` and the tables above.

## Deploy

Pushing to `main` builds and publishes to GitHub Pages via `.github/workflows/deploy.yml`.
