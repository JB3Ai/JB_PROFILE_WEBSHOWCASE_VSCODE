# JB³ — Founder Portfolio Website

**A React, TypeScript and Vite personal portfolio and project showcase associated with [jonoblackburn.com](https://jonoblackburn.com).** This repository is distinct from the JB³ corporate website at [jb3ai.com](https://jb3ai.com) and from the OS³ applications it describes.

## What is in this repository

The application routes declared in `src/App.tsx` include:

- `/`: Home page, with founder and project content.
- `/projects`: Projects page.
- `/os`: OS-related page.
- `/wishlist`: Wishlist / sponsorship page.

Several older paths, including `/about`, `/jono` and `/current-projects`, redirect to home-page anchors. The router falls back to Home for unrecognised paths.

Other notable files:

- `src/pages/` and `src/sections/`: page and section components.
- `public/`: static assets and web-related files, including `.htaccess`, `robots.txt` and `sitemap.xml`.
- `PRODUCT-LINKS-MATRIX.md`, `pdf-link-matrix.md` and related CSV files: documentation and checks relating to PDF and product links.
- `verify-headless-pdf-links.js`: repository script for link verification.
- `vite.config.ts`: build configuration, including a short commit hash intended for build traceability.

## Run locally

Requires Node.js and npm. Install dependencies and start the development server:

```bash
npm install
npm run dev
```

Other defined scripts:

```bash
npm run build
npm run lint
npm run preview
```

The build script performs a TypeScript project build followed by a Vite production build. No build, lint, live-site or deployment verification was performed for this README update.

## Publication and maintenance

The source includes static hosting assets and records of earlier routing, caching, SEO and mobile-performance work. **A historical deployment record is preserved below as a reference, not as a claim that every item remains active in production.** Confirm the live host's routing and publish workflow before updating [jonoblackburn.com](https://jonoblackburn.com). Never commit credentials or private visitor/client data.

## Historical deployment and optimisation record

The following material comes from the previous README and describes work dated **1 August 2026**. It has not been independently revalidated against the current deployment.

<details>
<summary>Show the original deployment record</summary>

JB³ OS: Master Deployment & Optimization Record
Date: August 1, 2026 Deployment: jonoblackburn.com (React/Tailwind/Framer Motion SPA)
I. Infrastructure & Server Optimization
•	Canonical Routing: Enforced strict apex-to-www and HTTP-to-HTTPS redirects via .htaccess to prevent duplicate indexing between the custom domain and the Vercel staging URL.
•	Asset Compression: Enabled Gzip/Deflate server-side compression for HTML, CSS, and JavaScript, reducing the initial uncompressed JS bundle load by over 500 KB.
•	Aggressive Caching: Implemented long-term cache headers (6–12 months) for immutable hashed build assets and compressed media formats.
•	Legacy URL Remediation: Established 301 redirects to permanently route outdated mobile paths (e.g., /current-projects-mobile/) to their canonical desktop equivalents.
II. SEO & AI Search Visibility
•	Dynamic Metadata: Injected route-specific, keyword-optimized Title Tags and Meta Descriptions for the Homepage, Founder (/about), and Ecosystem (/current-projects) pages.
•	Structured Data (JSON-LD): Deployed Person and Organization Schema markup in the document head to instantly establish entity authority and context for AI search engines (ChatGPT, Google AI).
•	Sitemap Coverage: Verified sitemap.xml and robots.txt resolution, ensuring standalone routes like /contact and /wishlist were properly indexed for crawlers.
III. Mobile Performance & UI/UX
•	Render Freeze Resolution: Eliminated a critical 60-second mobile rendering bottleneck by disabling heavy GPU backdrop-blur effects on viewports under 768px and replacing them with high-opacity solid backgrounds.
•	Framer Motion Optimization: Adjusted whileInView viewport triggers (margin adjustments and once: true) to prevent layout collapse and ensure instant content reveals on mobile scrolling.
•	Contrast Calibration: Permanently resolved light/dark mode contrast bugs on footer-level bio typography to ensure perfect readability.
IV. Brand Posture & Copywriting
•	"Executive Atelier" Tone: Conducted a global copy sweep to remove defensive phrasing (e.g., "Not desperation") and casual naming conventions, elevating the brand posture to a highly authoritative, clinical standard (e.g., "Strategic Availability. Focused Impact.").
•	Wishlist Redesign: Rebuilt the sponsorship page into a glassmorphic "Strategic Infrastructure & Sponsorships" portal with dynamic Framer Motion filtering, while preserving frictionless, recognizable payment gateway titles.
•	Typographic Discipline: Purged all em-dashes across the site and codebase, replacing them with strict colons, commas, or standard formatting to maintain the high-end aesthetic.

</details>

## Related work

- [JB³ GitHub portfolio](https://github.com/JB3Ai/JB3Ai)
- [Corporate website repository](https://github.com/JB3Ai/jb3ai_os3_WEBSITE) — a separate codebase.

The public-facing brand is **JB³**; **JB³Ai** is used for formal and official references.
