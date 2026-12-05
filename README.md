# leohong.ca

Static personal site for Lichuan Leo Hong. Plain HTML, no build step — ready for GitHub Pages.

## Deploy (GitHub Pages + Cloudflare)

1. Push this folder to a GitHub repo (e.g. `leohong.ca` or `<username>.github.io`).
2. Repo → Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
   The `CNAME` file in the repo root sets the custom domain to `leohong.ca`.
3. Cloudflare DNS for leohong.ca:
   - Apex (`@`): A records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: CNAME → `<username>.github.io`
   - Keep the proxy **off (DNS only)** until GitHub issues the HTTPS certificate, then it can stay DNS-only or be proxied with SSL mode **Full**.
4. In GitHub Pages settings, tick "Enforce HTTPS" once the certificate is issued.

Content rule: verified facts only (see the fact base in MEMORY.md). No inflated metrics.
