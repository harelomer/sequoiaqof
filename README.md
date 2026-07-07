# Sequoia QOF — website

One-page marketing / reach-out site for **Sequoia QOF**, a Bay Area real estate
Qualified Opportunity Fund. Static, single self-contained file (`index.html`) —
no build step, no dependencies.

## Deploy (Cloudflare Pages)

1. Cloudflare → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick this repo (`sequoiaqof-site`). No build command; output directory `/`.
3. Every push to `main` auto-deploys.
4. **Custom domains** → add `sequoiaqof.com`.

## Email

Contact form + footer point to **invest@sequoiaqof.com**. Set up free forwarding
in Cloudflare → **Email → Email Routing** (forward to a personal inbox).

## Edit

Everything is in `index.html`. Change copy/colors there and push — Pages redeploys.
