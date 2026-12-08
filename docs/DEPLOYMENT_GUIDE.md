# AV Rudra Studios — Post-Deployment & Production Checklist

## 1. Before Deploying
- Add your real studio photographs to `images/` (`hero1.jpg`, `hero2.jpg`, `hero3.jpg`, `s0.jpg`–`s3.jpg`, `p0.jpg`–`p4.jpg`, etc.).
- Add direct `.mp4` URLs to `CONFIG.videos` in `index.html` if using the Films section.
- Confirm your final production domain (currently set to `https://avrudhrastudios.vercel.app/` in `robots.txt` and `sitemap.xml`).

## 2. Vercel Dashboard Configuration
- **HTTPS**: Enabled automatically by Vercel.
- **Preview Deployments**: Enable **Deployment Protection** in Vercel if you want preview URLs restricted.
- **Firewall / DDoS**: Review Vercel Firewall settings under Project Settings → Security.

## 3. GitHub Repository Security
- Enable **Secret scanning** and **Push protection** (Settings → Code security and analysis).
- Enable **Dependabot alerts** and **Branch protection** on `main` (require pull request reviews).
- Ensure **2FA** is enabled on all maintainer accounts.

## 4. Search & Analytics Setup (After Deployment)
- **Google Search Console**: Verify your domain, submit `sitemap.xml`, and request indexing for `/`.
- **Bing Webmaster Tools**: Import from Google Search Console or verify and submit `sitemap.xml`.
- **Google Business Profile**: Link your production URL, verified phone number, and studio location.
- **PageSpeed Insights**: Run `https://pagespeed.web.dev/` on the live URL to measure real-world Core Web Vitals.
