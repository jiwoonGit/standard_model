# Lattice gauge theory and the Standard Model

Jiwoon Park · [jp5918@princeton.edu](mailto:jp5918@princeton.edu)

Two manuscripts on continuum limits in four dimensions use nonperturbative renormalization group methods. Each manuscript includes an AI statement.

- **QED4 (4D QED)** · [Marginal triviality and charge screening on a twisted torus](QED/QED4D-torus.pdf) · [LaTeX](QED/QED4D-torus.tex)
- **Electroweak theory with colour** · [Fixed-resolution continuum limit on the four-torus](EWc/EWc-4torus.pdf) · [LaTeX](EWc/EWc-4torus.tex)

[Repository archive v1.1.1 on Zenodo](https://doi.org/10.5281/zenodo.25587301)

## Marginal triviality of 4-dimensional lattice QED on a twisted torus at fixed weak bare charge

[Read the QED4 paper (PDF)](QED/QED4D-torus.pdf) · [LaTeX source](QED/QED4D-torus.tex) · [Open Quantum Problems, QF3](https://open-quantum-problems.vercel.app/p/QF3)

Does the charge of an electron vanish when the ultraviolet cutoff is removed in four-dimensional QED? Theorem 1.1 addresses this question at **fixed volume and fixed sufficiently small positive bare charge**. It gives a logarithmic screening bound and identifies the free-field limit of the correlations.

### Model and mass tuning

The model couples one Wilson electron to a noncompact photon on the unit four-torus. Translation by one period in one spatial direction reverses the photon potential and sends the electron to its charge conjugate. This twist removes the constant photon mode. At each lattice spacing the bare mass is tuned to a prescribed positive renormalised electron mass $m_\star$.

### Charge screening at fixed resolution

Let $a_N=1/(Mb^N)$ with $M\ge 8$ even and $b$ sufficiently large and odd. Take $k=N-r$ for a fixed integer $r\ge 0$. The physical block spacing $s_k=1/(Mb^r)$ stays fixed. Equation (1.10) bounds the renormalised squared charge by

$$
0 < g_{k,N}^{\xi}
\le \left(e_{\mathrm b}^{-2}+\frac{\log(s_k/a_N)}{24\pi^2}\right)^{-1}
\longrightarrow 0
\qquad (N\to\infty).
$$

### Continuum correlations and scope

The smeared renormalised field strength and the spinor in the averaged-path gauge converge in joint moments to a free Maxwell field strength and an independent free Dirac spinor of mass $m_\star$. The infinite-volume limit and the infrared photon problem remain open.

For the proof, see Theorem 1.1 (p. 5), Proposition 5.2 on the renormalization group estimates (p. 44) and Theorem 8.34 on the comparison of microscopic and blocked fields (p. 84). Page 6 describes the use of AI and the verification status.

## A fixed-resolution continuum limit for an electroweak model with colour on the four-torus

The model has gauge group $SU(3)\times SU(2)\times U(1)$, three generations of chiral fermions and one Higgs doublet. The only Yukawa coupling is that of the top quark.
We give a nonperturbative resolution of the Higgs triviality problem in the electroweak theory coupled to QCD with vanishing renormalised hypercharge.

### Tuning and continuum observables

The paper tunes the bare $SU(3)$ and $SU(2)$ couplings and the Higgs mass parameter to meet prescribed conditions at the reference resolution. For sufficiently weak target couplings, the main theorem gives a unique tuning within the stated bounds.

The chiral weight is complex, so cancellations could make the partition function vanish. The theorem states that it stays nonzero and that normalised expectations of gauge-invariant block observables converge as the microscopic spacing $1/(ML^N)$ tends to zero with the observation scale $1/(ML^n)$ held fixed. The limiting expectations are consistent under further blocking.

### Universality and hypercharge

The limits are independent of the bare Weinberg angle, the bare Yukawa and quartic ratios, and perturbations of the bare Higgs potential within the allowed ranges. At the reference resolution, the top Yukawa and Higgs quartic couplings have positive limits. The hypercharge coupling tends to zero at every fixed resolution. Expectations of contractible $U(1)$ Wilson loops tend to one, while the four cycle holonomies remain.

[Read the paper (PDF)](EWc/EWc-4torus.pdf) · [LaTeX source](EWc/EWc-4torus.tex)
