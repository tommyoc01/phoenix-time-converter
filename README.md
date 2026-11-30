# Phoenix Time Converter

Phoenix-first time zone converter. It's a static site with no build step and no server code.

```
index.html             the whole app (HTML, CSS, JS)
manifest.webmanifest   lets browsers install it as an app
sw.js                  offline cache
icons/                 app icons
```

## Run locally

```bash
python3 -m http.server 8917 --directory ~/phoenix-time-converter
```

Then open http://localhost:8917.

## Deploy

### Netlify Drop (fastest)
1. Go to https://app.netlify.com/drop and sign in (free).
2. Drag the `phoenix-time-converter` folder onto the page.
3. You get a URL like `https://something.netlify.app`. Rename it under Site configuration → Change site name.
4. To update later: open the site in Netlify → Deploys → drag the folder again.

### GitHub Pages
1. Create a new repository on github.com, for example `phoenix-time-converter`.
2. Upload these files (or push with git).
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site appears at `https://<your-username>.github.io/phoenix-time-converter/`.

## Install it as an app
- **Chrome / Edge:** open the site, then click the install icon in the address bar (or ⋮ → Cast, save, and share → Install page as app).
- **Safari (macOS):** File → Add to Dock.
- **iPhone:** Share → Add to Home Screen.

## Updating
Edit `index.html` and redeploy. The installed app picks up the new version the next time it opens while online.
If you add or rename files, also bump `VERSION` in `sw.js`.

Your city list and 12h/24h setting are saved in the browser on each device, so each device starts with the default cities.
