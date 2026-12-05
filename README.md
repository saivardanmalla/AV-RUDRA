# AV Rudra Studios

### Luxury Cinematic Photography & Filmmaking

*Every Frame. A Timeless Story.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

---

## Project Overview

**AV Rudra Studios** is a premium, single-page photography and cinematic filmmaking website developed for a professional creative studio led by **Vamsi Krishna Tej**.

The platform combines luxury visual aesthetics, immersive cinematic storytelling, advanced scroll-driven animations, interactive portfolio experiences and a streamlined client enquiry system to establish a sophisticated digital presence for the studio.

Built entirely with vanilla HTML5, CSS3 and JavaScript, the website leverages GSAP and ScrollTrigger to deliver engaging visual experiences without the overhead of a traditional frontend framework.

The project incorporates performance-conscious development, responsive design, accessibility, OWASP-aligned security configurations, technical SEO and automated repository security scanning.

## Key Features

| Feature | Description |
|---|---|
| Cinematic Intro | Fullscreen video introduction with flash transitions and skip functionality |
| Dynamic Hero Slideshow | Immersive photography presentation with animated headlines, navigation indicators and booking CTAs |
| Luxury User Interface | Sophisticated dark aesthetic with gold accents and editorial typography |
| Interactive Services | Responsive accordion showcasing weddings, portraits, cinematic filmmaking and drone photography |
| Horizontal Portfolio | GSAP-powered horizontal scrolling with progress indicators and native mobile scrolling |
| Cinematic Films | Dedicated visual storytelling and filmmaking showcase |
| Masonry Gallery | Category-based filtering with interactive photography previews |
| Accessible Lightbox | Keyboard-accessible image viewing experience |
| Before & After Slider | Interactive image comparison using a range-slider interface |
| Multi-Step Booking | Validated three-step client enquiry workflow |
| WhatsApp Integration | Pre-filled enquiry messages and direct studio communication |
| Google Maps Integration | Location and contact accessibility |
| Responsive Architecture | Adaptive experience across desktop, tablet and mobile devices |
| Technical SEO | Search-engine crawl configuration and XML sitemap |
| Security Automation | Automated credential and secret detection using Gitleaks |

## Technology Stack

### Frontend

- HTML5 — Semantic document structure
- CSS3 — Responsive styling and luxury visual design
- JavaScript (ES6+) — Interactive functionality and client-side logic

### Animation & User Experience

- GSAP — Advanced cinematic animations
- ScrollTrigger — Scroll-driven transitions and portfolio interactions
- CSS Transitions — Lightweight interface animations
- Native Browser APIs — Interactive controls and responsive behavior

### Security & DevOps

- Vercel — Static hosting and deployment configuration
- GitHub — Source code management
- GitHub Actions — Automated security workflows
- Gitleaks — Credential and secret detection
- Content Security Policy — Browser resource execution restrictions

### SEO & Integrations

- robots.txt — Search engine crawl directives
- XML Sitemap — Search engine discovery
- Google Maps — Studio location integration
- WhatsApp — Client enquiry integration
- Google Fonts — Premium typography

## Design System

The website follows a luxury cinematic design philosophy inspired by editorial photography, premium creative studios and immersive visual storytelling.

### Color Palette

| Color | Hex Code | Usage |
|---|---|---|
| Obsidian Black | #080808 | Primary background |
| Champagne Gold | #c6a477 | Accents and interactive elements |
| Warm Ivory | #f5f0e8 | Primary typography |

### Typography

| Font | Purpose |
|---|---|
| Cormorant Garamond | Luxury editorial headings |
| Playfair Display | Cinematic display typography |
| Manrope | Navigation, body text and interface elements |

### Design Principles

- Immersive cinematic storytelling
- Premium editorial composition
- Minimalist visual hierarchy
- Refined motion design
- Responsive interaction patterns
- Photography-first presentation
- Accessible user experience

## System Architecture

```text
Website Visitors
       │
       ▼
Vercel Static Hosting
       │
       ▼
HTTP Security Headers
       │
       ▼
AV Rudra Studios
       │
       ├── HTML5 / CSS3 / JavaScript
       ├── GSAP & ScrollTrigger
       ├── Photography & Film Gallery
       ├── Multi-Step Enquiry Form
       ├── WhatsApp Integration
       └── Google Maps Integration
```

The website uses a lightweight static architecture with client-side interactions, eliminating the need for a dedicated backend server or database for its current functionality.

## Project Structure

```text
AV-RUDRA-main/
│
├── index.html
├── 404.html
├── intro.mp4
├── logo.jpg
├── logo.png
├── vercel.json
├── robots.txt
├── sitemap.xml
├── SECURITY.md
├── README.md
├── .gitignore
│
├── .github/
│   └── workflows/
│       └── security.yml
│
└── docs/
    └── DEPLOYMENT_GUIDE.md
```

| File | Purpose |
|---|---|
| index.html | Main website structure, styling and interactive functionality |
| 404.html | Custom page-not-found experience |
| intro.mp4 | Cinematic introduction video |
| logo.jpg / logo.png | Studio branding and favicon assets |
| vercel.json | Security headers, caching and deployment configuration |
| robots.txt | Search engine crawling directives |
| sitemap.xml | XML sitemap for search engine discovery |
| SECURITY.md | Vulnerability reporting policy |
| security.yml | Automated Gitleaks security scanning workflow |
| DEPLOYMENT_GUIDE.md | Production deployment and post-deployment instructions |

## Performance Optimization

The project incorporates performance-conscious design and implementation practices, including:

- GSAP-powered cinematic animations.
- Native mobile portfolio scrolling.
- Responsive layouts and interaction patterns.
- User-controlled intro video skipping.
- Lightweight vanilla JavaScript architecture.
- Static asset caching configuration.
- No mandatory frontend framework or build pipeline.

Performance should be evaluated using Lighthouse, Chrome DevTools and Google PageSpeed Insights after production deployment.

## Security Implementation

AV Rudra Studios incorporates defense-in-depth security configurations aligned with applicable OWASP recommendations.

### HTTP Security Headers

| Security Header | Purpose |
|---|---|
| Content-Security-Policy | Restricts unauthorized resource loading and script execution |
| Strict-Transport-Security | Enforces HTTPS for supporting browsers |
| X-Frame-Options | Mitigates clickjacking |
| X-Content-Type-Options | Prevents MIME-type sniffing |
| Referrer-Policy | Controls referrer information disclosure |
| Permissions-Policy | Restricts unnecessary browser capabilities |
| Cross-Origin-Opener-Policy | Provides browsing context isolation |
| Cross-Origin-Resource-Policy | Controls cross-origin resource loading |
| X-Permitted-Cross-Domain-Policies | Restricts legacy cross-domain policies |
| X-DNS-Prefetch-Control | Controls browser DNS prefetching |

### Additional Security Measures

- Automated secret scanning using Gitleaks.
- GitHub Actions security workflow.
- Client-side enquiry form validation.
- Documented vulnerability reporting process.
- Production security header configuration.
- Git ignore rules for unnecessary or sensitive files.

Security configurations are defined in `vercel.json` and should be verified against the live production deployment.

For responsible vulnerability disclosure, refer to [SECURITY.md](SECURITY.md).

## Search Engine Optimization

The website includes technical SEO foundations designed to support search engine discovery and indexing.

- Search engine crawl directives.
- XML sitemap configuration.
- Semantic HTML structure.
- Mobile-responsive website architecture.
- Photography-focused content.
- Search Console integration readiness.
- Local SEO deployment preparation.
- Custom error page.

Post-deployment SEO configuration includes Google Search Console verification, sitemap submission, indexing requests, Google Business Profile and optional analytics integration.

## Client Enquiry Workflow

```text
Select Photography Service
            │
            ▼
Enter Enquiry Details
            │
            ▼
Validate Client Input
            │
            ▼
Generate Pre-Filled Message
            │
            ▼
Redirect to WhatsApp
            │
            ▼
Client Sends Enquiry to Studio
```

The three-step enquiry system provides a streamlined communication experience without requiring visitors to create an account.

The current implementation prepares a WhatsApp message rather than storing enquiries in a dedicated backend database.

## Getting Started

### Prerequisites

- Git
- Python 3 or another static HTTP server
- Modern web browser

### Clone the Repository

```bash
git clone https://github.com/saivardanmalla/AV-RUDRA.git
cd AV-RUDRA
```

### Start the Local Development Server

```bash
python -m http.server 8080 --bind 127.0.0.1
```

### Open the Website

```text
http://localhost:8080
```

No npm installation, frontend framework or build process is required.

## Deployment

The project is configured for static deployment using Vercel.

| Configuration | Value |
|---|---|
| Framework Preset | Other |
| Root Directory | Project root |
| Build Command | Not required |
| Install Command | Not required |
| Output Directory | . |
| Environment Variables | Not required for current functionality |

### Deployment Process

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure the static deployment settings.
4. Deploy the website.
5. Verify the production domain.
6. Validate security headers and HTTPS.
7. Verify sitemap and robots.txt.
8. Configure Google Search Console.
9. Complete local SEO and analytics setup.

For detailed production configuration, refer to the [Deployment Guide](docs/DEPLOYMENT_GUIDE.md).

## Quality Assurance

The project should be validated across the following areas before and after production deployment:

- Functional testing
- Responsive design testing
- Cross-browser compatibility
- Animation and scrolling performance
- Accessibility testing
- Security header verification
- Automated secret scanning
- SEO validation
- Broken link detection
- Client enquiry workflow testing

## Future Enhancements

Potential future improvements include:

- AI-powered photography booking assistant.
- Automated WhatsApp business workflows.
- Studio administration dashboard.
- Secure client gallery portal.
- Photography package and quotation management.
- Advanced booking management system.
- AI-powered image search.
- Automated email notifications.
- Advanced SEO and conversion analytics.
- Customer relationship management integration.

These features represent potential future development and are not part of the current implementation.

## Developer

**Malla Sai Vardan**

*Software Developer | Frontend Engineering | AI & Automation*

Designed and developed with a focus on premium digital experiences, modern frontend engineering, performance, security and scalable development practices.

- GitHub: [saivardanmalla](https://github.com/saivardanmalla)
- Portfolio: [saivardan.netlify.app](https://saivardan.netlify.app/)

## Credits

| Role | Name |
|---|---|
| Studio | AV Rudra Studios |
| Studio Lead | Vamsi Krishna Tej |
| Website Design & Development | Malla Sai Vardan |

## Copyright & Intellectual Property

All studio branding, photographs, cinematic films and creative media remain the property of their respective rights holders.

Unauthorized reproduction, redistribution or commercial use of protected studio assets is prohibited without appropriate permission.

---

### AV Rudra Studios

**Moments Fade. Memories Remain.**

*Digitally Crafted by [Vardan](https://saivardan.netlify.app/).* 
