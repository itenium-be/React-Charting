# React-Charting

[Github Pages](https://itenium-be.github.io/React-Charting/)

[itenium blog post](https://itenium.be/blog/javascript/what-chart-library-to-use-in-react/)

Sample project showcasing popular react charting libraries.

## Library comparison

<!-- metrics-date:start -->

Data collected on **2026-12-15**.

<!-- metrics-date:end -->

Setup time is no longer measured. The 2023 figures recorded a developer timing
themselves learning each library; this refresh was agent-implemented, so the
number is no longer comparable. Package size is now npm's unpacked tarball size,
which is not the metric the 2023 table used either.

### Overview

<!-- metrics-overview:start -->

| Library | Version | Package size | Weekly downloads | Rendering type | License | Documentation |
|---------|---------|--------------|------------------|----------------|---------|---------------|
| Recharts | 3.11.3 | 8.95 MB | 72,350,250 | Svg | MIT | Examples |
| Visx | 4.0.0 | 431 kB | 615,447 | Svg | MIT | Somewhat Interactive |
| Nivo | 0.99.0 + @nivo/core 0.99.0 | 371 kB + 254 kB | 1,389,850 + 2,217,790 | Svg / HTML / Canvas | MIT | Very Interactive |
| Victory | 38.2.0 | 30 kB | 846,319 | Svg | MIT | Gallery |
| React-chartjs-2 | 6.0.0 + chart.js 4.6.3 | 31 kB + 6.60 MB | 6,657,899 + 19,521,316 | Canvas | MIT | Gallery |
| ECharts | 3.1.0 + echarts 6.1.0 | 99 kB + 60.30 MB | 2,222,000 + 11,936,096 | Canvas / Svg | MIT | Very Interactive |
| Observable Plot | 0.6.19 | 1.74 MB | 1,437,207 | Svg | ISC | Gallery |
| Unovis | 1.8.1 | 231 kB | 28,759 | Svg / Canvas | Apache-2.0 | Gallery |
| React-vis | 1.12.1 | 2.18 MB | 99,376 | Svg / Canvas | MIT | Gallery |

`a + b` = React wrapper + underlying charting engine, for the three libraries that are wrappers around a separately published engine: ECharts, React-chartjs-2, Nivo.

<!-- metrics-overview:end -->

### Development activity

<!-- metrics-development:start -->

| Library | Stars | Last commit (total) | Issues open / closed | Charts | Storybook |
|---------|-------|---------------------|----------------------|--------|-----------|
| Recharts | 27,922 | 2026-12-14 (5,534) | 516 / 3,420 | 11 | WIP |
| Visx | 21,143 | 2026-06-22 (3,381) | 171 / 716 | 20+ | CodeSandbox |
| Nivo | 14,149 | 2026-07-21 (2,334) | 80 / 1,718 | 20 | YES |
| Victory | 11,280 | 2026-12-11 (8,716) | 95 / 1,847 | 10 | NO |
| React-chartjs-2 | 6,941 + 67,867 | 2026-12-11 (666) + 2026-12-12 (4,798) | 8 / 770 + 527 / 6,909 | 15 | CodeSandbox |
| ECharts | 5,011 + 67,949 | 2026-11-17 (42) + 2026-12-10 (10,469) | 44 / 489 + 1,490 / 18,210 | 20+ | NO |
| Observable Plot | 5,462 | 2026-12-12 (2,145) | 368 / 760 | 30+ | NO |
| Unovis | 2,877 | 2026-12-14 (1,554) | 100 / 199 | 20+ | NO |
| React-vis | 8,777 | 2024-12-18 (899) | 343 / 514 | 10 | Yes |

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
