# User Guide

## The Problem with Global Metrics

Imagine you deploy a pricing model for real estate, and it boasts an overall Mean Absolute Error (MAE) of $40,000. On paper, it sounds robust. But when you dig into the data, you discover that for houses older than 50 years near the ocean, the MAE balloons to $120,000.

Relying purely on global metrics masks critical algorithmic bias, data drift, and localized underfitting. Finding these edge cases manually by writing endless `groupby()` statements is tedious, non-scalable, and statistically dangerous — you might mistake random noise in a small sample for a real problem, or miss a real problem because you never thought to look there.

## The PySliceKit Solution

PySliceKit acts as an automated detective for your models. It does five things automatically:

1. **Bins numeric columns** — converts continuous columns like Age or Income into human-readable quartile labels so you never have to write `pd.cut()` yourself.
2. **Cross-products features** — combines columns together up to a configurable depth.
3. **Applies statistical rigor** — runs the right hypothesis test automatically (Z-Test, Fisher's Exact, or Bootstrap CI) to ensure a drop in performance is a mathematically real failure, not just noise.
4. **Flags low-sample segments** — any segment below `min_samples` is still shown, but visually hatched so you know to treat it with caution.
5. **Enforces a visual contract** — red always means bad, regardless of whether your metric is Accuracy (higher is better) or MAE (lower is better).

## How PySliceKit Processes Your Data

1. **Validation** — checks every input before doing any work. Mismatched lengths, invalid `slice_col` names, or unsupported metric strings raise a specific `PySliceKitValidationError`.
2. **Column pre-processing** — numeric columns are automatically binned into quartiles using `pd.qcut`. Categorical columns are used as-is. Columns with more than 20 unique values trigger a `UserWarning`.
3. **Segment construction** — generates every combination of column values up to `depth` levels deep. Depth is capped at 2 in the current version.
4. **Metric and gap computation** — computes your chosen metric per segment, then subtracts the overall dataset metric to produce a signed gap:
gap = segment_metric − overall_metric

5. **Statistical significance testing** — each gap is tested to determine whether it's a genuine structural failure or random noise.
6. **Sorting and rendering** — results are sorted by absolute gap, worst first. A heatmap (single-column slices only) and a ranked bar chart (all slices) are produced.


## Multiple-Comparisons Correction

PySliceKit evaluates multiple subgroups, which means that many statistical hypotheses may be tested during a single analysis.

When many hypotheses are tested, some low p-values may occur by chance. PySliceKit v2.0.1 provides methods for correcting subgroup significance results.

### Bonferroni Correction

Bonferroni correction adjusts the significance threshold based on the number of tests:

\[
\alpha_{\text{adjusted}} = \frac{\alpha}{m}
\]

It is designed to control the family-wise error rate.

### Benjamini–Hochberg Correction

The Benjamini–Hochberg procedure ranks p-values and identifies results that satisfy a rank-based false-discovery-rate threshold.

It is designed to control the false discovery rate rather than the family-wise error rate.

### Interpreting Corrected Results

A subgroup that is significant before correction may not remain significant after correction.

Users should compare:

- The original p-value
- The corrected p-value or corrected significance decision
- The subgroup sample size
- The magnitude of the performance gap
- The practical importance of the finding

Statistical correction reduces the risk of over-interpreting results from a large number of simultaneous subgroup tests.

## Understanding the Gap Sign

| Metric | Direction | Positive gap means... | Negative gap means... |
|---|---|---|---|
| accuracy, f1, precision, recall, r2 | Higher is better | Segment outperforms (green) | Segment underperforms (red) |
| mae, rmse, mse | Lower is better | Segment underperforms (red) | Segment outperforms (green) |

PySliceKit stores the direction for every metric in an internal registry (`METRIC_REGISTRY`), so the renderer always gets the colour right automatically.

## How PySliceKit Decides if a Gap Is Real

Decision tree:
Is the metric value NaN?
└── Yes → Cannot test. No marker shown.
Is n < min_samples?
└── Yes → Marked ⚠ (low-n). Test is skipped as unreliable.
Is the task regression (mae, rmse, mse, r2)?
└── Yes → Bootstrap Confidence Interval (1,000 resamples)
Is n >= 30?
└── Yes → Two-Proportion Z-Test
Is n < 30?
└── Yes → Fisher's Exact Test

A segment marked with `*` passed its test at p < 0.05.

### Two-Proportion Z-Test (classification, n ≥ 30)

Treats every row as a binary outcome (correct / incorrect) and asks whether the segment's proportion correct differs significantly from the overall proportion.
z = (p_segment − p_overall) / sqrt(p_overall × (1 − p_overall) / n)

### Fisher's Exact Test (classification, n < 30)

Makes no distributional assumptions, works directly with counts in a 2×2 contingency table. More reliable than the z-test at small n, though power is still limited below roughly n=10.

### Bootstrap Confidence Interval (regression)

1. Resample the segment's rows 1,000 times with replacement.
2. Compute the metric on each resample.
3. Build a 95% CI from the 2.5th and 97.5th percentiles.
4. If the overall metric falls outside that interval, the gap is significant.

## Reading the Charts

### The Heatmap

Shows single-column slices only (depth=1). Row = column name. Cell = value/bin. Bottom line in cell = metric value. `n=` = segment size. Colour: red underperforms, green outperforms, grey near baseline. Hatching = below `min_samples`. `*` = statistically significant.

### The Bar Chart

Shows the top N segments ranked by absolute gap, across all depths, worst first. Bar length = gap magnitude. Colour: same rule as heatmap. `⚠` = below `min_samples`. `*` = statistically significant. Dashed line at 0 = baseline.

## Walkthrough 1: Regression (California Housing)

```python
import pandas as pd
from sklearn.datasets import fetch_california_housing
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import train_test_split
import pyslicekit

cali = fetch_california_housing(as_frame=True)
df = cali.frame
X = df.drop(columns=['MedHouseVal'])
y = df['MedHouseVal']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = RandomForestRegressor(n_estimators=100, random_state=42)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

results = pyslicekit.evaluate(
    model=model,
    df=X_test,
    y_true=y_test,
    y_pred=y_pred,
    slice_cols=['HouseAge', 'AveRooms'],
    metric='mae',
    min_samples=50,
    depth=2
)

for r in results[:3]:
    print(r)
```

Overall MAE is 0.328. The worst segment is `HouseAge=Q4(37–52) & AveRooms=Q4(6.01–133)` with a gap of +0.149 and n=129 — meaning actual MAE there is roughly 0.477, about 45% worse than baseline. It did not reach significance, so treat it as a lead, not a confirmed failure. `AveRooms=Q4(6.01–133)` on the heatmap is red (MAE=0.400), while `AveRooms=Q2(4.4–5.19)` is green (MAE=0.274).

Export:

```python
pyslicekit.to_csv(results, "california_housing_audit.csv")
pyslicekit.to_json(results, "california_housing_audit.json")
```

## Walkthrough 2: Classification (Breast Cancer)

```python
from sklearn.datasets import load_breast_cancer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
import pyslicekit

cancer = load_breast_cancer(as_frame=True)
df_c = cancer.frame
X_c = df_c.drop(columns=['target'])
y_c = df_c['target']

X_train_c, X_test_c, y_train_c, y_test_c = train_test_split(X_c, y_c, test_size=0.25, random_state=42)

clf = LogisticRegression(max_iter=5000)
clf.fit(X_train_c, y_train_c)
y_pred_c = clf.predict(X_test_c)

results_clf = pyslicekit.evaluate(
    model=clf,
    df=X_test_c,
    y_true=y_test_c,
    y_pred=y_pred_c,
    slice_cols=['mean radius', 'mean texture'],
    metric='f1',
    min_samples=10,
    depth=2
)
```

Overall F1 is 0.972. `mean radius=Q3(13.5–15.9)` is deep red with F1=0.895, n=35, and marked `*` — a real, statistically confirmed blind spot. `mean radius=Q4(15.9–25.2)` shows `n/a` because F1 was undefined for that segment (likely one class only). The worst-looking bar, `mean radius=Q3 & mean texture=Q3` at gap -0.305, n=8, is hatched — don't act on it without more data.

## Working with SliceResult Objects

```python
results = pyslicekit.evaluate(...)

worst = results[0]
print(worst.label)          # "mean radius=Q3(13.5–15.9)"
print(worst.n)              # 35
print(worst.metric_value)   # 0.8952...
print(worst.overall_metric) # 0.972...
print(worst.gap)            # -0.0768...
print(worst.is_significant) # True
print(worst.p_value)        # 0.0083...
print(worst.test_used)      # "proportion_z"
print(worst.low_n)          # False
print(worst.slice_def)      # [("mean radius", "Q3(13.5–15.9)")]

flagged = [r for r in results if r.is_significant and r.is_underperforming]
trusted = [r for r in results if not r.low_n]
```

## Choosing the Right Parameters

**metric** — use `mae`/`rmse` for raw error magnitude, `accuracy` for balanced classes, `f1`/`f1_weighted`/`recall` for imbalanced classification.

**min_samples** — controls the minimum segment size before flagging as low-n. Recommended starting point: 30 for classification, 50 for regression. Too high risks `PySliceKitNoSegmentsError`; too low clutters charts with unreliable results.

**depth** — `depth=1` for a fast initial scan across single columns. `depth=2` to catch cross-cutting failures. Start at 1 with many columns, then narrow to 2–3 interesting columns.

**render_visuals** — set to `False` in automated pipelines to skip chart generation.

```python
results = pyslicekit.evaluate(
    model=model,
    df=X_test,
    y_true=y_test,
    y_pred=y_pred,
    slice_cols=['Age', 'Geography'],
    metric='accuracy',
    render_visuals=False,
)
pyslicekit.to_json(results, "pipeline_output.json")
```

## Common Mistakes and How to Fix Them

**"All candidate segments were dropped" (`PySliceKitNoSegmentsError`)** — every segment fell below `min_samples`. Lower it, or choose higher-cardinality columns.

**High-cardinality `UserWarning`** — a column has more than 20 unique values. Group it into coarser buckets first:

```python
df['region'] = df['city'].map(city_to_region_dict)
results = pyslicekit.evaluate(..., slice_cols=['region', 'age_group'], ...)
```

**Blank heatmap / placeholder message** — all your segments are depth=2 cross-products. Run with `depth=1` first to populate the heatmap.

**`depth=3` raises `PySliceKitValidationError`** — depth 3 is not supported in V1. Use `depth=2` and iterate on the columns that matter.

**`metric_value` is NaN** — expected when the metric is structurally undefined for that segment (e.g. only one class present). Surfaced as NaN, shown light grey in the heatmap.

## Exporting Results

```python
import pyslicekit
pyslicekit.to_csv(results, "audit.csv")
pyslicekit.to_json(results, "audit.json")
```

CSV columns: `segment, n, metric, metric_value, overall_metric, gap, is_significant, low_n, p_value, test_used`.

JSON additionally includes `slice_def`, the raw list of `[column, value]` pairs.

## Next Steps

See the [[API Reference]] for the complete parameter reference, or the [[FAQ]] for quick answers to common questions.
## Mathematical Background

For a detailed explanation of the mathematical methods used by PySliceKit, see the [Mathematics Behind PySliceKit](https://github.com/AnshumanTiwari2006/PySliceKit/wiki/Mathematics-Behind-PySliceKit) Wiki page.