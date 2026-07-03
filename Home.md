# Welcome to PySliceKit

**PySliceKit** is an automated auditing tool for machine learning models. It finds the hidden subgroups in your data where your model is secretly underperforming, and tells you whether that drop is statistically real or just noise.

Global metrics like "95% accuracy" or "MAE of 0.32" hide critical failures. A model can look excellent on average while quietly failing for a specific age group, region, or combination of features. PySliceKit finds those blind spots automatically, applies proper statistical testing to confirm they're real, and renders clear, color coded visuals so you know exactly where to look.

## What It Does

1. **Bins continuous columns** into readable quartiles (Q1, Q2, Q3, Q4) automatically.
2. **Cross products features** up to a configurable depth to catch intersectional failures.
3. **Applies statistical rigor** — Z-Tests, Fisher's Exact, or Bootstrap CI, chosen automatically based on task type and sample size.
4. **Flags low sample segments** so you don't act on unreliable results.
5. **Enforces a consistent visual contract** — red always means bad, regardless of whether the metric is "higher is better" or "lower is better."

## Quick Install
pip install pyslicekit

## Quick Example

```python
import pyslicekit

results = pyslicekit.evaluate(
    model=model,
    df=X_test,
    y_true=y_test,
    y_pred=y_pred,
    slice_cols=["Age", "Geography"],
    metric="accuracy",
    depth=2
)

for r in results[:5]:
    print(r.label, r.gap, r.is_significant)
```

## Wiki Contents

- [[Getting Started]] — installation, dependencies, supported metrics, minimal example
- [[User Guide]] — full walkthroughs on regression and classification, how to read the charts, understanding the gap sign, statistical tests explained
- [[API Reference]] — `evaluate()`, `SliceResult`, exporters, exceptions
- [[FAQ]] — common questions answered
- [[Changelog]] — release history

## Links

- **PyPI:** https://pypi.org/project/pyslicekit/
- **Full Documentation:** https://anshumantiwari2006.github.io/PySliceKit/index.html
- **Issues / Bug Reports:** [Open an issue](https://github.com/AnshumanTiwari2006/PySliceKit/issues)

## Why PySliceKit

Tools like Fairlearn and Evidently AI already exist in this space, and they're excellent for what they focus on — fairness auditing and drift monitoring respectively. PySliceKit isn't trying to replace them. It's built around one narrower job: take any model, any metric, any two columns, and tell you within seconds which specific combination is quietly underperforming, backed by a real statistical test.

## License

PySliceKit is open source under the **MIT License**, free for commercial and personal use.

## Contributing

Found a bug, or have an idea for a feature? Open an [issue](https://github.com/AnshumanTiwari2006/PySliceKit/issues) or submit a pull request. Contributions are welcome.
