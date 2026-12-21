---
title: Moving Average Convergence / Divergence (MACD)
permalink: /indicators/Macd/
type: price-trend
layout: indicator
---

# {{ page.title }}

><span class="indicator-syntax">**get_macd**(*quotes, fast_periods=12, slow_periods=26, signal_periods=9*)</span>

## Parameters

<!-- markdownlint-disable MD051 -- #candlepart-options resolves via Jekyll {% include candlepart-options.md %} below -->
| name | type | notes |
| -- | -- | -- |
| `quotes` | Iterable[Quote] | Iterable of the [Quote class]({{site.baseurl}}/guide/#historical-quotes) or [its sub-class]({{site.baseurl}}/guide/#using-custom-quote-classes). <br><span class='qna-dataframe'> • [See here]({{site.baseurl}}/guide/#using-pandasdataframe) for usage with pandas.DataFrame</span> |
| `fast_periods` | int, *default 12* | Number of periods (`F`) for the faster moving average.  Must be greater than 0. |
| `slow_periods` | int, *default 26* | Number of periods (`S`) for the slower moving average.  Must be greater than `fast_periods`. |
| `signal_periods` | int, *default 9* | Number of periods (`P`) for the moving average of MACD.  Must be greater than or equal to 0. |
| `candle_part` | CandlePart, *default CandlePart.CLOSE* | Specify candle part to evaluate.  See [CandlePart options](#candlepart-options) below. |
<!-- markdownlint-enable MD051 -->

### Historical quotes requirements

You must have at least `2×(S+P)` or `S+P+100` worth of `quotes`, whichever is more, to cover the convergence periods.  Since this uses a smoothing technique, we recommend you use at least `S+P+250` data points prior to the intended usage date for better precision.

`quotes` is an `Iterable[Quote]` collection of historical price quotes.  It should have a consistent frequency (day, hour, minute, etc).  See [the Guide]({{site.baseurl}}/guide/#historical-quotes) for more information.

{% include candlepart-options.md %}

## Returns

```python
MACDResults[MACDResult]
```

- This method returns a time series of all available indicator values for the `quotes` provided.
- `MACDResults` is just a list of `MACDResult`.
- It always returns the same number of elements as there are in the historical quotes.
- It does not return a single incremental indicator value.
- The first `S-1` slow periods will have `None` values since there's not enough data to calculate.

>&#9886; **Convergence warning**: The first `S+P+250` periods will have decreasing magnitude, convergence-related precision errors that can be as high as ~5% deviation in indicator values for earlier periods.

### MACDResult

| name | type | notes |
| -- | -- | -- |
| `date` | datetime | Date |
| `macd` | float, Optional | The MACD line is the difference between slow and fast moving averages (`macd = fast_ema - slow_ema`) |
| `signal` | float, Optional | Moving average of the `macd` line |
| `histogram` | float, Optional | Gap between of the `macd` and `signal` line |
| `fast_ema` | float, Optional | Fast Exponential Moving Average |
| `slow_ema` | float, Optional | Slow Exponential Moving Average |

### Utilities

- [.condense()]({{site.baseurl}}/utilities#condense)
- [.find(lookup_date)]({{site.baseurl}}/utilities#find-indicator-result-by-date)
- [.remove_warmup_periods()]({{site.baseurl}}/utilities#remove-warmup-periods)
- [.remove_warmup_periods(qty)]({{site.baseurl}}/utilities#remove-warmup-periods)

See [Utilities and Helpers]({{site.baseurl}}/utilities#utilities-for-indicator-results) for more information.

## Example

```python
from stock_indicators import indicators

# This method is NOT a part of the library.
quotes = get_historical_quotes("SPY")

# calculate MACD(12,26,9)
results = indicators.get_macd(quotes, 12, 26, 9)
```

## About {{ page.title }}

Created by Gerald Appel, [MACD](https://en.wikipedia.org/wiki/MACD) is a simple oscillator view of two converging/diverging exponential moving averages.
[[Discuss] &#128172;]({{site.dotnet.repo}}/discussions/248 "Community discussion about this indicator")

![image]({{site.dotnet.charts}}/Macd.png)

### Sources

- [C# core]({{site.dotnet.src}}/m-r/Macd/Macd.Series.cs)
- [Python wrapper]({{site.python.src}}/macd.py)
