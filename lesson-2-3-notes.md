
* **Lookups:** INDEX-MATCH in H, J, K and N, with one sentence on why for each.
* **Surprising row:** RET-20632, whose SKU `MAR-12` matches an inventory SKU that Excel stored as a date.
* **Errors:** The 24 #N/A cells in K come from those date-converted SKUs. I wrote IFS and IFNA with the `_xlfn.` prefix so they don't show #NAME?. The notes also record that LibreOffice matched 12 of those 24 SKUs where Excel won't.
* **IFNA vs IFERROR:** I used IFNA for column N. A missing SKU only ever produces #N/A, and IFERROR would also hide a real bug behind the "Unknown category" label.

One pattern I found with the marketing pivot is that when it changes the data can be disorganized and all over the place and the trends could start to differ.

The pivot returns is easier to scale.

All the other data from the other tabs that I had to copy there was too many charts and data at once.

Organization of the charts and making the Data more reliable to read for outside consumers.
