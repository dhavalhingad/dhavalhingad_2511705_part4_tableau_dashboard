# Chart Selection Justification — Executive Dashboard

**Dashboard:** executive_dashboard.twbx
**Principle Applied:** Every chart type was chosen to answer a specific business question in the most perceptually efficient way. Decoration was avoided in favour of clarity.

---

## Chart 1: Sales & Profit Trend — Dual-Axis Line Chart

**Business Question Answered:**
How are total sales and profit changing month-over-month across 2024 and 2025? Are the two moving together or diverging?

**Why This Chart Type:**
A line chart is the most appropriate visualisation for continuous time-series data. Human visual perception is highly sensitive to the slope and direction of lines, making trends, peaks, and troughs immediately apparent. A dual-axis line chart allows both Sales (left axis, blue) and Profit (right axis, orange) to be shown simultaneously without scale distortion, enabling comparison of their relative movements.

**Fields Used:**
- X-axis: `Order Date` (aggregated by Month-Year)
- Left Y-axis: `SUM([Sales])`
- Right Y-axis: `SUM([Profit])`
- Color: Blue for Sales, Orange for Profit

**Design Principle Applied:**
- **Preattentive processing**: Two distinct colours allow the eye to track each metric independently without confusion.
- **Context over precision**: Month granularity (not day) is appropriate for executive audiences who need directional insight, not granular detail.
- **Reference lines**: Average sales and average profit reference lines are added so viewers can instantly see which months are above or below average.

**Mistake Avoided:**
Avoided a bar chart for this view, which would make trend detection harder across 24 bars. Also avoided a stacked area chart, which would distort the perception of profit relative to sales since profit is much smaller in absolute value.

---

## Chart 2: Regional Performance — Filled Map + Bar Chart (Side by Side)

**Business Question Answered:**
Which region is generating the most sales and profit? Is there a geographic concentration of performance risk or opportunity?

**Why This Chart Type:**
A filled map (choropleth) uses geographic position — a cognitive shortcut — to communicate regional performance. Decision-makers instinctively understand geography, making this the fastest way to communicate regional data to leadership. The accompanying horizontal bar chart provides the precise numeric values that the map cannot convey with precision.

**Fields Used (Map):**
- Geographic field: `Region`
- Color saturation: `SUM([Sales])` — darker = higher sales
- Tooltip: Region, Sales, Profit, Margin, Orders

**Fields Used (Bar Chart):**
- Rows: `Region` (sorted descending by Sales)
- Columns: `SUM([Sales])` and `SUM([Profit])`
- Color: Encode profit margin using a diverging colour scale (green = high margin, red = low margin)

**Design Principle Applied:**
- **Dual encoding**: Both geographic position (map) and bar length (bar chart) encode the same variable, giving the viewer two ways to read the data — reinforcing comprehension.
- **Sort for clarity**: Bars are sorted from highest to lowest sales so ranking is immediately obvious without requiring the viewer to scan.
- **Minimal gridlines**: Only light horizontal gridlines on the bar chart to reduce clutter.

**Mistake Avoided:**
Avoided a pie chart for regional breakdown, which is a common mistake. Pie charts make it very difficult to compare segments accurately. Avoided 3D maps which distort spatial perception.

---

## Chart 3: Category & Sub-Category Profitability — Horizontal Bar Chart (Sorted)

**Business Question Answered:**
Which product categories and sub-categories drive the most profit? Which are the lowest performers or loss-making?

**Why This Chart Type:**
A horizontal bar chart sorted by profit allows immediate ranking and comparison. The horizontal orientation is chosen (rather than vertical) because sub-category names are long text labels that would be angled or truncated in a vertical bar chart, reducing readability. Color encoding is applied to the bars using profit margin as the color field, adding a second dimension to the chart without adding visual complexity.

**Fields Used:**
- Rows: `Sub-Category` (sorted descending by Profit)
- Columns: `SUM([Profit])`
- Color: `Profit Margin` calculated field — diverging palette (green = high margin, red = negative/low margin)
- Label: Profit Margin % shown on each bar

**Design Principle Applied:**
- **Sorting as insight**: Sorted bars eliminate the need for the viewer to scan and compare — the ranking is immediately visible.
- **Color as a second variable**: Using margin as the color field allows the viewer to see that a bar can be long (high profit) but also low-margin — these are not always the same thing.
- **Dual level of detail**: Category shown as a group header with sub-categories nested underneath, allowing drill-down without leaving the view.

**Mistake Avoided:**
Avoided a treemap for this view because treemaps are good for showing proportions of a whole but are poor at precise magnitude comparison. A treemap would make it difficult to see that Tables has the lowest margin. Avoided 3D bar charts, which distort bar height and are harder to read accurately.

---

## Chart 4: Customer Segment Comparison — Grouped Bar Chart

**Business Question Answered:**
How do Consumer, Corporate, and Home Office segments compare on sales, profit, and — critically — return rate?

**Why This Chart Type:**
A grouped bar chart allows direct side-by-side comparison of multiple metrics (Sales, Profit, Return Rate) across the three segments. This is more efficient than three separate charts and supports comparative analysis — the primary purpose of a segment view.

**Fields Used:**
- X-axis: `Customer Segment` (Consumer, Corporate, Home Office)
- Y-axis: `SUM([Sales])` (primary metric)
- Second view: Return Rate (calculated field `SUM([Return Flag]) / COUNT([Order ID])`) shown as a separate panel
- Color: One distinct color per segment, consistent across all views in the dashboard

**Design Principle Applied:**
- **Consistent color coding**: Each segment has the same color throughout all dashboard views, so the viewer builds a mental map. When they see "orange" anywhere, they know it means Home Office.
- **Multiple panels, shared axis**: Sales and Return Rate are in separate chart panels rather than a dual axis to avoid misleading scale relationships (they use different units).
- **Reference line**: A reference line at the average return rate (4.55%) enables immediate identification of above-average risk segments.

**Mistake Avoided:**
Avoided combining Sales and Return Rate on a single dual-axis chart, which would mislead the viewer into thinking the scale relationship between the two is meaningful. Avoided a radar/spider chart, which is visually exotic and harder to read for a standard executive audience.

---

## Chart 5: Discount vs. Profit — Scatter Plot

**Business Question Answered:**
Is there a relationship between the discount level applied to an order and the resulting profit? Does discounting help or harm the business?

**Why This Chart Type:**
A scatter plot is the definitive chart type for exploring relationships between two continuous numeric variables. Each point represents one order. The viewer can immediately perceive the direction (positive or negative), strength, and shape of the relationship between discount level (X) and profit (Y). A trend line is added to quantify the relationship statistically.

**Fields Used:**
- X-axis: `Discount` (0 to 0.35)
- Y-axis: `Profit`
- Color: `Category` — three colors (Furniture, Office Supplies, Technology) to show whether the discount-profit relationship differs by category
- Size: `Sales` (larger circles = higher-value orders)
- Trend line: Linear with 95% confidence interval

**Design Principle Applied:**
- **Show the data, not a summary**: The scatter plot preserves individual order-level detail, allowing the viewer to see outliers and clusters that an aggregate bar chart would hide.
- **Reference line at Profit = 0**: A horizontal reference line at zero immediately separates profitable orders (above) from loss-making orders (below), making the damage of high discounts visually obvious.
- **Color for categorical separation**: Three colors allow the viewer to see that Furniture (under heavy discount) is the category most likely to go into loss territory.

**Mistake Avoided:**
Avoided a bar chart for this view — aggregating discount into buckets would hide the continuous relationship and the spread of individual order outcomes. Avoided overplotting by using transparency (alpha ~60%) so dense clusters remain visible rather than becoming solid blocks.

---

## Chart 6: Shipping Performance — Horizontal Bar Chart with Average Line

**Business Question Answered:**
Which shipping mode is slowest? How does delivery delay vary by ship mode, and which modes are associated with better or worse outcomes?

**Why This Chart Type:**
A horizontal bar chart sorted by average delivery days makes the ranking of shipping modes immediately clear. An average delivery day reference line shows the overall benchmark. The chart is supplemented with order count labels to give context (a slow mode used rarely is different from a slow mode used 58% of the time).

**Fields Used:**
- Rows: `Ship Mode` (sorted descending by Avg. Delivery Days)
- Columns: `AVG([Delivery Days])` — using the Shipping Delay Bucket calculated field for color
- Label: Average delivery days and order count
- Color: Traffic light (green = fast, red = slow) using the `Shipping Delay Bucket` calculated field

**Design Principle Applied:**
- **Traffic light color**: Green/amber/red colour coding triggers an immediate intuitive response — no legend is needed to understand that red means "slow."
- **Sort by the decision-relevant variable**: Sorted by delivery speed (slowest at top) because the business question is about identifying the slowest modes, not alphabetical order.
- **Context labels**: Order count labels on each bar show that Standard Class is not just slow but also the dominant mode — amplifying the business significance of the finding.

**Mistake Avoided:**
Avoided a line chart, which would imply continuous change between ship mode categories (they are nominal, not ordinal). Avoided a pie chart, which would show proportional share of orders but not delivery speed — an entirely different question.

---

## Chart 7: Return Analysis — Heat Table (Highlight Table)

**Business Question Answered:**
Where are returns concentrated? Which combination of category and customer segment creates the highest return risk?

**Why This Chart Type:**
A highlight table (heat map grid) is the most compact way to show a two-dimensional categorical breakdown. The colour intensity encodes return rate, allowing the viewer to immediately spot the hottest cells (highest return risk combinations) without reading individual numbers. It is more space-efficient than a bar chart for a 3×3 or 3×4 matrix.

**Fields Used:**
- Rows: `Category` (Furniture, Office Supplies, Technology)
- Columns: `Customer Segment` (Consumer, Corporate, Home Office)
- Color: `Return Rate` calculated field — single hue sequential palette (light = low return rate, dark = high return rate)
- Label: Return rate percentage shown in each cell

**Design Principle Applied:**
- **Preattentive colour**: Dark cells draw the eye before the viewer reads any number, directing attention to the highest-risk combinations automatically.
- **Single-hue sequential palette**: A single-hue palette (e.g., white to dark red) avoids false dichotomies — every cell is compared on the same continuous scale.
- **Grand total row/column**: Row and column totals at the margin provide summary context without requiring a separate chart.

**Mistake Avoided:**
Avoided a multi-bar grouped chart, which would require 9 bars and be harder to spot patterns in. Avoided a pie chart, which cannot show a two-way breakdown. Avoided using the default Tableau blue-orange diverging palette, which implies that some cells are "positive" and some "negative" — here all return rates are negative outcomes, so a single-hue scale is more honest.

---

## KPI Cards — Big Number Tiles

**Business Question Answered:**
What are the five headline metrics leadership needs to see at a glance before examining any charts?

**Why This Design:**
KPI cards (big number tiles) provide instant numerical anchors. They require zero chart interpretation — the number is the message. Placed at the top of the dashboard, they set the context for everything below.

**KPIs Displayed:**
| KPI Card | Metric | Formatted As |
|----------|--------|-------------|
| Total Sales | ₹21.70 Crore | ₹ with Crore suffix |
| Total Profit | ₹3.33 Crore | ₹ with Crore suffix |
| Profit Margin | 15.35% | % with 2 decimal places |
| Return Rate | 4.55% | % with 2 decimal places |
| Total Orders | 4,200 | Integer with comma separator |

**Design Principle Applied:**
- **Hierarchy through size**: KPI numbers are in the largest font on the dashboard — the eye goes there first.
- **Consistent currency formatting**: All monetary values use INR (₹) and are formatted in Crore (1 Crore = 10 million) to match the Indian business context.
- **Neutral gray background**: Cards use a light gray background tile to visually separate them from the chart area without competing for attention.

**Mistake Avoided:**
Avoided gauge charts (speedometer-style) for KPIs, which add visual complexity without additional information. Avoided sparklines inside KPI cards unless a prior-period comparison reference was available.

---

## General Design Principles Applied Throughout the Dashboard

| Principle | How Applied |
|-----------|------------|
| **Consistent color language** | Each customer segment, category, and region has a fixed color used across all charts |
| **Minimal clutter** | Gridlines are light gray, borders are removed from chart frames, axis titles are concise |
| **Sort for instant insight** | All bar charts are sorted by the primary measure, not alphabetically |
| **Avoid chartjunk** | No 3D effects, no shadow, no decorative icons, no background images |
| **Business-friendly number formatting** | Sales shown in Crore (₹X.XX Cr), not in raw rupees (₹217,017,651) |
| **Readable at distance** | Minimum font size 11pt for labels; dashboard tested at 1280×720 resolution |
| **Filters in a single location** | All filters are grouped in a side panel, not scattered across the dashboard |
| **White space as a design tool** | Adequate padding between charts prevents visual crowding |
