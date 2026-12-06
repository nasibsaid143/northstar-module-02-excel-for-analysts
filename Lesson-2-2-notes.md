**Lookups

* VLOOKUP (=VLOOKUP(D2, inventory!A:F, 2, FALSE)) breaks silently if someone inserts a column, because the return column is a hard-coded number.
* XLOOKUP names the return column directly, so it survives column insertions. Exact match is the default. It requires Office 365, Excel 2021, or Excel for the Web.
* INDEX-MATCH works in any version and can look up right-to-left, which VLOOKUP can't.

Conditional logic

* Nested IF works but gets hard to read and edit as tiers are added.
* IFS is the cleaner version. End with TRUE, "default" as a catch-all, since IFS returns #N/A if nothing matches.
* AND inside IF handles compound conditions. Use DATE(2024,10,3) for date comparisons, never a text string like "2024-10-03".

Error handling

* IFERROR wraps any formula and replaces errors with a fallback like "Unknown", so downstream counts and filters behave predictably.
* XLOOKUP's built-in if_not_found argument does the same job more cleanly when you're already using XLOOKUP.

Verifying AI output

* The AI-generated IFS usually matches, but < vs <= is a common translation error that shifts boundaries by one.
* Test boundary values (exactly 25, 75, 200, 500) and compare against a known-correct column.
* Protocol: always check, always cite, always own.
* Leave an audit trail with a cell comment noting that Claude generated the formula, the date, and what it was verified against.

Troubleshooting

* Many #N/A results usually mean trailing whitespace or case mismatches in SKUs. A few #N/A results mean the SKUs are genuinely missing.
* Wrong column headers or a small row count means you're in the source file, not the working copy.

**
