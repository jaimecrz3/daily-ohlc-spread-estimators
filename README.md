# Which Daily OHLC Spread Estimator Tracks Realized Intraday Cost?

**MMF 1941 — Financial Data Analysis & Strategies**  
**Project 1 · Proposal A04-03 · University of Toronto**

## Overview

Bid-ask spreads are an important measure of trading costs and market liquidity, but reliable bid and ask quotes are not always available, particularly for historical analysis.

An alternative is to estimate spreads using daily **open, high, low and close (OHLC)** prices. These estimators are easy to calculate, but how closely do they reflect intraday trading conditions?

This project compares three established daily OHLC spread estimators:

- **Corwin–Schultz (CS)**
- **Abdi–Ranaldo (AR)**
- **EDGE**

The goal is to understand which estimator most closely matches an intraday spread proxy, how its performance changes across asset classes and liquidity levels, and where each method becomes unreliable.

## Research question

**Which daily OHLC spread estimator best tracks a one-minute intraday Roll benchmark, and does the answer depend on the market?**

Our initial hypothesis was that EDGE would perform best overall, especially in less liquid markets. We also expected Corwin–Schultz to underestimate spreads in low-liquidity assets and the relative ranking of the estimators to remain broadly consistent across asset classes.

Rather than assuming these hypotheses were correct, we tested them using the same observations and evaluation criteria for all three estimators.

## Data and methodology

We study **36 assets across four asset classes**, with nine assets per class divided into low-, medium- and high-liquidity groups.

| Asset class | Primary sample period |
|---|---|
| Stocks | August 2019 – December 2025 |
| ETFs | September 2020 – December 2025 |
| Futures | January – December 2024 |
| Cryptocurrencies | February 2022 – December 2025 |

The study uses daily Bloomberg OHLC data for stocks and ETFs, together with one-minute intraday data from the shared RiskLab/First Rate dataset. Futures and cryptocurrencies use validated OHLC data constructed from their respective provider sources.

For each asset-day, we calculate the three daily spread estimates and compare them with a **Roll spread proxy** constructed from one-minute price changes.

We evaluate the estimators using three main measures:

- **Bias:** whether an estimator tends to be above or below the benchmark.
- **Mean Absolute Error (MAE):** the average size of the estimation error.
- **Root Mean Squared Error (RMSE):** an error measure that penalizes large discrepancies more heavily.

We also examine how often each estimator produces negative raw estimates or undefined results.

The primary comparison uses **24,377 asset-days** for which the Roll benchmark and all three estimators are defined. This ensures that every method is evaluated on exactly the same observations.

FX was originally part of the research scope, but access to the official source remained blocked. We therefore continued with the four available asset classes without introducing substitute data.

## Main findings

### EDGE performs best overall

Across the full common sample, EDGE achieves the lowest MAE and RMSE.

| Estimator | Bias (bps) | MAE (bps) | RMSE (bps) |
|---|---:|---:|---:|
| Corwin–Schultz | 110.80 | 121.30 | 201.27 |
| Abdi–Ranaldo | 101.68 | 127.71 | 257.71 |
| **EDGE** | **25.99** | **53.59** | **122.18** |

EDGE reduces MAE by approximately **56% compared with Corwin–Schultz** and performs substantially better than Abdi–Ranaldo on both accuracy measures.

However, this does not mean EDGE is always the best choice.

### The ranking changes across markets

| Asset class | Lowest MAE | Lowest RMSE |
|---|---|---|
| Stocks | EDGE | Corwin–Schultz |
| ETFs | Corwin–Schultz | Corwin–Schultz |
| Futures | EDGE | EDGE |
| Cryptocurrencies | EDGE | EDGE |

These differences are one of the most important findings of the project.

EDGE performs particularly well for futures and cryptocurrencies, while Corwin–Schultz is more accurate for ETFs. For stocks, the preferred estimator depends on whether we focus on typical errors or give more weight to extreme errors.

We also find that some original expectations do not hold. Corwin–Schultz does not show the predicted downward bias in low-liquidity assets, and estimator rankings are not stable across asset classes.

**The main conclusion is therefore not that EDGE always wins, but that estimator performance depends on market structure and the measure of accuracy being used.**

## How reliable are the results?

We perform several robustness checks, including stricter intraday benchmark coverage requirements, equal weighting across assets, alternative daily-price conventions and leave-one-asset-out comparisons.

EDGE remains the overall accuracy leader in the main robustness exercises. However, some conclusions for individual stock samples and thinly traded groups are less stable.

There are also important limitations:

- **Roll is a proxy, not the true transaction cost.** It uses intraday price autocovariance rather than observed bid-ask quotes or actual execution costs.
- **The benchmark is not always available.** Roll is undefined on approximately 36% of eligible asset-days, which can affect the composition of the comparison sample.
- **The asset classes cover different periods.** The results should not be interpreted as a balanced comparison across the full 2015–2025 horizon.
- **Accuracy rankings are descriptive.** We did not perform a formal statistical significance test for differences in MAE or RMSE. HAC confidence intervals are reported for signed bias.

For example, EDGE's overall bias is **+25.99 bps**, with a 95% HAC confidence interval of **[22.43, 29.55] bps**. This indicates a statistically significant positive bias, but it does not establish that EDGE's MAE or RMSE advantage is statistically significant.

## Additional analysis

We also use cross-fitted machine learning models to investigate when the estimators tend to make larger errors.

The diagnostic analysis suggests that daily price range and open-to-close movements help explain estimation errors. Asset-class differences also matter.

This analysis is intended to understand estimator behavior, **not to develop a new spread estimator or a trading strategy**.

## Project structure

| Directory | Contents |
|---|---|
| `src/` | Data processing, spread estimators, benchmark construction and analysis |
| `tests/` | Unit tests and validation checks |
| `config/` | Project configuration |
| `docs/` | Research brief and additional documentation |
| `manifests/` | Data sources, sample selection and lineage |
| `outputs/results/` | Primary results, robustness checks and diagnostic summaries |
| `outputs/tables/` | Final research tables |
| `outputs/figures/` | Final research figures |
| `outputs/reproducibility/` | Reproduction guides, checksums and validation records |
| `paper/` | Final research paper |
| `presentation/` | Final presentation and speaker notes |

### Final deliverables

- [Research paper (PDF)](paper/MMF1941_Project1_Final_Paper.pdf)
- [Research paper (Markdown)](paper/MMF1941_Project1_Final_Paper.md)
- [Final presentation (PowerPoint)](presentation/MMF1941_Project1_Final_Presentation.pptx)
- [Reproduction guide](outputs/reproducibility/final_reproduction_guide.md)

## Reproducibility

The project separates the original research pipeline from the reproduction of saved results.

With the required private analytic bundle and a compatible Python environment, the final result tables can be reproduced using:

```bash
.venv/Scripts/python.exe -B src/reproduce_final_results.py
```

The final presentation tables and figures can be rebuilt from the locked aggregate results using:

```bash
.venv/Scripts/python.exe -B src/final_artifacts.py --run-tests
```

The original analytic inputs, prediction files, configuration records, input hashes and saved environment information are available in the **private Project 1 folder of the course's shared Google Drive**.

An independent replay using a separate copy of that delivered bundle successfully reproduced all **26 primary, robustness and diagnostic result tables**, with no comparison failures.

This validates reproduction from the saved analytic inputs. Reconstructing the entire study from raw intraday data additionally requires access to the licensed RiskLab/First Rate sources.

The exact historical run-time Git commit and shell invocation were not recorded. The available code snapshot, documented reproduction commands and later validation records are provided with that distinction.

Licensed raw data, observation-level analytic panels, predictions and fitted models are not distributed through the public GitHub repository.

See the [reproduction guide](outputs/reproducibility/final_reproduction_guide.md) and [publication notes](docs/PUBLICATION.md) for additional details.

## Conclusion

**EDGE provides the closest overall match to the one-minute Roll benchmark, but its advantage is not universal.**

The project shows that daily OHLC spread estimators can behave quite differently across asset classes, liquidity conditions and error measures. Choosing an estimator therefore requires more than comparing its overall average performance.

The broader takeaway is that **there is no single daily OHLC spread estimator that can be treated as the best choice for every market**.
