# com.smartlife

A simple single-page website based on the SmartLife canvas HTML.

## Files

- `index.html` — main site (root)
- `docs/index.html` — copy for GitHub Pages (if you prefer using the `docs/` folder)
- `docs/.nojekyll` — prevents Jekyll processing when serving from `docs/`

## Hosting

### GitHub Pages (quick)

1. In your repository settings, go to *Pages* and set the source to one of:
   - `main` branch, `/root` (serves `/index.html`)
   - `main` branch, `/docs` folder (serves `/docs/index.html`)
2. After a few minutes your site will be available at `https://<username>.github.io/<repo>/`.

### Netlify

- Drag & drop the repository folder or connect the repo from Netlify. Set the publish directory to `/` or `/docs` depending on the chosen source.

## Local preview

- Using Python (built-in):

  ```bash
  python3 -m http.server 8000
  # then open http://localhost:8000/index.html
  ```

- Using `serve` (npm):

  ```bash
  npx serve .
  # then open the printed local URL
  ```

If you'd like, I can add a `deploy` script using `gh-pages` or a `netlify.toml` for continuous deploy. Let me know which provider you'd prefer.
