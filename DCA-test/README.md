# DCA vs Lump Sum Investing (Using Simple Monte Carlo Simulation)

I will be simulating thousands of possible market paths to compare investing all at once (lump sum) and spreading it out (dollar-cost averaging) in an ETF.

**My goal:** I want to learn about how the Monte Carlo simulation works and about the assumptions made when we use it.

## Hypothesis

> DCA gives us higher final wealth than lump sum investing in an ETF, as it has been prophesied by the numerous tik-tok and ig gurus out there.

The idea is tested in two ways:
1. **Return:** DCA ends with more money than LS in most simulated paths.
2. **Risk:** DCA's worst 5% paths are compared with LS's worst 5% paths.

## Method

1. Download monthly prices for an ETF (default: SPY, S&P 500) using yfinance
2. Calculate monthly log returns and estimate the average return (μ) and volatility (σ)
3. Write two functions that calculate final wealth for Lump sum investing and DCA respectively
4. Monte Carlo, model 1 (Assumes that the log return follow a Geometric Brownian Motion, GBM): simulate 10,000 paths of 12 monthly log returns from a normal distribution with the historical μ and σ
5. Compare LS (Lump Sum) vs DCA through the % of paths where DCA or LS wins, average and median final wealth and worst 5% of outcomes for each
6. Monte Carlo, model 2 (bootstrap): instead of a assuming prices follow a normal distribution, we build paths by randomly picking real historical months. This keeps the impact that real fat tails have on price movements.
7. Test on historical data: run both strategies on every 12-month period in history
8. Sensitivity: change one assumption at a time (μ, σ, DCA length, interest on cash) and see when DCA is better than lump sum investing.

## Assumptions

### The main assumptions: prices follow a geometric Brownian motion (GBM)

Model 1 assumes the ETF price follows a **GBM**, the same model behind Black-Scholes equation:

| # | What GBM assumes | Why it might be wrong | How it's tested |
|---|---|---|---|
| 1a | Log returns are normally distributed | Real returns have fat tails and big price movements happen more often than a bell curve predicts | Model 2 (bootstrap) uses real historical price movements instead |
| 1b | Each month is independent of the last | Bad months for SPY might come together | Tested on actual historical prices (step 7) |
| 1c | μ and σ are constant, and equal to their historical values | There's no way to predict what the μ and σ of the next 12 months will look like | Sensitivity: try lower μ (including 0) and higher σ |

Model 2 also assumes that each month is independent of the last.
The test on historical data helps us test all three assumptions.

### Other assumptions

| # | Assumption | Why it might be wrong | How it's tested |
|---|---|---|---|
| 2 | Cash waiting to be invested earns 0% | It could sit in a savings account or fixed deposit | test with a positive interest rate |
| 3 | No fees, taxes or spreads | Fees would definitely affect DCA more as there are more trades in DCA | Noted as a limitation |


## Results

(US$12,000, DCA over 12 months)

| | Model 1 (GBM) | Model 2 (Bootstrap) | Test on historical data (1993–2026) |
| --- | --- | --- | --- |
| DCA win rate | ~30% | ~28% | ~21% |
| Average final wealth (LS / DCA) | $13,396 / $12,731 | $13,408 / $12,748 | $13,449 / $12,769 |
| Worst 5% (LS / DCA) | $10,385 / $10,922 | $10,369 / $10,900 | $9,577 / $10,614 |

**Sensitivity test on assumptions made**

| Change | DCA win rate |
| --- | --- |
| μ: +10% → +5% → 0% → −5% a year | 30% → 40% → 50% → 62% |
| σ: 7% → 15% → 30% a year | 13% → 30% → 40% |
| DCA length: 3 → 6 → 12 → 24 months | 40% → 35% → 29% → 21% |
| Interest on cash: 0% → 2% → 4% | 30% → 33% → 37% |

- Return: the hypothesis is not supported.** Lump sum beat DCA about 70–80% of the time and ended about $650 higher on average.
- Risk: the hypothesis is supported. DCA's worst 5% outcome was better in every test, and its standard deviation was about 40% lower. But DCA gave up more upside than it protected on the downside.
- Why : Lump sum is fully exposed to the market from the start, while DCA's exposure builds up gradually as each part is invested, so on average it carries less market risk (lower beta) over the year. CAPM says expected return is compensation for market risk, so a lower-beta strategy should earn a lower average return. The results are in tune with this. DCA had both lower risk and lower average returns than lump sum, and both have the same cause, which is less money exposed to the market.
- μ is the assumption that has the most impact on the results. DCA is better than LS when the market is not expected to rise (μ ≤ 0), because then market exposure is no longer rewarded.

## Reflections

This project helped me become abit more comfortable with Monte Carlo simulations. 

What I learned:
- GBM assumes 3 things: normal log returns, independent months and constant μ and σ.
- writing reusable functions (`summarise`, `run_gbm`), using the same random numbers across scenarios so only one assumption changes at a time, and checking new code against old results with `np.allclose`.

Limitations: only one ETF (SPY) and one period (1993–2026) was used, no fees or taxes was considered and the historical windows overlap (about 33 independent years).

## How to Run

```bash
pip install numpy pandas yfinance matplotlib
jupyter notebook dca_vs_lump_sum.ipynb
```

## Files

| File | Description |
| --- | --- |
| `dca_vs_lump_sum.ipynb` | Full analysis and simulations |
