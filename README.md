# Automotive Service Center Performance & Profitability Analytics Dashboard

A four-page Power BI dashboard covering revenue, workshop operations, spare parts and collections for an automotive service center. It uses 238 repair orders opened from February 2023 to May 2025.

![Executive Overview](docs/images/1_executive_overview.png)

## Questions it answers

- Which work types bring in the most revenue, and how is it changing?
- How is work spread across mechanics, and how long do repairs take?
- Which parts are used most, and on which jobs?
- Who still owes money, and how old are those invoices?

## Headline figures

| Metric | Value |
|---|---:|
| Total revenue (ex VAT) | 72,100.90 |
| Labour revenue / parts revenue | 52,994.80 / 19,106.10 |
| Total billed (inc 20% VAT) | 86,521.08 |
| Repair orders | 238 |
| Average repair value (ex VAT) | 302.94 |
| Average completion time | 2.62 days |
| Outstanding (inc VAT) | 9,590.16 across 24 invoices |
| Repeat customers | 53 of 60 (88.33%) |

The data names no currency, so amounts are shown without a symbol.

## Key findings

- July to December 2024 had 64.7% fewer orders than the same months of 2023.
- 20 of the 24 open invoices are more than a year old, while every paid invoice was settled within 30 days.
- Labour hours and days open are almost unrelated (correlation 0.12), so waiting time deserves attention.
- Orders that use parts average 357.10, against 230.74 for labour-only orders.

Full analysis: [Insights and Recommendations](docs/Insights_and_Recommendations.md)

## Dashboard pages

| Page | What it shows |
|---|---|
| Executive Overview | Headline KPIs, monthly labour and parts revenue, revenue by work type, month-on-month change |
| Workshop Operations | Orders, labour hours, completion time, mechanic performance, monthly workload |
| Spare Parts Analytics | Top parts by quantity and revenue, usage by work type, monthly demand |
| Financial & Customer | Paid and open invoices, payment methods, top customers, vehicle make and fuel type, unpaid invoice follow-up |

Every page has navigation buttons, slicers, tooltips and a button to clear filters.

<details>
<summary>More screenshots</summary>

![Workshop Operations](docs/images/2_workshop_operations.png)
![Spare Parts Analytics](docs/images/3_spare_parts_analytics.png)
![Financial & Customer](docs/images/4_financial_customer.png)

</details>

## Architecture

```mermaid
flowchart LR
    A[7 CSV files] --> B[Power Query<br/>clean, type, rename]
    B --> C[Data model<br/>7 tables + Calendar]
    C --> D[DAX measures]
    D --> E[4 report pages]
```

**Data model**

| Table | Role | Rows |
|---|---|---:|
| Repair Orders | Central fact, one row per job | 238 |
| Order Parts | Line-item fact, one row per part used | 323 |
| Invoices | Billing fact, one per repair order | 238 |
| Customers, Vehicles, Mechanics, Parts | Dimensions | 60, 91, 6, 20 |
| Calendar | Date table, 2023 to 2025 | 1,096 |

```mermaid
flowchart LR
    Customers -->|1 to many| Vehicles
    Vehicles -->|1 to many| RO[Repair Orders]
    Mechanics -->|1 to many| RO
    Calendar -->|1 to many, opened date| RO
    RO -->|1 to many| OP[Order Parts]
    Parts -->|1 to many| OP
    RO <-->|1 to 1| Invoices
```

**Design choices**

- Labour and parts are summed in their own tables and then added, so an order with several parts never counts its labour twice.
- VAT is calculated per invoice and rounded to two decimals before summing.
- Revenue follows the date a repair order was opened.
- Month-on-month change stays blank when the previous month has no orders.

All measures are listed in [DAX_Measures.dax](docs/DAX_Measures.dax).

## Validation

- Headline measures were checked against totals calculated separately from the CSV files.
- Revenue, billed amount and order count were summed by work type, mechanic, make, fuel type, customer, month and payment method. Each breakdown matched the overall total.

## Limitations

- There is no purchase cost, wage cost or overhead. The dashboard reports revenue and collections, not net profit.
- There is no stock data, so inventory levels are not covered.
- Customer emails use the reserved `example.org` domain, which suggests sample data.

## Open the project

1. Install Power BI Desktop and open `Automotive_Service_Dashboard_Final.pbix`. The data is already loaded.
2. To refresh on another computer, go to **Transform data > Data source settings** and point each source to your copy of the CSV files.

## Repository contents

| Path | Contents |
|---|---|
| `Automotive_Service_Dashboard_Final.pbix` | Report, model and data |
| `*.csv` | Source data |
| `docs/` | Insights, measures, theme and screenshots |

## Tools

Power BI Desktop, Power Query (M), DAX

## Author

Final-year B.Sc. (Hons) undergraduate in Financial Mathematics & Industrial Statistics, University of Ruhuna, Sri Lanka, with one year of practical training in an automotive workshop.
