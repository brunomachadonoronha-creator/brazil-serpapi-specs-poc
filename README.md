# 🇧🇷 Brazil High-Value Data Sources — SerpApi Engine Specs & PoC

A curated set of **6 technical specifications** and a **working Python Proof of Concept (PoC)** proposing high-demand Brazilian data engines for [SerpApi](https://serpapi.com).

Built to demonstrate market demand, normalized JSON schemas, and real-world scraping challenges (bot protection, datacenter IP blocks, and legacy session portals) across Latin America's largest digital economy.

---

## 🚀 Proposed Engines

| # | Engine | Domain | Primary B2B / Developer Demand | Key Technical Challenge |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Shopee Brazil** | `shopee.com.br` | E-commerce pricing, brand monitoring, LATAM retail intelligence | SPA rendering, login wall, strict anti-bot |
| 2 | **OLX Brazil** | `olx.com.br` | PropTechs, auto dealerships, real estate appraisals | Cloudflare protection, `__NEXT_DATA__` hydration |
| 3 | **Tabela FIPE** | `veiculos.fipe.org.br` | Insurers, auto-loan banks, fintechs, fleet managers | Sequential POSTs + strict datacenter IP rate limits |
| 4 | **ANVISA / CMED** | `gov.br/anvisa` | Pharmacy chains, HealthTechs, hospital procurement | Slow JS portals + monthly XLS/PDF normalization |
| 5 | **PNCP** | `pncp.gov.br` | B2G suppliers, GovTech SaaS, Law 14.133/2021 compliance | Complex filters, pagination, and document parsing |
| 6 | **INPI** | `busca.inpi.gov.br` | IP law firms, LegalTechs, brand-collision monitoring | Legacy anonymous-session cookie + sequential form POSTs |

---

## ⚡ Run the Proof of Concept (Google Colab)

The notebook [`brazil_serpapi_poc.ipynb`](./brazil_serpapi_poc.ipynb) demonstrates SerpApi-style JSON responses (`search_metadata`, `search_parameters`, and structured payloads) for **Tabela FIPE** (including automatic fallback when datacenter IPs are blocked) and **PNCP** (live public tenders).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brunomachadonoronha-creator/brazil-serpapi-specs-poc/blob/main/brazil_serpapi_poc.ipynb)

---

## 👤 Author

**Bruno Machado Noronha**  
Builder focused on AI agents, GovTech, and Brazilian public/market data APIs.  
- LinkedIn: [Bruno Machado Noronha](https://www.linkedin.com/in/bruno-machado-noronha-57a835bb/)
- GitHub: [@brunomachadonoronha-creator](https://github.com/brunomachadonoronha-creator)
