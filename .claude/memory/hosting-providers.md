---
name: hosting-providers
description: Which vendor does what for josephmyers.dev — Cloudnium (VPS host), Porkbun (registrar/DNS), Migadu (email)
metadata:
  type: reference
---

- **Hosting:** Cloudnium LLC, $7/mo VPS (Dallas, AS25846). QEMU/KVM guest, IP 185.126.158.64 (IP is leased via IPXO, so whois shows IPXO, not Cloudnium). Caddy serves `/var/www/dotdevresume/`; deploy is `rsync -avz dist/ root@josephmyers.dev:/var/www/dotdevresume/`.
- **Domain registrar + DNS:** Porkbun. See [[dns-porkbun-lapse]].
- **Email:** Migadu (MX/DKIM records live at Porkbun DNS).
