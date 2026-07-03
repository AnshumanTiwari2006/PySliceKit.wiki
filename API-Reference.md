# API Reference

## Core Functions

### `pyslicekit.api.evaluate(model, df, y_true, y_pred, slice_cols, metric='accuracy', min_samples=30, depth=2, render_visuals=True, **render_kwargs) → List[SliceResult]`

Evaluate a machine learning model across different slices (subgroups) of your data to discover hidden areas of poor performance.

```python
import pyslicekit

results = pyslicekit.evaluate(
    model=my_model,
    df=my_dataframe,
    y_true=y_actuals,
    y_pred=y_predictions,
    slice_cols=["Age", "Geography"],
    metric="accuracy",
    depth=2,
    render_visuals=True,
    top_n=15
)
```

**Parameters:**

- `model` (Any) — your trained model, needs only a `.predict()` method.
- `df` (pd.DataFrame) — your feature dataset.
- `y_true` (array-like) — ground truth labels.
- `y_pred` (array-like) — model predictions.
- `slice_cols` (List[str]) — columns to investigate.
- `metric` (str, optional) — `"accuracy"`, `"f1"`, `"mae"`, `"rmse"`, etc. Default `"accuracy"`.
- `min_samples` (int, optional) — minimum rows per group before flagging as low-n. Default 30.
- `depth` (int, optional) — 1 for single columns, 2 for cross-products. Default 2.
- `render_visuals` (bool, optional) — draw heatmap and bar chart automatically. Default True.
- `**render_kwargs` (Any) — e.g. `top_n=15`, `figsize_heatmap=(12, 6)`.

**Returns:** `List[SliceResult]`, sorted worst-first by absolute gap.

## Data Types

### `class pyslicekit.types.SliceResult`

Holds the evaluation result for a single data segment.

```python
SliceResult(
    slice_def: List[Tuple[str, Any]],
    n: int,
    metric_name: str,
    metric_value: float,
    overall_metric: float,
    gap: float,
    is_significant: bool = False,
    low_n: bool = False,
    p_value: float | None = None,
    test_used: str | None = None,
    extra: Dict[str, Any] = <factory>
)
```

| Field | Type | Description |
|---|---|---|
| `slice_def` | list of (column, value) tuples | e.g. `[("gender", "female"), ("age_bin", "Q1")]` |
| `n` | int | number of rows in this segment |
| `metric_name` | str | e.g. `"accuracy"`, `"mae"` |
| `metric_value` | float | metric value for this segment |
| `overall_metric` | float | metric value across the full test set |
| `gap` | float | `metric_value - overall_metric` |
| `is_significant` | bool | True if gap is significant (p < 0.05); False when n < 30 |
| `low_n` | bool | True when n < `min_samples` |
| `p_value` | float or None | from the significance test, None if not run |
| `test_used` | str or None | `"proportion_z"`, `"fisher_exact"`, `"bootstrap_ci"`, or None |
| `extra` | dict | reserved for future use |

**Properties:**

- `abs_gap` — absolute gap, used for sort ordering.
- `direction` — `MetricDirection` looked up from the registry.
- `is_underperforming` — True when the segment genuinely performs worse than baseline, accounting for metric direction.
- `label` — human-readable segment label, e.g. `'gender=female & age_bin=Q1'`.

## Exporters

### `pyslicekit.exporter.to_csv(results, filepath) → None`

```python
from pyslicekit.exporter import to_csv
to_csv(results, "audit_results.csv")
```

### `pyslicekit.exporter.to_json(results, filepath) → None`

```python
from pyslicekit.exporter import to_json
to_json(results, "audit_results.json")
```

Both accept `results: List[SliceResult]` and `filepath: str`.

## Exceptions

### `pyslicekit.exceptions.PySliceKitError`

Base class for all pyslicekit errors.

```python
try:
    results = pyslicekit.evaluate(...)
except PySliceKitError as e:
    print(f"pyslicekit failed: {e}")
```

### `pyslicekit.exceptions.PySliceKitValidationError`

Raised when inputs to `evaluate()` fail validation. Common causes:

- `y_true` and `y_pred` have different lengths
- `slice_cols` contains column names not in `df`
- metric name not in `SUPPORTED_METRICS`
- model has no `.predict()` method
- `df` is empty

```python
pyslicekit.evaluate(..., metric="made_up_metric")
# Raises: PySliceKitValidationError("Metric 'made_up_metric' is not supported.")

pyslicekit.evaluate(..., y_true=[1, 0, 1], y_pred=[1, 0])
# Raises: PySliceKitValidationError("Length mismatch: y_true has 3, y_pred has 2")
```

### `pyslicekit.exceptions.PySliceKitNoSegmentsError`

Raised when slicing produces zero usable segments (every candidate has n < `min_samples`).

```python
pyslicekit.evaluate(..., df=small_df, min_samples=200)
# Raises: PySliceKitNoSegmentsError("All candidate segments were dropped...")
```