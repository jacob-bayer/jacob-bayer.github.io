# jacob-bayer.github.io

Personal site: [jacobbayer.dev](https://jacobbayer.dev)

One plain HTML page (`index.html`) with its CSS inline. No JavaScript, no build step.
GitHub Pages serves it from the root of `main`, at the custom domain in `CNAME`.
DNS for `jacobbayer.dev` is on Cloudflare, DNS only (not proxied), pointing at GitHub Pages.

## Conventions

- Links that leave `jacobbayer.dev` (GitHub, etc.) open in a new tab:
  `target="_blank" rel="noopener"`. Links to projects on this domain open in the same tab.
- Each project card's image is the `docs/screenshot.png` from that project's own Pages site.

## Local dev

Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
