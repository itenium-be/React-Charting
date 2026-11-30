# React-Charting

[Github Pages](https://itenium-be.github.io/React-Charting/)

[itenium blog post](https://itenium.be/blog/javascript/what-chart-library-to-use-in-react/)

Sample project showcasing popular react charting libraries.

## Library comparison

<!-- metrics-date:start -->

Data collected on **2026-11-30**.

<!-- metrics-date:end -->

Setup time is no longer measured. The 2023 figures recorded a developer timing
themselves learning each library; this refresh was agent-implemented, so the
number is no longer comparable. Package size is now npm's unpacked tarball size,
which is not the metric the 2023 table used either.

### Overview

<!-- metrics-overview:start -->

| Library | Version | Package size | Weekly downloads | Rendering type | License | Documentation |
|---------|---------|--------------|------------------|----------------|---------|---------------|
| Recharts | 3.11.3 | 8.95 MB | 63,232,662 | Svg | MIT | Examples |
| Visx | 4.0.0 | 431 kB | 419,844 | Svg | MIT | Somewhat Interactive |
| Nivo | 0.99.0 + @nivo/core 0.99.0 | 371 kB + 254 kB | 1,108,107 + 1,863,508 | Svg / HTML / Canvas | MIT | Very Interactive |
| Victory | 38.1.1 | 30 kB | 739,110 | Svg | MIT | Gallery |
| React-chartjs-2 | 5.3.1 + chart.js 4.6.2 | 55 kB + 6.22 MB | 5,535,771 + 16,726,926 | Canvas | MIT | Gallery |
| ECharts | 3.1.0 + echarts 6.1.0 | 99 kB + 60.30 MB | 2,092,598 + 10,434,980 | Canvas / Svg | MIT | Very Interactive |
| Observable Plot | 0.6.19 | 1.74 MB | 1,207,023 | Svg | ISC | Gallery |
| Unovis | 1.8.1 | 231 kB | 27,343 | Svg / Canvas | Apache-2.0 | Gallery |
| React-vis | 1.12.1 | 2.18 MB | 93,262 | Svg / Canvas | MIT | Gallery |

`a + b` = React wrapper + underlying charting engine, for the three libraries that are wrappers around a separately published engine: ECharts, React-chartjs-2, Nivo.

<!-- metrics-overview:end -->

### Development activity

<!-- metrics-development:start -->

| Library | Stars | Last commit (total) | Issues open / closed | Charts | Storybook |
|---------|-------|---------------------|----------------------|--------|-----------|
| Recharts | 27,810 | 2026-11-30 (5,387) | 467 / 3,374 | 11 | WIP |
| Visx | 21,127 | 2026-06-22 (3,381) | 170 / 716 | 20+ | CodeSandbox |
| Nivo | 14,145 | 2026-07-21 (2,334) | 76 / 1,718 | 20 | YES |
| Victory | 11,271 | 2026-11-20 (8,713) | 95 / 1,846 | 10 | NO |
| React-chartjs-2 | 6,940 + 67,837 | 2026-11-30 (635) + 2026-11-29 (4,793) | 90 / 692 + 502 / 6,898 | 15 | CodeSandbox |
| ECharts | 5,012 + 67,836 | 2026-11-17 (42) + 2026-11-25 (10,403) | 43 / 489 + 1,478 / 18,186 | 20+ | NO |
| Observable Plot | 5,441 | 2026-11-05 (2,143) | 357 / 759 | 30+ | NO |
| Unovis | 2,875 | 2026-11-24 (1,547) | 106 / 197 | 20+ | NO |
| React-vis | 8,780 | 2024-12-18 (899) | 343 / 514 | 10 | Yes |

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
