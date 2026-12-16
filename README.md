# Evaluator

A single-page intrinsic value calculator built on Buffett's owner earnings (1986 letter):
net income, plus D&A and other non-cash charges, less maintenance capex, less extra
working capital, averaged over up to five years. Owner earnings grow at your rate for a set number of years, then at
inflation forever, discounted at the 30-year Treasury yield. Open `index.html` in a
browser (or serve it with GitHub Pages). It shows cost of $1, the business bond yield
against Treasuries and intrinsic value, with buy-below price, upside, value after debt,
implied growth and a sensitivity grid.

Valuations are saved only in the browser that made them (localStorage). Nothing is
stored in this repository. Use "Backup and transfer" on the page to copy a backup.

The sample shown on first open is Microsoft, from its public 10-K and 10-Q filings.
