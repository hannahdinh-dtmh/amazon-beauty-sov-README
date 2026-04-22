# Amazon Beauty — Brand Share of Voice Dashboard

A data pipeline and interactive Streamlit dashboard that scrapes Amazon.com search results for beauty & personal care keywords, then analyzes **brand Share of Voice (SOV)**, sponsored vs. organic presence, and pricing patterns across categories.

Built to surface the kind of competitive intelligence that CPG brands and sales teams actually use — which brands dominate Amazon search, which are buying their way to the top, and where organic opportunity exists.

---

## What It Does

- Scrapes the top 40 Amazon search results across **12 keywords** and **4 categories** using ScraperAPI
- Normalizes brand names from messy product titles using regex pattern matching
- Calculates **Share of Voice** on the top 20 results (industry-standard page 1 definition)
- Breaks down **sponsored vs. organic** appearances per brand
- Analyzes **price distributions** by brand, keyword, and category
- Visualizes everything in a 4-tab interactive Streamlit dashboard

---

## Dashboard Tabs

| Tab | What You See |
|---|---|
| **Overview** | SOV bar chart, sponsored vs. organic stacked bar, brand summary table |
| **Brand Deep Dive** | Per-brand SOV, keyword breakdown, sponsored rate |
| **Keyword Explorer** | Pie chart of brand share per keyword, full results table |
| **Price Analysis** | Avg price by brand, box plot by category, price vs. search position scatter |

---

## Key Findings (Sample Data)

- **L'Oréal leads SOV at 7.1%** — present across 7 of 12 keywords with zero paid spend (pure organic breadth)
- **La Roche-Posay appears in 6 keywords** but averages position 14 — present but not prominent
- **Clinique (80% sponsored) and Too Faced (75% sponsored)** are almost entirely paid — not winning organically
- **Skincare commands the highest prices** (avg $20, max $114) vs. Makeup (avg $15)
- **CeraVe punches above its weight** — 3.8% SOV as a single-line skincare brand competing against full-portfolio companies

---

## How Share of Voice Is Calculated

```
SOV % = brand appearances in top 20 results / 20 × 100
```

Top 20 = page 1 only, which matches the industry standard (page 2 traffic is negligible). The scraper collects 40 results to support the price-vs-position analysis, but SOV is always calculated on positions 1–20.

---

## Keywords Tracked

| Category | Keywords |
|---|---|
| Skincare | moisturizer, face serum, sunscreen, eye cream |
| Haircare | shampoo, conditioner, hair mask |
| Makeup | foundation, mascara, lip balm |
| Personal Care | deodorant, body lotion |

