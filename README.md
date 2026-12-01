# Palawan Collective — AI Revenue Agents (Marketing Site)

Recreated marketing site for Palawan Collective's AI revenue agents (inbound, outbound, expansion), reverse-engineered from the public 11x.ai marketing layer and rebranded.

## Run locally

No build step. Static HTML + Tailwind via CDN.

```bash
# Python
python -m http.server 8080

# or Node
npx serve .
```

Then open http://localhost:8080

## Pages

- `index.html` — home
- `inbound.html`, `outbound.html`, `expansion.html` — motion landing pages
- `platform.html` — capability groups
- `customers.html` — case studies / proof
- `about.html`, `security.html`, `demo.html` — company, security, demo request

## Docs

- `11x-analysis.md` — reverse engineering report (business model, product suite, IA, tech stack)
- `site-map.md` — full route inventory to recreate

## Notes

- Marketing layer only. Product apps (Alice/Julian equivalents) are auth-gated and not captured.
- Pricing unknown (demo-led). Treat as TBD.