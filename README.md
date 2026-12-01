# Minimax Robust Mean Estimation under Anisotropic Gaussian Noise and Star-Shaped Constraints

*Sharp rates on Euclidean balls and known subspaces*

**Aymen Hammami**  
Université Paris 1 Panthéon-Sorbonne, SAMM (UR 4543), Paris, France.

## Abstract

We study the estimation of a Gaussian mean constrained to a Euclidean ball of radius $R$ in a known affine subspace. The covariance $\Sigma \succ 0$ is known. An adversary may inspect all $N$ observations and replace up to $k$ of them. For every integer $k$ with $0 \leq 2k < N$, we determine the minimax expected squared Euclidean error up to universal constants. Let the columns of $B$ form an orthonormal basis for the direction space. With $V = (B^\top \Sigma^{-1} B)^{-1}$ and $\varepsilon = k/N$, the rate is

$$
\min\left\{R^2,\frac{\operatorname{tr}(V)}{N-2k}+\lambda_{\max}(V)\varepsilon^2\log\frac{e}{1-2\varepsilon}\right\}.
$$

An exact reduction to the subspace preserves the replacement budget. We obtain the upper bound by taking directional medians within spectral blocks. The lower bound combines posterior symmetrization with a one-dimensional bound along a diameter. We also give sufficient conditions under which blocks of bounded dimension attain the same rate. In Gaussian simulations, we compare four estimators on the same contaminated samples. For more general star-shaped sets, we give risk bounds that account for the different geometries of testing and loss.

## Availability of reproducibility materials

The code, data and reproducibility materials will be made publicly available once the manuscript is publicly accessible on HAL, subject to applicable editorial policies and licensing conditions.
