# F1 Start Timer & Reaction Test — Hosting Package

Ready-to-upload static site package. Extract the **contents** of this ZIP directly into your web root so `index.html`, `robots.txt`, `sitemap.xml`, and `images/` sit side by side.

## What's Included

- `index.html` — Single-page F1 Start Timer & Reaction Test (inline CSS & JS, zero external dependencies, JSON-LD schema, 7-question FAQ, optional 2026 blue 5s pre-start mode, dark/light theme).
- `404.html` — Custom branded 404 error page ("False Start — Page Not Found").
- `privacy.html` — Standalone privacy policy covering local-only `localStorage` (`f1_rt_v2`).
- `robots.txt` — Allows all crawlers and points to `sitemap.xml`.
- `sitemap.xml` — XML sitemap with image metadata (`lastmod: 2026-12-21`).
- `llms.txt` — Concise plain-text index for AI crawlers and assistants.
- `site.webmanifest` — Progressive Web App manifest for Add to Home Screen support.
- `browserconfig.xml` — Windows/Edge pinned tile configuration.
- `.htaccess` — Apache/Hostinger config (compression, caching, MIME types, security headers, 404 routing).
- `_headers` — Equivalent security & caching header rules for Netlify and Cloudflare Pages.
- `.nojekyll` — Ensures GitHub Pages serves every file verbatim without Jekyll filtering.
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` — Browser tab and iOS home screen icons.
- `images/og-preview.png` (`1200x630`) — Open Graph preview banner (Facebook, LinkedIn, WhatsApp, Discord).
- `images/twitter-card.png` (`1200x600`) — Twitter/X `summary_large_image` banner.
- `images/icon-192.png`, `images/icon-512.png`, `images/icon-maskable-512.png` — PWA install icons.
- `images/favicon-16x16.png`, `images/favicon-32x32.png`, `images/mstile-150x150.png` — Small PNG favicons & Windows tile.

## Upload Instructions

### Hostinger / cPanel Shared Hosting
1. Open **File Manager** and navigate to `public_html/` (or your addon domain folder).
2. Upload `f1-reaction-test-site.zip`, extract it directly into `public_html/`, and delete the uploaded ZIP file afterward.
3. Verify hidden dotfiles (`.htaccess`) are enabled in File Manager settings so compression and caching rules apply.
4. Once SSL is enabled in your hosting panel, optionally uncomment the HTTPS redirect block inside `.htaccess`.

### GitHub Pages
1. Push all extracted files (including `.nojekyll` and `images/`) to the root of the `f1-reaction-test` repository on the `main` branch.
2. In **Settings → Pages**, deploy from the `main` branch root (`/`).

### Netlify / Cloudflare Pages
1. Drag and drop the extracted folder into Netlify Drop or connect the repository in Cloudflare Pages (no build command required, publish directory `/`).
2. `_headers` and `404.html` are picked up automatically.

## Moving to a Custom Domain

All internal links (icons, manifest, `privacy.html`, back links) use relative paths so the app works immediately on any domain or subfolder. Canonical and social meta URLs currently point to:

`https://22066ayushkumar-jpg.github.io/f1-reaction-test/`

If you host it on a custom domain, run one find-and-replace across these files:
- `index.html` (`canonical`, `og:url`, `og:image`, `twitter:image`, and JSON-LD `url` / `image` / `screenshot` / `BreadcrumbList`)
- `privacy.html` (`canonical`, `og:url`, `og:image`)
- `robots.txt` (`Sitemap:` line)
- `sitemap.xml` (`<loc>` and `<image:loc>` entries)
- `llms.txt` (page links)

If deploying inside a subfolder on Apache/Hostinger rather than domain root, also update `ErrorDocument 404 /404.html` inside `.htaccess` to include the subfolder path.
