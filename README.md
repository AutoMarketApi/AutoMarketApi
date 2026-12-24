<div align="center">

# AutoMarketAPI

**Unified Automotive Market REST API & Native MCP Server**
*8M+ active verified vehicles across 21 countries, 28 automotive portals, and 11 currencies.*

[![Website](https://img.shields.io/badge/Website-automarketapi.com-0A66C2?style=for-the-badge)](https://automarketapi.com)
[![Live Docs](https://img.shields.io/badge/Docs-automarketapi.com%2Fdocs-10B981?style=for-the-badge)](https://automarketapi.com/docs)
[![Swagger / OpenAPI](https://img.shields.io/badge/OpenAPI-Swagger%20UI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://api.automarketapi.com/docs)
[![Free 7-Day Trial](https://img.shields.io/badge/Free%20Trial-7%20Days%20%E2%80%A2%202%2C000%20Req-F59E0B?style=for-the-badge)](https://automarketapi.com/pricing)
[![Hugging Face Datasets](https://img.shields.io/badge/Hugging%20Face-Datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/KTHESAT)
[![Kaggle Datasets](https://img.shields.io/badge/Kaggle-Datasets-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/automarketapicom)

</div>

---

**AutoMarketAPI** unifies live used and new vehicle inventory from **28 automotive portals** across **21 countries** into a single normalized REST API and native **Model Context Protocol (MCP)** endpoint. Built for vehicle valuation engines, automotive marketplaces, dealer pricing intelligence, fleet analytics, and AI agents.

- **8M+ Active Verified Vehicles** updated continuously with lifecycle & price-drop tracking
- **21 Countries & 28 Portals** across Europe, North America, the UK, the Nordics, and Japan
- **11 Native Currencies** (`EUR`, `GBP`, `USD`, `CAD`, `JPY`, `CHF`, `PLN`, `SEK`, `NOK`, `DKK`, `CZK`) with normalized EUR pricing
- **Native MCP Server** at `https://api.automarketapi.com/mcp` for Claude, Cursor, ChatGPT & n8n
- **OpenAPI 3.1 Spec**: [`api.automarketapi.com/openapi.json`](https://api.automarketapi.com/openapi.json)

---

## Official SDKs & Integrations

| Repository | Description | Links |
| :--- | :--- | :--- |
| **MCP Server** | Official Model Context Protocol server for Claude, Cursor, ChatGPT & n8n | [`AutoMarketApi/automarketapi-mcp`](https://github.com/AutoMarketApi/automarketapi-mcp) |
| **Python SDK** | Official Python client, typed models & vehicle valuation examples | [`AutoMarketApi/automarketapi-python`](https://github.com/AutoMarketApi/automarketapi-python) |
| **TypeScript / JS SDK** | Official TypeScript & Node.js SDK for web apps and backends | [`AutoMarketApi/automarketapi-js`](https://github.com/AutoMarketApi/automarketapi-js) |
| **Hugging Face** | Public automotive market research datasets & Parquet samples | [`huggingface.co/KTHESAT`](https://huggingface.co/KTHESAT) |
| **Kaggle** | Clean vehicle pricing & EV market datasets | [`kaggle.com/automarketapicom`](https://www.kaggle.com/automarketapicom) |

---

## Quickstart

Authenticate using either `X-API-Key` or `Authorization: Bearer`.

### REST API (`curl`)

```bash
curl -s "https://api.automarketapi.com/v1/cars/search?make=Porsche&model=911&country=DE&min_year=2020&limit=10" \
  -H "X-API-Key: YOUR_API_KEY"
```

```bash
# Alternative Bearer authentication
curl -s "https://api.automarketapi.com/v1/cars/search?country=DE,AT,CH&fuel=Electric&min_battery_kwh=70&sort=price_asc" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Native MCP Server (`https://api.automarketapi.com/mcp`)

Connect Claude Desktop, Cursor, ChatGPT, or n8n directly to the live AutoMarketAPI MCP endpoint:

```json
{
  "mcpServers": {
    "automarketapi": {
      "url": "https://api.automarketapi.com/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## Key Capabilities

- **Cross-Portal Deduplication (`sources[]`, `source_urls{}`):** Vehicles listed simultaneously across multiple marketplaces are merged into one canonical record with full portal provenance in `sources[]` and direct links in `source_urls{}`.
- **Multi-Currency Normalization:** Query in native currencies across **11 currencies** (`EUR`, `GBP`, `USD`, `CAD`, `JPY`, `CHF`, `PLN`, `SEK`, `NOK`, `DKK`, `CZK`) with `price_original`, `currency`, and normalized `price_eur` side by side.
- **EV Battery & CO2 Telemetry:** Filter and inspect `battery_capacity_kwh`, `charging_capacity_kw`, `co2_g_km`, and `co2_standard` for electric and plug-in hybrid vehicles.
- **GDPR-Safe Private Masking:** Separate `dealer` and `private` inventory via `seller_type`, with personal private-seller identifiers automatically masked for GDPR compliance.
- **Market & Price-Drop Intelligence:** Track `previous_price_eur`, `price_evaluation`, `discount=1` opportunities, `first_seen_at`, `last_verified_at`, `accident_free`, `vat_deductible`, and `hsn_tsn`.
- **Rich Equipment & Trim Filtering:** Filter by `options` (e.g., `panorama`, `hud`, `distronic`), `badges`, `drivetrain`, `power_hp`, `seats`, `body_type`, `age`, and regional groups (`EU`, `NORDICS`).

---

## 21-Country Coverage (28 Portals)

Live counts verified from [`GET /v1/markets`](https://api.automarketapi.com/v1/markets):

| Country | ISO-2 | Currency | Active Vehicles | Active Portals |
| :--- | :---: | :---: | ---: | :--- |
| United States | `US` | `USD` | 2,258,789 | `cars_com`, `mobile.de` |
| Germany | `DE` | `EUR` | 1,966,247 | `mobile.de`, `autoscout`, `autohus.de` |
| United Kingdom | `GB` | `GBP` | 692,000 | `autotrader_uk`, `mobile.de` |
| Japan | `JP` | `JPY` | 510,575 | `carsensor_jp`, `mobile.de` |
| Italy | `IT` | `EUR` | 411,259 | `autoscout`, `mobile.de` |
| Canada | `CA` | `CAD` | 410,750 | `autotrader_ca`, `mobile.de` |
| Spain | `ES` | `EUR` | 285,097 | `coches_es`, `autoscout`, `mobile.de` |
| Switzerland | `CH` | `CHF` | 245,119 | `autolina`, `autoscout`, `mobile.de` |
| Poland | `PL` | `PLN` | 228,749 | `otomoto`, `mobile.de` |
| Netherlands | `NL` | `EUR` | 208,753 | `autoscout`, `mobile.de` |
| Sweden | `SE` | `SEK` | 161,884 | `blocket`, `bytbil`, `bilweb`, `mobile.de` |
| Austria | `AT` | `EUR` | 142,622 | `willhaben_at`, `autoscout`, `mobile.de` |
| Norway | `NO` | `NOK` | 102,149 | `finn`, `autodb`, `bilia`, `drive`, `mobile.de` |
| Finland | `FI` | `EUR` | 90,302 | `nettiauto`, `autotalli`, `saka`, `mobile.de` |
| Belgium | `BE` | `EUR` | 89,126 | `autoscout`, `mobile.de` |
| France | `FR` | `EUR` | 85,065 | `autoscout`, `mobile.de` |
| Czechia | `CZ` | `CZK` | 83,278 | `sauto_cz`, `mobile.de` |
| Denmark | `DK` | `DKK` | 70,833 | `bilbasen`, `bilhandel`, `dba`, `mobile.de` |
| Slovakia | `SK` | `EUR` | 41,290 | `autobazar_sk`, `mobile.de` |
| Portugal | `PT` | `EUR` | 33,159 | `standvirtual_pt`, `mobile.de` |
| Romania | `RO` | `EUR` | 29,247 | `autovit_ro`, `mobile.de` |

---

## Transparent Pricing

Start immediately with a **Free 7-Day Trial** — no setup friction.

| Plan | Price | Monthly / Trial Quota | Rate Limit | Highlights |
| :--- | :---: | :---: | :---: | :--- |
| **Free 7-Day Trial** | **Free** | `2,000 req / 7 days` | `1 req/s` | Full REST API + MCP Server access |
| **Starter** | **€49/mo** | `10,000 req/mo` | `10 req/s` | Production apps, valuation tools & agents |
| **Pro** | **€149/mo** | `60,000 req/mo` | `30 req/s` | Multi-market search, analytics & SaaS |
| **Enterprise** | **€499/mo** | `300,000 req/mo` | `100 req/s` | High-throughput pipelines & dedicated SLAs |

Get your key at **[automarketapi.com/pricing](https://automarketapi.com/pricing)** or inspect endpoints in **[Swagger UI](https://api.automarketapi.com/docs)**.

---

## Support & Enterprise Inquiries

- **Technical Support:** [support@automarketapi.com](mailto:support@automarketapi.com)
- **Enterprise & Custom Data:** [enterprise@automarketapi.com](mailto:enterprise@automarketapi.com)
- **Website & Documentation:** [automarketapi.com](https://automarketapi.com) · [automarketapi.com/docs](https://automarketapi.com/docs)
