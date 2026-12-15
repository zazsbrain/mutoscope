# Contributing to Mutoscope

Thanks for taking an interest in Mutoscope. This is a small, solo-maintained open-source tool, so keeping changes focused and simple helps a lot.

## Design principles
- **One HTML file:** Everything lives in `mutoscope.html` (mirrored to `index.html` for GitHub Pages) with no build step and no external libraries.
- **Zero network requests:** Keep the strict Content Security Policy (`default-src 'none'`) intact — no CDNs, fonts, analytics, or external API calls.
- **Local-first:** User data stays in the browser (`localStorage` plus JSON export/import and self-contained HTML download).
- **Touch-friendly:** Test changes on desktop, iPad landscape, and phone widths.

## How to help
- **Bug reports & small fixes:** Open an issue using the Bug report template or submit a focused pull request.
- **Larger ideas:** Please open a Feature idea issue first so we can make sure it fits the single-file scope before you spend time coding.

## Testing locally
1. Open `mutoscope.html` directly in a modern browser (nothing to install).
2. Verify card rotation (drag/flick, arrows, keyboard), adding/editing/soft-deleting/restoring a project, and JSON export/import.
3. Check the browser console for zero errors and zero CSP violations across desktop, iPad landscape, and phone sizes.

## Credits & license
Created by David Zasloff (ZAZSBRAIN), with help from ChatGPT and Codex.
All contributions are released under the [MIT License](LICENSE).
