# Synchrony Call Center Forecasting Pipeline

**UIUC Statistics Datathon 2026**

This project forecasts 30-minute interval call center metrics for August 2025 across four Synchrony portfolios (A, B, C, D). For each interval in the month, the pipeline predicts call volume offered, call completion time (CCT), abandon rate, and abandoned calls.

---

## What We're Trying to Do

Given three months of historical call center data (April, May, and June 2025), we need to predict what August will look like — broken down into every 30-minute window of every day of the month. The competition scores predictions on four weighted error metrics:

- **E_V** — how accurate our call volume forecasts are (volume WAPE)
- **E_C** — how accurate our call completion time forecasts are (CCT WAPE)
- **E_B** — how accurate our abandon rate forecasts are (abandon WAPE)
- **P_t** — an asymmetric workload penalty that hurts more when we underforecast than when we overforecast

The key insight behind every design decision in this pipeline is that **under-forecasting workload is penalized more than over-forecasting**. So we intentionally skew our predictions slightly high.

---

## How the Pipeline Works

The notebook runs in eight sequential steps. Here is what each one does.

### Step 0 — Configuration

We define all the shared constants in one place: the input file name, the list of portfolios, the target month, the 48 half-hour interval labels, and the bias correction factors we apply to each metric.

The three bias values (CV_BIAS = 1.054, ABD_BIAS = 1.04, CCT_BIAS = 1.01) represent intentional upward nudges calibrated to reduce the workload penalty without inflating the volume error too much. PROFILE_BLEND = 0.90 controls how much we lean on the historical profile versus the machine learning correction (explained below).

### Step 1 — Daily Data Cleaning

For each portfolio we load the daily-level sheet from the Excel file. We convert dates into proper timestamps and pull out day-of-week, month, and year as separate columns.

For any missing values in Call Volume, CCT, or Abandon Rate, we look at the same day of the week within an 8-week window around the missing date and use the median of those neighbors. If there aren't enough neighbors, we fall back to the global same-day-of-week median. This approach respects the strong day-of-week pattern in call center data without pulling in numbers from very different parts of the year.

Finally, all values are clipped to valid ranges (call volume to non-negative, abandon rate to 0-1) and rounded.

### Step 2 — Interval Data Cleaning

We load the 30-minute interval sheets and do a few extra things compared to the daily cleaning.

First, we make sure every day has a full grid of all 48 intervals — even if some intervals had zero calls or were simply missing from the raw data. This prevents gaps in the output.

Then we impute null values using the median for the same interval at the same day of the week. Any values that are still null after that fall back to the interval-only median (ignoring day of week).

Abandoned Calls are always recomputed as Abandon Rate times Call Volume at the end, so the three columns stay internally consistent throughout the notebook.

### Step 3 — Recency-Weighted Intraday Profile Builder

This is the core of the approach. The idea is simple: instead of treating April, May, and June equally, we give June three times as much weight as April, since it's closest to August and therefore more predictive of what August will look like.

We build three profiles — one for each metric — indexed by day-of-week and interval.

**Call Volume Fraction (cv_frac):** We divide each slot's call volume by the day's total so we get a fraction rather than an absolute number. Then we duplicate each day's rows proportional to its month weight (June rows appear three times, May twice, April once), take the median, and normalize so the fractions for each day-of-week sum to exactly 1.0. A Gaussian smoothing pass (sigma = 1.5) reduces jitter between adjacent slots.

**Call Completion Time (cct):** We compute the volume-weighted mean CCT per slot using the same recency-duplicated data. Overnight slots with zero calls are filled with the row mean so there are no gaps. A lighter Gaussian smoothing (sigma = 1.0) keeps the CCT profile smooth without flattening real peaks.

**Abandon Rate (abd):** We take the median abandon rate per day-of-week and interval, then apply wider Gaussian smoothing (sigma = 1.5) to reduce the impact of single-day spikes.

### Step 4 — HGBR Residual Correction Model

The profile captures the typical intraday shape really well, but it can miss systematic biases — things like "the first week of the month always runs higher" or "call volume trends slightly upward through June." To catch these, we train a HistGradientBoostingRegressor on the residuals: the difference between what the profile predicts and what actually happened.

We train separate models for call volume fraction and abandon rate. CCT is left on the pure profile because its day-to-day variation is low enough that a machine learning correction just adds noise.

The features include hour of day, day of week, week of month, month number, sine and cosine encodings of hour and day-of-week (so the model understands that 11:30pm is close to midnight), the profile's own prediction for that slot, and the total daily call volume. Heavy regularization (max_depth = 4, min_samples_leaf = 8, l2_regularization = 2.0) keeps the model from memorizing the limited three-month training set.

### Step 5 — August Forecast Assembly

We build a complete 1,488-row grid (31 days, 48 intervals each) and fill it in one vectorized pass.

For call volume and abandon rate, the final prediction is a 90/10 blend: 90% from the recency-weighted profile and 10% from (profile plus HGBR residual). The blending formula is:

```
prediction = 0.90 * profile + 0.10 * (profile + residual_correction)
```

For CCT, we use the pure profile directly.

After blending, three post-processing steps refine the call volume:

1. **Peak shaping** — slots between 9am and noon get a 3% boost, slots between noon and 5pm get a 1.5% boost, reflecting real-world morning and early-afternoon traffic patterns.
2. **Ramp correction** — early-morning slots (6am to 9am) are scaled down by 3% to avoid an overly sharp ramp-up at the start of the business day.
3. **Renormalization** — after shaping, we normalize each day's interval values so they sum exactly to the daily total, then apply the bias correction (CV_BIAS = 1.054).

Call volumes are floored to integers, and the slot with the largest fractional remainder each day gets one extra call to make sure no volume is lost in rounding.

Finally, we apply ABD_BIAS to abandon rate and CCT_BIAS to CCT, and zero out all three metrics for any interval with zero predicted calls.

### Step 6 — Run Pipeline

This cell runs all five steps above for each of the four portfolios (A, B, C, D) in sequence, printing progress and a quick sanity summary along the way.

### Step 7 — Assemble Output CSV

We merge the four portfolios into a single DataFrame and write it to `forecast_v24.csv` in the competition's expected format: Month, Day, Interval, then the four columns per portfolio (Calls_Offered, Abandoned_Calls, Abandoned_Rate, CCT).

### Step 8 — Sanity Report

A quick validation pass that checks:
- Monthly call volume totals and peak slot values per portfolio
- No negative numbers anywhere in the output
- Abandoned Calls exactly equals round(Abandoned Rate x Calls Offered) for every row

---

## Output Format

The output CSV has 1,488 rows (31 days x 48 half-hour intervals) and 19 columns:

| Column | Description |
|--------|-------------|
| Month | Always "August" |
| Day | Day of month (1-31) |
| Interval | Half-hour slot label (e.g., "9:00") |
| Calls_Offered_A/B/C/D | Predicted call volume per portfolio |
| Abandoned_Calls_A/B/C/D | Predicted abandoned calls |
| Abandoned_Rate_A/B/C/D | Predicted abandon rate (0 to 1) |
| CCT_A/B/C/D | Predicted call completion time in seconds |

---

## Dependencies

```
pandas
numpy
scipy
scikit-learn
openpyxl
```

Install with:

```bash
pip install pandas numpy scipy scikit-learn openpyxl
```

---

## How to Run

1. Place `Data_for_Datathon__Revised_.xlsx` in the same directory as the notebook.
2. Open `datathon_v24_clean.ipynb` in Jupyter or Colab.
3. Run all cells from top to bottom.
4. The output file `forecast_v24.csv` will appear in the working directory.
