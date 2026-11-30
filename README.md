# Does the Grindr Stock Rise During Pride Month?

A simple seasonal trading strategy on Grindr (GRND), tested in-sample and out-of-sample.

**My goal:** My second quant project, after a mean reversion strategy on ETH. This time I'm testing my own idea instead of following a YouTube video.

## Hypothesis

Every June, Pride Month brings a lot of attention to the LGBTQ+ community. Companies that serve this community, like Grindr (NYSE: GRND), might get extra attention from investors too.

> **Grindr's stock beats the overall market in the weeks around Pride Month (June).**

## Method

1. Download daily prices (Nov 2022 – Nov 2026) using `yfinance` for:
   - **GRND**: the stock being tested
   - **IWM**: small-cap index ETF, used as the market
2. Compute daily log returns, and remove the first weeks after GRND's SPAC listing (the price fell ~74% in its first week, which would distort the averages)
3. Compute excess return = GRND return − IWM return, so that days when the whole market moved are filtered out
4. Group excess returns by month to see whether June stands out
5. Plot each year's cumulative excess return around the first trading day of June to see when the price movement starts
6. Backtest using a simple rule (buy X days before June 1, sell Y days after): go long GRND and short IWM, choose X and Y using 2023–2025 (in-sample), then test on 2026 (out-of-sample), with a 0.2% trading cost

## Results

**Does June stand out?**

| Metric | June | Other months |
| --- | --- | --- |
| Average monthly excess return | +1.8% | +1.4% |
| Months beating the market | 2 of 4 (50%) | 58% |

**June excess return by year:** 2023: −16.9% · 2024: +26.5% · 2025: −12.7% · 2026: +10.3%

**Backtest:** I tested 30 buy/sell rules on 2023–2025. None of them made money on average, and every rule only won in 1 of 3 years (2024). The best rule (buy 5 days before June, sell 10 days after) gave:

| Year | Period | Return |
| --- | --- | --- |
| 2023 | In-sample | −6.4% |
| 2024 | In-sample | +12.8% |
| 2025 | In-sample | −5.8% |
| 2026 | Out-of-sample | −12.7% |

- June does not consistently beat the market. It looks like an ordinary month.
- On average, GRND dips in the first few days of June and recovers later in the month, but only back to where it started. The late-June rise comes mostly from 2024 and 2026.
- June moves are large in either direction, which may point to more volatility rather than a directional effect.
- The hypothesis is not supported and there is no tradable Pride Month effect in GRND over this period.

## Things to note

- Only 4 Junes to test (GRND started trading in Nov 2022), so any result could be luck or due to other factors
- Other June events like index rebalancing in late June can move the stock for reasons unrelated to Pride
- Overfitting: the best buy/sell days from 3 years of data may not work in the next year

## Reflections

This was my first project testing my own idea instead of following a video. The hypothesis turned out to be wrong, and no buy/sell rule made money, not even in-sample. In my ETH project the strategy looked good in-sample and failed out-of-sample. 

What I learned:
- Compare returns against the market returns. Looking at GRND's price alone can be misleading. Subtracting the market's return (excess return) shows whether GRND actually did better.
- Clean the data first. GRND fell ~74% in its first week after the SPAC listing. Leaving that in would have distorted every average.
- One good year can fake a pattern.
- Small samples are risky. With only 4 Junes, choosing the "best" rule from 3 years is very easy to overfit.
- I also got more comfortable with pandas.

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook pride_month_analysis.ipynb
```

## Files

| File | Description |
| --- | --- |
| `pride_month_analysis.ipynb` | Full analysis and backtest |
| `requirements.txt` | Python dependencies |
