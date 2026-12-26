# Mini #23 — Python Data Visualisation Pack (matplotlib + seaborn) — Full Documentation

I am Muhammad Hashir. I built this project to show how I choose and build charts in Python. It takes one small shop dataset and draws it ten ways: a line chart, a bar chart, a grouped bar, a histogram, a box plot, a scatter, a heatmap, a pairplot, a dual-axis chart, and small multiples. Each chart answers one question. Each chart ships with the exact data behind it.

All data in this project is SAMPLE / DEMO data. The store is fictional. I named it "Noor Electronics". The orders, products, and daily traffic are fictional too. I do not claim any of it as real client data or real business data.

## 1. Overview

This is my data visualisation pack. It uses matplotlib for eight techniques and seaborn for two. It sits next to Mini #19, my groupby pack, and Mini #22, my merging and joining pack. The shop is the same fictional Noor Electronics shop as my Mini #1 and Mini #3 SQL projects. The clean base is the same too: 32 clean orders, 52 clean order lines, and PKR 346,800 of revenue, from January to June 2026.

Unlike Mini #22, this pack charts the clean base only. The planted mess from Mini #22 — duplicate keys, orphan lines, the bad customer key — is not reproduced here. A visualisation pack needs true numbers to chart. The mess already has its own pack.

One extra file supports technique 8. It is a June 2026 daily traffic file: 30 days of website sessions, store visitors, ad spend, and orders. Its 7 order days are exactly the 7 June order dates in the order book, so the traffic file reconciles with the sales data instead of floating free.

The ten techniques are:

1. Line chart — monthly revenue trend.
2. Bar chart — revenue by category.
3. Grouped bar — revenue by category and month.
4. Histogram — order-value distribution.
5. Box plot — line revenue by category.
6. Scatter — quantity against line revenue, coloured by category.
7. Heatmap — category by month revenue.
8. Pairplot — June daily traffic, sessions, visitors, and ad spend.
9. Dual-axis chart — revenue bars and order-count line, peak annotated.
10. Small multiples — monthly trend per category, one panel each.

One question runs through the whole pack. Which chart answers this question, and can I trust the picture? My answer has two parts. First, pick the chart by the question, not by habit. Trend wants a line. Comparison wants a bar. Shape wants a histogram. Spread wants a box. Relationship wants a scatter. Second, every chart ships its data. Each PNG has a matching CSV of the exact plotted values. Anyone can re-plot the CSV and get the same picture. A chart without its data is a claim, not evidence.

The check script has 372 checks. All 372 pass. It recomputes every number from the raw CSV files using only the Python standard library, with no pandas. It also checks that every chart PNG is a real PNG, larger than 10 KB, and at least 800 by 500 pixels.

## 2. Business problem

A manager does not read a table of 52 order lines. A manager looks at a picture and decides. That makes the picture powerful and dangerous at the same time. The same true numbers can look flat or dramatic, depending on where the axis starts. A peak can look like a triumph until someone asks how many orders made it.

The questions this pack answers are the ones a working analyst asks every week:

- Is revenue rising, falling, or flat over time?
- Which category brings in the most money?
- Which category leads in which month? Does the lead rotate?
- Where does the typical order value sit? How wide is the spread?
- How much do line values vary inside each category? What is extreme?
- Does buying more units mean a bigger line?
- Where is the hot spot in the month-by-category table?
- How do sessions, visitors, and ad spend move together?
- Do revenue and order count rise together? Where is the peak?
- Behind one rising total, whose shape is different?

Each question has a right chart and several wrong ones. A pie chart cannot show a trend. A line chart cannot compare four category totals as clearly as bars. A bar chart of averages hides the spread that a box plot shows. A scatter of two variables cannot scan three variables the way a pairplot can.

The traps are just as important as the chart choice:

- A truncated axis lies with true numbers. Monthly revenue from a zero baseline and from a PKR 30,000 baseline tells two different stories with the same values.
- Bars in data order hide the ranking. Bars sorted by value show it at a glance.
- Bins chosen after looking at the data can manufacture a shape. Bins fixed before plotting cannot.
- A box hides bimodality. It shows quartiles, not clusters.
- Correlation is not causation. Two lines moving together do not prove one caused the other.
- A rainbow heatmap palette lies about magnitude. A single-hue sequential scale does not.
- Dual axes with unrelated scales make lines cross by accident. Both axes must start at zero and be labelled.
- Small multiples with different y-scales make equal slopes mean different things. The scale must be shared.

So the problem I set myself was this. Build ten charts, one per question. Name the common mistake each chart avoids. Ship the data behind every chart. Then prove every number again with an independent check script, so the pictures can be trusted.

## 3. What it delivers

The project delivers ten charts, ten matching data files, one summary file, and one findings write-up. It also delivers the scripts that make all of them, a check script, and a test runner.

The headline numbers, all verified from the code and the data, are:

| Measure | Value |
|---|---|
| Clean orders / clean lines | 32 / 52 (Jan–Jun 2026) |
| Clean revenue | PKR 346,800 |
| Units sold | 81 |
| Peak month | 2026-06, PKR 94,200, 7 orders, 27.16% of total |
| Lowest month | 2026-03, PKR 30,500, 4 orders |
| January to June growth | +153.91% |
| Top category | Kitchen, PKR 106,000, 30.57% |
| Smallest category | Stationery, PKR 31,200, 9.00% |
| Zero-revenue cells | 2: Jan Furniture, Feb Stationery |
| Order value mean / median | PKR 10,837.50 / PKR 10,250 |
| Order value min / max | PKR 2,400 / PKR 20,400 |
| Orders PKR 5,000–15,000 | 20 of 32, 62.50% |
| Histogram bins | 5, 11, 9, 5, 2 |
| Quantity vs revenue | Pearson r = −0.151 |
| Hottest heatmap cell | 2026-06 Kitchen, PKR 43,500 |
| Coldest non-zero cell | 2026-01 Kitchen, PKR 3,200 |
| June traffic | 7,649 sessions, 2,382 visitors, PKR 45,600 ad spend |
| June conversion | 7 orders, 0.092% of sessions |
| Traffic correlations | sessions–visitors r = 0.995, sessions–ad spend r = 0.997 |
| Checks | 372 passing |

Monthly revenue is January PKR 37,100, February PKR 50,000, March PKR 30,500, April PKR 62,100, May PKR 72,900, and June PKR 94,200. Those six values sum to PKR 346,800. Category revenue also sums to PKR 346,800. Order values also sum to PKR 346,800. Three different groupings, one total. That reconciliation is the backbone of the pack.

The ten techniques, with their chart type and data rows, are:

| # | Technique | Tool | Data rows |
|---|---|---|---|
| 1 | Line chart, monthly revenue | matplotlib | 6 |
| 2 | Bar chart, revenue by category | matplotlib | 4 |
| 3 | Grouped bar, category by month | matplotlib | 24 |
| 4 | Histogram, order values | matplotlib | 5 |
| 5 | Box plot, line revenue by category | matplotlib | 52 |
| 6 | Scatter, quantity vs revenue | matplotlib | 52 |
| 7 | Heatmap, category by month | seaborn | 6 |
| 8 | Pairplot, June daily traffic | seaborn | 30 |
| 9 | Dual-axis, revenue and orders | matplotlib | 6 |
| 10 | Small multiples, trend per category | matplotlib | 24 |

Each technique writes one PNG and one CSV with the same base name in `outputs/`. For example, technique 1 writes `technique_01_monthly_revenue.png` and `technique_01_monthly_revenue.csv`.

`outputs/summary.json` holds the headline numbers in machine-readable form. It has 54 top-level keys, including nested objects for monthly revenue, category revenue, the category-by-month matrix, box-plot quartiles, and per-category peak months. `outputs/findings.md` is the teaching write-up. For each chart it says what the chart shows, when to use that chart type, and one common mistake.

## 4. Data

All data is SAMPLE / DEMO data. I generated it with `src/generate_data.py`. The generator has no randomness at all. The orders, lines, products, and traffic days are written out as fixed lists in the script. Running it again produces the identical files, byte for byte. I verified this in a clean copy of the project, and the check script verifies it on every run.

There are four raw files in `data/raw/`.

### orders_SAMPLE.csv — 32 rows

One row per order. Columns: `order_id`, `customer_id`, `order_date`. Order ids run 1 to 32. Customer ids run 1 to 10. Ten customers placed the 32 orders. Order dates run from 2026-01-08 to 2026-06-28. Orders per month are January 5, February 6, March 4, April 5, May 5, and June 7.

There is no customers file in this pack. The customer id is carried on the order, but no chart groups by customer. The pack does not need customer names or cities, so it does not ship them.

### order_items_SAMPLE.csv — 52 rows

One row per order line. Columns: `line_id`, `order_id`, `product_id`, `quantity`, `unit_price_pkr`. Line ids run 1 to 52. Product ids run 1 to 8. Quantity per line runs from 1 to 5. Total units sold are 81.

Line revenue is always quantity times unit price. The 52 lines total PKR 346,800. The largest single line is PKR 18,000, one Office Chair. The check script tests the total, the units, the maximum quantity, and the maximum line revenue.

### products_SAMPLE.csv — 9 rows

One row per product. Columns: `product_id`, `product_name`, `category`, `price_pkr`. Each product is listed once. This is the clean catalogue, with no duplicate key.

| ID | Product | Category | Price (PKR) |
|---|---|---|---|
| 1 | Wireless Mouse | Electronics | 2,500 |
| 2 | Mechanical Keyboard | Electronics | 8,500 |
| 3 | Laptop Stand | Electronics | 4,500 |
| 4 | Office Chair | Furniture | 18,000 |
| 5 | Desk Lamp | Furniture | 4,200 |
| 6 | Notebook Set | Stationery | 1,200 |
| 7 | Ceramic Mug Set | Kitchen | 3,200 |
| 8 | Dinner Set 24pc | Kitchen | 14,500 |
| 9 | Bluetooth Speaker | Electronics | 6,500 |

Four categories appear. Electronics has three products in the catalogue. Furniture has two. Kitchen has two. Stationery has one. Product 9, the Bluetooth Speaker, never sold. No chart can show it, because it has no revenue. Eight products sold.

Category line counts are Electronics 19 lines, Kitchen 14, Furniture 10, and Stationery 9. Those counts sum to 52.

### daily_traffic_SAMPLE.csv — 30 rows

One row per day in June 2026. Columns: `date`, `website_sessions`, `store_visitors`, `ad_spend_pkr`, `orders`. This is the supplementary file for technique 8. It is the only file that is not part of the order book.

Sessions per day run from 178 to 356. Visitors per day run from 49 to 121. Ad spend per day runs from PKR 900 to PKR 2,300. The `orders` column is 0 or 1. Seven days have an order. Those days are 2, 5, 12, 18, 20, 25, and 28 June. They are exactly the seven June order dates in the orders file.

Totals are 7,649 sessions, 2,382 visitors, PKR 45,600 ad spend, and 7 orders. Conversion is 7 divided by 7,649, which is 0.092% of sessions, rounded to three decimals.

The traffic file is illustrative, not causal. Sessions, visitors, and ad spend move together because I wrote them to move together. The correlations, r = 0.995 and r = 0.997, teach pairplots. They do not prove that ads cause orders.

### How the demo data was designed

The clean base comes first. It is the same shop data as Mini #1 and Mini #3, so the clean totals reconcile across my portfolio: 32 orders, 52 lines, PKR 346,800. Monthly revenue, category revenue, and order values all sum to that total.

The data has the shapes a visualisation pack needs. Revenue rises over six months with one clear dip in March. Three categories finish within PKR 2,000 of each other, and the fourth trails far behind. Two month-by-category cells are genuinely zero. Order values spread from PKR 2,400 to PKR 20,400 with the bulk in the middle. Line values inside Furniture swing from a PKR 4,200 lamp to a PKR 18,000 chair. Quantity and line revenue barely move together, because price decides the line total.

I did not plant a fake trend and then discover it. The numbers are the clean base, and the charts describe them honestly. Six months and 52 lines cannot prove a market trend. They can show what a trend, a dip, a zero cell, and a weak correlation each look like.

## 5. Architecture / pipeline

The pipeline has four Python scripts in `src/`. Data flows in one direction.

```text
src/generate_data.py
    writes 4 CSVs in data/raw/
        |
src/build_charts.py
    reads the raw CSVs, joins lines to products and orders
    writes 10 PNG charts in outputs/
    writes 10 technique CSVs in outputs/
    writes outputs/summary.json
    writes outputs/findings.md
        |
src/checks.py
    reads the raw CSVs and every output
    recomputes every number with the standard library only
    checks every PNG is real, large enough, and big enough
    re-runs the generator and the chart build
    prints one PASS / FAIL summary, exits 0 only if all pass
        |
src/run_tests.py
    runs src/checks.py and prints a one-line PASS / FAIL verdict
```

The generator is deterministic, so the sample data never drifts. `build_charts.py` is the analysis and the charting in one script. It uses pandas for the tables, numpy for the histogram and correlations, matplotlib for eight charts, and seaborn for the heatmap and pairplot.

`checks.py` is the independent proof. It uses only the Python standard library for its recomputation. It does not import pandas. That matters. If the build and the check shared the same code path, a shared mistake could pass both. Here the check rebuilds monthly revenue, category revenue, order values, quartiles, and correlations a second way.

One part of `checks.py` deserves a clear note. To prove the build is reproducible, the check script re-runs `build_charts.py` in the project root. That rewrites the outputs in place. Then it compares the new summary with the summary it read at the start. In my run, every output file was byte-identical before and after the check run. But a reader should know that `checks.py` is not read-only. It rebuilds the charts as part of checking them.

Shared chart style lives at the top of `build_charts.py`. Font sizes are fixed. Figure resolution is 150 dpi. Every chart carries the same source line at the bottom: SAMPLE data, Noor Electronics, fictional store, January to June 2026. Category colours are fixed across charts. Electronics is blue, Furniture is orange, Kitchen is green, and Stationery is purple. The same category is the same colour in every chart that uses colour by category.

Months and categories are derived from the data, with a preferred display order first. If new months or categories appear in the data, they are charted instead of silently dropped. New categories get colours from a spare colour list.

The dependencies are in `requirements.txt`:

```text
pandas>=2.0,<3
matplotlib>=3.7,<4
seaborn>=0.12,<1
numpy>=1.24,<2
```

Money handling is simple. Quantities and prices are integers. Line revenue is quantity times unit price, an integer. Shares and growth percentages are rounded to two decimals. Correlations are rounded to three decimals.

## 6. Database design

There is no database in this project. There is no SQL, no SQLite file, and no server. The data design is a flat-file design, and I keep it that way on purpose. The skill being shown here is visualisation, not database work. Other minis in my portfolio cover SQL and star schemas. Mini #3 covers the same shop with SQL joins.

The flat-file design still has a clear structure:

- `orders` is the order header table. One row per order. Key: `order_id`. It carries the customer id and the order date.
- `order_items` is the order line table. One row per line. Key: `line_id`. It points at `orders` through `order_id` and at `products` through `product_id`.
- `products` is the product dimension. Key: `product_id`. It carries the product name, category, and catalogue price.
- `daily_traffic` is a daily summary table. One row per June day. Key: `date`. It reconciles with the order book through the seven June order dates.

The chart script joins order lines to products to get the category, and to orders to get the month. That joined table, 52 rows, is the single source for nine of the ten techniques. Technique 8 uses the traffic file instead.

The output design matters as much as the input design. Every chart has a matching CSV at the same grain as the picture:

- Monthly charts ship six rows, one per month.
- The category bar ships four rows, one per category.
- Category-by-month charts ship 24 rows, one per month and category pair, or a six-row matrix for the heatmap.
- The histogram ships five rows, one per bin.
- The box plot and scatter ship all 52 lines, because those charts plot every line.
- The pairplot ships all 30 traffic days, because it plots every day.

That is the design rule. The CSV grain matches the chart grain. Nothing plotted is hidden, and nothing in the CSV is unplotted, except for a few clearly named extra columns like share percentages.

If this were real shop data, I would land these files in database tables and build the chart tables as views. For a teaching pack, CSV files keep every step visible. A reader can open any output and see the whole plotted dataset.

## 7. Transformation & analysis logic

This section explains each technique. It gives the chart choice, the exact transformation, and the result. It also names the common mistake each technique avoids.

### Technique 1 — Line chart, monthly revenue trend

Transformation: join lines to orders, take the month of each order date, sum line revenue by month, and count distinct orders by month. Average order value is revenue divided by orders.

Monthly revenue is January PKR 37,100 on 5 orders, February PKR 50,000 on 6, March PKR 30,500 on 4, April PKR 62,100 on 5, May PKR 72,900 on 5, and June PKR 94,200 on 7. Average order value by month is PKR 7,420.00, PKR 8,333.33, PKR 7,625.00, PKR 12,420.00, PKR 14,580.00, and PKR 13,457.14.

Month-on-month growth is February +34.77%, March −39.00%, April +103.61%, May +17.39%, and June +29.22%. January has no previous month, so its growth value is empty in the summary. June revenue is 2.54 times January revenue. January to June growth is +153.91%.

The chart is a line with a marker on each month and the value labelled above each point. The y-axis starts at zero and rises to 115% of the peak value, so the labels have room. A line chart answers the direction question. Is it rising, falling, or flat? The common mistake is starting the y-axis above zero to exaggerate the slope. This chart starts at zero.

### Technique 2 — Bar chart, revenue by category

Transformation: join lines to products, sum line revenue by category, count lines by category, and compute each category's share of total revenue. Bars are sorted largest to smallest.

Kitchen leads at PKR 106,000, which is 30.57% of revenue, from 14 lines. Furniture is second at PKR 105,600, 30.45%, from 10 lines. Electronics is third at PKR 104,000, 29.99%, from 19 lines. Stationery trails at PKR 31,200, 9.00%, from 9 lines.

The top three categories sit within PKR 2,000 of each other. Electronics needs 19 lines to make about what Furniture makes in 10 lines. That difference in line count is in the CSV, next to the revenue. A bar chart compares totals across a few named groups. The common mistake is sorting bars by the order the data arrived in. Here the bars run largest to smallest, and each bar is labelled with its value and share.

### Technique 3 — Grouped bar, category by month

Transformation: pivot line revenue into a month-by-category matrix, with zero filled where a category sold nothing in a month. The CSV melts that matrix back into 24 rows, one per month and category pair.

The matrix is:

| Month | Electronics | Furniture | Kitchen | Stationery |
|---|---|---|---|---|
| 2026-01 | 19,500 | 0 | 3,200 | 14,400 |
| 2026-02 | 16,000 | 8,400 | 25,600 | 0 |
| 2026-03 | 7,000 | 4,200 | 14,500 | 4,800 |
| 2026-04 | 8,500 | 36,000 | 12,800 | 4,800 |
| 2026-05 | 36,500 | 26,400 | 6,400 | 3,600 |
| 2026-06 | 16,500 | 30,600 | 43,500 | 3,600 |

All values are PKR. No category wins every month. Electronics leads January. Kitchen leads February, March, and June. Furniture leads April. Electronics leads May. Two cells are genuinely zero: Furniture in January and Stationery in February. The chart shows the gap instead of hiding it. A zero is information.

A grouped bar answers a two-dimension question: when, and what. The common mistake is too many groups per cluster. Four categories per month is readable. Ten would be noise.

### Technique 4 — Histogram, order-value distribution

Transformation: sum line revenue by order to get 32 order values. Count them into five fixed bins of PKR 5,000: 0 to 5,000, 5,000 to 10,000, 10,000 to 15,000, 15,000 to 20,000, and 20,000 to 25,000.

The bin counts are 5, 11, 9, 5, and 2. They sum to 32. Shares are 15.62%, 34.38%, 28.12%, 15.62%, and 6.25%. Twenty of 32 orders, 62.50%, fall between PKR 5,000 and PKR 15,000.

Order values run from PKR 2,400 to PKR 20,400. The mean is PKR 10,837.50. The median is PKR 10,250. The mean sits above the median, pulled up by the larger orders. A histogram answers the shape question. Where is the bulk, and how long is the tail? The common mistake is picking bins after looking at the answer. The PKR 5,000 bins here were fixed in the code before plotting.

One honest note. The chart draws the bins as separate bars with gaps, using a bar chart of bin counts. A classic histogram draws touching bars, because the bins are continuous ranges. The counts are exact either way, and the CSV gives the bin edges. Section 12 notes the styling choice.

### Technique 5 — Box plot, line revenue by category

Transformation: take all 52 line revenues, group them by category, and draw one box per category. The CSV ships every line revenue with its category, sorted by category and value, so the quartiles can be recomputed exactly.

The box statistics are:

| Category | Lines | Min | Q1 | Median | Q3 | Max |
|---|---|---|---|---|---|---|
| Electronics | 19 | 2,500 | 3,500 | 5,000 | 8,500 | 8,500 |
| Furniture | 10 | 4,200 | 4,200 | 8,400 | 18,000 | 18,000 |
| Kitchen | 14 | 3,200 | 3,200 | 6,400 | 13,275 | 14,500 |
| Stationery | 9 | 1,200 | 2,400 | 3,600 | 4,800 | 6,000 |

All values are PKR. Furniture lines swing widest. The median is PKR 8,400 and the maximum is PKR 18,000. One Office Chair at PKR 18,000 is 15 times one Notebook Set at PKR 1,200. Electronics lines cluster tighter, with a median of PKR 5,000. Kitchen's median is PKR 6,400. Stationery's median is PKR 3,600.

A box plot compares distributions side by side, especially spread. The common mistake is reading the box as the whole story. A box hides bimodality. Furniture is the example here: its lines are lamps at PKR 4,200, lamp pairs at PKR 8,400, and chairs at PKR 18,000. The box summarises that. The CSV shows it.

### Technique 6 — Scatter, quantity vs line revenue

Transformation: plot every line once. The x value is quantity, from 1 to 5. The y value is line revenue. Points are coloured by category. The CSV ships all 52 lines with product name, category, quantity, unit price, and line revenue.

Quantity barely moves revenue. The Pearson correlation is r = −0.151. That is a weak negative relationship, close to no relationship. A 5-unit Notebook Set line is PKR 6,000. A 1-unit Office Chair line is PKR 18,000. Price, not volume, decides the line total. Total units sold are 81 across 52 lines. The maximum quantity on a line is 5. The maximum single-line revenue is PKR 18,000.

A scatter hunts a relationship between two numbers. The common mistake is reading correlation as causation. This scatter shows the two barely move together. It does not say why. The why is in the price column: cheap products sell in higher quantities, and expensive products sell one at a time.

One honest note. Many points share the same quantity and revenue, so points overlap exactly. For example, six Kitchen lines sit at quantity 1 and PKR 3,200. The chart shows one point there, not six. The CSV holds all 52 lines. Section 12 notes the overplotting.

### Technique 7 — Heatmap, category by month revenue

Transformation: the same month-by-category matrix as technique 3, drawn as a seaborn heatmap. Categories are rows. Months are columns. Each cell is annotated with its exact PKR value. The CSV is the six-row matrix itself.

The hottest cell is June Kitchen at PKR 43,500. The coldest non-zero cell is January Kitchen at PKR 3,200. The two zero cells, January Furniture and February Stationery, are also in the matrix and annotated as zero.

Colour makes the pattern visible in one glance. Kitchen heats up late. Furniture peaks in April. Electronics peaks in May and fades in June. A heatmap fits when a two-way table is too wide to read as numbers alone. The common mistake is a rainbow palette that lies about magnitude. This heatmap uses a single-hue sequential scale, and every cell also carries its number, so colour is never the only evidence.

Techniques 3 and 7 show the same matrix two ways on purpose. The grouped bar is better for comparing values inside one month. The heatmap is better for spotting the hot spot across the whole table. Same data, different question, different chart.

### Technique 8 — Pairplot, June daily traffic

Transformation: take the 30 June traffic days. Plot every pair of the three numeric variables — website sessions, store visitors, and ad spend — as scatter panels, with a kernel density estimate on the diagonal. Days with an order are coloured orange. Days without an order are grey. The CSV ships all 30 days.

Sessions and visitors track tightly, with r = 0.995. Sessions and ad spend track even more tightly, with r = 0.997. Order days sit on the higher-traffic side of the panels, but they do not separate cleanly from non-order days. Traffic helps. It does not decide.

A pairplot scans several numeric variables for relationships at once. Three variables make a readable grid. The common mistake is pair-plotting ten or more variables. The grid explodes and nothing can be read.

The honest limit matters most here. The traffic data was written to move together. The near-perfect correlations are built in. This technique teaches the chart type. It does not prove that ad spend causes sessions, visitors, or orders. Conversion is 7 orders from 7,649 sessions, 0.092%. Seven order days in 30 is a small base for any claim.

### Technique 9 — Dual-axis chart, revenue and order count

Transformation: monthly revenue as bars on the left axis. Monthly order count as a line on the right axis. The peak month is annotated with an arrow. The CSV ships month, revenue, orders, and revenue share.

Revenue and order count rise together, except in March. June is the peak: PKR 94,200, 7 orders, 27.16% of all six-month revenue. March breaks the pattern. Revenue falls to PKR 30,500 while orders only dip to 4. So March is a small-basket month, not just a quiet month. Average order value in March is PKR 7,625.00, against PKR 14,580.00 in May.

Revenue share by month is January 10.70%, February 14.42%, March 8.79%, April 17.91%, May 21.02%, and June 27.16%. The shares sum to 100%.

A dual-axis chart fits two series that share a time axis but not a scale. The common mistake is two axes with unrelated scales that make lines cross by accident. Both axes here start at zero. Both are labelled. The annotation states the peak values in words, so the reader does not have to estimate them from the axes.

### Technique 10 — Small multiples, monthly trend per category

Transformation: one line panel per category, four panels in a two-by-two grid. Every panel uses the same months and the same y-scale. Each panel title gives the category total. Each panel annotates its peak month. The CSV ships 24 rows: month, category, revenue, and share of that category's total.

Per-category peak months are Electronics in May at PKR 36,500, Furniture in April at PKR 36,000, Kitchen in June at PKR 43,500, and Stationery in January at PKR 14,400. Four different shapes sit behind one rising total. Stationery does most of its business early: January alone is 46.15% of its six-month total. Kitchen does the opposite: June alone is 41.04% of its total.

Small multiples compare the same trend across groups without overplotting four lines on one axis. The common mistake is letting each panel have its own y-scale. Then equal-looking slopes mean different things. Here the y-axis is shared, so a slope means the same rupees in every panel.

## 8. Outputs

All outputs live in `outputs/`. There are twenty-two files there: ten PNG charts, ten technique CSV files, `summary.json`, and `findings.md`.

Every chart carries a title that states the finding, axis labels with units, and the SAMPLE data source line. Bar charts label each bar with its value. The line chart labels each point. The heatmap annotates each cell. The dual-axis chart annotates the peak. The small multiples annotate each panel's peak. A reader should not need to guess a value from an axis.

Chart sizes are fixed in the code. Most charts are 10 by 6 inches. The grouped bar is 11 by 6 inches, because it holds 24 bars. The small multiples figure is 10 by 7 inches, for the two-by-two grid. All charts render at 150 dpi. The shipped PNG files measure from 1,323 to 1,498 pixels wide and from 867 to 1,191 pixels tall. Every chart is well above the 800 by 500 pixel floor the checks enforce. File sizes run from about 46 KB to about 177 KB.

`findings.md` is the deliverable a person reads first. It gives the headline table, then one short section per chart: what it shows, when to use it, and one common mistake. It ends with five lessons. The headline numbers in it are written by `build_charts.py` from the computed summary. Some chart paragraphs carry fixed sample numbers in the template text. Section 12 lists that honestly. The check script searches the findings file and the README for the key figures, including PKR 346,800, PKR 94,200, PKR 106,000, PKR 30,500, PKR 43,500, 7,649 sessions, PKR 45,600 ad spend, the order-value mean and median, +153.91% growth, 62.50%, 27.16%, 0.092% conversion, and r = −0.151. If a headline number changes and the text does not, the check fails.

`summary.json` is the same headline set for a machine. It includes monthly revenue and orders, peak and lowest months, month-on-month growth, average order value by month, category revenue, shares and line counts, the full category-by-month matrix, zero cells, order-value statistics, histogram bins, box-plot quartiles, the scatter correlation, heatmap extremes, June traffic totals and correlations, per-category peak months, and the row count of every technique file.

## 9. Data-quality checks

`src/checks.py` is the quality gate. It has 372 checks. All 372 pass. It exits with code 0 only when every check passes. Any failure prints the failed check names and exits with code 1. A missing input file or unreadable JSON reports a clean failure instead of a traceback.

The checks fall into these groups:

- Raw orders. Thirty-two rows. Ids 1 to 32 unique. All customer ids are plain numbers.
- Raw items. Fifty-two rows. Line ids 1 to 52 unique. Total revenue PKR 346,800. Total units 81. Maximum quantity 5. Maximum line revenue PKR 18,000.
- Raw products. Nine rows. Ids 1 to 9 unique, with no duplicate key.
- Raw traffic. Thirty rows, June 1 to 30 in order. Seven order days. The order days are the seven June order dates. Sessions total 7,649. Visitors total 2,382. Ad spend totals PKR 45,600.
- Recomputed aggregates. Monthly revenue and orders per month. Category revenue and line counts. The category-by-month matrix, its two zero cells, its hottest cell, and its coldest non-zero cell. Order-value minimum, maximum, mean, and median. Histogram bins. Box-plot quartiles per category. The scatter correlation. The traffic correlations and conversion. Month-on-month growth. January to June growth. June share of total. June as 2.54 times January. The top three categories within PKR 2,000. One chair as 15 times a notebook set. Per-category peak months and per-month category leaders.
- Summary values. Every headline value in `summary.json` is compared with a recomputed value, including the nested monthly, category, matrix, histogram, box, heatmap, growth, average-order-value, peak-month, order-day, and technique-row-count values.
- Technique files. Headers checked exactly. Technique 1 revenue, orders, and average order value per month. Technique 2 row order largest first, revenues summing to PKR 346,800, revenue, lines, and share per category. Technique 3 every cell against the matrix, summing to PKR 346,800. Technique 4 bin counts, bin edges, and shares summing to 100. Technique 5 all 52 line revenues and categories against the raw files. Technique 6 quantity times price equals revenue, and product name, for all 52 lines. Technique 7 the full matrix. Technique 8 all 30 rows against the raw traffic file, orders summing to 7. Technique 9 revenue and orders against technique 1, shares summing to 100. Technique 10 every cell against the matrix, shares within each category summing to 100.
- Chart PNGs. For each technique number 1 to 10, exactly one PNG must exist. It must have a valid PNG header. It must be larger than 10 KB. It must be at least 800 by 500 pixels. That is 40 chart checks.
- Text checks. The findings file and the README must carry the key figures and the SAMPLE banner, and must never claim real client work. The findings box medians must match the README formatting, with no stray decimal or parenthesis.
- Generator determinism. The check script re-runs the generator into a temporary directory and byte-compares all four raw CSV files.
- Build reproducibility. The check script re-runs `build_charts.py` and compares the new summary with the original summary. They must be identical.
- Repo furniture. Requirements must name pandas, matplotlib, and seaborn. The `.gitignore` must exist. The data README must exist. The test runner must exist. The summary clean-line count must equal the technique 5 row count. The suite must run at least 350 checks, so it cannot silently shrink.

One honest note about this document. There is no inventory or file-count check that counts every file in the repo. The chart checks count PNG files per technique, and adding a markdown file does not affect them. Adding this `DOCUMENTATION.md` file does not break the suite. I ran the suite after adding it, and all 372 checks still pass.

I also rebuilt the project from a clean copy. I deleted all four raw CSV files and every output, then ran the generator, the chart build, the checks, and the test runner, in that order. The regenerated raw files, all ten technique CSVs, `summary.json`, `findings.md`, and all ten PNG charts are byte-identical to the shipped files. The clean rebuild used Python 3.12.3 with pandas 2.1.4, matplotlib 3.6.3, seaborn 0.13.2, and numpy 1.26.4. Those versions meet `requirements.txt` except matplotlib, which is below the stated 3.7 floor and still ran the build. Section 12 notes that.

`src/run_tests.py` is a thin runner. It runs `checks.py`, prints its output, adds a one-line PASS or FAIL verdict, and exits with the same code. It adds no checks of its own.

## 10. How to run / reproduce

From a fresh clone, five steps:

1. Install the dependencies: `pip install -r requirements.txt`. This gives pandas, matplotlib, seaborn, and numpy.
2. Read `outputs/findings.md` and look at the ten PNG charts in `outputs/`. That is the deliverable. The outputs are already in the repo.
3. To regenerate everything, run `python3 src/generate_data.py`, then `python3 src/build_charts.py`.
4. To verify everything, run `python3 src/checks.py`. It must print `372 checks passed, 0 failed`. Or run `python3 src/run_tests.py` for the same checks with a PASS verdict line.
5. To use your own data, replace the four raw CSV files with files that have the same columns. Then run step 3 without the generator, and run step 4. Do not run the generator on your own data. It would overwrite your files with the sample data.

One warning on step 5. The chart titles, several findings paragraphs, the histogram bins, and the scatter x-axis ticks name this sample's story directly. The check script also pins this sample's exact numbers. Your own data needs edits in those places, and the checks need new expected values. Section 12 lists the main spots.

## 11. Results

Revenue rises over the six months, with one clear dip. January is PKR 37,100. June is PKR 94,200, which is 2.54 times January and 27.16% of the whole half-year. March dips to PKR 30,500, down 39.00% month on month, on only 4 orders. April rebounds 103.61%. The rise is real inside the sample. It is also built on small numbers. June is 7 orders. One large order moves a month.

The category story is balance at the top and a long tail. Kitchen, Furniture, and Electronics finish within PKR 2,000 of each other, at about 30% each. Stationery trails at 9.00%. But they earn it differently. Electronics spreads across 19 lines. Furniture concentrates in 10 lines, four of them PKR 18,000 chairs. The bar chart shows the totals. The box plot shows the difference in shape. Both are needed.

The lead rotates by month. Electronics leads January and May. Kitchen leads February, March, and June. Furniture leads April. Stationery never leads a month, and its best month is January. Two cells are zero. A single total per category would hide all of that. The grouped bar and the heatmap show it.

Order values sit in the middle. Twenty of 32 orders fall between PKR 5,000 and PKR 15,000. The median order is PKR 10,250. The mean is PKR 10,837.50. Only two orders pass PKR 20,000. The histogram shows a bulk, not a long tail. For this shop, the typical order is a five-figure basket, and the extremes are rare.

Quantity does not drive line revenue. The correlation is r = −0.151. Cheap stationery sells in fours and fives. Expensive furniture sells one at a time. Price decides the line total. A manager who pushes units without watching price mix would push the wrong lever, at least in this sample.

June traffic moves as one block. Sessions, visitors, and ad spend correlate above 0.99. Order days sit on the higher-traffic side but do not separate cleanly. Conversion is 0.092% of sessions. The honest reading is narrow: in this invented June, busy days were busy in every measure at once. Nothing here proves ads cause orders.

What I take from this pack as an analyst is simple. Pick the chart by the question. Start bars at zero. Sort bars by value. Fix bins before plotting. Share the scale across panels. Label the values. And ship the data with every chart, so the picture can always be checked against the numbers.

## 12. Limitations & honest notes

- SAMPLE data only. The store, the sales, the traffic, and the findings are invented to teach the techniques. The matplotlib and seaborn patterns are real. No finding here is evidence about any real store.
- One shop, six months, 52 lines, 32 orders. The patterns scale. The row counts do not. A histogram of 32 orders shows the shape of the bins, not a law of the market. June's peak is 7 orders. One order more or less changes the story.
- The traffic file is illustrative, not causal. Sessions, visitors, and ad spend correlate above 0.99 because I wrote them to move together. The pairplot teaches the chart type. It does not prove that ads cause sessions, visitors, or orders.
- Product 9 never sold, so no chart shows it. The Bluetooth Speaker sits in the catalogue with PKR 6,500 price and zero revenue. Category charts group by category, so Electronics revenue silently excludes it. That is correct for revenue. A catalogue-coverage question would need a different chart, like the outer merge in Mini #22.
- The histogram is drawn as separated bars, not touching bars. The counts come from a true histogram calculation with fixed PKR 5,000 bins. The drawing uses a bar chart of those counts, with gaps between bins. A classic histogram style would touch. The numbers are exact either way. The look is a bar chart of bins.
- The scatter overplots. Many lines share the same quantity and revenue, so points sit exactly on top of each other. Six Kitchen lines share quantity 1 and PKR 3,200. The chart shows one point there. The CSV holds all 52 lines. Jitter or point size by count would show the stacking. I did not add either, to keep the plotted values exact.
- Box plots hide the clusters inside Furniture and Kitchen. Furniture lines are only three values: PKR 4,200, PKR 8,400, and PKR 18,000. The box summarises them as quartiles. The technique 5 CSV lists every line, so the clusters are one file away. Read the box with the data, not instead of it.
- Chart titles state this sample's findings. Titles like the June peak and the rotating category lead are written as fixed text in `build_charts.py`. They are true for this data. On different data, the titles would need rewriting, even though the plotted values would update.
- Several findings paragraphs carry fixed sample numbers. The headline table is computed from the summary. Parts of the per-chart text, such as the monthly values in technique 1 and the category values in technique 2, are fixed template text. They are correct for this data, and the check script verifies the key figures appear. If the data changed, those paragraphs would need an edit.
- Some chart settings name the sample shape. The histogram bins are fixed at PKR 0 to 25,000 in PKR 5,000 steps. The scatter x-axis ticks are fixed at quantities 1 to 5. The traffic pairplot maps order values 0 and 1 to labels, so a day with two orders would get no label. The March summary values are read by looking for a month ending in `-03`. On different data, those parts need small edits.
- `checks.py` is not read-only. It re-runs `build_charts.py` in the project root to prove reproducibility, which rewrites every output in place. In my run the rewritten files were byte-identical. But anyone running the checks should know the outputs get rebuilt.
- PNG bytes depend on library versions. In my clean rebuild, on the same environment, all ten PNG files were byte-identical. On a different matplotlib or seaborn version, the same charts can render with different bytes. The CSV, JSON, and findings outputs are the stable evidence.
- My rebuild environment had matplotlib 3.6.3, below the `matplotlib>=3.7` floor in `requirements.txt`. The build and checks still ran and passed. The code avoids the box-plot label argument that changed across matplotlib versions, which is why it runs on both old and new versions. A fresh install from `requirements.txt` is still the supported path.
- The README status lines disagree. The top of the README says the pack is built, verified, and published on GitHub. The Published section at the bottom says not published yet, built and verified locally on 23 Nov 2026. One of those lines is stale. The repo itself is the proof of publication. The bottom line needs an update. (Resolved 26 Dec 2026 testing cycle: README Published line now gives the GitHub URL.)
- Colour is the only category encoding in the scatter and grouped bar. The legend names each colour. A reader who cannot separate the colours must use the CSV. Direct labels on the chart would help. I kept the legend approach, which is the standard pattern this pack teaches.

## 13. File structure

```text
mini23-python-data-visualisation/
├── README.md
├── DOCUMENTATION.md          (this file)
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md             (data dictionary)
│   └── raw/
│       ├── orders_SAMPLE.csv
│       ├── order_items_SAMPLE.csv
│       ├── products_SAMPLE.csv
│       └── daily_traffic_SAMPLE.csv
├── outputs/
│   ├── findings.md
│   ├── summary.json
│   ├── technique_01_monthly_revenue.png
│   ├── technique_01_monthly_revenue.csv
│   ├── technique_02_revenue_by_category.png
│   ├── technique_02_revenue_by_category.csv
│   ├── technique_03_category_by_month.png
│   ├── technique_03_category_by_month.csv
│   ├── technique_04_order_value_histogram.png
│   ├── technique_04_order_value_histogram.csv
│   ├── technique_05_line_revenue_by_category.png
│   ├── technique_05_line_revenue_by_category.csv
│   ├── technique_06_quantity_vs_revenue.png
│   ├── technique_06_quantity_vs_revenue.csv
│   ├── technique_07_category_month_heatmap.png
│   ├── technique_07_category_month_heatmap.csv
│   ├── technique_08_june_daily_traffic.png
│   ├── technique_08_june_daily_traffic.csv
│   ├── technique_09_revenue_and_orders.png
│   ├── technique_09_revenue_and_orders.csv
│   ├── technique_10_monthly_trend_per_category.png
│   └── technique_10_monthly_trend_per_category.csv
└── src/
    ├── generate_data.py      (125 lines, deterministic, no randomness)
    ├── build_charts.py       (668 lines, the 10 techniques)
    ├── checks.py             (600 lines, 372 checks)
    └── run_tests.py          (33 lines, test runner)
```

File line counts I verified while writing this document:

- `README.md`: 193 lines.
- `data/README.md`: 99 lines.
- `outputs/findings.md`: 61 lines.
- `outputs/summary.json`: 229 lines, 54 top-level keys.
- `src/generate_data.py`: 125 lines.
- `src/build_charts.py`: 668 lines.
- `src/checks.py`: 600 lines.
- `src/run_tests.py`: 33 lines.

The licence is my standard one. The repo is public for viewing only. Copying, modifying, distributing, or using any part of it needs my written permission.

That is the whole project. One fictional shop, four sample files, ten charts each shipped with its exact data, and 372 independent checks that recompute every number a second way.
