# Tayno Labs website

Static site (plain HTML + CSS, no build step) hosted on GitHub Pages.

## Files
- `index.html` – home page
- `sprig/index.html` – Sprig Family Calendar page (/sprig)
- `paws-and-paths/index.html` – Paws & Paths page (/paws-and-paths)
- `styles.css` – styling (auto light/dark mode)
- `favicon.svg` – logo / browser tab icon

## Preview locally
Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Add a new app or game
In `index.html`, copy one `<a class="card">` block inside the `#apps` grid,
paste it, and edit the link, emoji, name, description, `--accent` colour and status.
Then copy the `sprig/` folder to a new folder (e.g. `my-game/`) for the app's page —
the folder name becomes the URL (`/my-game`).

## Publish on GitHub Pages (first time)
1. Create a new repo on github.com (e.g. `tayno-labs` or `taynolabs.github.io`).
2. From this folder:
   ```sh
   git add .
   git commit -m "Initial Tayno Labs site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   choose `main` and `/ (root)`, then Save. The site is live in a minute or two.

## Custom domain (optional)
After buying a domain (e.g. `taynolabs.com`), add it under **Settings → Pages → Custom domain**
and point your DNS at GitHub Pages per their docs. Tick **Enforce HTTPS**.

## Before / after the LLC (January)
- Footer currently reads "© Tayno Labs". Once the LLC is formed, change it to
  "© Tayno Labs LLC" in `index.html`.
- App stores will need a privacy policy URL for each app — add a `privacy.html` page then.
