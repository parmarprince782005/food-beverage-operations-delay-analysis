# Retail Operations Exploratory Analysis (2024–2025)

An end-to-end data cleaning and exploratory data analysis (EDA) of **12,162 cleaned retail and e-commerce orders** (prepared from 12,500 raw records) across 2024–2025. Built to identify why late deliveries and product returns spiked in the second half of 2025 and translate the findings into plain-language recommendations for store and operations management.

---

## Project Flow

```mermaid
flowchart TD
    A["1. Raw Operational Records\n(12,500 rows x 15 columns)"] --> B["2. Data Cleaning in Python (pandas)\nRemove 338 duplicate/invalid rows\nStandardize & engineer 8 features"]
    B --> C["3. Cleaned Dataset\ncleaned_retail_orders.csv\n(12,162 rows x 23 columns)"]

    C --> D["4A. Time-Based Analysis\nMonthly volume vs. late rate\nMon-Thu vs. Fri-Sun dispatch lag"]
    C --> E["4B. Root-Cause Investigation\nCarrier x Region bottlenecks\nReturns & discount tier impact"]

    D --> F["5. Visual & Tabular Outputs"]
    E --> F

    F --> G["Retail_Operations_EDA.ipynb\n(Executed Jupyter Notebook)"]
    F --> H["Retail_Operations_Workbook.xlsx\n(5-Tab Excel Workbook)"]
    F --> I["charts/ (5 PNG Visuals)\nTrends, Backlog, Carriers, Returns, Discounts"]

    G --> J["6. Executive Summary (2 Pages)\nEDA_Summary_Manager_Report.pdf & .md\nPlain-language diagnosis & action plan"]
    H --> J
    I --> J
```

---

## Key Numbers at a Glance

| Business Measure | Result | What It Means |
| :--- | :---: | :--- |
| **Cleaned Orders (2024 → 2025)** | **5,721 → 6,441 (+12.6%)** | Order demand grew steadily year over year. |
| **Total Revenue & Net Profit** | **$1.69M revenue / $426.6K profit** | Healthy top-line growth, though deep discounts compress margins. |
| **Late-Delivery Rate (Before vs. Since Jul 2025)** | **13.3% → 32.6%** | Nearly 1 in 3 shipped orders missed the 5-day promise from July 2025 onward (peaking >40% in Dec 2025). |
| **Weekend vs. Weekday Delivery** | **5.01 days (30.3% late) vs. 3.56 days (9.6% late)** | Fri–Sun orders sit over the weekend before dispatch. |
| **Customer Satisfaction (On-Time vs. Late)** | **4.08 vs. 3.02 / 5.00** | Late deliveries reduce customer rating by over 1 full point. |
| **Overall Return Rate** | **12.1%** | Online & app returns for Electronics and Home & Kitchen reach **19.0%** vs. **6.0%** in-store. |

---

## Root-Cause Summary & Recommended Actions

1. **QuickPost Capacity Breakdown in North & West:** QuickPost late deliveries in North and West jumped from **28.4% → 77.8%** starting July 2025, while FastShip stayed at **5.2%** in the same regions.  
   *Action:* Reassign North & West shipments from QuickPost to FastShip and MetroCourier.
2. **Weekend Warehouse Dispatch Gap:** Orders placed Friday–Sunday wait ~1.5 extra days across all months.  
   *Action:* Add a Saturday dispatch shift so weekend orders do not wait until Monday pickup.
3. **Online Fulfillment & Fragile Item Returns:** Nearly half of all returns stem from **Defective (23.3%)** or **Wrong Item (22.9%)**, alongside **Changed Mind (22.7%)** and **Damaged in Transit (14.6%)**.  
   *Action:* Add pre-shipment barcode verification and reinforced packaging for online Electronics and Home & Kitchen orders.
4. **Margin Erosion from 25%+ Flash Discounts:** Heavy discounts (25%+) cut average net profit by **90%** (**$49.17 → $4.67** per order) and push return rates up to **19.1%**.  
   *Action:* Cap standard promotions at **15–20%** and reserve 25%+ markdowns for slow-moving clearance stock.

---

## Repository Structure & Submission Deliverables

| Deliverable | File | Description |
| :--- | :--- | :--- |
| **EDA Summary (PDF)** | [`EDA_Summary_Manager_Report.pdf`](EDA_Summary_Manager_Report.pdf) | Print-ready 2-page plain-language executive summary with charts and action plan. |
| **EDA Summary (Markdown)** | [`EDA_Summary_Manager_Report.md`](EDA_Summary_Manager_Report.md) | GitHub-rendered summary linking directly to the visuals in `charts/`. |
| **Analysis Notebook** | [`Retail_Operations_EDA.ipynb`](Retail_Operations_EDA.ipynb) | Executed Python (`pandas`) notebook covering inspection, cleaning, time-based trends, root-cause tables, and embedded charts. |
| **Excel Workbook** | [`Retail_Operations_Workbook.xlsx`](Retail_Operations_Workbook.xlsx) | 5-tab workbook: `Executive Summary`, `Monthly Trends`, `Carrier & Region`, `Discount Impact`, and `Cleaned Orders`. |
| **Cleaned Dataset** | [`cleaned_retail_orders.csv`](cleaned_retail_orders.csv) | Final cleaned dataset (**12,162 rows**, **23 columns**). |
| **Visual Summary** | [`charts/`](charts) | 5 PNG charts (`01_monthly_orders_and_late_rate.png` to `05_discount_impact_profit_csat.png`). |

---

## Cleaned Dataset Schema (`cleaned_retail_orders.csv`)

- **Core Order & Fulfillment Fields (15):** `order_id`, `order_date`, `region`, `sales_channel`, `product_category`, `quantity`, `unit_price`, `discount_pct`, `order_amount`, `net_profit`, `shipping_carrier`, `delivery_days`, `customer_satisfaction`, `is_returned`, `return_reason`
- **Engineered Analysis Features (8):** `is_late`, `order_year`, `order_month`, `order_quarter`, `day_of_week`, `is_weekend_order`, `period_half`, `discount_tier`
