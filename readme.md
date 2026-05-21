# Manifest × O'Reilly — Enterprise Learning Partnership Microsite

**Prepared for:** Heather Jagher, VP Human Resources, Manifest  
**Manifest website:** https://www.manifest.com  
**O'Reilly platform:** https://learning.oreilly.com

---

## Overview

A co-branded sales enablement microsite built for O'Reilly's enterprise sales team to present a tailored learning partnership proposal to Manifest — an independent integrated marketing agency headquartered in Chicago, with offices in New York, Washington DC, Phoenix, and Saint Joseph, MI.

Manifest has 160+ employees ("thinkers, makers, and storytellers") across eight practice disciplines: Data Intelligence, Strategy, Creative, Performance Media, Editorial, Social, Technology, and Delivery. The site is designed specifically for Heather Jagher, VP Human Resources, who is responsible for talent acquisition, development, and retention across all five offices.

---

## Site Structure

The single-page site (`manifest-oreilly.html`) mirrors the structure of the Onix × O'Reilly template with Manifest-specific content throughout:

1. **Navigation** — Sticky nav with `Manifest × O'Reilly` branding, section anchors, and "Contact Us →" CTA linking to Calendly
2. **Book Cover Marquee** — Three rows of scrolling O'Reilly book covers (alternating direction and speed), with the label "O'Reilly Learning Library — 97,000+ Expert Resources"
3. **Hero** — Partnership headline ("The knowledge platform for teams turning *complexity* into certainty"), Manifest-specific value proposition, and O'Reilly platform stats sidebar
4. **Leadership Perspectives** — Quotes from Ross Shelleman (CEO), Steve Slivka (Partner/CXO), and Melissa Bouma (Partner/CGO), each with an O'Reilly content tie-in specific to their stated priorities
5. **Why O'Reilly** — Four measurable outcome stats + five Manifest-specific reasons O'Reilly is the right platform (AI fluency, data intelligence, technology, multi-office development, retention)
6. **Open Roles** — Five expandable role cards, each with discipline tag, tech stack/capabilities, key deliverables, and a four-book O'Reilly learning plan:
   - 01 AI-Augmented Creative Director
   - 02 Senior Data Analyst (Performance Analysis & Audience Intelligence)
   - 03 Full-Stack Engineer (Headless Architecture & Experience Platforms)
   - 04 Paid Media Strategist (Omnichannel & Programmatic)
   - 05 Brand & Content Strategist (Integrated Communications & UX Strategy)
7. **Sample Learning Plan** — Tabbed deep-dive (All / Books / On-Demand / Live Courses / Conferences) for the AI-Augmented Creative Director role
8. **MCP Integration** — Four-tab demo showing O'Reilly MCP in Claude, Figma/Design, Cursor/VS Code, and Slack — all with Manifest-specific questions and answers
9. **O'Reilly Answers** — Full answered example: "How should Manifest structure an enterprise learning program for 160 people across five offices and eight practice disciplines?"
10. **CTA Banner** — "Ready to Turn Learning Into a Breakthrough?" with Calendly link
11. **Footer** — Manifest × O'Reilly branding, site links, prepared-for attribution

---

## Design System

### Branding
- Adapted from Manifest's visual identity: bold, condensed, all-caps typographic style matching their "WE TURN BARRIERS INTO BREAKTHROUGHS" aesthetic
- Dark background (`#0a0a0a`) matching both Onix template and Manifest's dark brand presence
- **Manifest red** (`#e8412a`) as primary accent — matches Manifest's brand color
- **Gold** (`#f2c14e`) as secondary accent for italic display moments
- **O'Reilly red** (`#d42b2b`) used for O'Reilly-specific UI elements (source citations, book links, MCP badges)

### Typography
- **Barlow Condensed** (700, 800, 900 weight) — display headings, nav, labels, all-caps elements
- **Barlow** (300, 400, 500, 600 weight, including italic) — body copy, quotes, descriptions

### Key Design Patterns
- Scrolling book cover marquee (three rows, CSS `animation: scroll-left` with alternating `reverse` and varied durations)
- Expandable role cards (vanilla JS `toggleRole()`, CSS `display: none` → `display: block`)
- Tabbed panels for Learning Plan and MCP demo (vanilla JS `switchTab()` / `switchMcp()`)
- Hover-reveal top border animations on quote cards (`transform: scaleX(0)` → `scaleX(1)`)
- Scroll-reveal fade-in (IntersectionObserver, `.reveal` → `.visible` class)
- CTA banner with "WE TURN BARRIERS INTO BREAKTHROUGHS" watermark text in background

---

## Manifest Company Context

| Attribute | Detail |
|---|---|
| Type | Independent integrated marketing agency |
| Founded | ~1984 (40+ years) |
| Employees | 160+ |
| HQ | Chicago, IL |
| Other offices | New York, NY · Washington, DC · Phoenix, AZ · Saint Joseph, MI |
| Tagline | "We turn barriers into breakthroughs" |
| Disciplines | Data Intelligence · Strategy · Creative · Performance Media · Editorial · Social · Technology · Delivery |
| Industries served | B2C, B2B, D2C, CPG, Healthcare, Technology, Home Goods, Apparel, Travel, Financial Services, Beer/Wine/Spirits, Education |
| Key contact | Heather Jagher, VP Human Resources |
| Website | https://www.manifest.com |

---

## O'Reilly Content Mapped to Manifest's Disciplines

| Manifest Discipline | O'Reilly Coverage |
|---|---|
| Creative | Generative AI for creatives, prompt engineering, AI visual tools, design systems, brand storytelling |
| Data Intelligence | Python for data analysis, marketing analytics, data visualization, data engineering |
| Strategy | UX Strategy, content strategy, AI strategy, Good Strategy/Bad Strategy |
| Performance Media | Digital marketing analytics, programmatic advertising, SEO in the age of AI, marketing automation |
| Technology | React/Next.js, headless commerce, DevOps, AI-powered web applications |
| Editorial | Content strategy, brand journalism, AI-enabled content platforms |
| Social | Community management, social analytics, influencer strategy frameworks |
| Leadership | Creative leadership, organizational design, learning at scale |

---

## Customization Notes

To adapt this template for a different agency or company:

1. Update `Manifest × O'Reilly` nav brand text and `<title>`
2. Replace hero headline with company-specific language (use their actual tagline/voice)
3. Update leadership quote cards (names, titles, real quotes from public sources, O'Reilly tie-ins)
4. Revise Why O'Reilly bullets to match company's specific disciplines and growth challenges
5. Replace the five role cards with the target company's actual open roles or key disciplines
6. Update the Sample Learning Plan featured role and resource list
7. Rewrite the MCP demo Q&As to reflect the company's actual day-to-day work questions
8. Update the O'Reilly Answers featured question to match the HR/people leader's priorities
9. Update footer attribution line with new contact name and company

---

## Dependencies

- **Google Fonts:** Barlow Condensed + Barlow via CDN (`fonts.googleapis.com`)
- **Book cover images:** `coverbrowser.com/image/oreilly-books/` (sequential numbered images)
- **No JavaScript frameworks** — vanilla JS only (IntersectionObserver, classList toggling)
- **No build step** — single self-contained HTML file, opens directly in any browser
- **External links:** All O'Reilly resource links go to `learning.oreilly.com/search/?q=...` for live search results; CTA links go to `calendly.com`

## Usage

Open `manifest-oreilly.html` directly in a browser, or deploy to any static host (GitHub Pages, Netlify, Vercel). No server required.
