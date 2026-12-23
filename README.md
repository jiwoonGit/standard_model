# Lattice gauge theory and the Standard Model

Research by Jiwoon Park on the mathematical construction of the Standard Model of particle physics. The two manuscripts study continuum limits on the unit four-torus for an electroweak model with colour and for lattice quantum electrodynamics (QED). Each manuscript describes how the author used AI.

Contact: jp5918@princeton.edu

## A fixed-resolution continuum limit for an electroweak model with colour on the four-torus

The model has gauge group $SU(3)\times SU(2)\times U(1)$, three generations of chiral fermions and one Higgs doublet. The only Yukawa coupling is that of the top quark. The paper studies how colour affects the Higgs quartic coupling through the top quark, even though the Higgs carries no colour.

### Tuning and continuum observables

The paper tunes the bare $SU(3)$ and $SU(2)$ couplings and the Higgs mass parameter to meet prescribed conditions at the reference resolution. For sufficiently weak target couplings, the main theorem gives a unique tuning within the stated bounds.

The chiral weight is complex, so cancellations could make the partition function vanish. The theorem states that it stays nonzero and that normalised expectations of gauge-invariant block observables converge as the microscopic spacing $1/(ML^N)$ tends to zero with the observation scale $1/(ML^n)$ held fixed. The limiting expectations are consistent under further blocking.

### Universality and hypercharge

The limits are independent of the bare Weinberg angle, the bare Yukawa and quartic ratios, and perturbations of the bare Higgs potential within the allowed ranges. At the reference resolution, the top Yukawa and Higgs quartic couplings have positive limits. The hypercharge coupling tends to zero at every fixed resolution. Expectations of contractible $U(1)$ Wilson loops tend to one, while the four cycle holonomies remain.

### Chiral regulator

At finite cutoff, the paper also treats compact Lie groups equipped with a homomorphism into $SU(5)$, with fermion representations induced by that map. It describes how the regulator preserves locality and exact gauge invariance, cancels local and global anomalies, and avoids fermion doublers and mirror modes. The continuum result concerns the electroweak model with colour on the unit torus. Reflection positivity and the infinite-volume limit remain open.

[Read the paper (PDF)](EWc/EWc-4torus.pdf) · [LaTeX source](EWc/EWc-4torus.tex)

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

The author supplied the renormalisation group strategy and used AI to develop and organise the argument. See the paper for its discussion of verification.

[Read the paper (PDF)](QED4D-torus.pdf) · [LaTeX source](QED4D-torus.tex) · [DOI: 10.5281/zenodo.25181826](https://doi.org/10.5281/zenodo.25181826)
