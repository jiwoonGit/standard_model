# Lattice gauge theory and the Standard Model

Research by Jiwoon Park on the mathematical construction of the Standard Model of particle physics. The current manuscript studies the continuum limit of four-dimensional lattice quantum electrodynamics (QED). The author supplied the renormalisation group strategy and used AI to develop and organise the argument. See the manuscript for its AI statement and discussion of verification.

Contact: jp5918@princeton.edu

[DOI: 10.5281/zenodo.25181826](https://doi.org/10.5281/zenodo.25181825)

## Marginal triviality of lattice QED on a twisted torus

The paper studies one Wilson electron coupled to a noncompact photon on the unit four-torus. Translation by one period in the first spatial direction reverses the sign of the photon potential and sends the electron to its charge conjugate. This removes the constant photon mode. With the bare charge $e_{\mathrm b}>0$ fixed and sufficiently small, the paper tunes the bare electron mass at each lattice spacing to obtain the same prescribed renormalised mass $m_\star>0$.

### Charge screening at fixed resolution

The microscopic lattice spacing is $a_N=1/(Mb^N)$, where $M\ge 8$ is even and the block factor $b$ is a sufficiently large odd integer. After $k=N-r$ block transformations, the spacing is $s_k=1/(Mb^r)$. For each fixed integer $r\ge 0$, the paper gives the following bound on the renormalised squared charge at that resolution.

$$
0 < e_{\mathrm R,k}^{\,2}
\le \left(e_{\mathrm b}^{-2}+\frac{\log(s_k/a_N)}{24\pi^2}\right)^{-1}
\longrightarrow 0
\qquad (N\to\infty).
$$

### Continuum correlations

The renormalised field strength and the spinor in the averaged-path gauge, smeared against smooth test functions, converge in joint moments to a free Maxwell field strength and an independent free Dirac spinor of mass $m_\star$. In particular, all mixed connected correlations and all connected correlations of order greater than two tend to zero. The infinite-volume limit remains open.

[Read the paper (PDF)](QED4D-torus.pdf) · [LaTeX source](QED4D-torus.tex)
