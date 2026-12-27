# Variance-Sensitive Adaptive Data Analysis

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/variance-sensitive-adaptive-data-analysis.html) | [DOI](https://doi.org/10.5281/zenodo.25699112)

How many samples suffice to answer adaptive statistical queries when each query has small population variance?

For k queries taking values in [0,1], accuracy α and variance bound v between 256α² and 1/4, the minimax sample complexity is v/α² + √k min{1/α, v/α²} up to logarithmic factors. The mechanism learns corrections at several scales, clips their influence before averaging and adapts to individual query variances. We identify the additional cost of approximate differential privacy and show how adaptive truncation helps when variance is smaller than the target error. Matching bounds for adaptive histograms describe how the number of bins affects error across different norms.

Keywords: adaptive data analysis, statistical queries, differential privacy, population accuracy, adaptive histograms
