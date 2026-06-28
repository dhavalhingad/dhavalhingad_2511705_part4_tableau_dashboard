# Business Insights — Executive Dashboard

**Dataset:** dashboard_sales_data.xlsx | 4,200 Orders | January 2024 – December 2025
**Total Sales:** ₹21.70 Crore | **Total Profit:** ₹3.33 Crore | **Overall Margin:** 15.35%

---

## Calculated Fields Used in This Analysis

| Calculated Field | Formula in Tableau | Purpose |
|-----------------|-------------------|---------|
| **Profit Margin** | `SUM([Profit]) / SUM([Sales])` | Profitability ratio |
| **Cost** | `SUM([Sales]) - SUM([Profit])` | Derived cost of goods |
| **Average Order Value** | `SUM([Sales]) / COUNTD([Order ID])` | Revenue per order |
| **Return Rate** | `SUM([Return Flag]) / COUNT([Order ID])` | % of orders returned |
| **Shipping Delay Bucket** | `IF [Delivery Days] = 0 THEN "Same Day" ELSEIF [Delivery Days] <= 2 THEN "Fast (1-2 days)" ELSEIF [Delivery Days] <= 4 THEN "Standard (3-4 days)" ELSE "Slow (5+ days)" END` | Delivery speed categorisation |
| **Discount Band** | `IF [Discount] = 0 THEN "No Discount" ELSEIF [Discount] <= 0.10 THEN "Low (1–10%)" ELSEIF [Discount] <= 0.20 THEN "Medium (11–20%)" ELSEIF [Discount] <= 0.30 THEN "High (21–30%)" ELSE "Very High (31%+)" END` | Discount tier for scatter analysis |
| **Profit Status** | `IF SUM([Profit]) < 0 THEN "Loss" ELSE "Profitable" END` | Flags loss-making transactions |

---

## Insight 1 — Sales Trend: Seasonal Dips in Mid-Year Demand

**Observation:**
Monthly sales analysis shows consistent mid-year troughs in both 2024 and 2025. August 2024 recorded the lowest monthly sales at ₹63.0 Lakh, and April–May are weak months across both years. In contrast, Q3 and early Q4 show recovery spikes, with July 2025 hitting ₹1.07 Crore — the single strongest month across the 24-month period.

**Data Evidence:**
- Aug 2024: ₹63.0 Lakh (lowest month)
- Jul 2025: ₹1.07 Crore (highest month)
- Apr–May are consistently the two weakest months each year

**Business Interpretation:**
Mid-year seasonal slump may reflect procurement cycles in the Corporate and Home Office segments, where budgets are reviewed in Q2. The August dip could also reflect reduced retail activity during the monsoon season in key regions.

**Recommended Action:**
Launch targeted promotions and bundled offers in April–May and August to stimulate demand during low periods. Avoid heavy inventory build-up during Q2. Develop seasonality-adjusted sales targets to avoid penalising sales teams during structural troughs.

---

## Insight 2 — Regional Performance: South Leads But All Regions Are Healthy

**Observation:**
The South region is the strongest performer, generating ₹6.47 Crore in sales (29.8% of total) and ₹99.9 Lakh in profit. However, all four regions maintain a profit margin between 15.1% and 15.6%, indicating balanced profitability with no structurally underperforming region.

**Data Evidence:**

| Region | Sales (₹ Lakh) | Profit (₹ Lakh) | Margin | Orders |
|--------|---------------|----------------|--------|--------|
| South  | 646.9         | 99.9           | 15.44% | 1,210  |
| North  | 545.6         | 83.1           | 15.24% | 1,056  |
| East   | 488.6         | 76.0           | 15.55% | 897    |
| West   | 489.1         | 74.0           | 15.14% | 1,037  |

**Business Interpretation:**
The South region's leadership reflects a higher order volume (1,210 orders), likely driven by strong urban centres such as Hyderabad, Bengaluru, and Kochi. The East region, while 4th in sales, achieves the highest profit margin (15.55%), suggesting operational efficiency or a stronger product mix.

**Recommended Action:**
Investigate East region's margin advantage and replicate its product-mix strategy in West, which has the lowest margin. Evaluate whether increasing sales force or marketing spend in West could close the volume gap with South and North.

---

## Insight 3 — Category Profitability: Technology Carries the Business

**Observation:**
Technology is the dominant profit driver, generating ₹2.80 Crore in profit — 84.2% of total company profit — at an 18.22% margin. Office Supplies contributes a respectable 14.85% margin. Furniture, despite being the second-largest revenue category, contributes only 6.89% margin, making it a significant drag on overall profitability.

**Data Evidence:**

| Category | Sales (₹ Crore) | Profit (₹ Lakh) | Margin |
|----------|----------------|----------------|--------|
| Technology | 15.39 | 280.4 | 18.22% |
| Office Supplies | 1.15 | 17.1 | 14.85% |
| Furniture | 5.16 | 35.6 | 6.89% |

**Sub-category highlights:**
- Copiers: 18.00% margin (₹73.1 Lakh profit)
- Accessories: 18.33% margin (₹71.9 Lakh profit)
- Phones: 18.49% margin (₹71.0 Lakh profit)
- Tables: 5.67% margin — lowest among all sub-categories
- Bookcases: 5.71% margin

**Business Interpretation:**
Tables and Bookcases are structural underperformers. They likely suffer from high logistics costs (heavy, bulky items) and high return rates. Furniture overall may be priced too low or over-discounted.

**Recommended Action:**
Review pricing strategy for Tables and Bookcases. Consider exiting or deprioritising these sub-categories in regions where they consistently deliver margins below 5%. Reinvest margin improvements into Technology inventory and marketing to protect the company's primary profit engine.

---

## Insight 4 — Customer Segment Behaviour: Home Office Has the Highest Return Risk

**Observation:**
All three segments (Consumer, Corporate, Home Office) have similar profit margins (~15.2–15.5%), but the Home Office segment has a return rate of 5.67% — nearly 1.5× the Consumer segment (3.91%) and 1.4× the Corporate segment (4.00%).

**Data Evidence:**

| Segment | Sales (₹ Crore) | Profit (₹ Lakh) | Margin | Return Rate |
|---------|----------------|----------------|--------|-------------|
| Home Office | 7.45 | 115.6 | 15.51% | **5.67%** |
| Corporate | 7.06 | 107.2 | 15.18% | 4.00% |
| Consumer | 7.19 | 110.3 | 15.34% | 3.91% |

**Business Interpretation:**
The Home Office segment likely includes individual buyers purchasing for personal use who may have higher expectations or less predictable needs than corporate buyers. Higher return rates in this segment directly erode profitability and increase operational costs (return logistics, restocking).

**Recommended Action:**
Implement better product descriptions, size guides, and compatibility information on the e-commerce front-end for Home Office customers. Consider a stricter return policy or a restocking fee for non-defective returns from this segment. Investigate which specific product categories are being returned most by Home Office buyers.

---

## Insight 5 — Discount Impact: Discounts Above 20% Destroy Profitability

**Observation:**
A clear, inverse relationship exists between discount level and profit margin. Orders with no discount achieve a 20.56% margin, while orders with discounts above 30% deliver a **negative margin of −4.95%**, meaning the company is losing money on every such order.

**Data Evidence:**

| Discount Band | Orders | Sales (₹ Lakh) | Profit (₹ Lakh) | Margin |
|--------------|--------|---------------|----------------|--------|
| No Discount | 1,024 | 657.5 | 135.2 | **20.56%** |
| Low (1–10%) | 979 | 576.0 | 98.0 | 17.01% |
| Medium (11–20%) | 1,047 | 486.8 | 66.3 | 13.63% |
| High (21–30%) | 1,086 | 429.2 | 34.5 | 8.05% |
| Very High (31%+) | 64 | 20.7 | **−1.02** | **−4.95%** |

**Business Interpretation:**
The 31%+ discount band, though small in volume (64 orders), is actively destroying value. Even the 21–30% band delivers an 8.05% margin, which barely covers overheads. The company appears to be using high discounts as a volume-driving strategy, but the data does not support that they generate proportionally more revenue to compensate.

**Recommended Action:**
Immediately cap discounts at 20% across all categories. Create a discount approval workflow requiring manager sign-off for any discount above 15%. Conduct a pilot where the 21–30% bucket is replaced with value-adds (free shipping, bundled accessories) to maintain perceived value without eroding margin.

---

## Insight 6 — Shipping & Delivery Performance: Standard Class Is Slow but Dominant

**Observation:**
Standard Class handles 58% of all orders (2,435 orders) but averages 4.71 delivery days — the slowest mode. Same Day delivery, while the fastest (0.40 days average), is used for only 5.7% of orders. First Class and Second Class fill the middle ground.

**Data Evidence:**

| Ship Mode | Orders | % Share | Avg Delivery Days | Profit (₹ Lakh) |
|-----------|--------|---------|-------------------|----------------|
| Standard Class | 2,435 | 58.0% | 4.71 | 190.9 |
| Second Class | 894 | 21.3% | 2.68 | 73.9 |
| First Class | 630 | 15.0% | 1.77 | 46.4 |
| Same Day | 241 | 5.7% | 0.40 | 21.9 |

**Business Interpretation:**
The 5+ day delivery bucket (mostly Standard Class orders) carries significant customer satisfaction risk. In the context of rising e-commerce delivery expectations, slow delivery may be contributing to the return rate and low customer ratings in some segments. Orders delivered in 5+ days likely attract lower customer ratings.

**Recommended Action:**
Analyse customer ratings segmented by delivery speed. If correlation is confirmed, offer Standard Class customers a "delivery upgrade" option at checkout. Review Standard Class logistics contracts to negotiate faster handling times. Prioritise Same Day and First Class for Technology items (high-value, high-margin), where customer expectations are highest.

---

## Insight 7 — Return Pattern: Furniture Returns Are a Structural Problem

**Observation:**
Furniture has a return rate of 7.67%, more than double the Technology category (3.03%) and more than double the Office Supplies category (3.65%). A total of 191 orders were returned across all categories over 24 months.

**Data Evidence:**

| Category | Total Orders | Returns | Return Rate |
|----------|-------------|---------|-------------|
| Furniture | 1,147 | 88 | **7.67%** |
| Office Supplies | 1,669 | 61 | 3.65% |
| Technology | 1,384 | 42 | 3.03% |
| **Total** | **4,200** | **191** | **4.55%** |

Within Furniture, sub-categories with the lowest margins (Tables, Bookcases) likely also carry higher return rates, compounding their profitability problem.

**Business Interpretation:**
High return rates in Furniture suggest product quality issues, poor online product representation (customers receive items that don't match expectations), or packaging/damage-in-transit problems. Each return costs the business not only the refund but also reverse logistics, restocking, and potential markdown.

**Recommended Action:**
Conduct a root cause analysis by requesting return reason data from the operations team. Improve product imagery and 3D visualisation tools on the ordering platform for Furniture. Implement stricter quality checks before dispatch for high-return sub-categories. Set a return rate KPI target of under 4% for Furniture by Q4 2026.

---

## Insight 8 — Business Risk & Opportunity: Organic Channel Is the Most Efficient Acquisition Source

**Observation:**
The Organic channel drives 1,694 orders (40.3% of all orders) and ₹88.8 Lakh in sales — the single largest channel — at a margin of 15.14%. The Social channel delivers the highest margin at 15.79%, while the Referral channel shows the best combination of margin (15.73%) and low order volume (392 orders), suggesting it is underutilised.

**Data Evidence:**

| Channel | Orders | Sales (₹ Lakh) | Margin |
|---------|--------|---------------|--------|
| Organic | 1,694 | 887.8 | 15.14% |
| Email | 657 | 345.1 | 15.54% |
| Paid | 849 | 401.1 | 15.09% |
| Social | 584 | 311.0 | **15.79%** |
| Referral | 392 | 212.1 | **15.73%** |

**Business Interpretation:**
The Paid channel generates 849 orders at a 15.09% margin — the lowest among all channels. This suggests that paid acquisition cost is eating into the margin. The Referral channel, while small, is highly efficient and likely represents word-of-mouth and loyalty-driven customers who have lower return rates and higher average order values.

**Recommended Action:**
Scale the Referral channel by launching a structured customer referral incentive programme (e.g., INR 500 discount for the referrer and the new customer). Re-evaluate paid media spending ROI — if acquisition cost is high, reallocate budget to Social and Email, which deliver better margins. Investigate what drives Organic channel dominance (SEO? brand equity?) and invest to maintain that strength.

---

## Summary of Key Metrics

| KPI | Value |
|-----|-------|
| Total Orders | 4,200 |
| Total Sales | ₹21.70 Crore |
| Total Profit | ₹3.33 Crore |
| Overall Profit Margin | 15.35% |
| Return Rate | 4.55% |
| Best Region (by Sales) | South — ₹6.47 Crore |
| Best Category (by Margin) | Technology — 18.22% |
| Worst Sub-category (by Margin) | Tables — 5.67% |
| Best Ship Mode (by Speed) | Same Day — 0.40 days avg |
| Most Efficient Channel | Organic (40% of all orders) |
| Most At-Risk Discount Tier | 31%+ (−4.95% margin) |
