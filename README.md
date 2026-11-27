# Oil Market Analysis: the 2026 Strait of Hormuz Blockade

How did the 2026 US–Iran conflict affect Brent crude prices and volatility, and how does it compare with the 2022 Russia–Ukraine shock?

📄 **Full write-up:** [brent_hormuz_analysis.pdf](brent_hormuz_analysis.pdf)

## Key findings
* **Volatility rose 3.7× during the blockade.** The standard deviation of daily returns went from 1.8% before the conflict to 6.7% during it (28 Feb – 17 Apr 2026), and has stayed at about 1.9× the pre-conflict level (3.4%) since the reopening.
* **9 of the 10 largest daily moves fell inside the blockade.** The largest, a 15.4% fall, came on 17 Apr 2026 when the reopening of the Strait was announced. The one exception was a 9.4% fall on 6 May 2026.
* **Both diplomacy and physical supply moved the price.** Brent peaked at $138.21 on 7 Apr 2026, the day of the ceasefire, and fell 11.6% the next day. The largest single move came ten days later: a 15.4% fall when the reopening of the Strait was announced.
* **The 2026 shock was larger but settled sooner than 2022's.** Prices rose 94% above their pre-conflict level, against 34% in 2022, yet were back at that level within about four months, against about six months in 2022.
* **The pre-conflict trend was downward.** A linear fit from Oct 2022 to Feb 2026 gives a decline of about $6.6/bbl a year (R² = 0.57). UBS's June 2026 forecast of $80–85 sits well above that trend through mid-2027.

## Data
Daily Brent crude spot prices (FRED series [`DCOILBRENTEU`](https://fred.stlouisfed.org/series/DCOILBRENTEU), from the U.S. Energy Information Administration).
* `Oil.csv` — 1 year of daily prices, Jul 2025 – Jul 2026
* `5Y_Oil_Prices.csv` — 5 years of daily prices, Jul 2021 – Jul 2026

FRED records missing days as `.`; these are dropped.

## Method
* Daily returns as percentage changes in the closing price
* Volatility as the standard deviation of daily returns before, during and after the blockade
* Comparison of the 2026 shock with the 2022 Russia–Ukraine shock on peak size and time to return to the pre-shock price
* Ordinary least squares fit of price against trading day for the pre-conflict decline

## Limitations
* **Two events.** Comparing 2026 with 2022 is suggestive, not statistically established.
* **"Settled sooner" depends on the measure.** By time to return to the pre-shock price, 2026 was faster. By how quickly the premium halved after the peak, 2022 was faster (2 days against 10).
* **The data ends on 6 Jul 2026**, only days after prices returned to pre-conflict levels, so whether that return lasted is unconfirmed.
* **The trend is a simple linear fit** that explains just over half the variance (R² = 0.57) and leaves out supply, demand and inventory data.
* **Volatility figures depend on the window boundaries** chosen for the blockade.

## Data Visualisation

![Brent crude over five years, with the 2022 and 2026 shocks shaded](brent_5y_comparison.png)

*The 2026 spike was far larger than 2022's (+94% vs +34% above the pre-shock price), yet Brent was back at its pre-conflict level within four months; after the 2022 invasion it took about six months to settle sustainably below its pre-invasion price.*

![Pre-conflict trend in Brent alongside UBS's June 2026 forecast](brent_trend_ubs_forecast.png)

*A linear fit over Oct 2022 – Feb 2026 shows Brent falling about $6.6/bbl a year (R² = 0.57). UBS's June 2026 forecast sits well above that trend through mid-2027 (around $80–85 against a trend value near $57), implying UBS expects prices to stay elevated.*

## How to run
```
pip install -r requirements.txt
jupyter notebook Oil_Prices.ipynb
```
Then run all cells from the top.

## Files
* `Oil_Prices.ipynb` — analysis notebook
* `brent_hormuz_analysis.pdf` — full write-up
* `Oil.csv`, `5Y_Oil_Prices.csv` — price data
* `brent_5y_comparison.png`, `brent_trend_ubs_forecast.png` — figures
* `requirements.txt` — Python dependencies
