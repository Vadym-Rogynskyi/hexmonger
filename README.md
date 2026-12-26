# Hexmonger

Buy, trade and steal your way across a hex map. A ten-minute strategy game against three merchants who hold grudges.

**Live site:** https://vadym-rogynskyi.github.io/hexmonger/

![Screenshot of Hexmonger](cover.jpg)

## What it does

- Turn-based conquest on a fresh map every game
- Three rivals with different temperaments
- Dice-free combat, so every attack is a decision
- Upgrades to roads, markets and walls
- Plays well with one thumb

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
