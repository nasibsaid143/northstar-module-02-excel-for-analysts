
Applied Steps

* **Source and Changed Type:** Loads the table and sets each column's data type automatically.
* **Trimmed Text:** Removes stray spaces from the channel column, so " email" becomes "email".
* **Capitalized Each Word:** Standardizes the casing, so "SEARCH" and "search" both become "Search".
* **Replaced Value:** Swaps hyphens for spaces, so "Paid-Social" turns into "Paid Social".
* **Filtered Rows:** Drops any row where spend is blank or not greater than zero.
* **Added Custom:** Creates a month_year text column with Date.ToText([month], "MMM yyyy"), since my month column was a date type.

## Time comparison

The manual cleaning in Lesson 2.4's Practice took me about 30 minutes. Building this query took about 15 minutes, mostly because I was learning where everything lives in the ribbon. Cleaning fresh data next month should take under a minute: paste in the new rows, right-click the output table, and hit Refresh.

## What was harder in Power Query

The spend filter was the hardest part. In the manual method I could just sort and delete the blank and zero rows by eye. In Power Query I had to uncheck (blank) and then add a separate Greater Than 0 rule, and I had to think about the logic instead of seeing the rows disappear.

## What the query handles better

The biggest win is that it cleans new data automatically. When I added three messy rows (" email", "Paid-Social", "SEARCH") and refreshed, they came through with proper capitalization, spaces instead of hyphens, and no leading whitespace. The manual method would have meant redoing every fix by hand, and I might have missed one. The Applied Steps panel also gives me a written record of exactly what was changed.
