# tagusai.com

Website for **Tagus AI**: bilingual (English/Spanish) chatbots and AI tools for local businesses. Built by Manny Del Castillo in Weston, Florida.

- Static site: `index.html` + `favicon.svg`, no build step
- Hosted on Vercel, domain on Cloudflare
- Language toggle remembers the visitor's choice; Spanish-language browsers open in Spanish
- Contact form: set `FORM_ENDPOINT` in `index.html` to a Formspree endpoint to receive messages by email (until then it opens the visitor's email app)
