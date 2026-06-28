# Part 4: Tableau Executive Dashboard & Data Storytelling

## Business Problem Summary

The retail leadership team requires a centralized executive dashboard to monitor and evaluate sales performance, profitability, customer segment behaviour, category margins, shipping effectiveness, discount impact, and return patterns across all regions in India over the period 2024–2025.

The goal is to help leadership quickly identify business risks and opportunities without needing to sift through raw data — enabling faster, data-driven decision-making at the strategic level.

---

## Dataset Description

| Attribute | Details |
|-----------|---------|
| **File** | `dashboard_sales_data.xlsx` |
| **Records** | 4,200 orders |
| **Period** | January 2024 – December 2025 |
| **Fields** | 20 columns |
| **Geography** | 4 Regions (North, South, East, West) across multiple Indian states |

### Key Fields

| Field | Type | Description |
|-------|------|-------------|
| `order_id` | String | Unique order identifier |
| `order_date` | Date | Date the order was placed |
| `ship_date` | Date | Date the order was shipped |
| `customer_id` | String | Unique customer identifier |
| `customer_segment` | String | Consumer / Corporate / Home Office |
| `region` | String | North / South / East / West |
| `state` | String | Indian state |
| `city` | String | City name |
| `category` | String | Furniture / Office Supplies / Technology |
| `sub_category` | String | 13 sub-categories |
| `product_name` | String | Product name |
| `ship_mode` | String | Same Day / First Class / Second Class / Standard Class |
| `sales` | Number | Order revenue in INR |
| `quantity` | Integer | Units ordered |
| `discount` | Decimal | Discount applied (0–0.35) |
| `profit` | Number | Net profit in INR |
| `return_flag` | Binary | 0 = Not returned, 1 = Returned |
| `delivery_days` | Integer | Days from order to delivery |
| `customer_rating` | Decimal | Rating out of 5.0 |
| `campaign_channel` | String | Organic / Social / Paid / Email / Referral |

---

## Tableau Workbook Description

**File:** `tableau/executive_dashboard.twbx`

The packaged workbook includes the data source embedded and contains the following sheets and dashboard:

### Sheets Included

| Sheet Name | Purpose |
|------------|---------|
| Sales Trend | Monthly sales and profit line chart (2024–2025) |
| Regional Performance | Map + bar chart showing regional sales and margin |
| Category Profitability | Bar/highlight table for category and sub-category profit |
| Customer Segment View | Segment comparison — sales, profit, return rate |
| Shipping Performance | Ship mode delivery delay analysis |
| Discount vs Profit | Scatter plot showing discount impact on profit |
| Return Analysis | Returns by category, segment, and region |
| Executive Dashboard | Main dashboard combining all views with filters and KPIs |

---

## Calculated Fields Created

| Calculated Field | Formula | Purpose |
|-----------------|---------|---------|
| **Profit Margin** | `SUM([Profit]) / SUM([Sales])` | Measures profitability as a percentage of revenue |
| **Cost** | `SUM([Sales]) - SUM([Profit])` | Derives the cost of goods sold |
| **Average Order Value** | `SUM([Sales]) / COUNTD([Order ID])` | Measures average revenue per order |
| **Return Rate** | `SUM([Return Flag]) / COUNT([Order ID])` | Percentage of orders returned |
| **Shipping Delay Bucket** | `IF [Delivery Days] = 0 THEN "Same Day" ELSEIF [Delivery Days] <= 2 THEN "Fast (1-2 days)" ELSEIF [Delivery Days] <= 4 THEN "Standard (3-4 days)" ELSE "Slow (5+ days)" END` | Categorises delivery speed for analysis |
| **Profit Status** | `IF SUM([Profit]) < 0 THEN "Loss" ELSEIF SUM([Profit]) < 1000 THEN "Low Profit" ELSE "Profitable" END` | Flags loss-making orders |
| **Discount Band** | `IF [Discount] = 0 THEN "No Discount" ELSEIF [Discount] <= 0.10 THEN "Low (1–10%)" ELSEIF [Discount] <= 0.20 THEN "Medium (11–20%)" ELSEIF [Discount] <= 0.30 THEN "High (21–30%)" ELSE "Very High (31%+)" END` | Buckets discount levels for analysis |

---

## Dashboard Components

### KPI Cards (Top Row)
- **Total Sales** — ₹21.7 Crore
- **Total Profit** — ₹3.33 Crore
- **Overall Profit Margin** — 15.35%
- **Return Rate** — 4.55%
- **Total Orders** — 4,200

### Charts in Dashboard
1. **Sales & Profit Trend** (Line Chart) — Monthly trend 2024–2025
2. **Regional Map** (Filled Map + Bar) — Sales and margin by region
3. **Category Profitability** (Bar Chart) — Category and sub-category sorted by profit
4. **Segment Comparison** (Bar/Table) — Consumer, Corporate, Home Office
5. **Discount vs Profit Scatter** — Discount level against profit per order
6. **Shipping Performance** (Bar Chart) — Delivery delay by ship mode
7. **Returns by Category** (Bar) — Return rate per category and segment

---

## Filters and Interactions

| Filter | Type |
|--------|------|
| Region | Quick filter (multi-select) |
| Category | Quick filter (multi-select) |
| Customer Segment | Quick filter (multi-select) |
| Order Date (Year/Quarter) | Date range slider |
| Ship Mode | Quick filter |
| Campaign Channel | Quick filter |

### Dashboard Actions
- **Filter Action:** Clicking any region on the map filters all other views to that region
- **Highlight Action:** Hovering over a category highlights it across all charts
- **URL Action:** Order ID tooltip links to detail view

---

## Key Business Insights

1. **Technology drives 71% of total profit** (₹2.8 Crore) at an 18.22% margin, compared to Furniture's 6.89%.
2. **South Region leads in sales** (₹6.47 Crore) and profit (₹99.9 Lakh).
3. **Discounts above 30% destroy value** — orders with 31%+ discount show a net margin of **−4.95%**.
4. **Furniture has the highest return rate** at 7.67%, vs. 3.03% for Technology.
5. **Home Office segment** has the highest return rate at 5.67% — a risk requiring targeted quality controls.
6. **Standard Class accounts for 58% of orders** but has avg. delivery of 4.71 days — the slowest mode.
7. **Organic channel** drives 40% of all orders and 40% of all profit — the most cost-effective acquisition channel.
8. **Tables and Bookcases sub-categories** show the lowest profit margins (5.67% and 5.71%) — candidates for repricing or discontinuation.

---

## Dashboard Story Summary

The executive dashboard reveals a two-speed business. Technology is a high-growth, high-margin engine carrying overall profitability, while Furniture is dragging margins down with high return rates and low profitability — especially in the Tables and Bookcases sub-categories. Regionally, South is the strongest market, and no region shows a margin below 15%. The most pressing risk is the discount policy: orders with discounts exceeding 20% erode margins rapidly, and the 31%+ tier is loss-making. The Organic channel is the most efficient acquisition source and should be prioritised in budget allocation.

---

## Assumptions and Limitations

### Assumptions
- `order_date` and `ship_date` are stored as Excel serial numbers and were correctly parsed as dates.
- `delivery_days` is calculated as ship_date minus order_date (or order to delivery — assumed as-is from the data).
- `return_flag` = 1 indicates a confirmed return; 0 indicates no return.
- `customer_rating` has 32 missing values (0.76% of records) — excluded from rating averages.
- `campaign_channel` has some nulls — those records are excluded from channel-level analysis.
- Currency is assumed to be INR throughout.

### Limitations
- The dataset does not include customer acquisition cost, so true channel ROI cannot be computed.
- Return reasons are not captured — root cause of high Furniture returns is unknown.
- Delivery days may not reflect actual customer experience if the date is ship date, not delivery date.
- Two years of data (2024–2025) limits long-term trend analysis.
- City-level geographic drill-down is possible but may show sparse data for smaller cities.

---

## Screenshots Included

| File | Description |
|------|-------------|
| `screenshots/full_dashboard.png` | Complete executive dashboard view |
| `screenshots/sales_trend_view.png` | Monthly sales and profit trend (2024–2025) |
| `screenshots/regional_performance_view.png` | Regional map and bar chart |
| `screenshots/category_profitability_view.png` | Category and sub-category profitability chart |
| `screenshots/filter_interaction_view.png` | Dashboard with filters applied (e.g., South region selected) |

---

## Output Files

| File | Description |
|------|-------------|
| `outputs/dashboard_story.md` | Executive narrative for leadership |
| `outputs/business_insights.md` | 8+ data-backed insights with recommendations |
| `outputs/chart_selection_justification.md` | Justification for each chart type used |

---

## Tools Used

- **Tableau Desktop** — Dashboard and visualisation creation
- **Microsoft Excel** — Dataset storage
- **Python (pandas)** — Preliminary data exploration
- **GitHub** — Version control and submission
