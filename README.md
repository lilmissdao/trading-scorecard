# Trading Scorecard

A static page that charts day-trading results: P&L and trade counts by habit group, strategy results against a textbook scanner, and a full trade log.

- `index.html`: the page (d3 from cdnjs).
- `trades.json`: one row per round-trip trade.
- `opps.json`: textbook setups found by the scanner, with fixed-rule outcomes.

To update, replace the two JSON files and push. No build step.
