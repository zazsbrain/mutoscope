# Changelog

All notable changes to Mutoscope are documented here.

## v1.0.0 — 2026-12-13

First public tagged release of **Mutoscope by ZAZSBRAIN** — a rotating 3D card deck for tracking projects in one standalone HTML file.

### Included
- **Single-file HTML app:** 70,075 bytes (68.4 KiB), 1,290 lines, zero external dependencies, no build step, and no account required.
- **Per-project tracking:** Status, priority, due date, next action, and project details on each card, with drag, flick, arrow-button, and keyboard rotation.
- **Local-first data & backups:** Stored in browser `localStorage` with soft-delete and restore from Deleted, JSON import/export, and self-contained HTML download (with or without your projects).
- **Zero network requests:** Enforced via `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data: blob:; base-uri 'none'; form-action 'none'">`.
- **Responsive layout:** Built for desktop, iPad (landscape and portrait), and phone, with 10 built-in example projects to explore right away.
- **License & credits:** [MIT](LICENSE) © 2026 ZAZSBRAIN (David Zasloff). Built with help from ChatGPT and Codex.
