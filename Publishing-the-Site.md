# Publishing the Site

The project site is the `docs/` folder. It is plain HTML with no build step, served by Vercel.

## Steps

1. Push the repository to GitHub.
2. On Vercel, choose **Add New → Project** and import the repository.
3. Set **Root Directory** to `docs`. Leave the preset on **Other** and the build settings empty.
4. Click **Deploy**.
5. To use your own domain, open **Settings → Domains** on the project and add it. Then add a CNAME record at your DNS provider that points to `cname.vercel-dns.com`.

Every push to `main` deploys again on its own.

## Check it locally

```bash
cd docs && python3 -m http.server 8765
```

Then open `http://localhost:8765`. Opening `index.html` straight from disk blocks the fonts.

## Files that matter

| File | Purpose |
|---|---|
| `docs/index.html` | the page, with title, description, canonical URL and structured data |
| `docs/fonts/` | Inter and Great Vibes, with their licences |
| `docs/og.png` | the social preview image, taken from the page |
| `docs/robots.txt`, `docs/sitemap.xml`, `docs/llms.txt` | search and AI crawlers |

After you change the page, run `node scripts/readme-media.mjs` to refresh the banner, the preview and the phone shots.
