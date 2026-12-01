# Forecasting Gas and Oil Production Across Texas Sales Points for Revenue Planning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PreciousFaseyosan/nutdts816-group-d-production-forecast/blob/main/Group_D_Project.ipynb)

**NUTDTS 816 Time Series Analysis, MSc Data Science, NUTM · Group project, Group D**
Faseyosan Precious Oluwagbohunmi · Salaam Olawumi Suliat · Lecturer: Dr Tolulope Adesina

This project forecasts monthly gas and oil production for one Texas operator's sales points (sales meters) over the 12 months after the data end, May 2026 to April 2027, and turns the volumes into indicative gross revenue. A classical model (ETS) and a machine-learning model (global LightGBM) are compared, by rolling-origin evaluation, with a naive forecast and the Arps decline curve that the asset manager already uses.

## Problem and decision

An asset manager at the operator uses sales-point production to review trends and plan revenue. A better 12-month view supports budgeting, decisions on which sales points to keep, work over or protect from downtime, and A&D valuation and surveillance. The question: from data ending April 2026, can we forecast daily gas (MCF/d) for each of the 37 active sales points and for the portfolio, and daily oil (bbl/d) for the portfolio, more accurately than naive and decline-curve benchmarks?

## Results at a glance

Rolling-origin backtest, 8 monthly origins (September 2024 to April 2025), 12-month horizon, the same origins for every model. Portfolio gas:

| Candidate | MASE | MAE (MCF/d) | 80% coverage | 95% coverage |
|---|---:|---:|---:|---:|
| **LightGBM, bottom-up (selected)** | **0.650** | **282.9** | 0.865 | 0.969 |
| Combination, bottom-up | 0.755 | 328.6 | 0.698 | 0.854 |
| Arps exponential, WLS-reconciled | 0.787 | 341.9 | 0.625 | 0.844 |
| ETS, WLS-reconciled | 0.830 | 359.1 | 0.625 | 0.833 |
| ETS, bottom-up | 0.949 | 413.3 | 0.521 | 0.771 |
| Arps exponential, bottom-up | 1.102 | 481.1 | 0.448 | 0.604 |
| ETS, direct | 1.136 | 491.6 | 0.542 | 0.729 |
| Naive, direct (benchmark) | 1.145 | 495.3 | 0.500 | 0.740 |
| Arps exponential, direct (benchmark) | 1.479 | 645.9 | 0.240 | 0.573 |

- **Selected forecast: LightGBM bottom-up** (the sum of the 37 sales-point forecasts). Against the strongest classical forecast, Arps reconciled across sales points and portfolio (WLS, MASE 0.787), its error was 17% lower and it won at 7 of 8 origins, although reconciled Arps was more accurate over the first seven months. It beat the naive forecast at 7 of 8 origins (MASE ratio 0.57) and the direct Arps decline curve at 8 of 8 (ratio 0.44).
- **Short horizons.** The WLS-reconciled Arps forecast was more accurate in the first seven months (MASE 0.37 to 0.54) but deteriorated sharply after month 8.
- **Not statistically proven.** Diebold-Mariano on the one-step errors: p = 0.574 against naive and 0.039 against direct Arps (0.117 after the Holm adjustment; reconciled Arps was not tested). The advantage is consistent across origins, not statistically conclusive.
- **Sales points (32 main):** mean MASE LightGBM 1.094, Combination 1.104, ETS 1.178, naive 1.229, Arps 1.238 to 1.241.
- **Oil (portfolio):** LightGBM bottom-up leads with MASE 0.568, against 0.657 for Arps, 0.684 for ETS and 0.734 for naive.

**Forecast, May 2026 to April 2027:** portfolio gas averages 3,277 MCF/d (averages of the monthly 80% bounds: 2,951 to 3,754 MCF/d) and oil 48.3 bbl/d. Indicative gross revenue (8/8ths, before royalties, taxes and fees): USD 4.72 million at the November 2026 price deck, USD 3.68 to 5.75 million at prices 20% lower or higher. This is a retrospective valuation: the November 2026 price deck was not available at the April 2026 origin.

## Repository contents

```
Group_D_Project.ipynb    the analysis, run top to bottom (with outputs)
requirements.txt         exact package versions of the reference run
DATA_PROVENANCE.md       sources, build steps, checks, known gaps
LICENSE                  MIT licence for the code
data/
  production_sales_points.csv              monthly production, 58 coded sales points, Jan 1993 - Apr 2026
  production_sales_points_summary.csv      one row per sales point: start, last production, status
  production_sales_points.PROVENANCE.txt   source, columns, build steps, caveats
  nymex_prices.csv                         Henry Hub and WTI prices, May 2026 - Apr 2027
  price_assumptions.csv                    BTU factor, price differentials, price scenarios
  nymex_prices.PROVENANCE.txt              price sources and the revenue formula
```

## Data

Production volumes are public records of the Railroad Commission of Texas (RRC Production Data Query), summed by the group from well and lease level to 58 sales meters, coded SP01 to SP58: 17,202 sales-point months, January 1993 to April 2026, of which 37 sales points are active. April 2026 is the last month with complete filing. Volumes are gross (8/8ths); gas combines gas-well and casinghead gas, oil combines crude and condensate. Prices are NYMEX Henry Hub settlements and the 4 November 2026 strip (NRG Energy) and EIA WTI spot (series RWTC), with stated group assumptions for the BTU factor and price differentials. Full detail, including what could not be recorded, is in [DATA_PROVENANCE.md](DATA_PROVENANCE.md).

## Method

- **Preparation.** Monthly volumes are converted to daily rates; ETS and LightGBM model log(1 + rate). Zero months are recorded shut-ins or non-reports and are kept. The portfolio is the fixed cohort of the 37 sales points active at April 2026. Five sales points averaging under 5 MCF/d before the first origin are reported separately.
- **Models.** Naive; Arps exponential and hyperbolic decline curves (log-rate least squares over a trailing 24-month window); damped-trend ETS(A,Ad,N) on log(1 + rate); one global LightGBM trained on all 58 histories, predicting the next month's change in log(1 + rate) from 17 leak-safe features and forecasting 12 months recursively; and an equal-weight combination of ETS and LightGBM.
- **Portfolio.** Direct, bottom-up and WLS-reconciled forecasts are compared. The budget figure is bottom-up unless another approach wins on average and at 6 or more of the 8 origins.
- **Evaluation.** 8 scored monthly origins plus 25 earlier calibration origins used only to size empirical prediction intervals. MASE (primary) and MAE by horizon, 80% and 95% coverage, Winkler score, and a Diebold-Mariano test with the Harvey-Leybourne-Newbold correction and a Holm adjustment.

## How to run

**Google Colab (recommended).** Click the badge above, then *Runtime → Run all*. The first cell installs the pinned statsmodels 0.15.0 and lightgbm 4.5.0; the data are downloaded from this repository. A run takes about 2 to 7 minutes.

**Locally.**

```bash
git clone https://github.com/PreciousFaseyosan/nutdts816-group-d-production-forecast.git
cd nutdts816-group-d-production-forecast
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt jupyterlab
jupyter lab Group_D_Project.ipynb                      # then Restart kernel and run all
```

Run the notebook from the repository root: it reads `data/` there when present and writes its result tables to `outputs/`.

**Reproducibility.** On 1 December 2026 the notebook ran top to bottom, without errors, from a fresh environment with `requirements.txt` (Python 3.13) and with a Colab-like stack (Python 3.12, numpy 2.0.2, pandas 2.2.2), and every reported number was identical in the two runs. LightGBM uses a fixed seed and deterministic training, and its features are rounded to 9 decimals so that last-digit floating-point differences between library versions cannot change its trees.

## Limitations

- The forecast extends historical production and well counts. It cannot anticipate new wells, workovers, shut-ins, facility constraints, sales or contract changes.
- The evidence is thin: each model's 96 scored forecasts come from 8 overlapping 12-month paths, one miss moves coverage at a horizon by 12.5 points, and no Diebold-Mariano comparison is significant after the Holm adjustment.
- The backtest scores the April 2026 cohort, not the portfolio operating at each origin (a small effect for gas, up to 8.6% for oil).
- Back-transformed forecasts are medians, not means. Revenue is gross 8/8ths under assumed differentials and one strip snapshot.
- The RRC query parameters were not recorded and the aggregation script is private (it names the sales points), so the build from source records cannot be repeated from this repository.

## Confidentiality

The operator and the sales-point names are not named anywhere in this repository; sales points appear only as codes SP01 to SP58, and the code-to-name key is held privately. The underlying volumes are public RRC records.

## Licence

The code is released under the MIT licence (see [LICENSE](LICENSE)). The production data are derived from public records of the Railroad Commission of Texas and the price data from the public sources cited in the provenance files; they are included for academic use and are not covered by the code licence.

## Contribution and AI-use statements

**Contribution.** Faseyosan Precious Oluwagbohunmi led the problem framing and decision context, the data compilation, preparation and exploration, the naive, Arps and ETS models, and the oil forecast and decision statement. Salaam Olawumi Suliat led the shared rolling-origin evaluation and interval coverage, the global LightGBM model, the sales-point results, reconciliation and budget rule, the revenue view, and the notebook finalisation and documentation. Both worked on the report, slides and repository, and each can explain the whole project. The signed statement is in the report.

**AI use.** Claude (Anthropic) generated the starter code of the notebook from the group's plan and the course labs, helped compile and anonymise the production data and assemble the price files, drafted the README, provenance notes and requirements file, and assembled and edited the report and slides from the group's own text. Claude and ChatGPT (OpenAI) were also used for code review, debugging and the wording of results. The group reviewed, ran and tested all code and outputs and is accountable for every line and conclusion.
