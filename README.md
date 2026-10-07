# Melon Mart

A cozy 3D shop-tycoon game that runs in the browser. Grow fruit, stock the shelves, serve customers and turn a small roadside melon stand into a franchise.

Built for [YouTube Playables](https://developers.google.com/youtube/gaming/playables), and it also plays as a plain web page.

## How to play

Drag anywhere to walk. Everything else happens by walking up to it.

- Harvest ripe fruit from the fields and carry it to the shelves.
- Customers come in from the road, pick what they want and pay at the register.
- Collect the cash and spend it on the pads around the shop to unlock new things.
- Finish each stage's short checklist to open the next area.

## What's in the game

- **Farm and store:** fields, shelves, a register and a store rating driven by customer reviews.
- **Expansions:** a store annex, a bakery (wheat field, oven, bread), a dairy with cows, and a factory yard with machines.
- **Second location:** a beach with coconut palms, a shack and tourists.
- **Helpers:** farmhands that harvest and restock on their own, and a pet dog that fetches the cash.
- **Long-term progress:** upgrades, rebirth and franchise bonuses that permanently raise profit.
- **Things to come back for:** quests, a daily reward streak, gift boxes, weekly events, outfits, achievements and trophies.

Progress is saved automatically: to YouTube Playables cloud save when the game runs there, and to the browser's own storage otherwise.

## Run it locally

No build step and nothing to install. Serve the folder with any static web server and open it in a browser:

```sh
python -m http.server 8000
```

Then go to <http://localhost:8000/>.

Opening `index.html` straight from disk may not load the fonts or scripts in some browsers, so use a local server.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: markup, styles and code in one file |
| `three.min.js` | [three.js](https://threejs.org/), the 3D library the game is drawn with |
| `fonts/` | Lilita One and Nunito, the two fonts used in the interface |

The page loads one script from the network, the YouTube Playables SDK (`https://www.youtube.com/game_api/v1`). Everything else is in this folder.

## Publishing to YouTube Playables

Zip the contents of this folder, with `index.html` at the top level of the zip, and upload it through the Playables developer portal.

## Credits

- [three.js](https://threejs.org/) by the three.js authors, MIT License.
- [Lilita One](https://fonts.google.com/specimen/Lilita+One) and [Nunito](https://fonts.google.com/specimen/Nunito), SIL Open Font License.
