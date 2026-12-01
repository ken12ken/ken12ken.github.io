# homepage

Static personal homepage, served with GitHub Pages. No build step.

| File            | URL              | What it is                         |
| --------------- | ---------------- | ---------------------------------- |
| `index.html`    | `/`              | Main site                          |
| `terminal.html` | `/terminal.html` | Interactive terminal-style version |
| `404.html`      | any unknown path | Not-found page                     |
| `.nojekyll`     | —                | Tells Pages to serve files as-is   |
| `og-image.png`  | `/og-image.png`  | Link-preview image (1200×630)      |
| `favicon.*`, `apple-touch-icon.png` | — | Site icons                |
| `robots.txt`, `sitemap.xml` | —    | Crawler hints for search engines   |

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a GitHub repo. Name it `<username>.github.io` to serve the site at
   `https://<username>.github.io/`; any other name serves it at
   `https://<username>.github.io/<repo>/`.
2. Push this folder:
   ```sh
   git remote add origin git@github.com:<username>/<repo>.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save. The site is live in a minute or two.

### Custom domain (optional)

Add a `CNAME` file containing the domain (e.g. `example.com`), point the domain's DNS at
GitHub Pages (A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
`185.199.111.153`, or a `CNAME` record to `<username>.github.io` for a subdomain), then enable
**Enforce HTTPS** in Settings → Pages.

## SEO notes

- `index.html` carries the title/description, canonical URL, Open Graph/Twitter tags and
  JSON-LD (`Person` with services, `ProfilePage`, `FAQPage`). The JSON-LD repeats the service
  card and FAQ text, so update it when those change.
- `terminal.html` and `404.html` are `noindex` so the homepage is the only indexed page.
- Bump `<lastmod>` in `sitemap.xml` and `dateModified` in the JSON-LD after content changes.
