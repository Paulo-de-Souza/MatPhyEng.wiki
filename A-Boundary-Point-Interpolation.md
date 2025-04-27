## 2 Point interpolation

The point interpolants in BPIM are constructed on the 1-D bounding curve $\Gamma$ of 2-D domain $\Omega$, using a set of discrete nodes on $\Gamma$. As in the conventional BEM formulation, the displacement and traction can be constructed independently using point interpolation. The point interpolation for displacement $u(s)$ and traction $t(s)$ at a point $s$ on the boundary $\Gamma$ from the surrounding nodes uses polynomials

```math
u(s) =\sum_{i=1}^{n}p_{i}(s) a_{i} = \mathbf{p}^{\mathrm{T}}(s) \mathbf{a}
```

$t(s) =\sum_{i=1}^{n}p_{i}(s)b_{i}=\mathbf{p}^{\mathrm{T}}(s)\mathbf{b}$

where $s$ is a curvilinear co-ordinate (the arc length for 2-D problem) on $\Gamma$, $n$ is the number of nodes in the neighborhood of a point $s$, $p_{i}(s)$ is a basis function of a complete polynomial with $p_{1}=1$ and $p_{i}=s^{i-1}$, $a_{i}$ and $b_{i}$ are the coefficients. In matrix form, we have


