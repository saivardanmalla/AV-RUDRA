# AV Rudra Studios — Production SEO & Search Console Guide

## 1. Google Search Console (URL Prefix: `https://avrudhrastudios.vercel.app/`)
1. Open Google Search Console and add property `https://avrudhrastudios.vercel.app/`.
2. Choose **HTML tag** verification, copy the `<meta name="google-site-verification" content="..." />` tag, and paste it into `<head>` of `index.html`.
3. Deploy, click **Verify**, then submit `https://avrudhrastudios.vercel.app/sitemap.xml` under **Sitemaps**.
4. Use **URL Inspection** → **Request Indexing** for `https://avrudhrastudios.vercel.app/`.

## 2. Google Business Profile
- Register **AV Rudra Studios** with your verified studio address, phone (`+91 73821 98336`), email (`avrudhrastudios@gmail.com`), and website (`https://avrudhrastudios.vercel.app/`).

## 3. Optional Google Analytics 4 (GA4)
- When ready, add your GA4 `G-XXXXXXXXXX` script to `index.html` and allow `https://www.googletagmanager.com` and `https://www.google-analytics.com` in `vercel.json` CSP (`script-src` and `connect-src`).
- Tracked events to wire: `booking_cta_click`, `whatsapp_click`, `enquiry_form_start`, `enquiry_form_complete`, `phone_click`, `email_click`, `gallery_view`, `film_play` (never send PII).

## 4. Bing Webmaster Tools
- Import directly from Google Search Console or verify `https://avrudhrastudios.vercel.app/` and submit `sitemap.xml`.
