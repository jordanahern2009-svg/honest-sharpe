# Honest Sharpe
**Try it live: [jordanahern2009-svg.github.io/honest-sharpe](https://jordanahern2009-svg.github.io/honest-sharpe/)**
A single-page reality-check for backtest Sharpe ratios. Plug in your observed
Sharpe, the number of variants you actually tested, and the sample size, and
out comes a search-aware Sharpe significance check in the style of the
**Deflated Sharpe Ratio** (Bailey and Lopez de Prado, 2014) plus a proper
confidence interval.

If you know the cross-trial Sharpe dispersion, you can enter it directly. If
you do not, the calculator falls back to the common zero-skill null
approximation `sqrt(1 / (T - 1))` so the tool is still useful for quick
audits.

No build step. No dependencies. Runs entirely in your browser.

> Most retail backtests report a Sharpe ratio like a precise fact. It almost
> never is. The true number is usually wider, lower, and more luck-driven than
> the headline suggests.

## Why this exists

The most common failure mode in retail strategy research is simple: someone
runs a backtest, sees a high Sharpe, ignores how many variants they tested to
find it, and deploys.

The fix is older than crypto: account for selection bias, sample length, and
non-normal returns. This tool puts that reality check one click away.

## What it computes

**Search-aware Sharpe significance check** - the probability that the
strategy's true Sharpe exceeds the expected best Sharpe of `N` zero-skill
trials:

```text
P = Phi((SR_hat - SR_star) * sqrt(T - 1) / sigma)

where:
  SR_star ~= SD_trials * (
      (1 - gamma_em) * Phi^-1(1 - 1 / N) +
      gamma_em * Phi^-1(1 - 1 / (N * e))
  )

  sigma = sqrt(1 - gamma3 * SR_hat + ((gamma4 - 1) / 4) * SR_hat^2)
```

If `SD_trials` is not provided, the calculator falls back to:

```text
SD_trials ~= sqrt(1 / (T - 1))
```

That fallback keeps the tool usable for casual audits, but a paper-style DSR
input is better when you can compute Sharpe dispersion across the variants you
actually tested.

**95% Sharpe confidence interval** - a standalone single-trial confidence
interval for the annualized Sharpe, with the same skew/kurtosis adjustment.

**Verdict** - a simple three-state interpretation:

- `PASS`: probability >= 95%
- `SUSPECT`: probability between 80% and 95%
- `FAIL`: probability < 80%

Those cutoffs are an opinionated reporting layer, not something claimed by the
paper itself.

## How to use it

Open [index.html](./index.html) in a browser. That is it.

Or host it as a static site. GitHub Pages works fine.

## Inputs

| Field | What it means |
|---|---|
| **Observed Sharpe** | Annualized Sharpe from your backtest. |
| **Periods per year** | Annualization factor. Daily = 252, hourly = 8760, 8h funding intervals = 1095. |
| **Number of trials (N)** | How many variants you actually tested. Parameter sweeps count. |
| **Cross-trial Sharpe SD (optional)** | Standard deviation of annualized Sharpe ratios across tested variants. If omitted, the tool uses `sqrt(1 / (T - 1))`. |
| **Number of observations (T)** | Raw count of return periods in the backtest. |
| **Skewness (gamma3)** | Sample skewness of per-period returns. |
| **Kurtosis (gamma4)** | Regular kurtosis, not excess kurtosis. 3 = normal. |

## Worked examples

The examples below use the built-in fallback `SD_trials ~= sqrt(1 / (T - 1))`.

| Scenario | Inputs (SR, m, N, T, gamma3, gamma4) | Probability | Verdict |
|---|---|---|---|
| 1 year daily, single hypothesis, Sharpe 2 | 2, 252, 1, 252, 0, 3 | ~97.7% | PASS |
| Same backtest, 100 parameter combos | 2, 252, 100, 252, 0, 3 | ~29.7% | FAIL |
| 1 month hourly, single hypothesis, Sharpe 2 | 2, 8760, 1, 720, 0, 3 | ~71.7% | FAIL |
| Short-vol strategy, fat tails | 1.5, 252, 1, 252, -2, 12 | ~91.3% | SUSPECT |
| Standard SR = 1, daily, 1 year | 1, 252, 1, 252, 0, 3 | ~84.1% | SUSPECT |

The confidence intervals are deliberately sobering. A 1-year daily backtest of
Sharpe 1.0 has a 95% CI of roughly `[-0.97, 2.97]`.

## Honest limitations

- This is a frequentist tool. It cannot tell you the true Sharpe, only how
  surprising the observed Sharpe is under the assumptions entered.
- `N` is hard to get right. If your trials are correlated, raw `N` overstates
  the effective breadth of the search.
- Exact DSR wants cross-trial Sharpe dispersion. Leaving that input blank uses
  a practical null-model fallback, not full knowledge of your research process.
- `gamma3` and `gamma4` are sample estimates. If the sample missed the regime
  that matters most, those inputs can still be optimistic.
- This is not a substitute for out-of-sample validation, walk-forward testing,
  or a pre-registered kill policy.

## References

- Bailey, D. H. and Lopez de Prado, M. (2014). *The Deflated Sharpe Ratio:
  Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.*
- Lopez de Prado, M. (2018). *Advances in Financial Machine Learning.*
- Peter Acklam's inverse normal CDF algorithm.
- Abramowitz and Stegun 7.1.26 for the normal CDF approximation.

## License

MIT. See [LICENSE](./LICENSE).
