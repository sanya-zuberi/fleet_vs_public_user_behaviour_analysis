# # Fleet vs Public User Behaviour Analysis

Comparing the charging habits of fleet, public, taxi and delivery users, and finding which groups drive demand and revenue, to guide fleet partnership decisions.

## The Question

Do fleet, taxi, delivery and public users charge differently, and which of them drive demand and revenue? This project compares the four user types on how often they charge, how much energy they take, what they spend, when and where they charge and how much revenue they bring. It tests every comparison formally, checks whether a customer keeps one user type, finds which customers actually drive revenue, and works out what a partnership discount would cost. Station numbers grew from 8 to 33 over the period, so frequency is measured as sessions per station per day, not raw session counts.

## Repo Structure

```
├── notebooks/        → full analysis notebook
├── output/           → CSV outputs and chart images
├── dashboard/        → Power BI .pbix file + page screenshots
├── slides/           → presentation deck
└── documentation/    → project documentation and insight summary
```

## Data

The source is the EV charging dataset: `stations` (33 stations in 9 regions) and `sessions` (294,024 sessions from 8,000 customers, January 2022 to December 2024). Every session carries a user type (fleet, public, taxi or delivery). The raw file is not included in this repo. It is hosted as a Kaggle Dataset: https://www.kaggle.com/datasets/sanyazuberi/ev-charging-raw-dataset.

There are no missing values in user type, customer, energy or cost, and total cost equals price per kWh times energy for every session. Total revenue is 8,171,100 in the dataset's price units. 2024 (revenue 4,554,554) is the base year for the partnership what-if, because it is the latest full year.

Output files (in `output/`):
- `segmented_usage.csv`: the segmented usage dataset, 1,512 rows, one per user type, year, region, charger type, weekday or weekend, and tier, with sessions, customers, energy, revenue and averages
- `user_type_summary.csv`: one row per user type with sessions, energy, revenue, averages, sessions per station per day and shares of sessions, energy and revenue
- `customer_segments.csv`: one row per customer with sessions, energy, revenue, stations used, number of user types used and usage segment
- `customer_segment_summary.csv`: customers, sessions and revenue by light, regular and heavy segment
- `customer_concentration_curve.csv`: cumulative share of revenue against cumulative share of customers
- `revenue_by_year_user_type.csv`: revenue and revenue share by user type and year
- `hourly_profile_by_user_type.csv` and `weekday_profile_by_user_type.csv`: share of each group's sessions by hour and by day of week
- `tier_mix_by_user_type.csv`, `charger_mix_by_user_type.csv` and `region_mix_by_user_type.csv`: where and when each group charges
- `statistical_tests.csv`: p-value of each test comparing the user types
- `partnership_whatif.csv`: revenue given up and break-even volume for 5%, 10% and 15% discounts
- `kpi_summary.json`: headline figures
- `figures/`: the 8 charts saved by the notebook

## How the Analysis Was Done

- **User type.** The label on each session. A check shows it is not a fixed property of a customer (see Key Findings), so every comparison between user types is made on sessions.
- **Sessions per station per day.** A group's sessions divided by station-days (the number of stations open each day, added up over all days). A station counts as open from its first session.
- **Revenue contribution.** A group's total cost divided by the total cost of all sessions. It is compared with the group's share of sessions and energy.
- **Peak, shoulder and off-peak hours.** The same tiers as the pricing project. Peak is 09:00 to 16:59, off-peak is 21:00 to 05:59, and the rest is shoulder.
- **Premium window.** The hours 16:00 to 20:59, when the price per kWh is about 10% higher.
- **Statistical tests.** Chi-square tests check whether the mix of charger type, payment method, region, hour, weekday, tier and year differs by user type. Kruskal-Wallis tests check whether energy, spend, session length and price per kWh differ by user type. With 11 tests, about 0.6 would be expected to come out significant by chance alone.
- **Customer usage segments.** Customers grouped by total sessions over the three years: light (1 to 9), regular (10 to 24) and heavy (25 or more).
- **Revenue concentration.** Customers ranked by revenue, with the cumulative share of revenue at the top 1%, 5%, 10% and 20%.
- **Partnership what-if.** Using 2024 sessions, the revenue given up by a discount of 5%, 10% or 15% if volume does not change, for two possible partner groups: fleet-labelled sessions and heavy customers. The break-even volume is the extra sessions needed to leave revenue unchanged, which is the discount divided by one minus the discount.

## Key Findings

- **The four user types behave the same.** Each holds 24.9% to 25.1% of sessions, energy and revenue, and the shares stay between 24.7% and 25.2% in each of the three years. None of the 11 statistical tests finds a difference at the 5% level.
- **A customer is not tied to one user type.** 73.1% of customers appear under all four user types, and 25.0% appear under one (those with very few sessions). Of the 5,949 customers with 10 or more sessions, 97.8% appear under all four. User type describes the session, not the customer, so a fleet-versus-public comparison by customer is not possible.
- **No group charges more often.** Sessions per station per day are 3.45 to 3.48 for every group, and a test of an equal four-way split gives p = 0.44.
- **Energy depends on the charger, not the user.** Every group takes about 47 kWh per session (median 43.4 kWh). Sessions deliver about 33.0 kWh at 50 kW chargers, 49.0 kWh at 150 kW and 75.5 to 75.6 kWh at 300 kW for every group.
- **There is no fleet discount or public premium.** Every group pays the same price per kWh in each year: 0.512 in 2022, 0.639 in 2023 and 0.588 in 2024. Spend per session is 27.76 to 27.84 and sessions last about 35.1 minutes for every group.
- **Timing, chargers and places are the same.** Every group puts 61.6% to 62.1% of its sessions in peak hours and 9.9% to 10.2% off-peak. The largest gap between any two groups in any hour is 0.28 percentage points. Every group does 46.4% to 46.7% of its sessions on 50 kW chargers, and the largest regional gap is 0.63 percentage points.
- **Fleet, taxi and delivery vehicles do not charge off-peak more than public users,** so none of them is naturally placed to benefit from off-peak prices.
- **Revenue is concentrated by usage, not by user type.** The 2,311 heavy customers (28.9% of customers) make 77.3% of revenue. The top 1% of customers earn 7.7% of revenue, the top 10% earn 46.5% and the top 20% earn 66.2%. Inside the heavy segment each user type makes 24.9% to 25.1% of sessions.

## Comparison by User Type

| User type | Sessions | Sessions per station per day | Energy per session (kWh) | Spend per session | Revenue | Share of revenue |
|---|---|---|---|---|---|---|
| Fleet | 73,696 | 3.48 | 47.0 | 27.84 | 2,051,679 | 25.1% |
| Public | 73,754 | 3.48 | 47.0 | 27.80 | 2,050,618 | 25.1% |
| Taxi | 73,235 | 3.45 | 46.9 | 27.76 | 2,032,796 | 24.9% |
| Delivery | 73,339 | 3.46 | 46.9 | 27.76 | 2,036,007 | 24.9% |

## Customer Segments

| Customer segment | Customers | Share of customers | Share of sessions | Share of revenue |
|---|---|---|---|---|
| Light (1 to 9 sessions) | 2,051 | 25.6% | 0.8% | 0.8% |
| Regular (10 to 24) | 3,638 | 45.5% | 22.0% | 21.9% |
| Heavy (25 or more) | 2,311 | 28.9% | 77.2% | 77.3% |

## Partnership What-If

Based on 2024 sessions. The 41,848 fleet-labelled sessions made 1,141,229 in revenue, and the 130,243 sessions of heavy customers made 3,548,001, out of a total of 4,554,554.

| Discount | Revenue given up: fleet-labelled sessions | Revenue given up: heavy customers | Extra volume needed to break even |
|---|---|---|---|
| 5% | 57,062 (1.3% of total) | 177,400 (3.9% of total) | 5.3% |
| 10% | 114,123 (2.5% of total) | 354,800 (7.8% of total) | 11.1% |
| 15% | 171,184 (3.8% of total) | 532,200 (11.7% of total) | 17.6% |

The break-even volume depends only on the discount, but a discount on heavy customers costs about three times as much, because they make 78% of 2024 revenue. The data shows no response to price, so it cannot say whether a discount would bring that volume.

## Statistical Tests

None of the 11 tests is significant at 5%. The lowest p-values are region (0.059), day of week (0.087) and the peak, shoulder and off-peak split (0.122). The rest range from 0.33 to 0.91. See `output/statistical_tests.csv` for the full list.

## Recommendations

**Partnerships**
1. **Do not build a partnership on user type.** Fleet, taxi, delivery and public users behave the same in this data, so a fleet label is not a reason for a lower price or a special tariff.
2. **Target the heaviest customers.** The 2,311 customers with 25 or more sessions make 77.3% of revenue. Offer volume-based terms to them, whatever their user type, and keep one price list for everyone.
3. **Price any discount against break-even volume.** A 10% discount needs 11.1% more sessions to break even. Pilot with a small group first and track the volume it brings.
4. **Use prices, not labels, to move charging off-peak.** No group charges off-peak more than the others, so any shift needs a price signal that applies to everyone.

**Data and monitoring**
5. **Record the customer's real type.** Customer ID is not tied to a user type, so fleet accounts, vehicle IDs or contract types are needed before fleet behaviour can be measured.
6. **Monitor monthly** the revenue share of each user type (about 25% each) and of heavy customers (about 77%). A move outside these ranges means behaviour has changed.

## Dashboard

Built in Power BI, three pages:
- **User Type Comparison**: KPI cards, slicers for year, region, charger type, day type and tier, share of sessions, energy per session and spend per session by user type, a comparison table and sessions per station per day
- **Revenue, Timing and Mix**: revenue share by user type, revenue by year, hourly profile, peak, shoulder and off-peak mix, charger mix and a region-by-user-type matrix
- **Customers and Partnerships**: number of user types per customer, customer segment table, customers against revenue by segment, the revenue concentration curve, the partnership what-if and the statistical tests

See `dashboard/` for the `.pbix` file and page screenshots.

## Reproducing This Project

1. Download the raw dataset from the Kaggle link above.
2. Run the notebook in `notebooks/` from top to bottom in a fresh session. Set `DATA_PATH` to the location of the dataset. It writes the CSV files, `kpi_summary.json` and the `figures/` folder.
3. Open the `.pbix` in `dashboard/` and refresh the data sources if the CSV paths have changed.

## Tools Used

Python (pandas, NumPy, SciPy, Matplotlib, Seaborn) · Kaggle Notebooks · Power BI

## Limitations

- The dataset appears simulated. The user type seems to be assigned to each session independently of the customer and of the behaviour, so real fleets, taxis and delivery vehicles may behave differently.
- User type is a session label, so there is no customer-level fleet or public group. The customer segments (light, regular, heavy) are based on total sessions over three years, and their thresholds (1 to 9, 10 to 24, 25 or more) were chosen for this project.
- The partnership what-if covers revenue only. Costs, margins and any response of volume to a discount are not in the data, and no response to price is visible.
- Finding no difference is not proof that no difference exists. With about 73,000 sessions per group, a difference larger than about half a percentage point in a share would normally have been detected.
- Revenue is in the dataset's price units, and the what-if uses 2024 as its base year because it is the latest full year.
- Stations count as open from their first session, because some sessions pre-date the recorded install dates.
