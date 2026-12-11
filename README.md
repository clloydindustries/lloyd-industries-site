# lloyd-industries.com

Public site, hosted on Cloudflare Pages (moved off the Mac mini Dec 10, 2026).

- Site files live in `public/` (Cloudflare Pages "build output directory", no build step).
- `main` = live. Changes go on a branch + pull request; Cloudflare shows a preview link; Chris taps Merge to publish.
- Undo: Cloudflare dashboard → Workers & Pages → lloyd-industries-site → Deployments → older one → Rollback.
- Look and rules: AI Context/lloyd-industries-websites.md. No private data on any page.
