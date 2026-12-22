# Contributing Guide

This repository hosts the GitHub profile README, Jekyll/GitHub Pages configuration, static assets, and browser games.

## Repository Structure

- `README.md` — Main GitHub profile overview rendered on the user's profile page.
- `_config.yml` — Repository GitHub Pages / Jekyll configuration.
- `swan.png` — Root-level image asset referenced by the repository; keep it at its current relative path so existing links do not break.
- `assets/` — Visual assets for the profile, including `focus-pie.svg` and `profile-banner.png`.
- `games/tic-tac-toe/index.html` — Self-contained static Tic-Tac-Toe game.
- `.github/workflows/deploy-pages.yml` — GitHub Actions workflow that publishes GitHub Pages.
- `.github/workflows/snake.yml` — GitHub Actions workflow that generates the snake graphic asset.

## Local Preview

No build step or package dependencies are required. Start a local static server from the repository root:

```powershell
python -m http.server 8000
