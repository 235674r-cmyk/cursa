# Cursa GitHub build

This folder contains the Cursa launcher and its external DDLC archive. Upload **all six files** to the same GitHub repository folder and enable GitHub Pages. Do not rename the part files.

## Files
- `index.html` — Cursa launcher.
- `game.data.part1` through `game.data.part5` — consecutive binary pieces of the gzip-compressed original DDLC.html. Each is at most 20 MiB.

## Deploy
1. Create a GitHub repository.
2. Upload `index.html`, all five `game.data.partN` files, and this README to the repository root (or keep them together in the same folder).
3. In **Settings → Pages**, deploy from the branch and folder containing these files.
4. Open the published GitHub Pages URL.

The launcher fetches each part from the same directory as `index.html`, checks each response and exact byte length, joins the buffers into a Blob, creates a temporary object URL, and decompresses the gzip archive when the 10-click DDLC Easter egg is activated. All parts must remain beside `index.html`.

If a part is missing, the game loader displays the exact filename and HTTP status. GitHub Pages must be used; opening `index.html` as a local `file://` page will not allow these `fetch()` requests in normal browsers.
