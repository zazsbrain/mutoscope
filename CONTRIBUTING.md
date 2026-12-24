# Contributing to Mutoscope

Welcome, and thanks for stopping by. Mutoscope is a rotating 3D card deck for your projects: one file, no account, and your data stays in your browser. This is a small, solo-maintained project, so every bit of help counts.

## Ways to help

You don't need to write code to help. All of these are welcome:

- **Report a bug.** Use the [Bug report](https://github.com/zazsbrain/mutoscope/issues/new?template=bug_report.yml) form. Tell us what happened, the steps to see it, where you ran it and which device and browser you used.
- **Suggest a feature.** Use the [Feature idea](https://github.com/zazsbrain/mutoscope/issues/new?template=feature_request.yml) form. Tell us the problem you'd like solved and how you'd use the idea.
- **Share how you use it.** Use the [Share how you use it](https://github.com/zazsbrain/mutoscope/issues/new?template=show_your_setup.yml) form to show your projects or a deck you made your own.
- **Suggest a new starter deck.** Have an idea for a free starter deck, like a wedding planner, a class project or a garden season? Share it on the same form, with 6 to 10 example projects if you like.
- **Fix the docs.** Spotted a typo, a confusing step or a broken link in the README? Open an issue or send a pull request.
- **Send code.** Small, focused pull requests are easiest to review. For a bigger change, please open a Feature idea first so we can make sure it fits before you spend time building it.

## Design principles

- **One HTML file.** Everything lives in `mutoscope.html` (mirrored to `index.html` for GitHub Pages), with no build step and no external libraries.
- **Zero network requests.** Keep the strict Content Security Policy (`default-src 'none'`) intact: no CDNs, fonts, analytics or outside calls.
- **Local-first.** Projects stay in the browser, with JSON export and import.
- **Touch-friendly.** It should work well on desktop, iPad and phone.

## Testing locally

1. Download `mutoscope.html` and open it directly in any modern browser. There's nothing to install.
2. Check rotating the deck (drag, flick and arrow keys), adding, editing, soft-deleting and restoring a project, and JSON export and import, including any starter deck from `decks/`.
3. Check the browser console for zero errors and zero security-policy warnings, on desktop, iPad and phone sizes.

## Keeping it safe and private

- Keep changes small and focused on one thing, and describe what you changed and why.
- Never include private project data, personal details or credentials in an issue, a screenshot or a pull request. Use made-up example projects instead.

## Credits and license

Created by David Zasloff (ZAZSBRAIN). Built with ChatGPT and Codex, with thanks.

Mutoscope is released under the [MIT License](LICENSE). By contributing, you agree that your contribution is released under the same license.

Thanks for helping. We're glad you're here.
