# Woodworking Building Codes, Structural Span Tables & Lumber Mechanics Data

Verified, machine-readable engineering reference datasets covering **66 residential building-code jurisdictions across 5 countries (US, Canada, UK, Australia, New Zealand)**, **61 wood and engineered sheet-goods mechanical profiles**, and **3894 normalized deck joist span entries**.

> **Interactive 3D Workbench:** Need real-time stair stringer geometry, deck footing & joist layouts, Euler-Bernoulli shelf sag modeling, or true 1:1 tiled printable templates? Use **[CutBlueprint](https://cut.cleartoolhub.com)** ([Technical Dossier](https://cleartoolhub.com/workbenches/cutblueprint/)).

## Dataset Inventory

| File | Records | Format | Contents |
| --- | :---: | :---: | --- |
| `data/building-codes.json` / `.csv` | 66 | JSON + CSV | Stair rise/run/throat limits, guard heights, frost depths, design live loads, rafter notch ratios, plus full joist & beam span tables in JSON |
| `data/deck-joist-spans.json` / `.csv` | 3894 | JSON + CSV | Tidy relational table of maximum deck joist spans (feet & meters) by jurisdiction, timber species group, lumber size, and on-center spacing |
| `data/materials.json` / `.csv` | 61 | JSON + CSV | Modulus of Elasticity (MOE in psi & MPa), density, 1-year and 5-year viscoelastic creep factors, actual vs. nominal dimensions, and standard citations |

## Benchmark Preview: Multi-Country Residential Code Limits

| Jurisdiction | Standard | Max Rise (in) | Min Run (in) | Guard Height (in) | Frost Depth (in) |
| --- | --- | --- | --- | --- | --- |
| United States (IRC 2024 Baseline) | 2024 International Residential Code (IRC) — Model Baseline | 7.75 | 10 | 36 | 36 |
| California, USA | 2025 California Residential Code (CCR Title 24, Part 2.5, based on 2024 IRC with California amendments) & Title 24 Part 7 (CWUIC) | 7.75 | 10 | 42 | 12 |
| Minnesota, USA | 2020 Minnesota Residential Code (MN Rules Ch. 1309, adopting 2018 IRC with state amendments) | 7.75 | 10 | 36 | 60 |
| Ontario, Canada | OBC 2024 (O. Reg. 163/24) / SB-7 / NBC 2020 Harmonized | 7.874 | 10.039 | 35.433 | 47.24 |
| British Columbia, Canada | BCBC 2024 (NBC 2020 Base with BC Amendments) | 7.874 | 10.039 | 35.433 | 17.72 |
| United Kingdom (England & Wales) | UK Building Regulations (Approved Document K Stairs/Guarding; Approved Document A / Eurocode 5 Structure) | 8.661 | 8.661 | 35.433 | 17.72 |
| Australia (National Construction Code) | NCC 2022 Volume Two (Housing Provisions Parts 11.2 & 11.3) + AS 1684 / AS 1720.1 | 7.48 | 9.449 | 39.37 | 11.81 |
| New Zealand (NZBC & NZS 3604:2011) | NZBC D1/AS1 & F4/AS1 + NZS 3604:2011 (Timber-Framed Buildings) | 7.48 | 11.024 | 39.37 | 17.72 |

## Benchmark Preview: Wood & Sheet Goods Stiffness (MOE)

| Material | Category | MOE (psi) | MOE (MPa) | Density (lb/ft3) | 1-Yr Creep | Actual Thickness (in) |
| --- | --- | --- | --- | --- | --- | --- |
| Home Depot 3/4" MDF Panel (4x8) | retail_preset | 500,000 | 3,447 | 48 | 1.5 | 0.75 |
| Home Depot 3/4" Birch Plywood (4x8) | retail_preset | 1,400,000 | 9,653 | 42 | 1.25 | 0.71875 |
| IKEA BILLY/LACK & Lowe's 3/4" Melamine Particleboard | retail_preset | 400,000 | 2,758 | 45 | 1.6 | 0.75 |
| Lowe's 3/4" White Melamine Particleboard (4x8) | retail_preset | 320,000 | 2,206 | 45 | 1.6 | 0.75 |
| IKEA BILLY/LACK Particleboard Equivalent (18mm) | retail_preset | 290,000 | 1,999 | 43 | 1.65 | 0.7087 |
| Home Depot 3/4" x 12" x 48" White Melamine Closet Shelf | retail_preset | 250,000 | 1,724 | 44 | 1.65 | 0.75 |
| Lowe's 1x12 Common Eastern White Pine Board | retail_preset | 1,240,000 | 8,549 | 25 | 1.2 | 0.75 |
| Bunnings 18mm Radiata Pine Project Panel (SpecRite) | retail_preset | 1,480,000 | 10,204 | 31 | 1.25 | 0.7087 |
| B&Q 18mm General Purpose MDF Board (2440x1220mm) | retail_preset | 350,000 | 2,413 | 46 | 1.55 | 0.7087 |
| Home Depot 3/4" Edge-Glued Radiata Pine Panel | retail_preset | 1,480,000 | 10,204 | 31 | 1.22 | 0.75 |
| Home Depot 1-1/2" Acacia Butcher Block Countertop | retail_preset | 1,650,000 | 11,376 | 47 | 1.15 | 1.5 |
| Lowe's 1" Butcher Block Hevea (Rubberwood) Panel | retail_preset | 1,340,000 | 9,239 | 40 | 1.18 | 1 |

## Authoritative Sources

- **Solid Wood Mechanics:** USDA Forest Products Laboratory *Wood Handbook* (Tables 4-3a & 5-3a) and AWC NDS 2018/2024 Supplement Tables 4A/4B.
- **Engineered Sheet Goods:** ANSI A208.1 (Particleboard), ANSI A208.2 (MDF), APA PS 1-19 (Structural Plywood), EN 636-2, BS EN 622-5, and AS/NZS 2269.
- **Residential Codes:** ICC IRC 2021/2024 + 52 US residential jurisdictions (50 states, DC & IRC baseline), 10 Canadian provincial codes (OBC/BCBC/ABC/QCC/NSBC/etc.), UK Approved Document K & BS EN 338, Australia NCC 2022 & AS 1684, and New Zealand NZBC D1 & NZS 3604.

## Quick Start

```bash
npm test
```

```python
import pandas as pd
codes = pd.read_csv("data/building-codes.csv")
spans = pd.read_csv("data/deck-joist-spans.csv")
print(spans[(spans["jurisdictionId"] == "us-irc-2024") & (spans["lumberSize"] == "2x8")].head())
```

## Scope & Engineering Disclaimer

This repository publishes **objective, publicly verifiable engineering parameters and code thresholds** for transparent auditing and reuse. Local municipal amendments, county snow loads, seismic zones, and soil bearing conditions always supersede national/state baseline tables. Verify final framing plans with your local building department or licensed structural engineer.

## Report a Code Amendment or Errata

Spot a state/provincial code update or timber spec discrepancy? Open a structured **[Data Correction Issue](https://github.com/cleartoolhub/woodworking-code-and-material-data/issues/new/choose)** with the official code section citation.

---
Maintained by **[ClearToolHub](https://cleartoolhub.com)** | Live Calculator: **[https://cut.cleartoolhub.com](https://cut.cleartoolhub.com)**
