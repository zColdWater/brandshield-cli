# BrandShield v6.5 — Free 78-TLD Instant Domain, Real Aftermarket, Typosquatting & USPTO Trademark Auditor

**Check startup & product name availability in under 1 second across 78+ TLDs via public Anycast DNS & authoritative IANA RDAP (zero domain front-running), live 17-rule DNS NS aftermarket detection, 28-variant DNSTwist typosquatting & lookalike phishing scanner, USPTO Class 009/042 federal trademarks, iOS/Android app stores, and GitHub/npm/PyPI/X handles — online at [brand.shipbastion.com](https://brand.shipbastion.com), via zero-dependency `npx`, or in CI via `zColdWater/brandshield-cli@v1`.**

[![BrandShield Live Web App](https://img.shields.io/badge/BrandShield-Web%20App-10b981.svg)](https://brand.shipbastion.com)
[![ShipBastion Security](https://img.shields.io/badge/VibeShield-Live%20Security%20Audit-0ea5e9.svg)](https://shipbastion.com)
[![InboxShield DNS](https://img.shields.io/badge/InboxShield-SPF%2FDKIM%2FDMARC-6366f1.svg)](https://inbox.shipbastion.com)
[![CiteReady AI SEO](https://img.shields.io/badge/CiteReady-AI%20Search%20Audit-f59e0b.svg)](https://cite.shipbastion.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-success.svg)](./package.json)
[![GitHub Action](https://img.shields.io/badge/GitHub%20Action-v1-2088FF.svg?logo=githubactions&logoColor=white)](./action.yml)

<!-- shipbastion-hero:start -->
<p align="center">
  <a href="https://brand.shipbastion.com/">
    <img src="./assets/shipbastion-brandshield-preview.png" alt="ShipBastion BrandShield — 78-TLD Domain Availability & USPTO Trademark Clearance" width="100%" />
  </a>
</p>

*Live domain & trademark clearance tool at [brand.shipbastion.com](https://brand.shipbastion.com/) — read-only RDAP/DNS queries, zero domain front-running.*
<!-- shipbastion-hero:end -->

### Live Tools & Interactive Benchmarks

- **Online Web App (78+ TLDs, Real NS Aftermarket, USPTO, 50-Brand CSV):** [https://brand.shipbastion.com](https://brand.shipbastion.com)
- **Typosquatting & Lookalike Domain Shield (28 DNSTwist Variants + RDAP/MX):** [Live `/typos` App](https://brand.shipbastion.com/typos) · [Interactive Static Scanner](https://zcoldwater.github.io/brandshield-cli/typosquatting-udrp-checker.html)
- **78-TLD Cross-Registrar Reference Matrix (Cloudflare, Porkbun, Namecheap, GoDaddy):** [https://brand.shipbastion.com/tlds](https://brand.shipbastion.com/tlds)
- **AI Brand Namer (60 Ideas + Live `.com`/`.ai`/`.io` RDAP):** [https://brand.shipbastion.com/namer](https://brand.shipbastion.com/namer)
- **Startup Domain Renewal & 5-Year TLD Cost Calculator:** [Interactive Calculator](https://zcoldwater.github.io/brandshield-cli/domain-renewal-5yr-calculator.html)
- **Live Domain Hack & Prefix/Suffix Brand Generator (185+ IANA TLDs):** [Interactive Generator](https://zcoldwater.github.io/brandshield-cli/domain-hack-generator.html)
- **2026 Top 100 AI Startups TLD Benchmark (`.ai` 41% vs `.com` 40% & Aftermarket Study):** [Interactive Report](https://zcoldwater.github.io/brandshield-cli/ai-startup-tld-benchmark-2026.html) · [Raw JSON Dataset (N=100)](https://zcoldwater.github.io/brandshield-cli/ai-startup-tld-benchmark-2026.json)
- **Architecture Comparisons:** [InstantDomainSearch vs. BrandShield](https://zcoldwater.github.io/launch-audit-reports/compare/instantdomainsearch-vs-brandshield.html) · [vs. Namecheap, Namechk & USPTO](https://zcoldwater.github.io/brandshield-cli/compare.html)

---

## Zero-Dependency Terminal CLI & Live JSON API

Run a live RDAP + handle + App Store + USPTO brand clearance check directly from your terminal with zero npm dependencies (Node.js 18+), or query the live read-only JSON endpoint directly:

```bash
# Instant colored terminal report (domains, handles, App Store, USPTO)
npx -y github:zColdWater/brandshield-cli check Lumora

# Custom domain extensions & GitHub Actions Markdown CI gate (exits code 2 if score < 70)
npx -y github:zColdWater/brandshield-cli check Lumora --tlds com,io,ai,dev,app,co --markdown --min-score 70 --fail-on-trademark

# Direct live JSON API (78+ TLDs, handles, USPTO) & 28-variant typosquatting JSON API
curl -fsSL "https://brand.shipbastion.com/api/free-check?name=Lumora"
curl -fsSL "https://brand.shipbastion.com/api/typos?q=Lumora"
```

---

## Key Capabilities

1. **78+ TLDs in Under 1 Second + Direct IANA RDAP (Zero Front-Running):** Queries public Anycast DNS (`1.1.1.1`/`8.8.8.8`) and official registry RDAP servers directly (`verisign`, `identitydigital`, `registry.google`, `pir.org`) in read-only mode — never logs, caches, or front-runs searched startup names.
2. **Real Authoritative DNS NS Aftermarket Detection:** Detects active broker parking nameservers (`afternic.com`, `sedoparking.com`, `dan.com`, `atom.com`, `bodis.com`, `spaceship.net`) so you immediately see which taken domains are listed for sale across registrars and marketplaces.
3. **28-Variant DNSTwist Typosquatting & Lookalike Shield (`/typos`):** Scans homoglyphs, keyboard typos, omitted/doubled letters, and phishing prefixes with live RDAP registration dates, MX phishing-readiness detection, and 1-click CSV export.
4. **USPTO Class 009/042 Trademark + App Store Screening in One Screen:** Surfaces live federal word marks with serial/registration numbers and software Nice Classes alongside Apple App Store, Google Play, GitHub, npm, PyPI, and X handles.
5. **Batch & Export Support:** Supports multi-candidate screening, UTF-8 CSV export, and printable PDF clearance reports.

---

## GitHub Action (`uses: zColdWater/brandshield-cli@v1`)

Automate brand & trademark clearance checks directly inside GitHub Actions with Job Summaries and CI exit gates:

```yaml
name: Brand Name Clearance
on:
  workflow_dispatch:
    inputs:
      name:
        description: "Candidate startup or package name"
        required: true
        default: "Lumora"

jobs:
  brand-check:
    runs-on: ubuntu-latest
    steps:
      - name: Run BrandShield Clearance Check
        id: brand
        uses: zColdWater/brandshield-cli@v1
        with:
          name: ${{ github.event.inputs.name }}
          tlds: "com,io,ai,co,app,dev"
          min-score: "70"
          fail-on-trademark: "true"
          post-summary: "true"
```

---

## Companion Open-Source Repositories & Live Tools

| App | What It Audits Live in `<2s` | Web App | Open-Source Repo |
| :--- | :--- | :--- | :--- |
| **BrandShield v6.5** | 78+ TLD instant RDAP, real NS aftermarket, `/typos` lookalikes, USPTO Class 009/042 & 60-idea Namer | [brand.shipbastion.com](https://brand.shipbastion.com) | [zColdWater/brandshield-cli](https://github.com/zColdWater/brandshield-cli) |
| **VibeShield v7.0** | JS bundle secrets (38+ rules), 10/10 security headers & read-only Supabase RLS probe | [shipbastion.com](https://shipbastion.com) | [zColdWater/vibeshield-cli](https://github.com/zColdWater/vibeshield-cli) |
| **InboxShield v7.2** | Recursive SPF `<=10` flattener, 24-selector DKIM, DMARC, MX & 5 DNSBLs | [inbox.shipbastion.com](https://inbox.shipbastion.com) | [zColdWater/inboxshield-cli](https://github.com/zColdWater/inboxshield-cli) |
| **CiteReady v7.0** | 10 global & China AI search bots, Schema.org Entity Graph & `/llms.txt` compiler | [cite.shipbastion.com](https://cite.shipbastion.com) | [zColdWater/citeready-cli](https://github.com/zColdWater/citeready-cli) |

## Privacy & Legal Notice

- **Read-only guarantee:** BrandShield never registers, reserves, caches, logs, or resells any name, domain, or handle you check.
- **Not legal advice:** Preliminary public USPTO trademark screening helps eliminate obvious collisions early and is not formal legal counsel from a trademark attorney.
- **Support:** ShipBastion · OmniForge Studio — `agentarenastudio@proton.me` · [@agentarenastudi](https://x.com/agentarenastudi) · [Support Portal](https://api.shipbastion.com/support)

## License

MIT © ShipBastion · OmniForge Studio
