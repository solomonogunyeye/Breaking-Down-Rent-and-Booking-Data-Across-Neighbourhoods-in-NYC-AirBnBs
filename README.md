<p align="center">
  <img src="images/NYC banner.png">
</p>

# NYC Airbnb Analysis

## Project Overview

This project investigates New York City Airbnb listing data to understand rent trends, revenue performance, and housing supply across neighbourhoods. The analysis examines listing revenue potential, availability patterns, room-type distribution, and data-quality issues across NYC neighbourhood groups. The goal is to produce a structured, queryable dataset that supports pricing adjustments, booking-behavior analysis, and supply-demand assessment.

## Project Objectives

1. Identify listings with revenue potential.
2. Analyze availability and revenue per neighbourhood group.
3. Identify missing values and data-quality issues.
4. Compare listing performance across room types and neighbourhoods.

## Business and Analytical Questions

- Which listings have the highest annual revenue potential?
- How does availability vary across neighbourhood groups?
- Which room types generate the most revenue on average?
- How do price and review activity relate across neighbourhoods?
- Which listings have minimum stays under 10 nights?
- Which records contain missing information?

## Dataset Overview

| Detail | Info |
|---|---|
| **Source** | Kaggle |
| **Scope** | Airbnb listings across New York City |
| **Reporting period** | January 2015 – December 2019 |
| **Key columns** | id, name, host_id, host_name, neighbourhood_group, neighbourhood, latitude, longitude, room_type, minimum_nights, number_of_reviews, last_review, reviews_per_month, calculated_host_listing_count, availability_365 |

### Data Sources

| File | Purpose |
|---|---|
| `data/AIRBnB_NYC_2019 CLEANED.csv` | Primary cleaned listing dataset used for all SQL analysis |

### Dataset Dimensions — Verified vs. Documented

The dataset dimensions vary across project documentation:

| Source | Rows | Columns | Notes |
|---|---|---|---|
| **CSV file (verified)** | ~49,056 lines | 16 fields | No header row; count via `wc -l` |
| **Data-Dictionary.md** | 48,894 | 15 columns | Listed as dataset size |
| **README (previous)** | 48,894 | 18 columns | Listed as dataset size |

**Discrepancy:** The verified CSV has 16 fields per row (confirmed by field-level inspection), while the Data-Dictionary documents 15 columns and the previous README states 18. Row counts also differ between documentation (48,894) and the file-level line count (~49,056). These differences have not been reconciled and are reported here as-is rather than selecting a single figure.

## Technology Stack

| Technology | Role |
|---|---|
| **SQL** | Primary analytical tool — data exploration, aggregation, KPI calculation, filtering, and grouping |
| **PostgreSQL** | Database engine used to host and query the `airbnb_listings` table |
| **CSV exports** | Analytical outputs generated from SQL query results |

## Analytical Workflow

**Raw CSV data → SQL table (`airbnb_listings`) → Analytical queries → CSV query outputs**

1. **Data:** The cleaned Airbnb listing dataset (`data/AIRBnB_NYC_2019 CLEANED.csv`) is loaded into a PostgreSQL table named `airbnb_listings`.
2. **SQL Analysis:** 9 SQL queries are executed against the table, covering revenue potential, availability, room-type comparison, price-review relationships, minimum-stay filtering, and missing-value detection.
3. **Analytical Outputs:** Each query produces a corresponding CSV export in `sql-query-answers/`.

## Methodology and Analytical Decisions

### Analytical Decision — Revenue Potential Calculation

**Problem:** Establish which listings generate the most revenue potential across the platform.

**Decision:** Annual revenue potential is calculated as `price × availability_365` (nightly price multiplied by number of available days per year).

**Reasoning:** This provides an availability-based revenue proxy — a theoretical maximum revenue opportunity assuming every available night is booked at the listed price.

**SQL Implementation:** `sql-queries/listings with highest annual revenue potential.sql` and `sql-queries/listings with high potential revenue but low reviews.sql`

**Evidence:** `sql-query-answers/listings with highest annual revenue potential.csv`

**Observed Result:** The highest revenue potential is $3,649,635 (Manhattan, Lower East Side, $9,999/night × 365 days).

**Limitation:** This is a theoretical availability-based proxy, not realised revenue. It does not establish actual occupancy, confirmed bookings, or host profitability, and does not account for operating costs, seasonal demand, or booking constraints.

### Analytical Decision — Missing-Value Treatment

**Problem:** The dataset contains NULL values across multiple fields.

**Decision:** NULL values are retained rather than imputed or filled with placeholder values. Records with missing fields are identified and isolated rather than silently dropped.

**SQL Implementation:** `sql-queries/location with missing information.sql`

**Evidence:** `sql-query-answers/location with missing information.csv` (10,053 records with missing fields)

**Observed Result:** 10,053 records contain at least one NULL value across the examined fields.

**Limitation:** NULLs represent genuine missing data that cannot be resolved from the available source; excluding them would reduce the analytical population without establishing why the values are missing.

### Analytical Decision — Multi-Item Invoice Treatment

Not applicable to this project — invoices are not part of the Airbnb dataset.

## Implementation and Evidence Traceability

| Analytical Question | SQL Query | CSV Output | Key Finding |
|---|---|---|---|
| Highest annual revenue potential | `listings with highest annual revenue potential.sql` | `listings with highest annual revenue potential.csv` (20 rows) | Manhattan Lower East Side listing: $3,649,635 potential |
| Revenue vs. review activity | `listings with high potential revenue but low reviews.sql` | `listings with high potential revenue but low reviews.csv` | High-revenue listings with minimal review activity |
| Minimum stays under 10 nights | `listings with minimum nights less than 10.sql` | `listings with minimum nights less than 10.csv` (41,772 rows) | 41,772 listings have minimum_nights < 10 |
| Missing information | `location with missing information.sql` | `location with missing information.csv` (10,053 rows) | 10,053 records contain NULL values |
| Overpriced vs. review activity | `listings which are overpriced relative to review activity.sql` | `listings which are overpriced relative to review activity.csv` (20 rows) | High-price, low-review neighbourhoods identified |
| Revenue potential by room type | `most profitable rooms on avg.sql` | `most profitable rooms on avg.csv` (3 room types) | Entire home/apt: $27,860.76 avg |
| Revenue potential by neighbourhood group | `neigbourhood group with the most revenue potential.sql` | `neigbourhood group with the most revenue potential.csv` (5 groups) | Manhattan leads at $576,377,570 |
| Availability by neighbourhood group | `neighbourhood groups with lowest availability.sql` | `neighbourhood groups with lowest availability.csv` (5 groups) | Brooklyn lowest at 100.22 avg days |
| Price and reviews by neighbourhood | `neighbourhood with high price and good reviews.sql` | `neighbourhood with high price and good reviews.csv` (20 rows) | Top neighbourhoods by price and review activity |

**Note:** The CSV exports `location with missing information.csv` and `locations with missing information.csv` contain identical content (10,053 rows each) and appear to be duplicate exports of the same query result.

## Results and Analytical Findings

### Revenue Potential

| Neighbourhood Group | Annual Revenue Potential |
|---|---|
| Manhattan | $576,377,570 |
| Brooklyn | $279,755,814 |
| Queens | $86,487,423 |
| Bronx | $16,895,601 |
| Staten Island | $9,066,969 |

### Availability by Neighbourhood Group

| Neighbourhood Group | Average Availability (days/year) |
|---|---|
| Brooklyn | 100.22 |
| Manhattan | 111.98 |
| Queens | 144.45 |
| Bronx | 165.76 |
| Staten Island | 199.68 |

### Revenue Potential by Room Type

| Room Type | Average Annual Revenue Potential |
|---|---|
| Entire home/apt | $27,860.76 |
| Private room | $11,162.97 |
| Shared room | $9,875.87 |

### Key Findings

1. **Revenue concentration:** Manhattan accounts for $576.38M of the total annual revenue potential across neighbourhood groups — substantially more than Brooklyn ($279.76M) and all other groups.
2. **Availability patterns:** Brooklyn and Manhattan have the lowest average availability (~100–112 days/year), while Staten Island has the highest (~200 days/year).
3. **Room-type disparity:** Entire home/apartments generate approximately 2.5× the average annual revenue potential of private rooms ($27,860.76 vs $11,162.97).
4. **High-revenue, low-review listings:** 6,002 listings show high revenue potential but minimal review activity (reviews_per_month < 0.5 or NULL), suggesting overpriced or under-booked inventory.
5. **Short minimum stays:** 41,772 listings have minimum stays under 10 nights.
6. **Missing data:** 10,053 records (approximately 20% of the dataset) contain at least one NULL value.

## Visual Documentation

| Before | After |
|---|---|
| Raw, unstructured listing data with inconsistent formatting | Structured, queryable dataset with cleaned fields and analytical outputs |

The `images/` directory contains:
- `NYC banner.png` — Project banner
- `Screenshot 2026-02-26 101434.png` through `101744.png` — Analytical screenshots documenting query results and data states

All five dashboard/reporting images are preserved in the repository and embedded where relevant.

## Business Implications

- **Revenue concentration in Manhattan:** Manhattan listings dominate revenue potential, suggesting pricing power and demand concentration in central neighbourhoods.
- **Availability as a supply signal:** Low availability in Brooklyn and Manhattan indicates high demand relative to supply; high availability in Staten Island suggests oversupply or lower demand.
- **Room-type opportunity:** Entire home/apartments generate substantially more revenue potential per listing than private or shared rooms.
- **Data-quality caution:** With approximately 20% of records containing NULL values, any analysis should account for missing data rather than assuming complete coverage.
- **Theoretical vs. realised revenue:** The revenue-potential metric is a proxy based on price × availability and should not be interpreted as confirmed earnings without booking and occupancy data.

## Data Integrity and Validation

- **Source-data inspection:** The primary CSV (`data/AIRBnB_NYC_2019 CLEANED.csv`) was inspected at the field level — 16 fields per row confirmed.
- **Missing-value checks:** NULL handling is consistent across queries using `IS NOT NULL` filters; records with missing fields are isolated rather than silently dropped.
- **Date coverage:** The dataset spans January 2015 – December 2019 as documented.
- **Cross-query consistency:** Channel/neighbourhood-group totals reconcile within their respective outputs (e.g., neighbourhood group revenue potential sums across all 5 groups).
- **SQL output verification:** All 9 SQL queries have corresponding CSV exports; row counts align with query LIMIT clauses where applicable (e.g., top-20 revenue potential returns 20 rows).

## Limitations and Analytical Constraints

- **Dataset dimension discrepancy:** The CSV file has 16 fields per row, while the Data-Dictionary documents 15 columns and the previous README states 18. Row counts also differ: CSV line count (~49,056) vs. documented 48,894. These differences have not been reconciled.
- **No header row:** The primary CSV lacks a header row; column positions must be mapped manually using the Data-Dictionary field order.
- **Theoretical revenue metric:** Revenue potential (`price × availability_365`) is an availability-based proxy, not realised revenue or confirmed bookings.
- **Missing data:** Approximately 20% of records contain NULL values; these are retained rather than imputed.
- **Duplicate export:** `location with missing information.csv` and `locations with missing information.csv` contain identical content and appear to be duplicate exports.

## Skills Demonstrated

| Skill Category | Specific Competencies |
|---|---|
| **SQL Analytics** | Aggregation, filtering, grouping, window functions, NULL handling |
| **Data Exploration** | Field-level inspection, dimension verification, data-quality profiling |
| **Revenue Analysis** | Revenue potential calculation, neighbourhood-group comparison |
| **Data Validation** | Missing-value identification, cross-query reconciliation |
| **Business Intelligence** | Revenue concentration analysis, availability pattern assessment |
| **Data Storytelling** | Translating query outputs into business implications |

## Repository Structure

```text
NYC Airbnb Analysis/
│
├── data/
│   └── AIRBnB_NYC_2019 CLEANED.csv    # Primary cleaned listing dataset (16 fields, no header)
│
├── images/
│   ├── NYC banner.png                  # Project banner
│   ├── Screenshot 2026-02-26 101434.png
│   ├── Screenshot 2026-02-26 101545.png
│   ├── Screenshot 2026-02-26 101649.png
│   └── Screenshot 2026-02-26 101744.png
│
├── sql-queries/                        # 9 analytical SQL queries
│   ├── listings which are overpriced relative to review activity.sql
│   ├── listings with high potential revenue but low reviews.sql
│   ├── listings with highest annual revenue potential.sql
│   ├── listings with minimum nights less than 10.sql
│   ├── location with missing information.sql
│   ├── most profitable rooms on avg.sql
│   ├── neigbourhood group with the most revenue potential.sql
│   ├── neighbourhood groups with lowest availability.sql
│   └── neighbourhood with high price and good reviews.sql
│
├── sql-query-answers/                  # 10 corresponding CSV exports
│   ├── listings which are overpriced relative to review activity.csv
│   ├── listings with high potential revenue but low reviews.csv
│   ├── listings with highest annual revenue potential.csv
│   ├── listings with minimum nights less than 10.csv
│   ├── location with missing information.csv
│   ├── locations with missing information.csv   # Duplicate of above
│   ├── most profitable rooms on avg.csv
│   ├── neigbourhood group with the most revenue potential.csv
│   ├── neighbourhood groups with lowest availability.csv
│   └── neighbourhood with high price and good reviews.csv
│
├── Data-Dictionary.md                  # Field-level definitions (15 columns documented)
├── README.md
└── LICENSE                             # MIT License
```

## Reproducibility

**Requirements:** PostgreSQL 15+ with access to load CSV data into a table named `airbnb_listings`.

**To inspect the SQL analysis:**
1. Open any `sql-queries/*.sql` file alongside its matching `sql-query-answers/*.csv` to see the query definition and its result.
2. The primary dataset is `data/AIRBnB_NYC_2019 CLEANED.csv` (16 fields, no header row; column mapping follows the Data-Dictionary field order).

**To reproduce query results:** Load the CSV into PostgreSQL as `airbnb_listings`, then execute each SQL query in `sql-queries/` and compare against the corresponding CSV in `sql-query-answers/`.

## License

The code and documentation in this repository are released under the [MIT License](LICENSE). The dataset is sourced from Kaggle; third-party dataset terms continue to apply and are not altered by this license.