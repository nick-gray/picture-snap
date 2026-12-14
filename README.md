# Picture Snap

A photo puzzle game for phones, tablets and desktops. Pick a built-in picture or upload your own; it is cut into square or picture-shaped pieces and shuffled across the frame. Drag a piece (or a joined group) and the pieces in the way shift or swap to make room. Neighbours that belong together snap, lose the line between them and share one outline.

## Full screen

- Landscape on a phone: the menu becomes a slim rail on the left and tucks away after a few seconds; tap the menu button to bring it back. It fades while you drag.
- The Full screen button hides the browser bars where the browser allows it (Android, iPad).
- iPhone Safari cannot hide its bars for a page, so add the game to the Home Screen (Share, then Add to Home Screen). It then opens with no browser bars, using `manifest.webmanifest` and the Apple web app tags.

## Run it

It is one static file with no build step. Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```

## Deploy

Pushing to `main` runs `.github/workflows/pages.yml`, which publishes the folder to GitHub Pages. In the repository settings, set **Pages > Source** to **GitHub Actions** once.

## How it is built

- `store` (in `index.html`) is the storage port: six methods (`listImages`, `putImage`, `deleteImage`, `listPuzzles`, `putPuzzle`, `deletePuzzle`). Today it uses IndexedDB in the browser. To add accounts, write an API-backed store with the same methods and swap it in.
- The puzzle rules (`jR`, `jD`, `groupOf`, `moved`, `shuffled`, `gridFor`) are pure functions on a board array (cell to piece), so they can be unit tested or moved to a server unchanged.
- Small preferences (last piece count and shape) are kept in `localStorage`.

## Next steps

- Split `index.html` into modules with Vite and TypeScript, and add Vitest tests for the puzzle rules.
- Backend: accounts, cloud saves and shared puzzles behind the `store` port.
