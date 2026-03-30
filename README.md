# Armed by Design
### Visualizing the Financial Architecture of Modern Conflict

**Course:** Data Visualization — Cal State LA  
**Dataset coverage:** 1949–2026  
**Final deliverable:** Tableau Story dashboard

---

## Project Overview

This project traces the pipeline from defense spending to arms transfers to on-the-ground violence across the Middle East, culminating in the 2026 US-Israel military campaign against Iran. The central argument is that the current conflict did not emerge suddenly — it is the product of decades of documented military investment, weapons flows, and escalating political violence that only becomes visible when examined as a system.

The visualization is built around three questions:
1. **Who spent how much, and when?** (SIPRI Military Expenditure)
2. **Where did the weapons go?** (SIPRI Arms Transfers)
3. **What did it produce on the ground?** (GTD + ACLED)

---

## Data Sources

| Source | Coverage | Access                                                                   |
|---|---|--------------------------------------------------------------------------|
| SIPRI Military Expenditure Database | 1949–2024 | [sipri.org](https://www.sipri.org/databases/milex) |
| SIPRI Arms Transfers Database | 1950–2025 | [armstransfers.sipri.org](https://armstransfers.sipri.org) |
| Global Terrorism Database (GTD) | 1970–2021 | [start.umd.edu/gtd](https://www.start.umd.edu/gtd) |
| ACLED | 2014–March 2026 | [acleddata.com](https://acleddata.com) |

---

## Repository Structure

```
armed_by_design/
│
├── raw/                                        # Original unmodified source files
│   ├── SIPRI-Milex-data-1949-2024_2.xlsx
│   ├── globalterrorismdb_0522dist.xlsx
│   ├── gtd_21jan-june_1222dist.xlsx
│   ├── arms_transfer_recipient.csv
│   ├── arms_transfer_supplier.csv
│   └── Middle-East_aggregated_data_up_to_week_of-2026-03-14.xlsx
│
├── processed/                                  # Cleaned outputs ready for Tableau
│   ├── milex_middle_east.csv
│   ├── milex_full.csv
│   ├── gtd_me_clean.csv
│   ├── gtd_me_annual.csv
│   ├── sipri_at_clean.csv
│   ├── sipri_at_annual_flows.csv
│   ├── sipri_at_iran_proxy_flows.csv
│   ├── acled_me_clean.csv
│   ├── acled_me_annual.csv
│   └── acled_me_violent_core.csv
│
└── README.md
```

---

## Processed Files — Description & Tableau Usage

### SIPRI Military Expenditure

**`milex_middle_east.csv`**  
Military spending for Middle East countries plus key global actors (US, Russia, China), 1949–2024. Primary file for Tableau.

| Column | Description |
|---|---|
| `country` | Country name |
| `year` | Calendar year |
| `spending_const_usd_m` | Spending in constant 2023 USD millions |
| `spending_curr_usd_m` | Spending in current USD millions |
| `spending_pct_gdp` | Military spending as % of GDP |
| `spending_per_capita_usd` | Per capita spending in USD |
| `is_middle_east` | Boolean — country is in ME scope |
| `is_key_actor` | Boolean — US, Russia, China, Israel, Iran, Saudi Arabia |

**Tableau use:** Line chart, year on X axis, `spending_const_usd_m` on Y, one line per country. Secondary view using `spending_pct_gdp`.

---

**`milex_full.csv`**  
Same schema as above but all 174 countries globally. Use for global context comparisons only.

---

### SIPRI Arms Transfers

**`sipri_at_annual_flows.csv`**  
Aggregated arms transfer flows by supplier, recipient, year, and weapon category.

| Column | Description |
|---|---|
| `supplier` | Supplying country |
| `recipient` | Receiving country or actor |
| `year` | Delivery year |
| `weapon_category` | Aircraft, Missiles, Artillery, etc. |
| `total_tiv` | Total SIPRI TIV delivered (millions) |
| `num_deals` | Number of unique deals |
| `is_proxy_flow` | True if Iran supplying a non-state proxy |

**Tableau use:** Sankey diagram or flow map. Supplier → Recipient sized by `total_tiv`.

---

**`sipri_at_iran_proxy_flows.csv`**  
Subset of transfers where Iran is the supplier and the recipient is a non-state proxy (Hezbollah, Houthis, etc.). Use to highlight Iran's proxy network specifically.

---

**`sipri_at_clean.csv`**  
Full row-level transfer data after cleaning. One row per delivery year per deal. Use for detailed drill-down or weapon category breakdowns.

---

### Global Terrorism Database (GTD)

**`gtd_me_annual.csv`**  
Terrorism incidents aggregated by country and year, 1970–2021. Primary file for time series.

| Column | Description |
|---|---|
| `year` | Year of incident |
| `country` | Country where incident occurred |
| `incidents` | Total incident count |
| `killed` | Total fatalities |
| `wounded` | Total wounded |
| `successful` | Count of successful attacks |

**Tableau use:** Line chart overlaid on Milex spending to show correlation between military investment and terrorism incidence.

---

**`gtd_me_clean.csv`**  
Row-level incident data with lat/long, attack type, group name, and casualties. Use for the map view showing incident locations over time.

---

### ACLED

**`acled_me_annual.csv`**  
Conflict events aggregated by country, year, and event type, 2014–2026. Picks up where GTD ends.

| Column | Description |
|---|---|
| `year` | Year |
| `country` | Country |
| `event_type` | Battles, Protests, Explosions/Remote violence, etc. |
| `num_events` | Total event count |
| `fatalities` | Total fatalities |

**Tableau use:** Continuation of the GTD time series. Filter to violent event types for conflict intensity view.

---

**`acled_me_violent_core.csv`**  
Violent events only (Battles, Explosions, Violence against civilians) for Iran, Iraq, Syria, Lebanon, Yemen, Israel, Palestine. Use for the present-day conflict intensity map showing the situation up to March 2026.

---

## Tableau Story Structure

| Dashboard | Primary File | Visualization |
|---|---|---|
| 1. The Money | `milex_middle_east.csv` | Line chart — spending over time by country |
| 2. The Weapons | `sipri_at_annual_flows.csv` | Sankey / flow map — arms into the Middle East |
| 3. Iran's Proxy Network | `sipri_at_iran_proxy_flows.csv` | Flow diagram — Iran to Hezbollah, Houthis, etc. |
| 4. The Violence (historical) | `gtd_me_annual.csv` + `gtd_me_clean.csv` | Time series + map — terrorism 1970–2021 |
| 5. The Violence (present) | `acled_me_violent_core.csv` | Animated map — active conflict to March 2026 |