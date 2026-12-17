# sumline.eu (temporary)

A temporary one-page website for Sumline ApS: the logo, the company's details and a short recap of what Sumline will
offer. Static files served by GitHub Pages at `sumline.eu` (the `CNAME` file); every push to `main` publishes.

The logo, icons and IBM Plex fonts come from the brand kit (`sumlinehq/brandkit`). The fonts are under the SIL Open Font
License (`fonts/LICENSE-IBM-Plex.txt`).

## DNS (at the registrar)

- `sumline.eu`: A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  (and optionally AAAA `2606:50c0:8000::153` … `8003::153`).
- `www.sumline.eu`: CNAME `sumlinehq.github.io`.

Then tick "Enforce HTTPS" under Settings → Pages once GitHub has issued the certificate.
