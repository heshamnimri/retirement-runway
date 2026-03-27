# Retirement Runway

An interactive retirement calculator that visualizes how long your savings will last under different scenarios. Explore the relationship between savings, spending, and investment returns through color-coded heatmaps.

## Features

- **Interactive Controls** — Adjust current age, annual return rate, initial savings, and monthly spending via sliders or direct input
- **Three Heatmap Views** — Visualize years until depletion across:
  - Savings × Monthly Spend
  - Return Rate × Monthly Spend
  - Savings × Return Rate
- **Summary Cards** — See your current scenario's runway, monthly interest earned, max sustainable spend, and whether you're in drawdown or sustainable territory
- **Tooltips** — Hover over any cell for detailed breakdowns including depletion age

## Live Demo

Hosted on GitHub Pages: [https://heshamnimri.github.io/retirement-runway/](https://heshamnimri.github.io/retirement-runway/)

## Usage

Open `index.html` in any modern browser. No build step, dependencies, or server required.

## How It Works

The calculator uses the standard annuity depletion formula to determine how many years a lump sum lasts given a fixed monthly withdrawal and a constant annual return rate. Cells showing **∞** indicate scenarios where investment returns fully cover monthly spending, meaning the principal is never depleted.

## License

MIT
