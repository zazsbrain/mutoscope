# Mutoscope by ZAZSBRAIN

**A rotating 3D card deck for your projects. One file, no account, your data stays in your browser.**

### [▶ Try it live](https://zazsbrain.github.io/mutoscope/) · [⬇ Download mutoscope.html](https://raw.githubusercontent.com/zazsbrain/mutoscope/main/mutoscope.html)

**[Printable quick-start cheat sheet (1-page PDF)](docs/mutoscope-quick-start.pdf)**

Also live at https://askzaz.com/mutoscope-demo/

![Mutoscope cards rotating](screenshots/mutoscope-demo.gif)

![Mutoscope on desktop](screenshots/desktop-1280x800.png)

<p align="center">
  <img src="screenshots/ipad-1024x1366.png" alt="Mutoscope on iPad" width="45%">
  &nbsp;
  <img src="screenshots/phone-390x844.png" alt="Mutoscope on phone" width="22%">
</p>

## Features

- Track each project's status, priority, due date, and next action on its card
- Drag, flick or use the arrow keys to rotate the deck
- Add, edit, and soft-delete projects, with restore from Deleted
- Import and export your projects as JSON
- Download the app with or without your projects
- Works on iPad and phone
- 10 example projects to start

## How to use

Download `mutoscope.html` and open it in any modern browser. There's nothing to install.

## Starter decks

Free, ready-to-import decks to get you started. Each one is a JSON file with 8 example projects you can edit, rename or delete to make it your own.

| Deck | What it's for | Download |
| --- | --- | --- |
| Product Launch | Take a product from working prototype and beta testing through pricing, packaging, launch day and post-launch support | [product-launch.json](decks/product-launch.json) |
| Home Project Planner | Plan practical home projects like patio lights, pantry shelves, a garage workbench, drip irrigation and seasonal maintenance | [home-project-planner.json](decks/home-project-planner.json) |
| Reading List | Track well-known books on design, engineering, systems, biography and habits, with a key takeaway and next chapters for each | [reading-list.json](decks/reading-list.json) |
| Personal Goals | Balance goals across fitness, learning a skill, a creative side project, finances, paperwork and daily habits | [personal-goals.json](decks/personal-goals.json) |

**How to load one**

1. Download the deck's JSON file.
2. In Mutoscope, click **Data**, then **Import JSON…**, choose the file, and pick **Replace all** (or **Add to mine** to keep your current projects).

## Your data

Your projects are stored in your browser's `localStorage`. Nothing is sent to a server. The file ships with a strict Content Security Policy (`default-src 'none'`), so it makes no network requests and has no trackers. Export JSON regularly to keep a backup.

If you used an earlier version, your projects carry over automatically in the same browser.

## Credits

Built with ChatGPT and Codex, with thanks.

## License

[MIT](LICENSE) © 2026 ZAZSBRAIN (David Zasloff)
