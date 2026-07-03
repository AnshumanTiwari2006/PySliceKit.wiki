# Changelog

All notable changes to this project will be documented in this file.

## [v0.1.1] - Metadata Hotfix

- Updated PyPI description metadata to render absolute image URLs.
- Added "Quick Links" section to README for better repository navigation.

## [v0.1.0] - Initial Release

### Features

- **Core `evaluate()` Engine** — automatically slice datasets up to depth N and test ML model performance across subgroups.
- **Statistical Rigor** — auto-switching statistical backends (Z-Test, Fisher's Exact, Bootstrapping) to guarantee robust comparisons against global baseline metrics.
- **Visual Output System** — integrated matplotlib renderers generating automated, colour-coded heatmaps and "Worst Segments" bar charts.
- **Universal Metric Support** — built-in support for classification metrics (`accuracy`, `f1`, `precision`, `recall`) and regression metrics (`mae`, `rmse`, `r2`, `mse`).
- **Exporters** — added `pyslicekit.to_csv()` and `pyslicekit.to_json()` for seamless external auditing and dashboard integration.
- **Documentation Suite** — Sphinx-based documentation containing Getting Started guide, User Guide, FAQ, and complete API reference.

### Limitations

- Visualizations currently rely entirely on matplotlib (interactive charts like Plotly are not yet supported).
- Very deep slicing (`depth > 3`) on wide datasets may cause significant performance degradation and memory usage due to combinatorial explosion.

### Known Issues

- Overlapping text on the heatmap Y-axis labels when column names or categorical string values are exceptionally long.
- High variance in Bootstrap Confidence Intervals when dealing with extremely small, skewed regression segments near the `min_samples` boundary.

### What's Next

- **Performance Enhancements** — integration of multiprocessing/parallelization to handle massive datasets and deeper slice combinations faster.
- **Interactive Dashboard** — export capabilities that automatically generate an interactive HTML dashboard.
- **Custom Metrics** — allowing users to pass their own callable metric functions instead of just pre-defined string names.