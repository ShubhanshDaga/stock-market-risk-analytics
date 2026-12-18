# Market Risk Intelligence

An interactive, browser-based analytics case study for tracking security performance, portfolio risk and market activity.

**[Open the dashboard](https://shubhanshdaga.github.io/stock-market-risk-analytics/)** · [Source code](index.html)

## Business questions

- How does a selected security perform against a benchmark over a configurable period?
- Which securities have stronger cumulative returns, lower realized volatility or smaller drawdowns?
- How do price, moving averages and trading volume behave across the selected window?

## Features

- A reproducible, seeded 252-session dataset: five fictional securities and one synthetic market benchmark (1,512 rows).
- Security and benchmark selectors; 21-, 63-, 126- and 252-session lookbacks.
- Indexed performance, 20/50-session rolling averages, cumulative returns, annualized sample volatility, maximum drawdown, benchmark correlation and average daily volume.
- CSV import and downloadable metrics; no backend or external dependencies.

## Run locally

Download `index.html` and open it in a browser. For your own daily data, upload a CSV with header `date,ticker,close,volume` and ISO dates (YYYY-MM-DD). Use consistent adjusted or unadjusted prices; duplicate dates within a security and invalid numeric records are rejected.

## Metric definitions

| Metric | Method |
|---|---|
| Return | Last close / first close - 1 |
| Annualized volatility | Sample standard deviation of daily returns × √252 |
| Maximum drawdown | Minimum close / running peak - 1 |
| Excess return | Security cumulative return minus benchmark cumulative return |
| Correlation | Pearson correlation of matched daily returns |
| Moving averages | Mean of trailing 20 or 50 observed closes |

Benchmark analysis uses overlapping dates; the comparison table uses the same calendar window for each security and displays observation counts.

**Data provenance:** all default securities, prices and volumes are fictional, generated deterministically for demonstration. This is not a live trading tool, forecast or investment recommendation. User-provided CSV data remains local in the browser.
