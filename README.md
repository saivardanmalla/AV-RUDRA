# AV Rudra Studios

**Luxury Cinematic Photography & Filmmaking** — *"Every Frame. A Timeless Story."*

A single-page static website for **AV Rudra Studios** (led by **Vamsi Krishna Tej**), built with vanilla HTML5, CSS3, and JavaScript, featuring GSAP + ScrollTrigger animations and a dark luxury aesthetic (`#080808` background, `#c6a477` gold accents, `#f5f0e8` ivory text).

## Features

- **Fullscreen Intro Loader**: Plays `intro.mp4` with a flash transition and a **Skip intro** button.
- **Hero Slideshow**: Fullscreen cinematic slideshow with headline reveal, dot indicators, and booking CTAs.
- **Interactive Services Accordion**: Expandable panels for Weddings, Portraits, Cinematic Videography, and Drone services (responsive vertical accordion on mobile).
- **Horizontal Portfolio Showcase**: Desktop pinned horizontal scroll with progress bar and native swipe/scroll on mobile.
- **Cinematic Films & Masonry Gallery**: Filterable exhibition (`All`, categories) with a keyboard-accessible lightbox modal.
- **Before & After Slider**: Interactive range-slider image comparison.
- **Multi-Step Booking & WhatsApp Integration**: Validated 3-step enquiry form that prepares a pre-filled WhatsApp message, plus Google Maps integration and a floating WhatsApp button.

## Project Structure

```text
AV-RUDRA-main/
├── index.html                    # Main single-page application
├── 404.html                      # Custom 404 page
├── intro.mp4                     # Intro loader video
├── logo.jpg / logo.png           # Studio branding & favicons
├── vercel.json                   # Vercel security headers, caching & cleanUrls
├── robots.txt                    # Search engine crawl rules
├── sitemap.xml                   # XML sitemap
├── SECURITY.md                   # Vulnerability reporting policy
├── .gitignore                    # Git ignore rules
├── .github/workflows/security.yml# Automated Gitleaks secret scanning
└── docs/DEPLOYMENT_GUIDE.md      # Post-deployment checklist
```

## Local Development

Run any static HTTP server from the `AV-RUDRA-main` directory:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Then open `http://localhost:8080` in your browser.

## Security & Deployment

- Configured for **Vercel** static deployment with OWASP-aligned HTTP security headers in `vercel.json` (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `COOP`, `CORP`, `X-Permitted-Cross-Domain-Policies`, `X-DNS-Prefetch-Control`).
- See [docs/DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md) for post-deployment DNS, Search Console, and dashboard steps.

## Credits

- **Studio**: AV Rudra Studios
- **Digitally Crafted by**: [Vardan](https://saivardan.netlify.app/)
