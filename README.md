# Conor Walsh: Professional Portfolio

Desk-scene portfolio site for the CareersLab Professional Portfolio assignment. Plain HTML/CSS/JS, no build step.

## Files
- `index.html` – the page and all portfolio text
- `scene.js` – the 3D desk scene (Three.js, bundled; no CDN needed)
- `cv.pdf` – CV without phone/email
- `evidence/` – screenshots used as evidence (keep the folder name)

Note: because `scene.js` is a JavaScript module, opening `index.html` by double-clicking won't show the 3D scene. Use GitHub Pages, or run `python -m http.server` in this folder and open http://localhost:8000.

## Deploy on GitHub Pages
1. Create a new public repo named `conorwalsh-1.github.io`.
2. Upload `index.html`, `scene.js`, `cv.pdf`, the `evidence` folder (and `photo.jpg` once you have one) to the repo root.
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at https://conorwalsh-1.github.io/

## Filling in placeholders
Search `index.html` for `class="todo"`. Replace each with your own text and
remove the `todo` class (it is what makes the yellow "TO FILL IN" box).

## PDF archive for Brightspace
Open the live site, click **Plain view**, then print (Ctrl+P) → Save as PDF.
Tick "Background graphics" off; the plain view is already print-friendly.

Deep links: add `#about`, `#learn`, `#others`, `#industry`, `#beyond`, `#developed`, `#next` or `#projects` to the URL.
