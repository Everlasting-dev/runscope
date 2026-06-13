# Runscope — Project Report

## Overview

Runscope is a client-side ECU log analysis tool for CSV and TXT tuning logs. It is designed for tuners and enthusiasts who want to inspect time-series channels, compare runs, and review metadata without uploading files to a remote service.

## Current Version

v1.3.0

## Core Features

| Area | Description |
|------|-------------|
| Time Plot | Per-channel mini charts with click-to-inspect readouts |
| Analysis | Multi-channel overlay, scaling, smoothing, and time-window tools |
| Metadata | Reads generic vehicle and ECU fields from supported log headers |
| Export | Plot and report export where enabled in your build |
| Privacy | Local parsing in the browser; no server upload required |

## Tech Stack

- Vanilla JavaScript (ES modules)
- Plotly.js for interactive charts
- PapaParse for CSV/TXT parsing
- Progressive Web App support in supported builds

## Privacy Note

Runscope does not send your log files to application servers during normal local use. Any optional cloud or desktop authentication features in specific builds are documented in that build’s release notes.

When sharing screenshots or issue reports, redact:

- VIN and registration details
- ECU CAL IDs and dongle serials
- Customer or workshop names
- Real dyno or track data you do not intend to publish

## Supported File Formats

- `.csv`, `.txt`, `.log`
- ECU exports with a header block and numeric time-series columns
- EcuTek-compatible CSV/TXT where column layout matches supported patterns

## Known Limitations

- Browser memory limits apply to very large logs
- Some advanced desktop-only tools may not appear in the web build
- Internet access may be required for CDN-hosted libraries in web deployments

## Future Roadmap

- Additional comparison workflows
- More export formats
- Expanded template and preset library
- Continued mobile UX refinements

## Setup (Developers)

This public repository does not include application source code. For local development access, contact the maintainer or use an authorized private checkout.

To run a static preview of this documentation site locally:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## Testing Checklist

- [ ] Landing page loads without console errors
- [ ] README and changelog render correctly on GitHub
- [ ] Favicon and social preview image display correctly
- [ ] No sensitive sample data in repository files
- [ ] Issue templates discourage uploading private logs

## Repository Scope

| Included | Not included |
|----------|----------------|
| README, changelog, project report | Application source (`app.js`, `compare.js`, etc.) |
| Brand assets (icons, favicon) | Real customer logs or calibration data |
| GitHub Pages landing page | API keys, tokens, or `.env` files |
| Release documentation | Internal brainstorming or restore-point archives |

---

Maintained by AK Everlasting Dev.
