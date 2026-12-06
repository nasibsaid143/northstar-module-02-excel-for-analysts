
* **Variants:**
  * `Email` and `" Email"` (leading space) are one channel.
  * `Paid social` and `paid social` are one channel.
  * `"Search "` has a trailing space in every row, and `display` is lowercase in every row. They didn't split anything, but they would still break a lookup or a slicer.
* **Formula:** `=TRIM(PROPER(B2))` in a new column E, `channel_clean`, on `marketing_spend`. The original column is untouched, as the lesson recommends. Labels become title case, so `display` becomes "Display".
* **Before and after:** Distinct channels go from 7 to 5.
  * Paid Social changes most. Its two raw rows show $151,588 and $150,949, against a true total of $302,537 (+$150,949, about +100% on the larger row).
  * Email's two rows show $55,952 and $51,849, against a true total of $107,801 (+$51,849, about +93%).
  * The other three channels don't change, and the grand total stays $1,013,395.06.
* **Takeaway:** A pivot on dirty labels runs without errors and still understates two of five channels by about half.
