


# AI Use Disclosure: Module 2 Lesson 2.9 Guided Example

## Interaction [N]

**Task**: Recommend a chart type for showing how returns are distributed across product categories.

**Tool**: Claude (claude.ai), accessed December 4, 2026.

**Prompt**:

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

**Original output**:

> 1. **Sorted horizontal bar chart (best):** Plot total refund amount per category, largest at the top, with data labels (or percent of total), so the VP can read the ranking and the size of the gaps at a glance, with room for long category names in a compact tile.
> 2. **Sorted clustered column chart:** It makes the same accurate length comparison and works well if your tile is wide and short, but six category names may wrap or tilt and slow reading.
> 3. **Doughnut chart (weakest of the three):** It signals "share of total" immediately, but six slices are hard to compare by angle or arc, especially when values are close and the chart is small beside two others.

**Verification**:

- Data fields: [Confirm that product category and refund amount exist and hold the expected data.]
- Chart availability: Bar, column and doughnut are all built-in Excel chart types.
- Readability: [Record what you saw when testing the chart at dashboard size: labels, sort order and whether the answer was clear in five seconds.]

**Decision**: [State whether you accepted, modified or rejected the recommendation, and what you added to the dashboard.]
