# Tallied

> **Pakistan's FBR Digital Invoicing platform for tax consultants.**
> Direct PRAL integration on API v1.12. Multi-business dashboard. All 28 FBR sandbox scenarios supported.

🌐 **Website:** https://tallied.pk
📘 **Blog:** https://tallied.pk/blog/
💬 **Support:** support@tallied.pk · WhatsApp +92 314 9444 785

---

## What this repo is

This is the public-resources repository for **Tallied** — a Pakistani SaaS platform built for tax consultants and businesses navigating FBR Digital Invoicing compliance under SRO 709(I)/2025.

You'll find here:

- 📄 [Sample FBR Digital Invoicing JSON payload](./examples/sample-invoice.json) — a working example of the structure FBR expects for a B2B taxable supply
- 📋 [FBR Integration developer guide](https://tallied.hashnode.dev/fbr-digital-invoicing-api-developer-guide) — step-by-step walkthrough for connecting to the PRAL API
- 📚 [Complete FBR Digital Invoicing guide](https://tallied.pk/blog/fbr-digital-invoicing.html) — regulations, deadlines, penalties, 28 sandbox scenarios
- 🆚 [Software comparison](https://tallied.pk/blog/fbr-digital-invoicing-software-pakistan.html) — PRAL direct vs licensed integrators vs managed platforms

## Why Tallied exists

Pakistan's Federal Board of Revenue made digital invoicing mandatory in 2025. Every sales-tax-registered business now has to transmit invoices to FBR in real time via the Digital Invoicing API operated by PRAL (Pakistan Revenue Automation).

For tax consultants managing many client businesses, this creates a multi-tenant operational problem: separate FBR bearer tokens per client, separate sandbox testing, separate compliance audit trails. Tallied solves this with a single multi-business dashboard.

For developers integrating with PRAL directly, see the [developer guide](https://tallied.hashnode.dev/fbr-digital-invoicing-api-developer-guide).

## Quick facts

- **Regulation:** SRO 709(I)/2025 (April 2025)
- **API version:** PRAL Digital Invoicing API v1.12
- **Sandbox scenarios required:** 28 (across 7 categories)
- **Correction window:** 72 hours post-issuance (Sales Tax General Order No. 01 of 2026)
- **Penalty framework:** Section 33, Sales Tax Act 1990

## Contributing

Found a bug in the sample JSON? Have a documentation correction or a real-world FBR integration story worth sharing? Open an issue or PR.

For commercial inquiries about Tallied: support@tallied.pk

## License

MIT — see [LICENSE](./LICENSE).

---

🇵🇰 Built in Peshawar, Pakistan.
