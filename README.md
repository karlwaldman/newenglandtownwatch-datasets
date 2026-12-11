# New England Town Watch — Open Civic Datasets

Clean, flat, municipality-level public-record datasets covering all **1,528 cities, towns, and plantations across New England** (Connecticut, Massachusetts, Maine, New Hampshire, Rhode Island, and Vermont), compiled for [New England Town Watch](https://newenglandtownwatch.com).

- **Interactive Map & Town Fact Books:** [newenglandtownwatch.com](https://newenglandtownwatch.com)
- **Flagship Analysis & 2-Town Calculator:** [The 2-Mile Electric Cliff: Why Adjacent New England Towns Pay Double for Power](https://newenglandtownwatch.com/guides/the-two-mile-electric-cliff)
- **Full Primary Sources & Methodology:** [newenglandtownwatch.com/sources](https://newenglandtownwatch.com/sources#power-sheds)
- **License:** [CC BY 4.0](LICENSE) (attribution required; underlying federal/state public records remain public domain)

---

## Released Datasets

### 1. New England Power Sheds & Home Heating (`datasets/power-sheds-2025/`)

**File:** [`datasets/power-sheds-2025/new-england-power-sheds-2025.csv`](datasets/power-sheds-2025/new-england-power-sheds-2025.csv) · **1,528 municipalities** · **18 columns** · Frictionless schema in [`datapackage.json`](datasets/power-sheds-2025/datapackage.json)

#### Headline Regional Findings
- **111 Municipal Light Plant (MLP) municipalities** sit immediately beside investor-owned utilities (`24–36¢/kWh`), creating town-line rate cliffs worth **$1,200 to $3,700+/year** per household:
  - **Hudson, MA** (`13.1¢/kWh`, Hudson Light & Power) vs. adjacent **Marlborough, MA** (`33.7¢/kWh`, National Grid) — **$2,060/yr** at 10,000 kWh/yr.
  - **Shrewsbury, MA** (`15.5¢/kWh`, SELCO) vs. adjacent **Worcester, MA** (`33.7¢/kWh`, National Grid) — **$1,820/yr**.
  - **Wallingford, CT** (`17.8¢/kWh`, Wallingford Electric Division) vs. adjacent **North Haven & Hamden, CT** (`35.4¢/kWh`, United Illuminating) — **$1,760/yr**.
  - **Kennebunk, ME** (`13.5¢/kWh`, Kennebunk Light & Power) vs. **Kittery, ME** (`27.4¢/kWh`, CMP) — **$1,390/yr**.
- **65% of New England municipalities** have under 5% piped natural gas for home heating once outside the six interstate pipeline corridors.
- **89 municipalities in Northern and Eastern Maine** (`NMISA`) have no direct high-voltage tie to ISO New England and operate synchronized to New Brunswick, Canada.

#### Data Dictionary

| Column | Type | Description |
| :--- | :--- | :--- |
| `state` | string | Two-letter state code (`CT`, `MA`, `ME`, `NH`, `RI`, `VT`) |
| `town` | string | Official city, town, or plantation name |
| `county` | string | County or planning region name |
| `key` | string | Canonical URL slug (`{state}/{slug}`, e.g. `ma/hudson`) |
| `electric_utility` | string | Primary electric distribution utility (state agency rosters) |
| `ownership` | string | `iou`, `municipal`, or `coop` |
| `has_municipal_light_plant` | string | `yes` or `no` |
| `cents_per_kwh` | number | Average residential bundled rate in ¢/kWh (EIA-861/861S) |
| `rate_year` | integer | `2025` (or `2024` final fallback for Eversource NSTAR Electric MA; see note below) |
| `rate_basis` | string | `residential-bundled` (EIA-861) or `all-sector-861s` (small municipal EIA-861S) |
| `grid` | string | Balancing authority: `ISO-NE` or `NMISA` (New Brunswick / Canada) |
| `load_zone` | string | Wholesale load zone (`NEMA`, `WCMA`, `SEMA`, `CT`, `NH`, `RI`, `VT`, `ME`, `NMISA`) |
| `occupied_housing_units` | integer | Occupied housing units (Census ACS 2020–2024 Table B25040) |
| `piped_gas_pct` | number | % of occupied units heating with utility piped natural gas |
| `fuel_oil_pct` | number | % of occupied units heating with fuel oil or kerosene |
| `propane_pct` | number | % of occupied units heating with bottled/tank/LP gas |
| `electric_heat_pct` | number | % of occupied units heating primarily with electricity |
| `wood_pct` | number | % of occupied units heating primarily with wood |

> **Methodology note (Eversource NSTAR Electric, MA):** In EIA-861 2025 early-release Part A, NSTAR Electric's bundled residential revenue/kWh (`21.5¢`) sat within `1.4¢` of its own Part C delivery-only figure (`20.1¢`), indicating a supply-revenue reporting anomaly. This dataset substitutes NSTAR Electric's 2024 EIA-861 final residential bundled rate (`29.9¢/kWh`) and explicitly marks `rate_year = 2024`. Missing values are blank (`null`), never `0`.

---

## Primary Sources

- **Electric utility territories (100% of 1,528 towns):** MassGIS / MA DPU (Oct 2025), NH DOE Utilities by City/Town, VT VCGI Electric Utility Service Areas, ME PUC Electric Utility Territory Rosters, CT PURA & RI PUC statutory rosters.
- **Electricity rates (99.8% coverage):** U.S. Energy Information Administration Form EIA-861 & Form EIA-861S (`2025` + `2024` final fallback).
- **Home heating fuel (99.7% coverage):** U.S. Census Bureau American Community Survey 2020–2024 5-Year Estimates, Table B25040 (House Heating Fuel).

---

## Quick Start (Python)

```python
import pandas as pd

url = "https://raw.githubusercontent.com/karlwaldman/newenglandtownwatch-datasets/main/datasets/power-sheds-2025/new-england-power-sheds-2025.csv"
df = pd.read_csv(url)

# Compare median municipal light plant rate vs. investor-owned utility rate by state
print(df.groupby(["state", "ownership"])["cents_per_kwh"].median().unstack())
```

---

## Suggested Citation

> New England Town Watch (2026). *New England Power Sheds & Home Heating Dataset (2025)* [Data set]. Available at https://newenglandtownwatch.com/guides/the-two-mile-electric-cliff. Primary sources: U.S. EIA Form EIA-861 (2025/2024), U.S. Census Bureau ACS 2020–2024 Table B25040, and New England state PUC/DPU utility rosters.

Found a split-utility border town or rate correction? Open an issue here or submit a note at [newenglandtownwatch.com/contact](https://newenglandtownwatch.com/contact).
