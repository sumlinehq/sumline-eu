# sumline.eu (temporary)

A temporary one-page website for Sumline ApS: the logo, the company's details and a short recap of what Sumline will
offer. Static files served by GitHub Pages at `www.sumline.eu` (the `CNAME` file); every push to `main` publishes.

The logo, icons and IBM Plex fonts come from the brand kit (`sumlinehq/brandkit`). The fonts are under the SIL Open Font
License (`fonts/LICENSE-IBM-Plex.txt`).

## DNS (one.com)

- `www.sumline.eu`: CNAME `sumlinehq.github.io`. That is the only record this site needs.
- The bare `sumline.eu` is not this site's: it keeps its own A record (today the NUC).

Then tick "Enforce HTTPS" under Settings → Pages once GitHub has issued the certificate.
