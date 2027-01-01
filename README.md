# Explicit Two-Sided Bounds and an Integral Formula for the Black–Scholes Implied Volatility and the Generalized Inverse Gaussian Median

**Adrien Portier** · Master's student in Actuarial Science, UCLouvain, Belgium

[![Paper PDF](https://img.shields.io/badge/Paper-PDF-b31b1b.svg)](paper/implied-volatility-gig-bounds.pdf)
[![Hexagon](https://img.shields.io/badge/Hexagon-2612.09819v1-0d7a72.svg)](https://hexagonmath.org/2612.09819v1)
[![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.25869215.svg)](https://doi.org/10.5281/zenodo.25869215)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--5975--0419-A6CE39.svg)](https://orcid.org/0009-0008-5975-0419)
[![Code license: Apache-2.0](https://img.shields.io/badge/Code-Apache--2.0-blue.svg)](LICENSE)
[![Paper license: CC BY 4.0](https://img.shields.io/badge/Paper_license-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Away from the money, the Black–Scholes implied volatility has no explicit closed-form formula, and the same holds for the median of the generalized inverse Gaussian distribution with index $`p \neq 0`$ (proved in the companion repository [`implied-volatility-gig-nonexistence`](https://github.com/AdrienPortier/implied-volatility-gig-nonexistence)). This [manuscript](paper/implied-volatility-gig-bounds.pdf) develops the constructive side: certified two-sided bounds with cubic convergence for both quantities, together with an exact contour integral formula on an explicit bounded circle for the median, for the other quantiles inside this circle, and for the implied volatility on an interval of prices. This repository contains the [LaTeX source](paper/implied-volatility-gig-bounds.tex) and the figures with the program that draws them.

## Results

### Implied volatility (Theorem 1.1)

With the log-strike $`k=\log(K/F)`$, the normalized price $`c=e^{rT}C/F`$, and $`\max(0,1-e^k)\lt c\lt 1`$, the total implied volatility is the unique positive solution $`v=v(k,c)`$ of

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/eq-bs-price-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/eq-bs-price-light.svg">
    <img alt="Normalized Black-Scholes call price" src="assets/eq-bs-price-light.svg">
  </picture>
</p>

For every admissible strike and price, a single evaluation of the Black–Scholes price at any trial volatility $`w \gt 0`$ yields both a lower bound $`L(w)`$ and an upper bound $`U(w)`$ of $`v`$, with exact bracket width given by a Kullback–Leibler divergence scaled by the reciprocal vega. Iterating this enclosure with an explicit weighting roughly triples the number of exact digits at each step.

![One evaluation of the price gives a lower and an upper bound](assets/fig_newton.png)

> Figure 1 of the manuscript, for $`K=1.2F`$ and the observed price $`c=0.05`$. The price is computed at $`w=0.2`$ only. Left: the logarithm of the price is concave, so its tangent reaches the observed price too early, at $`L(w)=0.263`$. Right: the other function is convex, so its tangent reaches it too late, at $`U(w)=0.301`$. The exact value is $`v=0.2876\ldots`$

![Gap between the bounds of the implied volatility](assets/fig_iv.png)

> Figure 5 of the manuscript. Gap between the lower and the upper bound after $`n`$ evaluations of the price, on a logarithmic scale. Left: strike $`K/F=1.2`$, compared with the fixed bounds of Tehranchi and of Choi, Huh, and Su. Right: largest gap over all prices, as a function of the strike (numerical illustration).

### Median of the generalized inverse Gaussian distribution (Theorems 3.1, 4.1, and 4.2, Corollary 3.5)

For the median $`m`$ of $`\mathrm{GIG}(p,a,b)`$ (including the inverse Gaussian and gamma distributions), Theorem 3.1 gives an exact contour integral representation on an explicit bounded circle in the right half-plane. Corollary 3.5 shows that the same circle gives every quantile that it encloses, and hence an integral formula for the implied volatility on an explicit interval of prices. Theorems 4.1 and 4.2 construct iterative chord-and-tangent two-sided bounds with cubic convergence. For the inverse Gaussian distribution $`\mathrm{IG}(\mu,\lambda)`$, the initial ($`n=0`$) bounds are optimal rational functions of the parameters with ratio less than $`1.003`$, and after $`n`$ steps the relative gap is below $`10^{-2\cdot 3^n}`$.

![The circle of the integral formula](assets/fig_circle.png)

> Figure 3 of the manuscript. The median is a quotient of two integrals on an explicit circle (Theorem 3.1). Colors give the argument of a function which vanishes at the median; the circle encloses this zero and no other. White curves: level lines of the modulus.

![The median in the whole family and the gap between its bounds](assets/fig_family.png)

> Figure 7 of the manuscript. Left: the median of $`\mathrm{GIG}(p,\omega,\omega)`$; in orange, the only case which has an explicit formula. Center: gap between the bounds of the manuscript for this distribution, for $`n=0`$ (dashed) and $`n=1`$ (solid). Right: gap for the gamma distribution, compared with the bounds of Chen and Rubin, those of Lyon (dotted), and the best of the known bounds (Chen and Rubin, Berg and Pedersen, Gaunt and Merkle, Lyon).

![Simple bounds of the median of the inverse Gaussian distribution](assets/fig_rational.png)

> Figure 6 of the manuscript. Inverse Gaussian distribution: relative errors of the bounds of the median, in percent of the exact median, on a logarithmic scale. Solid: upper bounds. Dashed: lower bounds. Blue, with circles: the simplest bounds of the manuscript ($`n=0`$, rational functions of the parameters). Orange, without markers: the best bounds of Choi, Huh, and Su.

![Convergence of the bounds](assets/fig_convergence.png)

> Additional illustration, not in the manuscript. Gap after $`n`$ steps. Left: implied volatility. Right: median of the gamma distribution, starting from the interval of Chen and Rubin and from the best of the known bounds. Dashed: bisection.

![Structure of the proofs (Figure 2 of the manuscript)](assets/proof_structure.png)

## Related papers

The nonexistence of explicit formulas for the Black–Scholes implied volatility, for the median of the generalized inverse Gaussian distribution ($`p \neq 0`$), and for the quantiles of the gamma and $`\chi^2`$ distributions is proved in *No Explicit Formula for Black–Scholes Implied Volatility or Generalized Inverse Gaussian Quantiles* ([GitHub](https://github.com/AdrienPortier/implied-volatility-gig-nonexistence), [Hexagon](https://hexagonmath.org/2612.08905v1)).

## Reproduce the results

```sh
cd paper/figures
python -m pip install numpy scipy mpmath matplotlib
python make_figures.py
```

The proofs do not depend on any numerical computation.

## Build the paper

```sh
cd paper
latexmk -pdf implied-volatility-gig-bounds.tex
```

## Use of AI

This paper was written with extensive help from Claude Opus (Anthropic), an AI tool. It assisted with the proofs, the programs and the text. The author directed the work and is responsible for its content. The author has checked and understood all parts of the paper. The paper has not been peer reviewed, and corrections are welcome as issues in this repository.

## Citation

```bibtex
@misc{portier2026impliedvolbounds,
  title  = {Explicit Two-Sided Bounds and an Integral Formula for the {B}lack--{S}choles Implied Volatility and the Generalized Inverse {G}aussian Median},
  author = {Portier, Adrien},
  year   = {2026},
  note   = {Preprint, Hexagon 2612.09819v1},
  doi    = {10.5281/zenodo.25869215},
  url    = {https://hexagonmath.org/2612.09819v1}
}
```

## License

The paper is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and the code under the [Apache License 2.0](LICENSE).
