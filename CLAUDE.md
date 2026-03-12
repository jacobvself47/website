# CLAUDE.md — Self Security Services Website

## Project Overview

This is the consulting website for **Self Security Services LLC**, a fractional CISO practice run by Jacob Self (CISSP, CISA, CRISC). The site lives at `selfsecurityservices.com` and is deployed via **Cloudflare Pages** as a static site.

This is NOT a personal portfolio or blog. It is a quiet, professional landing page for warm prospects — someone gets Jacob's name from a VC contact or warm intro, Googles the company, and lands here. The site must immediately answer: **who he helps, what he does, and how to engage him.**

---

## Strategic Context

- Jacob is currently Director of Information Security at Mastery Logistics (day job) while running this practice on the side
- This site is intentionally **separate** from his personal site (`jakeself.dev`) and personal LinkedIn
- It should NOT be linked from his personal social media — it is marketed through warm outreach and VC relationships only
- The tone is **founder-facing**, not developer-facing — speak to seed/Series A founders who are intimidated by compliance, not to engineers

---

## Target Audience

**Primary:** Seed and Series A SaaS founders who need SOC 2 Type II and don't have a full-time CISO

**Secondary:** Growth-stage companies managing ongoing compliance and vendor risk

**AI Niche:** Agentic AI companies facing enterprise buyer security questionnaires

---

## Tech Stack

- **Framework:** Plain HTML + CSS + vanilla JS (no Next.js, no React — this is a static one-pager)
- **Hosting:** Cloudflare Pages
- **Fonts:** Load from Google Fonts or use system fonts — no npm dependencies
- **No build step required** — files deploy directly to Cloudflare Pages

---

## Design Direction

Match and complement the aesthetic of `jakeself.dev`:
- **Dark theme** — near-black background (#0a0a0a or similar)
- **Clean, minimal typography** — professional, not flashy
- **Muted color palette** with a single sharp accent (green works well given the security/compliance context — trust, safety)
- **No stock photos, no hero illustrations** — credibility comes from copy and credentials, not imagery
- Subtle card-based layout for service packages
- Mobile responsive

The site should feel like it was built by someone who takes security seriously — clean, precise, no clutter.

---

## Site Structure

Single HTML file (`index.html`) with the following sections in order:

### 1. Navigation
- Logo/name: "Self Security Services"
- Links: Services | About | Contact
- CTA button: "Book a Call" (links to Calendly — use `#contact` as placeholder)

### 2. Hero
- Headline: **"Fractional CISO for Seed and Series A Companies"**
- Subheadline: *"I help startups get SOC 2 and manage security risk — and unlike most fractional CISOs, I'm also building AI-native security tooling. I understand agentic systems from the inside."*
- Two CTAs: "View Services" (anchor link) + "Book a Call"
- Credentials badge row: CISSP · CISA · CRISC

### 3. Who I Help (3-column cards)
- **Seed / Series A SaaS** — First SOC 2 Type II, building security from scratch
- **Growth-Stage Companies** — Ongoing compliance, vendor risk, continuous SOC 2 surveillance
- **Agentic AI Companies** — Enterprise buyer security questionnaires, AI governance, threat modeling

### 4. Services (3 detailed cards)
Each card: title, tagline, bullet list of deliverables, outcome statement

**SOC 2 Readiness & Audit Support**
- Tagline: *From gap assessment to Type II attestation — including auditor liaison*
- Bullets: Initial gap assessment against SOC 2 Trust Service Criteria, Policy and control documentation buildout, Evidence collection process design and automation guidance, Auditor selection support and relationship management, Point of contact throughout fieldwork and findings remediation
- Outcome: SOC 2 Type II attestation

**Fractional CISO Retainer**
- Tagline: *Ongoing security program ownership for companies without a full-time CISO*
- Bullets: Security questionnaire ownership and response (enterprise sales unblocked), Vendor risk management and third-party assessment, Policy maintenance and annual review, Incident response planning and tabletop exercises, Board / investor-level security reporting, Ongoing SOC 2 surveillance and continuous compliance
- Outcome: A security program that scales with your company

**AI Security & Compliance**
- Tagline: *Purpose-built for companies developing or deploying agentic AI systems*
- Bullets: Threat modeling for agentic AI pipelines and LLM-integrated architectures, SOC 2 scoping for AI service providers, AI Governance program design: data classification, acquisition standards, review processes, Security review for embedded AI features and purchased AI tooling, SBOM analysis and supply chain controls for AI/ML dependencies, Security narrative for enterprise buyer questionnaires and investor diligence
- Outcome: Enterprise-ready security posture for AI companies

### 5. About / Differentiators
- Short bio: 10 years in security compliance and risk management. Auditor background at Crowe (SOC 1, SOC 2, HITRUST, SOX). Practitioner experience building security programs at growth-stage SaaS companies. Active AI builder — building AI-native security tooling, which means I understand agentic systems from the inside.
- 4 differentiator callouts:
  - Auditor background (Crowe) + practitioner experience — rare combination
  - Active AI builder — hands-on engineering in the exact space clients are building in
  - Enterprise AI Governance program experience, directly applicable to agentic AI startups
  - CISSP, CISA, CRISC credentials

### 6. Contact / CTA
- Section headline: "Let's Talk"
- Body: "I take on a small number of engagements at a time. If you're building a SaaS company and need a security partner who can get you to SOC 2 and keep you there — reach out."
- Email: jacob@selfsecurityservices.com
- Calendar booking button (placeholder link)
- Note: No contact form needed — email and calendar link only

### 7. Footer
- "Self Security Services LLC"
- "Jacob Self, CISSP, CISA, CRISC"
- Email link
- Simple copyright line

---

## Copy & Tone Guidelines

- **Speak to founders, not auditors** — avoid jargon like "Trust Service Criteria" in headlines; use it in detail sections where appropriate
- **Outcomes over process** — founders buy results (SOC 2 attestation, enterprise deals unblocked), not hours or methodologies
- **Confident, not salesy** — this is a warm-prospect site, not a cold marketing site
- **No buzzwords** — avoid "leverage," "synergy," "best-in-class," "world-class"
- **First person** — write as Jacob speaking directly: "I help," "I work with," "I've seen"

---

## Key Differentiator to Weave In

Jacob's core differentiator is the **combination** of:
1. Auditor background (he knows what auditors actually look for)
2. Practitioner experience (he's built security programs inside SaaS companies)
3. Active AI builder (he understands agentic systems from the inside)

This combination is rare and resonates specifically with startup founders who are intimidated by the audit process and building AI products. Every section should subtly reinforce this.

---

## What NOT to Include

- No blog or writing section (keep that on jakeself.dev)
- No mention of SecureAudit AI by name (too specific to personal projects)
- No mention of Mastery Logistics or current employer
- No personal LinkedIn link
- No photos (credibility comes from copy and credentials)
- No pricing (handled in private conversations)
- No testimonials section yet (add later once anchor clients are signed)

---

## File Structure

```
/
├── index.html        # Single page — all HTML, CSS, and JS in one file
└── favicon.ico       # Optional — simple shield or "SS" monogram
```

---

## Deployment Notes

- Deploy via **Cloudflare Pages** — connect GitHub repo or use direct upload
- Custom domain: `selfsecurityservices.com` registered via Cloudflare Registrar
- Email: `jacob@selfsecurityservices.com` via Proton Mail + Cloudflare Email Routing
- No environment variables, no API keys, no backend — pure static

---

## Future Additions (don't build yet)

- Testimonials section — once first anchor clients are signed
- Case studies — anonymized, once engagements are complete
- "SOC 2 for Startups" lead magnet PDF download
- Connect personal LinkedIn once Jacob goes full-time on consulting