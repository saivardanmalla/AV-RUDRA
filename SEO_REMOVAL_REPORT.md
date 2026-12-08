# AV Rudhra Studios — SEO Removal Report

## 1. Removed Configurations
- **Google Tag Manager**: Removed `GTM-TFTG6KNK` `<script>` from `<head>`, `<noscript>` iframe from `<body>`, and `dataLayer` event listeners.
- **Google Search Console**: Removed `<meta name="google-site-verification" ... />` from `index.html`.
- **On-Page & Social SEO**: Removed `<meta name="description">`, `<link rel="canonical">`, Open Graph (`og:*`), and Twitter Card (`twitter:*`) tags from `index.html`.
- **Structured Data**: Removed Schema.org JSON-LD `@graph` from `index.html`.
- **Crawl & AI Files**: Deleted `sitemap.xml` and `llms.txt`; reset `robots.txt` to `User-agent: *` / `Allow: /`.
- **Indexing Directive**: Added `<meta name="robots" content="noindex, nofollow">` to `index.html`.

## 2. Preserved Elements
- Basic `<title>`, `charset`, `viewport`, `favicon`, `apple-touch-icon`, security headers (`vercel.json`), UI, animations, and booking/WhatsApp functionality.

## 3. Remaining Manual Actions
- Push these changes to GitHub so Vercel redeploys the clean `noindex, nofollow` state.
