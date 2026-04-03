# Syrup Project Report (Static Site)

This repository contains a static, self-contained HTML report (for GitHub Pages or any static host).

## What’s inside
- `index.html` – the report page
- `styles.css` – minimal styling
- `assets/` – CSV outputs and generated plots used by the report

## How to regenerate
In the source workspace that contains the simulation/docking data:
1. Run `python -m scripts.generate_all` (this regenerates CSVs/plots and rebuilds `web_report/`).
2. Copy the contents of `web_report/` into this repository root.

## Hosting
Enable GitHub Pages for this repo and choose the branch/root folder that contains `index.html`.
