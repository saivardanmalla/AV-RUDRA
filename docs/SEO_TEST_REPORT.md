# AV Rudra Studios — SEO & Pre-Deployment Test Report

## 1. Local Route & Asset Verification
- `/` (`index.html`): **HTTP 200**
- `/sitemap.xml`: **HTTP 200**
- `/robots.txt`: **HTTP 200**
- `/404.html`: **HTTP 200**
- Core local assets (`intro.mp4`, `logo.jpg`, `logo.png`): Present.

## 2. Security & Metadata Checks
- `google-site-verification` meta tag: Present immediately after `<meta charset="utf-8">`, no duplicates.
- Canonical URL: `https://avrudhrastudios.vercel.app/`
- `vercel.json`: OWASP security headers (`CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `COOP`, `CORP`, `X-Permitted-Cross-Domain-Policies`, `X-DNS-Prefetch-Control`) and static media `Cache-Control` configured.

## 3. Pending Post-Deployment Tests
- Run **Google PageSpeed Insights** (`https://pagespeed.web.dev/`) on `https://avrudhrastudios.vercel.app/` for live Lighthouse & Core Web Vitals scores.
- Run **Google Rich Results Test** and **Schema.org Validator** on the live URL.
- Click **Verify** in Google Search Console and submit `sitemap.xml`.
