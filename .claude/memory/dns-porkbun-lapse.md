---
name: dns-porkbun-lapse
description: josephmyers.dev DNS lives at Porkbun; VPS is 185.126.158.64; domain lapse swapped apex to parking ALIAS; www HTTPS still unfixed
metadata:
  type: project
---

DNS for josephmyers.dev is managed at Porkbun (Cloudflare-backed). VPS/Caddy host is 185.126.158.64.

On 2026-12-15 the site was "down" after the domain lapsed and was renewed: Porkbun had replaced the apex with `ALIAS → pixie.porkbun.com` (parking) plus a `*` CNAME to the same. Fixed by deleting both and adding apex `A → 185.126.158.64`. No redeploy was needed; the VPS was serving fine the whole time. Migadu email records were untouched and still work.

**Why:** if the site looks parked again, check DNS before redeploying.

**How to apply:** Open item: `https://www.josephmyers.dev` fails TLS (Caddy has no cert for www; Caddyfile likely lacks a www block). User declined to fix on 2026-12-15. The `_acme-challenge` TXT records at Porkbun are likely stale leftovers.
