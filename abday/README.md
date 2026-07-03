# for anshika — birthday site

A single-page site: a candle you blow out to reveal a message, a photo "memory lane," and a set of notes.

## 1. Add your photos
Create an `images` folder next to `index.html` and drop in:
```
images/photo1.jpg
images/photo2.jpg
images/photo3.jpg
images/photo4.jpg
images/photo5.jpg
images/photo6.jpg
```
Square-ish photos (roughly 1:1) look best — they sit inside polaroid-style frames. Want more or fewer than 6? In `index.html`, find `<div class="filmstrip">` and copy/delete `<div class="frame">...</div>` blocks as needed.

## 2. Personalize the text
Search `index.html` for `EDIT ME` — there are five spots:
- the wish under the candle
- six photo captions
- four notes
- your name in the footer

## 3. Put it on GitHub Pages
1. Create a new repo (e.g. `anshika-birthday`) on GitHub — can be named anything.
2. Upload `index.html` and the `images` folder to it (drag-and-drop on github.com works, or `git add . && git commit -m "birthday site" && git push`).
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment," set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
5. Wait a minute, then your site is live at:
   `https://<your-github-username>.github.io/<repo-name>/`
   e.g. `https://radhika-mude.github.io/anshika-birthday/`
6. Send her that link.

That's it — no build step, no dependencies, just the one HTML file.
