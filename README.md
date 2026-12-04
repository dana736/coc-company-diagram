# Cash Out Challenge — Company Diagram Builder

## Deploy
1. Unzip into the root of a NEW private GitHub repository. This is a separate tool; do not overwrite the KPI Builder repository.
2. Connect that repository to Netlify (publish `public`, functions `netlify/functions`, Node 20+). Set `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET_KEY` in Netlify. Add the new Netlify hostname to the Cloudflare Turnstile widget's allowed hostnames. Optional daily limit variables are documented in `.env.example`. No OpenAI key, Google, or database account required.
3. Verify the published site directly, then paste `kajabi-embed.html` into a paid Kajabi lesson, replacing both hostname placeholders. Increase iframe height as needed, or use the included direct-open link if embedded verification fails.

## Member workflow
Choose a business model; customize thirteen process stages, accountable roles, systems, metrics, exception paths and statuses. Complete optional scenario assumptions and human verification. Download the self-contained HTML file, open it in a modern browser, edit the map, export SVG, print/save as PDF (A3 portrait recommended), and save an updated HTML copy. SVG is vector artwork, not a native Lucidchart diagram; the HTML is the editable source. The map uses a fixed thirteen-stage architecture with custom labels and exception branches, not a freeform node editor. The full stage register preserves text that may be shortened in the diagram.

## Test
Run `npm install` and `npm test` using Node 20+. Sample: 1,000 monthly leads, 2% current and 3% target conversion, $500 average sale, 50% margin, 5 hours/week freed, $40/hr, 50% cash realization, $2,000 annual incremental costs, 3x multiple. Expected $60,000 revenue change, $33,200 net earnings change, $99,600 illustrative valuation sensitivity. The scenario is not a guarantee; verify all assumptions and avoid double counting.

## Security
Turnstile is verified server-side. Netlify Blobs maintains best-effort per-IP/global daily counters; they are not atomic hard caps. Kajabi restricts lesson access, not direct access to the Netlify URL. No member data is intentionally stored; only usage counters persist. Avoid customer PII or confidential records. The downloaded document is local and contains the entered company information. No AI API is necessary: the preset library, structured workflow and deterministic calculations run without external model calls.

## Live checks required
Verify Netlify dependency install and function bundling, production Turnstile and Blobs, direct download, Kajabi iframe on desktop/mobile, and browser print/save behavior. Local tests cover domain logic and file generation; they do not establish live service availability.
