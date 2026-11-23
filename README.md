# React-Charting

[Github Pages](https://itenium-be.github.io/React-Charting/)

[itenium blog post](https://itenium.be/blog/javascript/what-chart-library-to-use-in-react/)

Sample project showcasing popular react charting libraries.

## Library comparison

<!-- metrics-date:start -->

Data collected on **2026-11-23**.

<!-- metrics-date:end -->

Setup time is no longer measured. The 2023 figures recorded a developer timing
themselves learning each library; this refresh was agent-implemented, so the
number is no longer comparable. Package size is now npm's unpacked tarball size,
which is not the metric the 2023 table used either.

### Overview

<!-- metrics-overview:start -->

| Library | Version | Package size | Weekly downloads | Rendering type | License | Documentation |
|---------|---------|--------------|------------------|----------------|---------|---------------|
| Recharts | 3.11.0 | 8.89 MB | 71,353,674 | Svg | MIT | Examples |
| Visx | 4.0.0 | 431 kB | 535,041 | Svg | MIT | Somewhat Interactive |
| Nivo | 0.99.0 + @nivo/core 0.99.0 | 371 kB + 254 kB | 1,273,698 + 2,199,663 | Svg / HTML / Canvas | MIT | Very Interactive |
| Victory | 38.1.1 | 30 kB | 891,079 | Svg | MIT | Gallery |
| React-chartjs-2 | 5.3.1 + chart.js 4.6.1 | 55 kB + 6.23 MB | 6,195,944 + 17,950,574 | Canvas | MIT | Gallery |
| ECharts | 3.1.0 + echarts 6.1.0 | 99 kB + 60.30 MB | 2,233,425 + 11,384,716 | Canvas / Svg | MIT | Very Interactive |
| Observable Plot | 0.6.19 | 1.74 MB | 1,364,094 | Svg | ISC | Gallery |
| Unovis | 1.8.1 | 231 kB | 19,501 | Svg / Canvas | Apache-2.0 | Gallery |
| React-vis | 1.12.1 | 2.18 MB | 111,145 | Svg / Canvas | MIT | Gallery |

`a + b` = React wrapper + underlying charting engine, for the three libraries that are wrappers around a separately published engine: ECharts, React-chartjs-2, Nivo.

<!-- metrics-overview:end -->

### Development activity

<!-- metrics-development:start -->

| Library | Stars | Last commit (total) | Issues open / closed | Charts | Storybook |
|---------|-------|---------------------|----------------------|--------|-----------|
| Recharts | 27,739 | 2026-11-23 (5,331) | 483 / 3,353 | 11 | WIP |
| Visx | 21,117 | 2026-06-22 (3,381) | 170 / 716 | 20+ | CodeSandbox |
| Nivo | 14,142 | 2026-07-21 (2,334) | 75 / 1,718 | 20 | YES |
| Victory | 11,249 | 2026-11-20 (8,713) | 94 / 1,846 | 10 | NO |
| React-chartjs-2 | 6,939 + 67,819 | 2026-11-20 (626) + 2026-11-23 (4,638) | 111 / 692 + 557 / 6,853 | 15 | CodeSandbox |
| ECharts | 5,009 + 67,784 | 2026-11-17 (42) + 2026-10-13 (10,403) | 43 / 489 + 1,476 / 18,173 | 20+ | NO |
| Observable Plot | 5,433 | 2026-11-05 (2,143) | 357 / 759 | 30+ | NO |
| Unovis | 2,873 | 2026-11-17 (1,542) | 108 / 196 | 20+ | NO |
| React-vis | 8,781 | 2024-12-18 (899) | 343 / 514 | 10 | Yes |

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
