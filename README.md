# Multi-Asses Momentum Strategy (Python backtest)

The stragategy compares the performance of 11 ETFs over the last 12 months. It then selects the 3 highest performing (greatest increase in value) and holds them for the next 1 month before repeating. Our data starts January 2007 and ends in November 2026.
We have compared our strategy against and equal weighting of all 11 ETFs and SPY.

## Data

- 11 US listed ETFs covering US/international equities, bonds, gold, commodities and property:
- SPY, QQQ, IWM, EFA, EEM, TLT, IEF, LQD, GLD, DBC, VNQ
- Daily adjusted close prices from Yahoo Finance ('yfinance'), Jan 2007 - Nov 2026
- End date is fixed so results are reproducible

## Method

- At each month end, rank ETFs by trailing 12 month return and hold the top 3, equally weighted, for the next month
- One month lag ('shift') so each decision only uses data available at the time (no look-ahead bias)
- 0.1% trading cost applied to turnover each month
- Benchmarks: SPY (buy and hold) and an equal weight portfolio of all 11 ETFs
- Backtest runs Feb 2008 - Nov 2026

## Results

| Metric           | Momentum (net) | SPY | Equal weight |
| --- | ---| ---| --- |
| CAGR (%)         | 6.4 | 11.3 | 7.0 |
| Volatility (%)   | 13.0 | 15.5 | 11.4 |
| Sharpe           | 0.54 | 0.77 | 0.65  |
| Max drawdown (%) | -23.4 | -46.3 | -34.2 |


Shows the growth of our strategy vs the benchmarks:
![Growth of $1, Feb 2008 - Nov 2026](equity_curve.png)

Investing $1 in every strategy would yield: $7.51 (SPY), $3.55 (equal weight), $3.23 (Momentum)

This means that SPY far outperformed our Momentum strategy as well as equal weight.
However the momentum strategy is good at protecting money when the markets crashes (2008 Financial crisis. 2020 COVID-19 crash, 2022 Inflation and interest rate shock)

| Where              | Momentum (net) | SPY | Equal Weight |
| --- | ---| ---| --- |
| 2008 annual return (%) | +4.1% | -32.7% | -19.8% |
| 2022 annual return (%) | -8.0% | -18.2% | -16.5% |
| 2020 worst month (%)   | -4.6% | -12.5% | -9.5%  |
| Max drawdown (%)       | -23.4%| -46.3% | -34.2% |

### Risk

| Metric                             | Momentum (net) | SPY | Equal Weight |
| --- | --- | --- | --- |
| 95% monthly Value at Risk (%)      | -6.27 | -7.68 | -4.43 |
| 95% monthly Expected Shortfall (%) | -8.14 | -9.72 | -7.26 |

This shows that the bad months for our strategy are not as bad as SPY's but worse than equal weight's. This is expected because equal weight holds gold and bonds whilst Momentum only holds 3 ETFs.

Equal weight has the mildest of the bad months but a greater max drawdown than momentum (-34.2% vs -23.4%). Thi is because VaR and ES measure single months, while drawdown measures the maximum fall that could happen over many months. Equal weight always holds every ETF, so in 2008 it kept losing month after month. Momentum's ranking system took it out of falling assets after a few bad months, which stopped losses from building up.

### Robustness

Here we vary the amount of ETFs held (2 vs 3 vs 4) and vary our lookcack period ( 6 vs 9 vs 12 months).
We observe the Sharpe ratio because holding different numbers of ETFs means you hold different levels of risk. Sharpe lets us compare them on equal footing because it tells us return per unit risk.

| Lookback (months) | 2 ETFs | 3 ETFs | 4 ETFs |
| --- | ---| ---| --- |
| 6  | 0.45 | 0.54 | 0.77
| 9  | 0.49 | 0.66 | 0.73
| 12 | 0.47 | 0.54 | 0.71

In every row, Sharpe rises as more ETFs are held , so diversification mattered more than the choice of lookback period.

We also split the first half of the period (February 2008 -June 2017) vs the second half of the period (July 2017 - November 2026) and compare them seperately.

| Period | Sharpe | CAGR (%) |
| --- | --- | ---|
| First Half | 0.35 | 3.8% |
| Second Half | 0.74 | 9.1% |
| Whole period | 0.54 | 6.4% | 

This shows that the the whole period numbers hide a big difference. The strategy actually performed a lot better over the second half than the first half. Performance depends strongly on market conditions but I haven't looked into why.

## Design choices

Risk free rate set to 0% for simplicity.
Daily results are annualised using the average number of trading days per year (roughly 251.6) rather than the 252 convention

## Mistakes I found and fixed

1. Wrong ticker: I initially tried using `IWN` instead of `IWM`. The code ran because IWN is actually a real fund but not the one I intended. I caught it by comparing the chart legend against my intended list of ETFs.

2. Sign error: I wrote `monthly_returns -1` instead of `+1` when compounding returns, which inverted the ranking, so the strategy was buying last years 'losers'. I noticed because SPY and QQQ were almost never held, while bond and commodity ETFs were held about half the time. I traced the problem back through each step and fixed it.

3. Negative trading costs: I multiplied the cost by the months return, so in losing months the "cost" became negative. I caught it by asking myself whether a fee can actually be negative. Costs now depend on turnover.

4. Results changed every time I ran the notebook: With no end date, each download pulled new data, including a partial month, so the numbers in my write up nonlonger matched the outputs. Fixing the end date made the results reproducible and replaced the manual trims I'd been using t drop the incomplete month.

## Limitations and future work

- Risk free rate set to 0: A proper Sharpe ratio subtracts the return on cash (e.g. US Treasury bills). Rates were near 0% in 2009-15 but around 5% in 2023-24 so the sharpe ratios were overestimated especially in recent years.

- Weaker first half: The strategy did much better from July 2017 to November 2026 (Sharpe 0.74) than from February 2008 to June 2017 (0.35) I'd like to test why. One likely factor is momentum's known weakness in sharp reversals.

- Equal weighting of holdings: The top 3 ETFs are always held in equal amounts. Weighting by volatility could improve risk adjusted returns.

- Just because we have done a backtest does not mean we know how the strategy will perform in the future. It's important to remember this.

## How to run

1. Clone the repo and create a virtual environment
2. `pip install -r requirements.txt`
3. Open `momentum.ipynb` and run all cells