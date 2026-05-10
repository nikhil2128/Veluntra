# Changelog

All notable changes to `Veluntra` are documented in this file.

> Historical note
> As of May 10, 2026, GitHub shows no pull requests for `Dicast3/Veluntra` (open, closed, or merged). Because there are no merged PRs to summarize, this changelog was reconstructed from the `main` branch commit history.

## 2025-10-04 - Documentation rework and repository cleanup

### Changed
- Reworked `README.md` into the main project landing page with clearer project scope, requirements, variant descriptions, and usage guidance.
- Split the step-by-step setup and usage instructions into `Tutorial.md`.
- Updated both `Disclaimer.md` and `Disclaimer-eng.md`.
- Expanded and refined `Glossario.md`.

### Renamed and reorganized
- Renamed `README.md` to `Tutorial.md`.
- Renamed `NewREADME.md` to `README.md`.
- Renamed `Disclaimer-ita.md` to `Disclaimer.md`.
- Moved `Assets/spiegone-ita.md` into the root documentation set as `Glossario.md`.

### Removed
- Removed the legacy bilingual readme files `README-eng.md` and `README-ita.md`.
- Removed obsolete asset files such as `Assets/Versioni.png` and temporary placeholder content.

## 2025-08-12 - Initial project setup and script variants

### Added
- Added the initial repository structure, `LICENSE`, and core documentation.
- Added bilingual disclaimer files.
- Added the three supported script variants:
  - `Code/Veluntra I/Veluntra.py` using `requests` and `BeautifulSoup`.
  - `Code/Veluntra V/Veluntra.py` using Selenium with Microsoft Edge for scroll-assisted capture.
  - `Code/Veluntra X/Veluntra.py` using Playwright for lazy-loading image capture.
- Added the first tutorial and glossary source material that later evolved into the current docs.

### Changed
- Reworked the README content repeatedly to clarify setup, CSS selector customization, download-path configuration, and Windows-oriented usage.
- Reorganized the first script from `Code/VeluntraI.py` into `Code/Veluntra I/Veluntra.py`.
- Iterated on the code and docs for the supported scraping workflows throughout the initial buildout.

### Repository notes
- The historical commit log contains many small same-day documentation updates; this changelog groups them into milestone summaries for readability.
