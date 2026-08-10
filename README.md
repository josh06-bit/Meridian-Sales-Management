# Meridian — Sales Management Dashboard

A single-file sales dashboard (`index.html`) served by Google Apps Script (`code.gs`), reading the **Data** sheet of a Google Sheets workbook. Tailwind CSS for layout, Apache ECharts for visualisation, all via CDN. If Apps Script is unreachable the dashboard falls back to a deterministic development dataset so the UI never breaks.

[Online_retail](https://docs.google.com/spreadsheets/d/1OJeJ4kGSH0Ljusr799bY37pWIvmcHI7v6GLzX4vQc-I/edit?usp=sharing)
<br>
[Live dashboard](https://script.google.com/macros/s/AKfycbzmQ5ctfAepy4F_6uMKqs1EyFiQ4TsGMpmmshiU_AQ/dev)

**Views:** Overview · Orders · Products · Customers — all driven by one shared filter state (Day / Month / Year, search, country, minimum line value).

---

<img width="1812" height="910" alt="image" src="https://github.com/user-attachments/assets/b69bd156-7189-4972-8cc3-6fd9e596eb8b" />


---

## Ten questions this dashboard answers

> **About the figures below.** Every number comes from the bundled development dataset — 889 transaction lines, 320 invoices, 162 customers, 16 products, 10 markets, covering 2 Jan – 28 Dec 2011, totalling **£88,566.97** in revenue and **24,825** units. The dataset is seeded and deterministic, so these results reproduce exactly on any machine. Point `CONFIG.APPS_SCRIPT_URL` at a live deployment (or open the web app directly) and every figure recalculates from the real sheet without a code change.

---

### 1. Where does revenue actually come from?

**Answer:** The United Kingdom contributes **£49,989 (56.4%)**, with the remaining 43.6% spread across nine export markets.

| Market | Revenue | Share |
|---|---:|---:|
| United Kingdom | £49,989 | 56.4% |
| France | £8,104 | 9.2% |
| Netherlands | £5,985 | 6.8% |
| EIRE | £5,774 | 6.5% |
| Spain | £5,054 | 5.7% |
| Germany | £5,008 | 5.7% |
| Other 4 markets | £8,653 | 9.8% |

**Insight:** The home market is the anchor, but no single export market exceeds 10% — international revenue is genuinely diversified rather than dependent on one neighbour.

**Recommendation:** Treat France, the Netherlands, EIRE, Spain and Germany as one "near-Europe" cluster worth £29.9k (33.8%). A shared shipping and pricing policy across those five is likelier to move the needle than five separate country strategies.

---

### 2. Is the business seasonal, and how strongly?

**Answer:** Yes, sharply. **Q4 delivers £32,090 (36.2%)** of annual revenue, and November alone (**£14,877**) is nearly three times the weakest month, October (**£4,840**).

| Half | Revenue | Orders | AOV |
|---|---:|---:|---:|
| Jan–Jun | £35,132 | 153 | £229.62 |
| Jul–Dec | £53,435 | 167 | £319.97 |

**Insight:** November and December together carry **30.8%** of the year in two months. October's dip immediately before the peak looks like customers holding back rather than a genuine demand collapse.

**Recommendation:** Lock inventory and staffing decisions by end of September. Plan cash flow around the fact that roughly a third of the year's revenue lands in a 60-day window — and use October for pre-orders instead of discounting.

---

### 3. How concentrated is revenue across the catalogue?

**Answer:** Highly. The **top 3 products carry 38.9%** of revenue, the top 5 carry 55.3%, and the top 10 of 16 products carry **83.3%**.

| Rank | Product | Revenue | Share |
|---|---|---:|---:|
| 1 | Regency Cakestand 3 Tier | £16,866 | 19.0% |
| 2 | Spotty Bunting | £9,097 | 10.3% |
| 3 | Wood Black Board Ant White Finish | £8,527 | 9.6% |
| 4 | Party Bunting | £7,979 | 9.0% |
| 5 | Jam Making Set With Jars | £6,533 | 7.4% |

**Insight:** One product — the Regency Cakestand — accounts for nearly a fifth of the business on just 1,287 units. A stockout on that single SKU is a material revenue event, not an operational inconvenience.

**Recommendation:** Give the top 3 SKUs their own safety-stock policy and supplier redundancy. Everything below rank 10 (16.7% of revenue combined) can run on a leaner reorder rule.

---

### 4. Do high-volume products also produce high value?

**Answer:** No — volume and value diverge sharply.

| Product | Units | Revenue | Avg price |
|---|---:|---:|---:|
| Jumbo Bag Red Retrospot | 2,079 | £4,349 | £2.09 |
| White Hanging Heart T-Light Holder | 1,977 | £5,111 | £2.59 |
| Pack Of 72 Retrospot Cake Cases | 1,910 | £1,058 | £0.55 |
| **Regency Cakestand 3 Tier** | **1,287** | **£16,866** | **£13.10** |

**Insight:** The Cakestand moves 38% fewer units than the Jumbo Bag yet earns nearly four times the revenue. Meanwhile the Cake Cases are the third-highest volume item and contribute only **1.2%** of revenue while consuming picking, packing and shipping capacity like any other line.

**Recommendation:** Stop ranking the catalogue by units. Judge low-price, high-volume items on their attach rate to larger baskets — if they don't pull a bigger order along with them, they are costing more in handling than they return.

---

### 5. What does a typical order look like, and which orders actually matter?

**Answer:** The median order is **£212.42** against an average of **£276.77** — a right-skewed distribution, so the average overstates the typical customer.

| Order band | Orders | % of orders | Revenue | % of revenue |
|---|---:|---:|---:|---:|
| Under £100 | 83 | 25.9% | £4,356 | 4.9% |
| £100–£400 | 166 | 51.9% | £39,385 | 44.5% |
| £400 and above | 71 | 22.2% | £44,826 | **50.6%** |

**Insight:** The top fifth of orders produces more than half of all revenue. Orders at 2× AOV or higher (35 of them, **10.9%**) alone account for **31.1%** of the year.

**Recommendation:** Set the free-shipping or volume-discount threshold just above the median (~£250). Moving orders from the middle band into the £400+ band is worth far more than chasing additional sub-£100 orders, which return roughly £52 each.

---

### 6. Are international customers worth more than domestic ones?

**Answer:** Per order, yes. International orders average **£311.11** against the UK's **£255.05** — about **22% higher**.

| Segment | Revenue | Orders | AOV |
|---|---:|---:|---:|
| United Kingdom | £49,989 | 196 (61%) | £255.05 |
| International (9 markets) | £38,578 | 124 (39%) | £311.11 |

**Insight:** The UK produces more orders but smaller ones. Export customers order less frequently and buy more each time — consistent with shipping cost being a threshold that customers batch around. In November and December international revenue actually overtook the UK (£8,131 and £7,171 versus £6,745 and £5,202).

**Recommendation:** Acquisition spend in export markets deserves a higher allowance per customer than UK spend, because each converted order is worth 22% more. Keep testing whether reducing export shipping friction converts batching into frequency.

---

### 7. How much of the business depends on repeat buyers?

**Answer:** **58.6% of customers (95 of 162) order more than once**, and they generate **78.2% of revenue**. Average orders per customer: **1.98**.

**Insight:** A minority of one-time buyers (41.4% of the base) contributes barely a fifth of revenue. The economics live in the second purchase — that transition, not the first sale, is the real conversion event.

**Recommendation:** Measure and target the first-to-second-order window explicitly. A post-purchase sequence aimed at the 67 single-order customers has a larger addressable upside than equivalent spend on new-customer acquisition.

---

### 8. Is there dangerous customer concentration?

**Answer:** No. The largest customer represents **2.3%** of revenue and the top 10 combined only **18.1%**. But value is still tiered:

| Segment (vs £546.71 average customer value) | Customers | % of base | Revenue | % of revenue |
|---|---:|---:|---:|---:|
| Champions (≥2× average) | 21 | 13.0% | £29,521 | 33.3% |
| Core (1–2× average) | 43 | 26.5% | £33,111 | 37.4% |
| Casual (0.5–1× average) | 42 | 25.9% | £17,629 | 19.9% |
| Occasional (<0.5× average) | 56 | 34.6% | £8,306 | 9.4% |

**Insight:** Losing any single account is survivable — losing the 21 Champions would remove a third of the business. Concentration risk sits at the segment level, not the account level.

**Recommendation:** Run retention against the 64 Champion and Core customers (39.5% of the base, 70.7% of revenue) as a named list with an owner. The 56 Occasional customers are a reactivation experiment, not a service priority.

---

### 9. Is growth coming from more orders or bigger orders?

**Answer:** Bigger orders. Comparing halves: revenue rose **+52.1%**, units rose **+55.5%**, but order count rose only **+9.2%** (153 → 167). Average order value climbed **+39.3%**, from £229.62 to £319.97.

**Insight:** The customer base is not meaningfully wider in H2 — the same buyers are buying more per visit. That is basket growth, and it is more fragile than order growth, because it depends on seasonal intent rather than a larger audience.

**Recommendation:** Do not read the H2 revenue jump as market expansion. The dashboard's Day / Month / Year toggle makes this visible: switching from Month to Day shows the November spike concentrated in a handful of trading days rather than distributed across the month.

---

### 10. Can the numbers be trusted when the data source misbehaves?

**Answer:** The pipeline is defensive at every stage, and the dashboard reports its own state rather than failing silently.

| Failure mode | Behaviour |
|---|---|
| Apps Script unreachable, HTTP error, or 8s timeout | Falls back to the development dataset; status panel flips to amber "Development · mock data" |
| Sheet contains only headers | Returns `status: 'empty'` with a safe empty payload — never `null` or `undefined` |
| Currency strings like `£1,234.56`, `(12.30)`, `1.234.56`, `""` | `cleanCurrency()` strips non-numeric characters via regex and returns a number, defaulting to **0** instead of `NaN` |
| Malformed or blank rows | Dropped during normalisation with a `console.error` carrying message, stack and context |
| Live connection succeeds | 3-second controlled delay, then render — the loading state is deliberate, not incidental |

**Insight:** Currency arriving as a formatted string is the single most common cause of silently wrong dashboard totals. Every arithmetic path here — KPI cards, chart series, table columns — goes through the same `cleanCurrency()` helper, so there is no second implementation to drift out of sync.

**Recommendation:** Read the status indicator in the right sidebar before quoting any figure. Amber means the numbers on screen are sample data, not the business.

---

## Conclusion

Across all ten questions the same structural pattern appears: **this business is concentrated, and its concentration is where both the risk and the opportunity sit.**

- **Concentrated in product** — 3 SKUs carry 38.9% of revenue, one of them 19.0% on its own.
- **Concentrated in time** — 36.2% of the year lands in Q4, 30.8% in November and December alone.
- **Concentrated in order size** — the top 22.2% of orders produce 50.6% of revenue.
- **Concentrated in customer segment** — 39.5% of customers produce 70.7% of revenue, and repeat buyers produce 78.2%.

The one place concentration is *absent* is geography and key accounts: ten markets with no single export market above 10%, and no customer above 2.3%. That is a healthy shape — the exposure is to seasons and hero products, not to a fragile relationship.

Three actions follow directly from the data, in priority order:

1. **Protect the top 3 SKUs and the Q4 window.** Safety stock, supplier redundancy and a locked September planning deadline defend the 38.9% and 36.2% of revenue that everything else depends on.
2. **Engineer bigger baskets, not more small orders.** With sub-£100 orders returning ~£52 each and the £400+ band delivering half of revenue, thresholds and bundles beat volume acquisition.
3. **Own the second purchase.** Repeat customers are 58.6% of the base but 78.2% of revenue; the 67 single-order customers are the clearest measurable upside on the board.

The final question matters as much as the nine before it. Every figure above is only as good as the pipeline that produced it — a single shared `cleanCurrency()` function, a consistent payload shape that never returns `undefined`, and an explicit live-versus-sample indicator. **A dashboard that quietly shows the wrong number is worse than one that shows none**, which is why this build states its data source on screen before it states its totals.

---

## Method and reproducibility

- Every statistic in this document was computed from the same aggregation functions the dashboard renders from (`normalise()` → `aggregate()`), not from a separate analysis script with its own logic — so the README and the UI cannot disagree.
- The development dataset is generated by a seeded PRNG (`mulberry32`), so the figures are stable across runs and reviewers.
- The `cleanCurrency()` helper was verified against 13 edge cases (nulls, empty strings, parenthesised negatives, European decimal separators, non-numeric junk) plus empty-dataset and malformed-row runs.
- Code in this repository was generated with AI assistance (Claude) and then specified, tested, corrected and validated by hand — the verification steps above are the human contribution.
