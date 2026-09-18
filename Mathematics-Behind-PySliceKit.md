
# Mathematics Behind PySliceKit

PySliceKit uses statistical and mathematical techniques to identify machine-learning performance gaps across data subgroups.

This page explains the mathematical concepts behind subgroup evaluation, statistical testing, bootstrap confidence intervals, and multiple-comparisons correction.

---

## 1. Global and Segment Metrics

Let the complete evaluation dataset be:

\[
D = \{(x_i, y_i, \hat{y}_i)\}_{i=1}^{N}
\]

where:

- \(x_i\) represents the input features.
- \(y_i\) is the actual target.
- \(\hat{y}_i\) is the model prediction.
- \(N\) is the total number of observations.

PySliceKit first calculates the metric across the complete dataset.

We call this the **global metric**:

\[
M_{\text{global}} = M(D)
\]

For a particular subgroup or segment \(S\), PySliceKit calculates:

\[
M_{\text{segment}} = M(S)
\]

The segment may represent a single feature value, a numeric bin, or a combination of multiple feature values.

---

## 2. Performance Gap

PySliceKit calculates the performance gap using:

\[
\text{Gap} =
M_{\text{segment}} - M_{\text{global}}
\]

The meaning of a positive or negative gap depends on the metric.

### Metrics where higher is better

Examples:

- Accuracy
- F1 score
- Precision
- Recall
- \(R^2\)

For these metrics:

- Positive gap: the segment performs better than the global baseline.
- Negative gap: the segment performs worse than the global baseline.

### Metrics where lower is better

Examples:

- Mean Absolute Error
- Root Mean Squared Error
- Mean Squared Error

For these metrics:

- Positive gap: the segment performs worse than the global baseline.
- Negative gap: the segment performs better than the global baseline.

This metric direction is maintained internally so that the visualizations can consistently highlight underperforming segments.

---

## 3. Numeric Binning

Continuous numerical features can contain many unique values.

To make subgroup analysis practical, PySliceKit divides numerical columns into quartile-based groups.

For example, a feature may be divided into:

- Q1 — lowest 25% of values
- Q2 — 25th to 50th percentile
- Q3 — 50th to 75th percentile
- Q4 — highest 25% of values

The quartile boundaries are obtained from the distribution of the selected feature.

This allows PySliceKit to analyze meaningful ranges instead of creating a separate segment for every unique numerical value.

---

## 4. Subgroup Construction

If multiple columns are selected for slicing, PySliceKit constructs combinations of their values.

For example:

- `Age = Q3`
- `Region = North`
- `Age = Q3 AND Region = North`

For a combination of \(k\) columns, a segment can be represented as:

\[
S = \{x : x_{j_1}=v_1,\ldots,x_{j_k}=v_k\}
\]

The `depth` parameter controls the maximum number of columns used in a combination.

Higher depths can reveal more specific failures, but they can also produce smaller segments and increase computational cost.

---

## 5. Two-Proportion Z-Test

For classification tasks, PySliceKit can compare the proportion of correct predictions in a segment with the global proportion.

Let:

- \(p_s\) be the proportion of correct predictions in the segment.
- \(p_g\) be the global proportion of correct predictions.
- \(n\) be the number of observations in the segment.

The test statistic is:

\[
z =
\frac{p_s-p_g}
{\sqrt{\frac{p_g(1-p_g)}{n}}}
\]

The resulting statistic is used to determine whether the observed difference is statistically meaningful.

The Z-Test is used for sufficiently large segments.

---

## 6. Fisher's Exact Test

For smaller classification segments, PySliceKit can use Fisher's Exact Test.

The observations are arranged in a 2 × 2 contingency table:

| | Correct | Incorrect |
|---|---:|---:|
| Segment | \(a\) | \(b\) |
| Reference group | \(c\) | \(d\) |

Fisher's Exact Test calculates the probability of observing a table at least as extreme as the observed table under the null hypothesis.

The test does not rely on the large-sample approximation used by the Z-Test.

However, statistical power may still be limited when the segment contains very few observations.

---

## 7. Bootstrap Confidence Intervals

For regression metrics, the sampling distribution of a metric such as MAE or RMSE may not be straightforward.

PySliceKit therefore uses bootstrap resampling.

The process is:

1. Select a segment containing \(n\) observations.
2. Draw a bootstrap sample of size \(n\) with replacement.
3. Calculate the metric on that sample.
4. Repeat the process many times.
5. Use the resulting metric distribution to construct a confidence interval.

For a 95% percentile confidence interval:

\[
CI_{95\%} =
\left[
Q_{0.025},
Q_{0.975}
\right]
\]

where \(Q_{0.025}\) and \(Q_{0.975}\) are the 2.5th and 97.5th percentiles of the bootstrap metric distribution.

If the global metric lies outside the confidence interval, the segment may be considered statistically different from the global baseline.

---

## 8. Two-Tailed Bootstrap Significance

A two-tailed test considers deviations in both directions.

The null hypothesis is:

\[
H_0:
M_{\text{segment}} = M_{\text{global}}
\]

The alternative hypothesis is:

\[
H_1:
M_{\text{segment}} \neq M_{\text{global}}
\]

This is important because a segment can perform either substantially better or substantially worse than the global baseline.

The direction of the performance gap is interpreted separately according to whether higher or lower metric values are desirable.

---

## 9. Multiple-Comparisons Problem

PySliceKit evaluates many subgroups simultaneously.

If each hypothesis is tested at a significance level of:

\[
\alpha = 0.05
\]

then testing many hypotheses increases the probability of obtaining at least one apparently significant result by chance.

If \(m\) independent hypotheses are tested, the probability of obtaining at least one false positive can increase approximately as:

\[
1-(1-\alpha)^m
\]

This is known as the multiple-comparisons problem.

PySliceKit v2.0.1 introduces correction methods to help address this issue.

---

## 10. Bonferroni Correction

The Bonferroni method controls the family-wise error rate by adjusting the significance threshold.

For \(m\) simultaneous tests:

\[
\alpha_{\text{adjusted}} =
\frac{\alpha}{m}
\]

A hypothesis is considered significant only when:

\[
p_i \leq \frac{\alpha}{m}
\]

where \(p_i\) is the original p-value for hypothesis \(i\).

Bonferroni correction is simple and conservative. It reduces the probability of false positives but may also reduce statistical power.

---

## 11. Benjamini–Hochberg Correction

The Benjamini–Hochberg procedure controls the false discovery rate.

Suppose there are \(m\) p-values. First, sort them in ascending order:

\[
p_{(1)} \leq p_{(2)} \leq \cdots \leq p_{(m)}
\]

For a chosen false-discovery-rate threshold \(q\), calculate:

\[
\frac{i}{m}q
\]

for each ranked p-value \(p_{(i)}\).

Find the largest index \(k\) satisfying:

\[
p_{(k)} \leq \frac{k}{m}q
\]

The hypotheses corresponding to:

\[
p_{(1)},\ldots,p_{(k)}
\]

are marked as significant under the Benjamini–Hochberg procedure.

Unlike Bonferroni correction, this method is designed to control the expected proportion of false discoveries among the discoveries.

---

## 12. Bootstrap Resolution

Bootstrap-based p-values have finite resolution because the number of bootstrap resamples is finite.

If \(B\) resamples are used, the smallest non-zero empirical probability may be limited by the number of resamples.

As a result:

- A small number of resamples can produce coarse p-value estimates.
- Increasing the number of resamples improves the resolution of the estimated probability.
- Multiple-comparisons correction can require a significance threshold smaller than the available bootstrap resolution.

Therefore, the number of bootstrap resamples should be considered when interpreting corrected bootstrap results.

---

## 13. Statistical Interpretation

A statistically significant gap does not automatically prove that a model is unfair, defective, or causally biased.

A significant result indicates that the observed difference is unlikely under the assumptions of the selected statistical test.

Users should also consider:

- Segment size
- Data quality
- Feature selection
- Multiple-comparisons correction
- Practical importance of the gap
- Possible data-distribution differences
- Whether the segment is representative of the intended population

PySliceKit is designed to identify potential blind spots that require further investigation.