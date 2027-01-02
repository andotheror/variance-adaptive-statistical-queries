# Variance-Sensitive Adaptive Data Analysis

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/variance-sensitive-adaptive-data-analysis.html) | [DOI](https://doi.org/10.5281/zenodo.25699112) | [alphaXiv](https://www.alphaxiv.org/abs/2701.variance-sensitive-adaptive-analysis)

How does the difficulty of answering adaptive statistical queries depend on their variance? For $k$ queries in $[0,1]$ of population variance at most $v$, we show that the sample complexity at error $\alpha$ is, up to logarithms, $\frac{v}{\alpha^2}+\sqrt{k}\min\left\{\frac{1}{\alpha},\frac{v}{\alpha^2}\right\}$ for $256\alpha^2\le v\le1/4$. Under approximate differential privacy the second term is multiplied by $1/\varepsilon$. One algorithm adapts to the variance of each query. It uses a clipped correction cascade with larger updates for smaller discrepancies on low-variance queries. Short descriptions control the central part of each correction and privacy controls the tail. An adaptive truncation step gives the second regime when the variance falls below the target accuracy. For $k$ adaptively chosen histograms with $d$ bins we also characterize the error in every $\ell_a$ norm. In total variation the sample complexity is $\widetilde\Theta(d/\alpha^2+d\sqrt k/\alpha)$ without privacy.

Research question: When does low population variance reduce the sample size for answering adaptively chosen statistical queries? The rate changes when the variance bound falls below the target accuracy.

Keywords: adaptive data analysis, statistical queries, differential privacy, population accuracy, adaptive histograms
