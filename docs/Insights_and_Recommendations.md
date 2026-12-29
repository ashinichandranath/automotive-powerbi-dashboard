# Insights and Recommendations

Source: the seven project CSV files, 238 repair orders opened from 5 February 2023 to 19 May 2025.
Revenue is excluding VAT unless marked "inc VAT". The data names no currency, so none is shown.

## Summary

1. **Workload fell sharply in the second half of 2024.** This is the most important question to resolve.
2. **Unpaid invoices are old, not recent.** 20 of the 24 open invoices are more than a year old.
3. **Repair time is not driven by labour time.** Jobs average under 3 labour hours but stay open 2.62 days.
4. **Orders that use parts are worth more.** They average 357.10, against 230.74 for labour-only orders.

## Findings

### 1. Revenue and demand

| Period | Repair orders | Revenue |
|---|---:|---:|
| 2023 (from 5 February) | 123 | 38,015.20 |
| 2024 | 109 | 32,120.80 |
| 2025 (to 19 May) | 6 | 1,964.90 |
| July to December 2023 | 85 | 25,526.30 |
| July to December 2024 | 30 | 8,887.60 |

- July to December 2024 had 64.7% fewer orders and 65.2% less revenue than the same months of 2023.
- March and April 2025 have no orders. The data cannot show whether demand fell or records are incomplete.
- The best month was February 2024, with 6,345.20 from 20 orders.
- Labour brings in 73.5% of revenue (52,994.80) and parts 26.5% (19,106.10).

### 2. Work types

| Work type | Orders | Revenue | Share | Average value | Average days |
|---|---:|---:|---:|---:|---:|
| Scheduled Service | 69 | 21,397.10 | 29.7% | 310.10 | 2.86 |
| Brakes | 47 | 12,028.70 | 16.7% | 255.93 | 2.40 |
| Battery & Electrics | 29 | 9,868.10 | 13.7% | 340.28 | 2.52 |
| Diagnostics | 22 | 8,448.40 | 11.7% | 384.02 | 2.64 |
| Suspension | 19 | 6,652.00 | 9.2% | 350.11 | 1.95 |
| Tyres & Wheels | 24 | 6,443.10 | 8.9% | 268.46 | 3.17 |
| Cooling | 17 | 3,991.70 | 5.5% | 234.81 | 2.47 |
| Clutch & Gearbox | 11 | 3,271.80 | 4.5% | 297.44 | 2.55 |

- The top three work types produce 60.0% of revenue.
- Diagnostics has the highest average value, on only 22 orders.

### 3. Workshop operations

- Labour hours and days open are almost unrelated (correlation 0.12). Waiting time is a likelier cause of long repairs than work content, although the data does not record a reason.
- 43 orders (18.1%) closed the same day. 45 orders (18.9%) took 5 or 6 days.
- Tyres & Wheels takes longest at 3.17 days, despite averaging about 2.6 labour hours.
- Esmeralda Torphy (Master) handled 50 orders, 22.6% of labour hours and 25.9% of revenue. That is a dependency on one person.
- Labour revenue per hour equals each mechanic's set rate, so it is not a measure of efficiency.

### 4. Spare parts

- 136 of 238 orders (57.1%) used parts. They produced 67.4% of all revenue.
- Oil filters, engine oil, air filters and pollen filters are 63.8% of units used and 34.3% of parts revenue.
- The top five parts by revenue (engine oil, oil filter, timing belt kit, 12 V battery, front brake discs) make up 53.1% of parts revenue.

### 5. Billing and collections

- 214 invoices are paid (76,930.92 inc VAT) and 24 are open (9,590.16 inc VAT). The collection rate is 88.9%.
- Every paid invoice was settled within 30 days, 15.3 days on average.
- Ages below are counted to 23 May 2025, the latest invoice date in the data.

| Age of open invoices | Invoices | Owed (inc VAT) |
|---|---:|---:|
| Up to 90 days | 0 | 0.00 |
| 91 to 365 days | 4 | 1,740.36 |
| More than 365 days | 20 | 7,849.80 |

- The five largest open invoices hold 42.3% of the balance (4,057.32).
- Scheduled Service accounts for 54.4% of the balance (5,212.68).

### 6. Customers and vehicles

- 53 of 60 customers (88.3%) came back at least once. They generate 96.1% of revenue.
- The top 10 customers bring in 34.2% of revenue.
- Volkswagen, Toyota and Ford account for 62.1% of revenue.
- Petrol vehicles bring in 55.8% of revenue and diesel 27.5%. Diesel orders average 319.26, against 295.89 for petrol.

## Recommendations

| Priority | Action | Why | How to track it |
|---|---|---|---|
| 1 | Check whether the records after June 2024 are complete. If they are, contact customers who have not returned since. | Orders fell 64.7% in the second half of 2024 | Total Repair Orders by month |
| 2 | Call the five customers with the largest open invoices first, then work down the follow-up table. | 42.3% of the balance is in five invoices | Outstanding Payments |
| 3 | Flag any invoice still unpaid at day 30. | No paid invoice took longer than 30 days | Open Invoices, Days Outstanding |
| 4 | Record why each job waits: parts, approval, bay or collection. | Days open do not follow labour hours | Average Repair Duration |
| 5 | Keep service items such as filters and oil ready for booked services. | They are 63.8% of units used | Total Parts Quantity |
| 6 | Send service reminders to existing customers. | Scheduled Service is the largest work type and most customers return | Repeat Customer % |
| 7 | Spread complex work across more than one senior mechanic. | One mechanic carries 25.9% of revenue | Orders and hours by mechanic |

## Data checks to raise with the workshop

These records look unusual from a workshop point of view. They were left unchanged.

- **Engine parts on electric vehicles.** Ten part lines on electric vehicle orders are for combustion engines: 7 oil filter lines, plus engine oil, a spark plug set and a timing belt kit.
- **High quantities per order.** Oil filters average 2.1 units per line and timing belt kits 2.3. One per job is normal for both.

## Limitations

- There is no part purchase cost, wage cost or overhead, so profit and margin cannot be calculated.
- There is no stock data, so reorder levels cannot be set.
- Paid and open are current statuses. The dashboard does not show cash received by month.
- Several groups are small, such as 13 electric vehicle orders, so treat their averages with care.
- Customer emails use the reserved `example.org` domain, which suggests sample data rather than a real workshop.
