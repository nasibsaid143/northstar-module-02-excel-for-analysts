## What I checked on my own work

I didn't trust my dashboard just because it looked finished. I traced every KPI tile back to its source cells and recomputed each one on its own. I looked at the source range behind every pivot, checked which pivot each chart reads from, and recounted the A/B test conversions with fresh counts.

## One issue I found

My A/B analysis tab had two formula mistakes. Cell `C3` counted variant A in both rows, so both variants showed 518 purchases and a 0% lift. Cell `B16`, the margin of error, was empty, which made the confidence interval show 0 to 0. Once I fixed both, the recount matched what I expected: A had 518 purchases out of 28,000 (1.85%) and B had 588 (2.10%).

The dashboard had a bigger problem: revenue showed $0 because one sales cell (`G2`) held a formula pointing at itself.

## Peer questions

I haven't had a peer look at this yet, so there are no real questions to report. Here are the ones I expect, with the answers I'd give.

- **"Where does $4,390,368.33 come from?"** It's the total of `gross_revenue` across 28,000 orders, once the broken `G2` cell is fixed.
- **"Why do the conversion rates differ when the send counts match?"** Both variants went to 28,000 people, but B produced 588 purchases and A produced 518.
- **"How do you know the pivots include everything?"** I checked their source ranges against the row counts and they match today. They aren't Tables, though, so that could change.

## The memo

The memo is a short doc for Beatrix with five sections: what I checked, what I found (ten numbered items, each with a severity), what I fixed, what's still pending, and what I'd want for next time.

## The AI critique

I asked Claude to review the memo draft for clarity, business framing and technical accuracy. This was one tool reading its own draft, so it's a first pass.

- **Fix the floating-point line.** I wrote "4 billionths of a cent", but the real drift is 4 billionths of a dollar. *Accepted:* it was off by a factor of 100.
- **Say the cleaned file hasn't been opened in Excel.** *Accepted:* Beatrix should know how far to trust the fix.
- **Re-rank the findings by severity.** *Rejected:* they were already in severity order.
- **Shorten the memo.** *Still open:* it runs a bit past one page, so I may trim it.
