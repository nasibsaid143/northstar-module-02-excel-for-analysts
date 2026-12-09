# Module 2 AI Use Disclosure (Tier 2)

**Engagement: LinenLane Q4 2024   Author: Nasib Said Date **:** 12-6-26

---

## Block 1: Choosing a chart type for the returns dashboard question (Lesson 2.9)

**Task.** Recommend a chart type for showing how returns are distributed across product categories.

**Tool.** Claude (claude.ai), accessed December 4, 2026.

```
Role: You're a senior data visualization advisor.

Task: Recommend a chart type for a specific dashboard question.

Context: I'm building a one-page dashboard for a VP of Marketing.
I have returns data with columns for product category and refund
amount. The question is "how are returns distributed across
product categories?" The audience needs the answer in five seconds.

Constraints: Excel chart. Must be readable on a one-page dashboard
alongside two other charts. Categories number around six.

Output format: 2-3 chart type options ranked from best to worst,
with one sentence of rationale per option.
```

**Orginal Output**

> 1. Sorted horizontal bar chart (best)**:** Plot total refund amount per category, largest at the top, with data labels (or percent of total), so the VP can read the ranking and the size of the gaps at a glance, with room for long category names in a compact tile.
> 2. Sorted clustered column chart**:** It makes the same accurate length comparison and works well if your tile is wide and short, but six category names may wrap or tilt and slow reading.
> 3. Doughnut chart (weakest of the three)**:** It signals "share of total" immediately, but six slices are hard to compare by angle or arc, especially when values are close and the chart is small beside two others.

**Verification.**

- Data fields: My return tab has no category column so I looked up categroy from different returns. Refund amount in column E has count of 67.90 values
- The dashboard size the chart showed high and low metrics for different categories. A horizontl bar chart of refund dollars of the return season of the largest at the bottom of the axis.
- Decision- I accepted the reccomendation to see new metrics for the different data presented.



## Block 2: Auditing the working workbook

Task**.** Check `linenlane-q4-2024_working.xlsx` against the brief's deliverables checklist and find broken or missing pieces.

Tool. Claude see above. Claude read the file with Python scripts pandas and openpyxl and did not change it.

Prompt. I attached `linenlane-q4-2024_working.xlsx` and the brief, with no extra text.

**Original output.**

> The workbook isn't ready to ship yet. One broken cell zeroes your dashboard totals, and several required pieces aren't in this file. I read the file with scripts rather than opening it in Excel, and I haven't changed it.
>
> Fix first, in this order
>
> 1. **`sales_2024!G2` is overwritten. `gross_revenue` holds a revenue-tier formula that refers to itself, so Total Revenue and Average Order Value show 0. Replace it with `32.83` (1 unit × $32.83).
> 2. Category is filled in on only one row. `category_lookup` (column J) stops at row 2, so your revenue-by-category pivot shows a single "(blank)" category. Fill it down.
> 3. Three inventory SKUs turned into dates (the gene-name pitfall). This leaves 304 orders, worth $44,810 (about 1%), without a category. Restore the codes as text from the original source, then refresh.
> 4. Return reasons aren't cleaned. There's no `return_reason_clean` column, and there are 20 spellings of what look like 7 reasons.
> 5. Other cleaning is incomplete**.**`customer_segments` has 90 repeated customer IDs, and `marketing_spend` still has inconsistent channel names. `returns` also has 12 repeated return IDs and 17 blank refunds to investigate.
>
> **Against the checklist**
>
> | Requirement                                  | Status                                                                                                                                                                                                 |
> | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
> | Cover tab                                    | Missing                                                                                                                                                                                                |
> | `stats_workspace` and `ab_test_analysis` | Both missing. Check for another saved copy                                                                                                                                                             |
> | Revenue by category pivot                    | Exists, broken by item 2                                                                                                                                                                               |
> | Segment performance pivot                    | Counts orders by tier; needs revenue, order count and average order value                                                                                                                              |
> | Returns by reason pivot                      | Needs cleaned reasons, return count and total refunds                                                                                                                                                  |
> | Dashboard with 4+ charts                     | Only 1 chart there; 3 others sit on pivot tabs. Title typo: "Peformance"                                                                                                                               |
> | No scratch or old tabs                       | Remove `Sheet1`–`Sheet3`, `BH_scratch`, `jr_pivot_v2`, `sales_2023`, `sales_2022_archive`, `inventory_2023_OLD` (check nothing depends on them first; `Sheet2` has a pivot and chart) |
>
> **Numbers to check your A/B work against**
>
> | Per recipient (28,000 each) | A      | B      | Reading                                          |
> | --------------------------- | ------ | ------ | ------------------------------------------------ |
> | Purchase rate               | 1.85%  | 2.10%  | +25 per 10,000 (95% CI about 2 to 48), p = 0.033 |
> | Open rate                   | 23.56% | 24.42% | p = 0.017                                        |
> | Click rate                  | 8.53%  | 8.70%  | No clear difference (p = 0.47)                   |
> | Revenue                     | $2.33  | $2.51  | No clear difference (p = 0.28)                   |
>
> So you can say B produced more purchasers, but **not** that it clearly produced more revenue. The brief's "25 per 10,000" example does match your data.
>
> **Next step:** do items 1–4 in Excel, then Refresh All. Total revenue should come to about **$4,390,368**. Also check your folder: the file was last saved with `module-02` nested inside `module-01-foundations…`, which isn't the path in the brief.
>
> If you have a copy with the stats and A/B tabs, or your notes from Lessons 2.6–2.9, upload them. If not, I can walk you through rebuilding those tabs next.

Verification- Claude's own checks: it recomputed revenue as units × unit_price (one mismatch, `G2`), counted orders with no matching inventory SKU (304), counted distinct values in `return_reason` (20), and recomputed the A/B rates with a two-proportion z-test from the raw `email_campaign_q4_2024` rows. I opened Sales_2024 and found the chronlogical order of the data that was being presented.

Decision- I applied fixes of duplicate customers and the rows reduced to each ID. The return_reasons become more cleaned and each SKU has its own category. Corrected values was introduced and changed.

---

## Block 3: Reviewing lesson screenshots

**Task.** Check my Lesson 2.4 to 2.7 screenshots (return reasons, marketing spend, refund statistics, histogram and A/B test sheet) for errors.

**Tool.** Claude (see above).

**Prompt.**

> 2.3 is the last working  book
> lesson 2.4-  is this png
> lesson 2.6
> 2.7-
> 2.8-
> https://cdn.disco.co/media/LinenLane_Data_Quality_Notes_2e652222-828e-48c9-aceb-dbe313577cdc.docx
> 2.9-

(with six screenshots, two empty markdown files, and the lesson 2.1 and 2.2 notes attached earlier)

**Original output.**

> Here's where each lesson's work stands, based on what you've sent. The files for 2.6 through 2.9 are mostly missing or empty, and I found two errors that matter.
>
> | Lesson | What I have                        | Status                                                                                                                                                                                                                                                                                                       |
> | ------ | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
> | 2.3    | My last working workbook          | The workbook from my first check (the file you attached last time). I haven't re-checked it                                                                                                                                                                                                                  |
> | 2.4    | `return_reason_clean` screenshot | Works for the casing variants, but I can only see the first rows. The column isn't in the workbook I checked, so it needs to be in the final file. Check that `Damaged.`, `late delivery.`, `Not-as-described`, `Wrong-Size` and `Wrong size` with a leading space all land in the 7 clean reasons |
> | 2.5    | Two screenshots                    | The marketing pivot has rows 1 to 6 instead of channel names. The Power Query screenshot shows junk columns (`Column67`–`Column74`, all null). Fix the query so it removes empty columns and keeps the real headers                                                                                     |
> | 2.6    | Two screenshots                    | Two problems, below                                                                                                                                                                                                                                                                                          |
> | 2.7    | A/B screenshot                     | Error- Variant B shows 518 purchases, the same as A, so the result reads "No". B's value is 588                                                                                                                                                                                                             |
> | 2.8    | Word link                          | I couldn't read it; the file came through as unreadable binary. Please upload the .docx here                                                                                                                                                                                                                 |
> | 2.9    | Disclosure and practice notes      | Both files are empty, so none of the five blocks exist yet                                                                                                                                                                                                                                                   |
>
> **Errors to fix**
>
> 1. **A/B sheet:** change `C3` to 588. With it, the conversion rate for B becomes 0.0210, the difference 0.0025, the z-statistic about 2.13 and the p-value about 0.033. The CI should come out to about 0.0002 to 0.0048, and the relative lift to about +13.5%.
> 2. **Refund statistics are off by two rows.** The Analyze Data cards are headed "67.90", which is a data value, so the range started one row too low. The total shows 136,527.46, but the correct total is **136,732.52**, a gap of 205.06 (137.16 + 67.90). The median and average are probably slightly off too. Redo them with the header row selected.
> 3. **Histogram:** the order-value chart has negative bins because 4 orders have negative units, and 5 orders have zero revenue (one of those is the broken `G2`). Decide what to do with these and explain it in your data quality notes. The axis is also too long for the data. Cap it near $1,000.

Verification- Claude's own checks: the 205.06 gap equals the first two refund values visible in the screenshot (137.16 and 67.90); the 588 comes from the raw email data (518 purchases for A, 588 for B). On my A/B sheet, C3 was 518 purchases and filtered the tab to the variant b and sum purchased.

Decsion- I redid the refund statistic with the header and the mediab amount was 67.90 and the mean amount was about the same.

Block 4: Lesson 2.1 exercise and Lesson 2.2 notes

**Task.** The 2.1 exercise said "No AI assistance". I pasted it along with my blank 2.1 templates and my completed 2.2 notes, and Claude's job was to say what to do next.

**Tool.** Claude (see above).

**Prompt.** I pasted the Lesson 2.1 Practice instructions (eight tool-decision scenarios) and attached blank `lesson-2-1-notes.md`, blank `lesson-2-1-tool-decision-matrix.md`, `Lesson-2-2-notes.md` and a newer workbook, ending with the words "Lesson 2.2".

**Original output.**

> I haven't opened the new workbook yet, and I'm not sure what you're asking for, so here is what I found in the files.
>
> **Lesson 2.1:** Both files are blank templates. `lesson-2-1-notes.md` has an empty first-look form, and `lesson-2-1-tool-decision-matrix.md` has the scenario format with no answers. The exercise says **no AI assistance**, so I won't write the eight scenario answers. If you write them, I can read them afterward and tell you where the reasoning is thin. I can also explain the self-check questions. This matrix isn't in the capstone's deliverables. From 2.1 the project only needs the workbook structure and the `_README`, which you already have.
>
> **Lesson 2.2:** Your notes are complete and match the workbook. A few things to check:
>
> - **Boundary tests:** Your note says to test exactly 25, 75, 200 and 500. The revenue tier columns do use `<`, which is consistent with that.
> - **Audit trail:** Cell comments saying Claude generated a formula, with the date and what you checked it against, would feed straight into your disclosure blocks. I didn't see any in the file I checked.
> - **Duplicate tier columns:** `sales_2024` has several columns that all do the same job: `revenue_tier_nested_if`, an unnamed IFS column, and `revenue_tier_ai`. They agree with each other. For the final file, keep one, and keep the one labelled as AI-generated if that's the interaction you're disclosing.
> - **Broken `gross_revenue` cell:** `G2` is still the thing to fix first, if you haven't already.
>
> **What do you want next?**
>
> 1. I re-check the new workbook against my earlier list.
> 2. I give feedback on your 2.1 answers once you've written them.
> 3. I help with a different lesson, such as 2.3 or 2.4.

Verification- Claude's own checks: it confirmed the 2.1 files were empty templates and that the three tier columns in `sales_2024` matched each other (same counts per tier). I filled the 2.1 excercise without AI and checked them against each other.

Decision- Duplicate tier columns was introduced and they had to be changed and removed from the data,

## Block 5: Drafting the memo figures and drafting the project files

**Task.** Recompute the headline figures from the data and draft the memo, README, LinkedIn post and workbook fix steps.

**Tool.** Claude (see above). Claude used Python (pandas, scipy) on the newer `linenlane-q4-2024_working.xlsx`, with `G2` corrected to 32.83 in memory only.

**Prompt.**

> can you make each file for me

**Original output.** The files delivered in this session: `beatrix_holloway_memo.md`, `README.md`, `linkedin-post-draft.md` and `workbook_fix_steps.md`.

Figures Claude calculated, used in the memo:

| Figure                                 | Value                                                                                   |
| -------------------------------------- | --------------------------------------------------------------------------------------- |
| Total revenue / orders / average order | $4,390,368.33 / 28,000 / $156.80                                                        |
| Q4 share of revenue                    | 34.7%                                                                                   |
| Oct vs Sep revenue                     | +29%                                                                                    |
| VIP vs New average order               | $187.00 vs $154.11 (difference $32.88, 95% CI $16.71 to $49.06, Welch t-test p < 0.001) |
| Total refunds / returns                | $136,732.52 / 1,500                                                                     |
| A/B purchase rate                      | A 1.85%, B 2.10% (+25 per 10,000, 95% CI +2 to +48, p = 0.033)                          |

Claude restored the three date-turned SKUs as `JAN-15`, `MAR-12` and `OCT-7`. For `JAN-15` and `MAR-12` the product names matched the `inventory_2023_OLD` tab. For `OCT-7` there was no match, so the code was inferred from the date (October 7) and the product name "October Harvest Garland".

Verification- Claude's own checks: category totals sum exactly to total revenue ($4,390,368.33), return counts sum to 1,500, and the memo is 666 words. The pivot tables changed from the sum of unit price and gross revenue they have two different metrics.
