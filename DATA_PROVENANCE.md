# Data provenance

**Project:** Forecasting Gas and Oil Production Across Texas Sales Points for Revenue Planning (NUTDTS 816, Group D)
**Prepared:** 29 November 2026; revised 1 December 2026.

This document records where the project data come from, how they were prepared, and how the notebook (`Group_D_Project.ipynb`) uses them. Each statement is labelled with the strength of its evidence:

| Label | Meaning |
|---|---|
| **Verified** | Checked directly: the notebook tests it on every run (and the check passed in the latest executed copy), or it was confirmed while preparing this document. |
| **Documented** | Stated in the group's own provenance files (`data/*.PROVENANCE.txt`) or the proposal, but not independently re-checked against the original source. |
| **Not recorded** | The detail was not recorded when the data were prepared and cannot now be confirmed. |

No raw data, operator identifiers, lease or well identifiers, credentials or private file paths are included here.

---

## 1. Files

The four data files and the two provenance notes are in the `data/` folder of this repository. The notebook reads them from a local `data/` folder when one is present (for example in a clone of the repository); otherwise, as on Colab, it downloads them from the repository's raw-file URL.

| File | Content | Size and shape |
|---|---|---|
| `production_sales_points.csv` | Monthly production by coded sales point (long format) | 17,202 rows × 5 columns (Verified) |
| `production_sales_points_summary.csv` | One row per sales point: start, last production, status, months, maximum producing wells | 58 rows (Verified) |
| `nymex_prices.csv` | Monthly Henry Hub and WTI prices, May 2026 to April 2027 | 12 rows (Verified) |
| `price_assumptions.csv` | BTU factor, gas and oil differentials, price scenarios | 5 rows (Verified) |
| `production_sales_points.PROVENANCE.txt` | The group's description of the production source and build steps | text |
| `nymex_prices.PROVENANCE.txt` | The group's description of the price sources, assumptions and revenue formula | text |

**Version fingerprint (Verified).** SHA-256 of the files as served by the repository's raw-file URL on 29 November 2026. The notebook run used for the reported results loaded these files from that URL on the same day.

| File | SHA-256 |
|---|---|
| `production_sales_points.csv` | `8cec2c841957dd9fed6e4d28293f8d36e23b84dfc68c6facc2c75b0a2c7be2d4` |
| `production_sales_points_summary.csv` | `c8af42ab4db3659b8416c2c8a2c5939827e273fcee2488a1bf98d1e187416f41` |
| `nymex_prices.csv` | `d4d728770e3686ac56d1f8e13eaf6248532887c131eb27c91bb0160cf33d48b9` |
| `price_assumptions.csv` | `2866ad7a7686bff8c500014039f9ed8719f6840d19aa8de757a181b29da432e3` |
| `production_sales_points.PROVENANCE.txt` | `4415902236e0860b75349848a084955481cd11e616ffb797ed43fcd07515a6a4` |
| `nymex_prices.PROVENANCE.txt` | `0b05b891d482a21ba02800ea783aa3f055f2096196072da71b58a8fba8809f11` |

## 2. Production data

### 2.1 Provider, access route and retrieval

| Item | Detail | Status |
|---|---|---|
| Original provider | Railroad Commission of Texas (RRC) | Documented |
| Access route | RRC Production Data Query (public record), well- and lease-level monthly production reports | Documented |
| Exact query URL, query parameters and search criteria | Not recorded | **Not recorded** |
| Retrieval date | Retrieved by 6 November 2026, the date on the downloaded workbooks | Documented |
| Retrieval method | Downloaded workbooks, one per sales point, each with one sheet per well plus a "Total" sheet. Whether the downloads were manual or scripted is not recorded. | Partly documented |
| Original format | Excel workbooks (.xlsx), one sheet per well and a "Total" sheet | Verified |
| Who did the aggregation | Faseyosan Precious Oluwagbohunmi, with a Python script | Documented |
| Aggregation script | Held privately by the group: it contains the sales-point names, so it is not published. The step from the RRC workbooks to `production_sales_points.csv` therefore cannot be re-run from this repository. | Documented |
| Mapping from wells or leases to sales points | Held privately by the group; not in the repository | Documented |

### 2.2 Coverage

| Item | Detail | Status |
|---|---|---|
| Operator | One Texas operator. The name is withheld (see Section 7). | Documented |
| Geography | Texas. The price note refers to gas sold in South and East Texas. Counties and districts are not recorded in the files. | Partly documented |
| Sales points | 58 coded sales meters, SP01 to SP58, in both files, all matching the pattern `SP` + two digits | Verified |
| Observation period | January 1993 to April 2026, monthly. Every sales point's record ends in April 2026. | Verified |
| Start of record | Each sales point starts at its first month with production. 14 sales points are on record from January 1993, where the RRC download begins, so any earlier history is not available (left-censored). | Verified (count); reason Documented |
| End of data | April 2026 is the last month with complete filing. The PROVENANCE note says the number of "NO RPT" wells was stable at 33 from January 2025 to April 2026, then rose (46 in May, 47 in June, 122 in July 2026) as reports were still arriving. | Documented |
| Status | 37 active and 21 inactive. "Active" means gas or oil above zero in January to April 2026. The notebook reproduces this status for all 58 sales points from the production file. | Verified |

### 2.3 Variables and units

| Column | Definition | Unit | Status |
|---|---|---|---|
| `date` | First day of the production month | date | Verified (all dates fall on day 1) |
| `sales_point` | Coded sales meter | code | Verified |
| `gas_mcf` | Gas produced in the month: gas-well gas plus casinghead gas from oil leases | MCF per month | Definition Documented |
| `oil_bbl` | Liquids produced in the month: crude oil plus condensate, combined because the RRC split was not verified | bbl per month | Definition Documented |
| `producing_wells` | Wells (for oil sales points: leases) reporting a non-zero volume that month | count | Documented. The notebook verifies that it is above zero exactly when gas or oil is above zero. |

All volumes are **gross (8/8ths)** production, not the operator's net share (Documented).

### 2.4 Build steps applied by the group before the files were saved

These steps are documented in `production_sales_points.PROVENANCE.txt`. They could not be re-run because neither the source workbooks nor the script are in the project files.

1. **Sum the well sheets.** For each month, the well sheets in each workbook were summed. Gas-well gas and casinghead gas both go into `gas_mcf`; condensate and crude oil both go into `oil_bbl`.
2. **Count oil leases once.** An oil lease is reported as one lease total, so its well sheets repeat the same numbers. Identical sheets were counted once (this affects one sales point, SP11).
3. **Treat "NO RPT" as zero.** "NO RPT" (no report filed) is counted as zero volume, and the well is not counted as producing.
4. **Set the record limits.** Each sales point runs from its first producing month (or January 1993) to April 2026.
5. **Check against the totals.** Summed gas matches each workbook's "Total" sheet for every sales point. In six oil-lease workbooks, the Total sheet labels its oil and gas columns the wrong way round; the values themselves match.

No other filtering, correction or exclusion is documented. Whether the RRC revised any record after retrieval is not known.

### 2.5 Integrity checks run by the notebook (Verified)

Every run executes 18 checks, and the run stops if any of them fails. All 18 pass in the latest executed copy. They confirm:
- **Row count.** The number of rows equals the sum of the summary file's `months` (17,202).
- **Codes.** 58 unique, well-formed codes, the same in both files.
- **No bad values:**
  - no duplicate (date, sales point) rows;
  - no missing values;
  - no negative volumes or well counts.
- **Dates and record continuity.** All dates fall on the first of the month. There is no missing month inside any sales point's record, and every record ends in April 2026.
- **Summary file agreement.** The summary file agrees with the production file on start, months, last producing month, maximum wells and active/inactive status for all 58 sales points.

**Source records are not changed.** The notebook never modifies them. Derived columns exist only in memory.

## 3. Price data and assumptions

| Item | Source and detail | Status |
|---|---|---|
| Henry Hub, May to November 2026 ("actual") | NYMEX final contract settlement prices, NRG Energy "NYMEX Natural Gas Historical Prices", https://www.nrg.com/resources/energy-tools/nymex-settlement-history.html, accessed 6 November 2026 | Documented |
| Henry Hub, December 2026 to April 2027 ("strip") | NYMEX settlement prices of 4 November 2026, NRG Energy daily market update, https://www.nrg.com/content/dam/nrg/web/en/multimedia/documents/pdfs/daily-market-update/11-05-26/nymex.pdf | Documented; accessed 6 November 2026 |
| WTI, May to September 2026 ("actual") | Monthly average Cushing, OK WTI spot price, EIA series RWTC, https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?n=PET&s=RWTC&f=M | Documented; accessed 6 November 2026 |
| WTI, October 2026 ("actual", partial) | Average of the three EIA weekly spot prices published for October (weeks ending 2, 9 and 16 October) | Documented |
| WTI, November 2026 to April 2027 ("strip") | NYMEX crude settlement of 4 November 2026 from the same NRG update. It gives three values: the prompt month (used for November and December 2026), the Q1 2027 average (used for January to March 2027) and the 12-month average (used for April 2027 as an approximation). | Documented |
| Mixed label | The file labels November 2026 "actual gas / strip oil". The notebook splits it into a gas basis (actual) and an oil basis (strip), in memory only. | Verified |
| Price check | The 12 price months equal the 12 forecast months; all prices are present and positive. | Verified |
| `btu_factor` | 1.05 MMBtu per MCF | Documented (group assumption) |
| `gas_differential` | −0.30 USD/MMBtu, based on an EIA note on Houston Ship Channel prices (EIA, *Today in Energy*, 21 August 2023, https://www.eia.gov/todayinenergy/detail.php?id=60180) | Documented (group assumption) |
| `oil_differential` | −5.00 USD/bbl, a round assumption for field condensate and light crude | Documented (group assumption) |
| Price scenarios | Prices × 0.80 (low) and × 1.20 (high) | Documented (group assumption) |

**These are not the operator's realised prices.** The assumptions are not the operator's realised prices or contract terms.

**The price deck post-dates the forecast origin.** Every price is from November 2026, after the April 2026 origin. The revenue view is therefore a retrospective valuation of the ex-ante volume forecast, not an April 2026 revenue forecast. Prices are never used in model fitting, selection or interval sizing (Verified from the notebook code).

## 4. Preparation in the notebook

All of these steps are Verified from the notebook code and its executed output.

### 4.1 Daily rates and modelling scale

1. **Daily rates.** Daily rate = monthly volume ÷ days in that month. Gas is in MCF/d and oil in bbl/d. The notebook checks that the conversion recovers the original monthly volumes exactly.
2. **Modelling scale.** ETS and LightGBM model log(1 + daily rate). Forecasts are back-transformed with exp(prediction) − 1, with no bias correction.
3. **Panels.** Data are arranged as month × sales point panels for gas, oil and producing wells. Nothing is imputed.

### 4.2 Zero production and missing observations

| Case | Treatment |
|---|---|
| Month on record with zero volume | A **recorded value**, kept as zero in every model, average and score. It covers shut-ins, workovers, no-sales months and "NO RPT". The data cannot separate a filed zero from a non-report. |
| Months before a sales point's first record | **Missing (NaN)**, not zero. They are excluded from sales-point model fitting and contribute nothing to the portfolio sum. |
| Missing months inside a record | None (checked) |
| Counts in the data | 1,757 zero-gas months across all 58 sales points: 243 with oil only, and 1,514 with no gas and no oil. 718 months fall after a sales point's last recorded production. 386 zero-gas months are in the 37 active sales points. |
| Active sales points with no gas in January–April 2026 | Two, SP25 and SP32 (active on oil only). Their gas forecasts start from zero. |

### 4.3 Sales-point inclusion and exclusion

| Use | Sales points |
|---|---|
| LightGBM training | All 58 histories, including inactive sales points and their recorded zeros |
| Forecasting and scoring | The 37 sales points active at April 2026 |
| Excluded from forecasting | The 21 inactive sales points (no gas or oil in January–April 2026) |
| Size groups | "Small" means a day-weighted average gas below 5 MCF/d over October 2023 to September 2024, the 12 months ending at the first evaluation origin, so no later data are used. 5 small (SP25, SP31, SP36, SP42, SP50) and 32 main. Small sales points are reported separately. |

### 4.4 The April 2026 fixed cohort

- **Definition.** The portfolio is the fixed set of the **37 sales points active at April 2026** (gas or oil above zero in January–April 2026). It is summed at every month and every origin, in the backtest and in the final forecast. Before a member's first record, its contribution is treated as zero for aggregation purposes only.
- **Why it is used.** The final forecast, the bottom-up sums and the budget all refer to this cohort, so the backtest scores the same quantity the forecast is for.
- **Limitation (survivorship).** The cohort is defined with 2026 information. At the evaluation origins:
  - 45 to 51 sales points were actually operating, 10 to 14 of them outside the cohort;
  - the operating portfolio's 12-month gas target differs from the cohort's by −0.6% to +1.3%;
  - for oil it is up to 8.6% higher.

  The notebook reports this as a sensitivity check and uses it in no model.

### 4.5 Forecast origins and horizon

| Setting | Value |
|---|---|
| Forecast horizon | 12 months, monthly steps |
| Evaluation origins | 8 monthly origins, September 2024 to April 2025. The last one forecasts May 2025 to April 2026. |
| Calibration origins (interval sizing only) | 25 monthly origins, September 2021 to September 2023, whose targets all end by September 2024 |
| Final forecast origin | April 2026; the forecast covers May 2026 to April 2027 |
| Information rule | Every model is refitted at every origin using data up to that origin only. A LightGBM leakage check at one sales point and origin confirms that the features do not change when later data are altered. |

## 5. Assumptions and limitations affecting interpretation

- **Data provenance cannot be fully reproduced.** The source query parameters are not recorded and the aggregation script is private, so the build from RRC records to the CSV files cannot be repeated independently (Section 2.1).
- **Liquids.** Oil and condensate are combined, because the RRC classification split was not verified.
- **Zeros and non-reports.** These cannot be separated. Well-count changes mark possible structural breaks, but the data do not show their cause.
- **Gross volumes.** Volumes are gross (8/8ths), not net to the operator.
- **Fixed-cohort backtest.** Survivorship affects oil more than gas.
- **Prices and revenue.** Prices are a single snapshot from November 2026, and the differentials are group assumptions. Revenue is gross and indicative.
- **Later revisions.** RRC records for recent months can be revised or filed late. The data reflect what was available when they were retrieved (by 6 November 2026).

## 6. Known gaps

1. **The RRC query.** The exact query route and its parameters were not recorded.
2. **The aggregation script.** It is kept private because it names the sales points.
3. **Re-identification.** The coded series come from public RRC records, so a determined reader could in principle match them to the operator. The operator is not named here, and the data themselves are public records.

## 7. Confidentiality

**What is withheld:**
- the operator's name;
- the sales-point names;
- the mapping from wells or leases to sales points.

**Not to be added.** None of these may be added to this repository. Sales points appear only as codes SP01–SP58.

**Publication.** The production data are public records of the Railroad Commission of Texas, aggregated and coded by the group, and published in this repository for academic use.
