# Reverse Engineering Report: 11x.ai

Source: https://www.11x.ai/ (public marketing site) + linked subdomains alice.11x.ai / julian.11x.ai
Captured: 2026-12-01
Method: web capture + static analysis of page content (Webflow-hosted marketing layer; product apps are separate, auth-gated).

## 1. Business model

11x sells **AI revenue agents** (digital workers) that run three motions for B2B GTM teams:
- **Inbound** — voice + chat agents answer every lead in <60s, qualify like a rep, book/route meetings.
- **Outbound** — researches accounts/contacts, writes personalized multi-channel sequences, manages deliverability.
- **Expansion** — voice agents call the existing customer base to upsell/cross-sell, renew, and catch churn.

Pricing is not public (demo-led, enterprise). Funding: ~$75M (a16z, Benchmark, 20VC, Visionaries, Activant, Quiet Capital, Project A, HubSpot Ventures). Offices: San Francisco + London. Positioning: "AI Growth Company", "the execution layer behind inbound/outbound motions."

Target buyer: revenue leaders (Sales, Marketing, Growth, RevOps) at startups through Fortune 500. Value props: speed-to-lead <60s, coverage 24/7 across time zones/languages (105 languages, 11x channels), headcount substitution ("40 BDRs in a click"), pipeline generation.

## 2. Product suite

| Agent | Surface | Role |
|---|---|---|
| **Julian** (inbound) | julian.11x.ai | Voice + chat lead qualification, speed-to-lead, routing, scheduling, PLG engagement |
| **Alice** (outbound) | alice.11x.ai | Prospecting (400M contacts), research, personalized multi-channel sequences, smart replies, power dialer |

Core capability matrix (from platform page):
- Data & Lead Gen: real-time company/contact DB (400M), live web search + AI prospecting, lead qualification, website visitor tracking/de-anonymization
- Outreach & Workflows: outbound lead gen, multi-channel sequences, sequence builder, smart replies, multi-lingual outreach, consented outbound calling, event registration/follow-up/no-show
- Research & Messaging: deep research, AI personalization, playbooks, knowledge base
- Inbound Handling: AI phone agent, inbound lead qualification, intelligent lead routing
- Analytics & Deliverability: deep analytics, mailbox health, call deliverability + number management
- Integrations: CRM (Salesforce/HubSpot/Pipedrive), Slack, G2, API

## 3. Site architecture (information architecture)

Navigation: Use Cases (Inbound/Outbound/Expansion + 9 plays) → Platform (6 capability groups, ~25 feature pages) → Solutions (Marketing/Sales/Growth/RevOps/Enterprise) → Customers → Company (About/Careers/Blog/Docs).

Key route groups:
- `/` home
- `/inbound`, `/outbound`, `/expansion` (motion landing pages)
- `/platform` + `/platform/{group}/{feature}` (capability pages)
- `/products/alice/*`, `/products/julian/*` (play pages: speed-to-lead, lead-nurture, closed-lost, etc.)
- `/solutions/{marketing,sales,growth,revops,enterprise}`
- `/customers`, `/case-study/{slug}` (15+)
- `/about-us`, `/security`, `/demo`
- `/compare/11x-vs-{artisan,outreach}`, `/guides/*-vs-11x` (SEO comparison pages)
- `/blog`, `/legal/*`
- External: `docs.11x.ai`, `alice.11x.ai`, `julian.11x.ai/login`, `trust.11x.ai`

## 4. Tech stack (observed)

- Marketing site: **Webflow** (cdn.prod.website-files.com, *.webflow.io patterns, Webflow interactions). Static, image-heavy, SEO-optimized.
- Product apps: separate SPA hosts (alice.11x.ai, julian.11x.ai) — likely React/Next behind auth (not inspectable without login).
- Voice AI demo: embedded real-time voice widget (ElevenLabs/Retell-style) on inbound page.
- Integrations: Salesforce, HubSpot, Pipedrive, LinkedIn, G2, Slack, Gmail, Outlook, Google Calendar, API.
- Compliance: SOC 2 Type II, CASA Tier 3, GDPR, CCPA. Infra: AWS (RDS, TLS, AES-256), Vanta trust center (trust.11x.ai).

## 5. Content/messaging patterns

- Hero formula: "{motion} in {time}." + agent value prop + two CTAs (Get a demo / Try Voice AI).
- Proof: case-study carousel with logos + quantified outcomes (pipeline $, reply rate %, meetings, ROI, hours saved).
- Before/after tables comparing "today" vs "with 11x".
- Feature grids with deep links to platform pages.
- Footer: quicklinks, compare (SEO), social, legal, office addresses.

## 6. Recreation plan (open-source, rebranded)

Goal: replicate the same business for the agency (Palawan Collective) with original branding/content.

Phase 1 — Marketing site (this deliverable): static site mirroring IA, rebranded.
Phase 2 — Product: build an "Alice-like" outbound agent + "Julian-like" inbound agent on top of open-source components:
  - Voice: LiveKit / Vapi / Retell open alternatives, or self-hosted Whisper + TTS.
  - LLM: OpenAI/Anthropic via existing provider keys (no new paid subs beyond what's configured).
  - Data: 400M-contact DB → use Apollo/Crustdata/People Data Labs free tiers or scraped; or skip and require user CSV.
  - CRM: HubSpot/Salesforce/Pipedrive connectors.
  - Sequencing + deliverability: Listmonk / Mautic for email, plus mailbox warmup.
  - Knowledge base + RAG: pgvector / Qdrant.
Phase 3 — Ops: SOC2 not required initially; basic TLS + encryption + audit logs.

## 7. Deliverables in this folder

- `11x-analysis.md` — this report
- `index.html` — recreated marketing site (rebranded), single-page, Tailwind via CDN, dark theme.
- `site-map.md` — full route inventory to recreate.

## 8. Gaps / not captured

- Product apps (alice/julian) are auth-gated; feature depth inferred from marketing copy + platform pages.
- Pricing unknown. No public API docs fetched (docs.11x.ai not crawled).
- Voice AI demo not exercised (requires mic + live session).
- Case study detail pages not individually fetched.
- Legal/security deep text not fully captured.
Recreation should treat these as TBD and validate during build.
