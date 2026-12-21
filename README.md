# Restaurant Financial Performance Analysis

A Power BI report built on a restaurant's income statement, to answer the question the owner could not answer from his own books: **where does the profit go, and what would happen if operating expenses came down?**

## The business question

Revenue looked healthy. Net profit did not. The owner could see the top line and the bottom line but not the steps between them, so decisions about cutting costs were made on instinct.

## What the report does

- Restates the income statement in three steps: revenue, cost of sales, gross profit, net profit.
- Breaks operating expenses down by category so the largest cost lines are visible at a glance.
- Tracks gross margin over time, to separate a margin problem from a volume problem.
- Adds a **What-If parameter** on operating expenses: the owner moves one slider and sees the effect on net profit immediately, without touching the model.

## Key figures

| Line | Value |
|---|---|
| Revenue | 549.21K |
| Cost of sales | 324.12K |
| Gross profit | 225.09K |
| Gross margin | 40.98% |
| Largest expense categories | 155.40K |
| Net profit (as reported) | 1.89K |

## What it shows

A 40.98% gross margin is healthy. The problem sits underneath it: operating expenses absorb almost all of the 225.09K gross profit, leaving 1.89K net. In other words, **cost control, not sales, is what is keeping net profit near zero.**

That is why the report is built around the What-If parameter rather than around revenue charts. A reduction in operating expenses moves net profit further than the same percentage increase in revenue would, and the owner can see it in one interaction.

## Note on disclosure

The expense chart shows the **largest** expense categories, not every ledger line, and net profit is taken from the income statement as reported. The remaining operating expenses are deliberately not itemised, to protect the client's confidentiality. This is why the categories shown do not add up to the full gap between gross and net profit.

## Built with

Power BI, DAX measures for the income-statement steps and margins, a What-If parameter table, and a custom theme.

## Files

- `تحليل مالى لمطعم.pbix` — the full report, opens in Power BI Desktop
- `IMG-20260926-WA0020(2).jpg`, `WA0021`, `WA0022` — page screenshots
