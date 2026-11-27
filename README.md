# Tunisia's Strategic Import Supply Chain: Power BI Dashboard

A Power BI project analysing where Tunisia sources its strategic imports (wheat, oils, sugar, feed, dairy and medicines), how exposed it is to supplier risk, and whether it pays fair prices compared with the world market.

## Overview

Tunisia relies on imports for food and other essentials: wheat, barley, maize, vegetable oils, sugar, animal feed, milk powder, rice and medicines. This dashboard is built for a **procurement analyst** at the Office des Céréales or the Ministry of Commerce, and answers three questions:

1. **Where** does Tunisia buy these products?
2. **How risky** is that dependence?
3. **Is Tunisia paying a fair price** compared with the world market?

The project ties directly to Tunisia's food-sovereignty and supply-security goals.

## Data Sources

| # | Dataset | Description | Source |
|---|---------|-------------|--------|
| 1 | **Tunisia imports, 2015-2024** | ~1,500 rows, 13 products, ~90 supplier countries. Yearly value (USD, incl. freight and insurance) and weight (kg) per product, supplier and year. | [UN Comtrade](https://comtradeplus.un.org) (Tunisian customs data reported to the UN) |
| 2 | **World commodity prices** | ~1,560 rows of monthly world market prices, Jan 2015 to Oct 2026, for 11 of the 13 products. Used as the price benchmark. | [World Bank Commodity Markets "Pink Sheet"](https://www.worldbank.org/en/research/commodity-markets) |
| 3 | **Dim_Product** | 13 rows: product name, category (cereals, oils, sugar, feed, dairy, health) and matching world price series. | Built by the team |
| 4 | **Dim_Country** | ~95 rows: region, EU member, AfCFTA signatory, Black Sea supplier flag. | Built by the team |
| 5 | **Dim_Date** | Calendar table. | Generated in Power BI |

## Data Model

A **star schema with two fact tables**:

- `Fact_Imports` (yearly): value, weight, product, supplier country, year
- `Fact_WorldPrices` (monthly): benchmark price per product per month

Both facts connect through the shared `Dim_Product` and `Dim_Date` tables, and `Dim_Country` filters `Fact_Imports`. This makes it possible to compare what Tunisia paid with the world price for the same product and year.

```
Dim_Country ──┐
              ├──> Fact_Imports ──┐
Dim_Product ──┼───────────────────┼──> (shared dimensions)
              ├──> Fact_WorldPrices
Dim_Date ─────┘
```

## Questions the Dashboard Answers

- **Black Sea dependence:** how has the Black Sea suppliers' share evolved, including after the war in Ukraine began?
- **Single-supplier risk:** which products rely on one supplier (for example, soybean meal from Argentina)?
- **2022 crisis impact:** how much did import spending and world prices rise?
- **Supplier substitution:** who replaced Ukraine as a supplier of key products?
- **Price fairness:** how does Tunisia's unit price compare with the world price? Most products fall around 1.0-1.2x (normal once freight is included), so outliers need explaining.
- **Outlook:** where is the import bill heading, based on world prices up to October 2026?

## Data Preparation (Power Query)

Real-world data problems handled during cleaning:

- Total rows mixed in with country rows
- Missing weights
- Non-country partners (e.g. "Areas, nes")
- Leading zeros lost from HS codes
- HS product codes changing version over time
- Values reported in different units

**Validation:** the "World" total rows in Comtrade are reconciled against the sum of the country rows.

## Known Limitations

- Tunisia's own import data stops at 2024. Supplier-side 2025 figures are too incomplete to use (Ukraine and Russia did not report).
- Import data is yearly, not monthly.
- 2024 weights are missing for maize and medicines.
- Barley has no world price after 2020.
- Durum wheat uses a proxy price.
- Medicines can only be analysed by value, not by unit price.

Each limitation and the fix applied is documented in the process document.

## Repository Structure

```
.
├── README.md
├── data/
│   ├── raw/            # Original downloads (Comtrade CSVs, World Bank Excel)
│   └── reference/      # Dim_Country.csv, Dim_Product.csv
├── powerbi/
│   └── tunisia_imports.pbix
├── docs/
│   └── process_document.md
└── screenshots/
```

> Adjust this to match your actual folders. Large raw files may be better kept out of Git; if so, add them to `.gitignore` and document where to download them.

## Getting Started

1. Clone the repository.
2. Download the raw data (see [Data Sources](#data-sources)) into `data/raw/`.
3. Open `powerbi/tunisia_imports.pbix` in Power BI Desktop.
4. In Power Query, update the file paths to your local `data/` folders and refresh.

## Tools

- Power BI Desktop (Power Query, DAX)
- Excel / CSV

## Team

- Hiba
- _Add team members here_

## Data Attribution

Trade data: UN Comtrade. Price data: World Bank Commodity Price Data (The Pink Sheet). Please check each provider's terms of use before redistributing the raw files.
