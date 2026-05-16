# Oasis Theme — Manual

This repo hosts the public manual for the **Oasis** beauty & skincare theme for Zid.

The single-page manual is `index.html` — it's fully self-contained (no build
step, no dependencies). Once published the URL goes in the **Theme Manual URL**
field of the Zid theme submission.

## Publish to GitHub Pages — 4 steps

1. Go to <https://github.com/new> and create a new public repo named
   `oasis-theme-manual` (any name works).

2. Drag-and-drop **both** files from this folder onto the empty repo's web UI:
   - `index.html`
   - `README.md`

   Click **Commit changes**.

3. In the repo, open **Settings → Pages**. Under "Build and deployment" set:
   - **Source**: Deploy from a branch
   - **Branch**: `main`, folder `/ (root)` → **Save**

4. Wait ~30 seconds, then refresh the Pages settings panel. Your URL will appear:

   ```
   https://<your-github-username>.github.io/oasis-theme-manual/
   ```

   Paste that into the Zid "Theme Manual URL" field.

## Customise

Open `index.html` in any editor — every section is plain HTML. Edit copy, swap
the brand block at the top, change colors via the `:root` CSS variables.
