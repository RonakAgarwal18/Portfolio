# ronakagarwal.dev

Personal portfolio of **Ronak Agarwal** — B.Tech Electrical Engineering, NIT Silchar (class of 2028), working on LLMs, multimodal models, AI agents and NLP for Indic languages.

**Live:** [ronakagarwal.dev](https://ronakagarwal.dev) · [GitHub](https://github.com/RonakAgarwal18) · [LinkedIn](https://www.linkedin.com/in/RonakAgarwal18/)

## Overview

A single static page. No framework, no build step, no dependencies to install. The whole site is one HTML file with inline CSS and JavaScript, one hero image, and a small Vercel config for subdomain routing.

Sections: research interests, projects, honors, leadership, skills, education and contact.

## Design

The look is based on *Monster* by Naoki Urasawa — black and gray manga panels, off-white paper tones, thin ink borders, halftone textures, and one restrained red used like a seal stamp. The hero artwork is Johan Liebert, credited on the page. Two quotes from the series are used, attributed to Johan Liebert and Grimmer.

Layout inspiration came from editorial portfolio sites on Awwwards, in particular [Tuccio Studio](https://www.awwwards.com/sites/tuccio-studio): oversized typography, chapter-style section markers, lots of negative space, and content treated like printed pages rather than cards on a dashboard.

Typography: Anton for display headings, Fraunces italic for accents, Inter for body text, JetBrains Mono for labels. All loaded from Google Fonts. Motion is kept slow — scroll reveals and a marquee — and `prefers-reduced-motion` is respected.

## Projects

Every project on the site lives on its own subdomain.

| Project | What it is | Live | Code |
| --- | --- | --- | --- |
| ROast | AI claim-evaluation league; stock tips from AI sources graded against real NSE/BSE closing prices | [roast.ronakagarwal.dev](https://roast.ronakagarwal.dev) | [ROast](https://github.com/RonakAgarwal18/ROast) |
| ROSense | Indic NLP triage engine for code-mixed Hinglish support complaints | [rosense.ronakagarwal.dev](https://rosense.ronakagarwal.dev) | [rosense](https://github.com/RonakAgarwal18/rosense) |
| ROScan | Multimodal diagnostic agent; photo-based phone damage grading with repair-cost estimates | [roscan.ronakagarwal.dev](https://roscan.ronakagarwal.dev) | [ROSCAN-Multimodal-Diagnostic-Agent](https://github.com/RonakAgarwal18/ROSCAN-Multimodal-Diagnostic-Agent) |
| ROamly | Self-hosted AI trip planner with maps, itineraries, budgets and packing lists | [roamly.ronakagarwal.dev](https://roamly.ronakagarwal.dev) | [ROamly](https://github.com/RonakAgarwal18/ROamly) |

## Architecture

```
index.html    the entire site — markup, styles and scripts inline
hero.jpg      hero artwork (grayscale, compressed)
vercel.json   host-based subdomain redirects
```

Hosting is split by what each project runs on:

- **Portfolio** (`ronakagarwal.dev`, `www`) — static deployment on Vercel. DNS is managed at Name.com: an `A` record for the apex and `CNAME` records for subdomains, pointing at the targets Vercel/Render provide.
- **roast.ronakagarwal.dev** — served directly by ROast's own Vercel project; the subdomain is attached to that project, so there is no redirect.
- **roamly.ronakagarwal.dev** — served directly by the ROamly service on Render as a custom domain.
- **rosense / roscan.ronakagarwal.dev** — currently redirect to the Streamlit Cloud deployments (`rosense.streamlit.app`, `roscan.streamlit.app`) via the host rules in `vercel.json`, since Streamlit Cloud does not support custom domains. Migration to Render, so both serve directly on the subdomain like ROamly, is in progress.

One detail worth knowing if you edit `vercel.json`: each host needs an explicit `"/"` source entry in addition to `"/:path*"`. The wildcard alone does not match the root path, so the subdomain root would serve the portfolio instead of redirecting.

## Tech stack

- HTML, CSS, vanilla JavaScript — no framework, no bundler
- Google Fonts (Anton, Fraunces, Inter, JetBrains Mono)
- Vercel for hosting and subdomain routing
- Name.com for DNS
- Render and Streamlit Cloud for the individual project apps

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

1. Deploy `index.html`, `hero.jpg` and `vercel.json` together to the Vercel project (framework preset: Other, no build command). All three must be in the deployment root or the redirects and hero image will not resolve.
2. Attach domains in the Vercel project settings: apex, `www`, and any redirect subdomains.
3. At Name.com, add the DNS records Vercel shows for each domain (`A` for the apex, `CNAME` for subdomains, TTL 300).
4. For projects served directly, attach the subdomain to that project's own hosting instead (Vercel project domains for ROast, Render custom domains for ROamly) and point its `CNAME` at the target that host provides.

## Notes

- Hero artwork and quotes are from *Monster* by Naoki Urasawa and belong to their respective owners. They are used here as a personal design reference, with credit on the page.
- This is a personal portfolio. The code is free to read and learn from; please do not reuse the content, artwork or identity as your own.
