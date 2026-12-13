# "This is my favorite place" – school map game

Clone of the G5 U5 map game for school places (people icons instead of cars). Vanilla JS + Vite, `clr.css`, Phosphor icons, Cardbox v3 SFX.

## Run
```
npm install
npm run dev
npm run build
```

## Add the images
Put `.png` / `.webp` / `.jpg` files of school rooms in `images/`. File name = place name (`music-room.png`).
Settings needs at least 16 places switched on (`MIN_PLACES` in `src/state.js`).

## Language and controls
Only three buttons: **Go straight**, **Turn left**, **Turn right** (↩ sends the token back to where the turn began).
One *Go straight* moves the token to the very next stop (circle or square) in the direction it faces.
Standing on a square makes that card wobble. Tap it, say *"This is my favorite place. The ___ room."*, and win the hidden symbol.
The 8 places on the board are replaced together once 4 are claimed; each team keeps its position between turns.
Team icons are arms-spread people. Tap a team's box to see its symbol counts. Stop ends the game and reveals the points.

## Deploy (GitHub Pages)
1. Push to `main`.
2. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions** (not "Deploy from a branch").
3. Check the **Actions** tab: the "Deploy to GitHub Pages" run must be green. Add your images to `images/` before pushing so they are built in.
