# Spaghettimustache Games

**https://spaghettimustache.github.io/** opens a launcher with an animated intro, where you pick a game:

| Game | Address | Folder |
|---|---|---|
| 🌱 Push-Up Gardens Simulator | https://spaghettimustache.github.io/push-up-gardens/ | `push-up-gardens/index.html` |
| 🦍 Gilla WebXR | https://spaghettimustache.github.io/gilla/ | `gilla/index.html` |

- `index.html` is the launcher (one file, no dependencies). Card pictures are in `assets/`.
- To add another game: put it in a new folder and copy one of the `<article class="card">` blocks in `index.html`.

## Gilla WebXR: the whole game in one file
`gilla/index.html` is the entire game in a single file (about 30 MB): every script, 3D model, song and picture is inside it.
- The map, textures and sound effects load from the asset site (`gillawebxr.pages.dev`), so it needs the internet.
- Multiplayer, owner and Floor Is Lava use the game server on Render, the same as the main site.
- It's built from the files in [Spaghettimustache/Gilla-vercel](https://github.com/Spaghettimustache/Gilla-vercel).
  When you rebuild it, save the result as **`gilla/index.html`** (not the top-level `index.html`, which is now the launcher).

## Push-Up Gardens Simulator
Source code: [Spaghettimustache/Jamangocopy.github.io](https://github.com/Spaghettimustache/Jamangocopy.github.io).
Rebuild there with `node tools/build.mjs` and copy its `index.html` to `push-up-gardens/index.html` here.
