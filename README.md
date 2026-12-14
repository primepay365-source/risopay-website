# RisoPay: coming-soon website

The RisoPay "coming soon" landing page: **Let's rise together.**

A single static page with no build step and no dependencies. Open `index.html` in a browser, or serve the folder from any static host.

## What's in it

| Path | What it is |
|---|---|
| `index.html` | The page: animated logo, tagline and "Coming soon" badge |
| `styles.css` | Navy, silver and gold brand styling; responsive from phones to large screens |
| `assets/logo-anim.mp4` | The animated RisoPay logo (loops, muted, autoplays) |
| `assets/logo.png` | Still logo, shown before the video loads |
| `assets/og-image.png` | Preview image used when the link is shared (WhatsApp, LinkedIn, X) |
| `assets/risopay-teaser.mp4` | 1920×1080 teaser video of the full page, for social posts |
| `assets/favicon.png` | Browser-tab icon |

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish it

Any static host works; there is nothing to build.

- **GitHub Pages (live):** https://primepay365-source.github.io/risopay-website/ is served from `main`, root folder. A push to `main` updates it within a minute or two.
- **Netlify / Vercel / Cloudflare Pages:** import the repository, with no build command and `/` as the publish directory.

Brand colours: navy `#0e1f49`, silver `#c3c5c8`, gold `#c99a2e` / `#e6bf5a`.
