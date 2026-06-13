# Runscope

A lightweight, client-side ECU log viewer for CSV/TXT tuning logs. Runscope helps inspect time-series data, compare channels, and analyze runs directly in the browser.

**Current version:** v1.3.0

## Features

- **Time Plot view** for individual channels
- **Analysis view** for multi-channel comparison
- **Cursor snapping** with raw value readouts
- **Time or RPM-based inspection** where supported
- **Client-side parsing only** — your files stay on your device
- **Session caching** for quick view switching
- **Responsive UI** for desktop and mobile

## Privacy

Runscope processes files locally in the browser. Log files are not uploaded to a server by this app.

Vehicle metadata shown in the UI comes from the log file you choose to open. No account is required for the web viewer.

## Supported Formats

- `.csv`
- `.txt`
- `.log`
- ECU log exports with a header row and time-series columns
- EcuTek-compatible CSV/TXT exports where applicable

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript (ES modules)
- Plotly.js
- PapaParse

## Downloads

Prebuilt desktop builds and release notes are published on [GitHub Releases](https://github.com/Everlasting-dev/runscope/releases).

This repository contains product documentation and release notes only. Application source code is not published here.

## Known Limitations

- Single-file workflow unless multi-file comparison is enabled in your build
- Very large logs may affect browser performance
- CDN dependencies require network access unless assets are bundled locally

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for version history.

## Project Report

See [PROJECT_REPORT.md](./PROJECT_REPORT.md) for an overview, roadmap, and testing checklist.

## Support

For bugs or feature requests, open an issue in this repository. Do not attach real customer logs, VINs, dongle serials, or other private vehicle data.

---

**Made by AK Everlasting Dev · v1.3.0**
