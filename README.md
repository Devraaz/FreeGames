# Webokraft Games

A collection of browser games by Webokraft Solutions, playable on computers and phones with nothing to download. Play at [games.webokraft.in](https://games.webokraft.in).

## Structure

Each game has its own folder with an `index.html` and a `banner.webp`. The main `index.html` is the homepage.

## Adding a game

Add the game's folder, then run:

```bash
npm install puppeteer   # first time only
node make-banners.js    # creates banners
node update-games.js    # updates the game list
```

## Publishing

Upload `index.html`, `games.js` and the game folders to your hosting. No server-side setup is needed.
