# Frequently Asked Questions

**1. What is PySliceKit?**
A Python library that automatically identifies, quantifies, and visualizes the hidden subgroups in your dataset where your machine learning model is underperforming.

**2. Why shouldn't I just use SHAP or LIME?**
SHAP and LIME explain *why* a model made a specific prediction. PySliceKit profiles *where* the model fails in aggregate across cohorts. They're complementary — use PySliceKit to find the failing cohort, SHAP to understand why.

**3. Do I need to re-train my model?**
No. PySliceKit is fully model-agnostic — it only needs your trained model's `.predict()` output and the raw features.

**4. What metrics are supported?**
Classification: `accuracy`, `f1`, `precision`, `recall`. Regression: `mae`, `rmse`, `mse`, `r2`.

**5. How does PySliceKit know if a drop in performance is "real"?**
It applies statistical significance testing automatically — Z-Tests for proportions, Fisher's Exact for small samples, Bootstrap CI for continuous metrics.

**6. What does the `depth` parameter do?**
`depth=1` checks single columns. `depth=2` checks pairwise intersections.

**7. My dataset is massive, will `depth=3` be too slow?**
`depth=3` isn't supported in V1 — high depth on wide datasets causes a combinatorial explosion. Stick to depth 1 or 2, or limit `slice_cols`.

**8. Can I pass PyTorch or TensorFlow models?**
Yes, as long as you wrap the model so `model.predict(X)` returns a flat numpy array.

**9. Why are some bars in the bar chart faded?**
Faded bars are segments that underperform but did NOT reach statistical significance (p ≥ 0.05). Solid red bars are statistically significant failures.

**10. What does the warning icon mean in the heatmap?**
It flags a segment with fewer samples than `min_samples` (default 30) — the math is less reliable for tiny cohorts.

**11. Why does the renderer enforce "Red means bad"?**
To reduce cognitive load — a drop in accuracy is bad (negative gap) while a drop in RMSE is good (positive gap). The renderer aligns colours automatically so red always means a negative outcome.

**12. Can I export the raw data instead of visualizations?**
Yes — `evaluate()` returns a list of `SliceResult` objects, and you can also use `pyslicekit.to_csv()` and `pyslicekit.to_json()`.

**13. Does PySliceKit automatically bin continuous columns?**
Yes, continuous numeric columns are automatically binned into quartiles (Q1–Q4).

**14. How can I change the chart colors?**
Currently fixed to a colour-blind friendly palette for dark themes. Custom matplotlib cmap support is planned for a future release.

**15. Does it support multi-class classification?**
Built-in metrics are currently optimized for binary classification and regression. For multi-class, binarize your labels (One-vs-Rest) first.

**16. What happens if I pass highly correlated columns?**
They're evaluated independently. Highly correlated columns (e.g. Age and Tenure) will likely show similar flagged performance drops.

**17. Can I integrate PySliceKit into my CI/CD pipeline?**
Yes — run it with `render_visuals=False` and assert no cohort drops below a chosen threshold before allowing deployment.

**18. What is the difference between `metric_value` and `overall_metric`?**
`overall_metric` is performance on the entire dataset. `metric_value` is performance on the specific slice. `gap` is the difference between them.

**19. How do I handle missing data (NaNs) in my slice columns?**
Impute or drop NaNs before passing your `df` to `evaluate()`. PySliceKit does not currently slice on NaN as its own category.

**20. Is PySliceKit free for commercial use?**
Yes — distributed under the MIT License.