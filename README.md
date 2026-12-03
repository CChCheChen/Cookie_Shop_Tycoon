# Oskar's Cookie Shop Tycoon

A browser game about running a neighborhood cookie shop for 30 days. Start with $100 and aim to finish the season with a profit.

## Run locally

Open `index.html` in a web browser. Keep `index.html`, `style.css`, and `game.js` in the same folder. No packages or build tools are required.

You can also serve the folder with Python 3:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000 in your browser.

## How to play

1. Choose how many cookies to bake. Ingredients cost $0.50 per cookie.
2. Set a price between $0.25 and $20 per cookie.
3. Choose an advertising budget, keeping total spending within your available cash.
4. Open the shop and watch customers buy cookies or leave without buying.
5. Review sales, revenue, expenses, profit, and cash in the daily ledger.

Unsold cookies are donated at closing. Prices, advertising, the day of the season, and random demand affect sales. After day 30, review your season totals and start a new season.

Progress is saved in your browser's local storage. Saves belong to the browser and location used to open the game; switching from a file URL to localhost may use a separate save. The original `kevinsCookieShopSave` storage key is retained for existing players.

## Project files

- `index.html` — page structure and game controls.
- `style.css` — layout, colors, responsive styling, and customer animations.
- `game.js` — game state, demand, daily calculations, customer visits, and saves.

Built with HTML, CSS, and vanilla JavaScript.
