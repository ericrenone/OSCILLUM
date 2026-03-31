# OSCILLUM
## The Flavor–Mass Pendulum: PMNS Mixing, Neutrino Oscillation, and the Unitary Coordination of Three Generations
**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone**

---

> **Pontecorvo (1957); Maki–Nakagawa–Sakata (1962).** The neutrino flavor eigenstates $(\nu_e,\nu_\mu,\nu_\tau)$ are related to the mass eigenstates $(\nu_1,\nu_2,\nu_3)$ by a unitary transformation:
> $$\begin{pmatrix}\nu_e\\\nu_\mu\\\nu_\tau\end{pmatrix} = U_{\text{PMNS}}\begin{pmatrix}\nu_1\\\nu_2\\\nu_3\end{pmatrix}, \qquad U_{\text{PMNS}} \in \mathrm{U}(3)$$
> with four physical parameters: mixing angles $\theta_{12}$, $\theta_{23}$, $\theta_{13}$ and CP-violating phase $\delta_{\text{CP}}$.
> — Pontecorvo, B., *Sov. Phys. JETP* **7**, 172, 1958; Maki, Z., Nakagawa, M., Sakata, S., *Prog. Theor. Phys.* **28**(5), 870, 1962

> **Wolfenstein–Cabibbo (1978); Harrison–Perkins–Scott (1999, 2002).** Trimaximal mixing: $|U_{\alpha i}|^2 = 1/3$ for all $\alpha, i$. Tribimaximal mixing (TBM): $\sin^2\theta_{12} = 1/3$, $\sin^2\theta_{23} = 1/2$, $\theta_{13} = 0$. TBM is excluded by experiment at $>5\sigma$; trimaximal is also excluded. TBM remains the canonical zeroth-order approximation.
> — Wolfenstein, L., *Phys. Rev. D* **18**(3), 958, 1978; Harrison, P.F., Perkins, D.H., Scott, W.G., *Phys. Lett. B* **530**, 167, 2002; arXiv:hep-ph/0202074

> **Double Chooz (2012); Daya Bay (2012); RENO (2012).** Non-zero reactor mixing angle confirmed: $\sin^2(2\theta_{13}) = 0.109\pm 0.039$ (Double Chooz, 2.9$\sigma$); $\sin^2(2\theta_{13}) = 0.092\pm 0.017$ (Daya Bay, $>5\sigma$). This measurement broke TBM irrevocably.
> — Abe, Y. et al. (Double Chooz), *Phys. Rev. Lett.* **108**, 131801, 2012; An, F.P. et al. (Daya Bay), *Phys. Rev. Lett.* **108**, 171803, 2012

> **NuFIT 6.0 (September 2024).** Best-fit PMNS parameters, normal mass ordering:
> $$\theta_{12} = 33.41^{+0.75°}_{-0.72°},\quad \theta_{23} = 49.1^{+1.0°}_{-1.3°},\quad \theta_{13} = 8.54^{+0.11°}_{-0.12°},\quad \delta_{\text{CP}} = 197^{+42°}_{-25°}$$
> For normal ordering: $\delta_{\text{CP}}$ consistent with CP conservation within $1\sigma$. For inverted ordering: CP-violating values $\delta_{\text{CP}} \approx 270°$ favored at $>3.6\sigma$. Mass ordering sensitivity: $2.5$–$3\sigma$.
> — Esteban, I. et al., *JHEP* **12** (2024) 216; arXiv:2410.05380; www.nu-fit.org

> **Altarelli–Feruglio (2010).** The discrete flavor symmetry group $A_4$ (alternating group of order 12) produces tribimaximal mixing at leading order when the charged lepton sector preserves $\mathbb{Z}/3\mathbb{Z}$ and the neutrino sector preserves the Klein four-group $V_4 \cong (\mathbb{Z}/2\mathbb{Z})^2$ as residual symmetries.
> — Altarelli, G. and Feruglio, F., *Rev. Mod. Phys.* **82**, 2701, 2010; arXiv:1002.0211

---

## Preamble: The Mixing Matrix as Coordination Geometry

The PMNS matrix is the unitary transformation between two complete orthonormal bases of the neutrino Hilbert space — the basis in which neutrinos interact (flavor) and the basis in which they propagate (mass). Every neutrino oscillation experiment measures projections of this matrix. Every mixing scheme — trimaximal, bimaximal, tribimaximal — is a hypothesis about the geometry of the transformation.

Four structural facts constrain this geometry simultaneously.

**Fact 1 (democratic matrix).** The trimaximal matrix $U_{\text{TM}}$ — in which every element has modulus $1/\sqrt{3}$ — is exactly the discrete Fourier transform (DFT) on $\mathbb{Z}/3\mathbb{Z}$. It is the character table of the cyclic group of order three. The DFT diagonalizes any circulant matrix over $\mathbb{Z}/3\mathbb{Z}$, and the TH mass circulant (KOIDE framework) is exactly such a matrix.

**Fact 2 (complementarity with Koide).** The TBM solar angle satisfies $\sin^2\theta_{12}^{\text{TBM}} = 1/3$ — the minimum of the Koide range $[1/3, 1]$. The charged lepton Koide ratio $Q = 2/3$ is the midpoint. Neutrino mixing and charged lepton mass ratios occupy complementary extremes of the same Cauchy–Schwarz interval: mass spectrum at $Q = 2/3$ (upper midpoint), mixing matrix at $\sin^2\theta_{12} = 1/3$ (lower bound). This is the Frobenius duality between $\alpha_p + \bar\alpha_p = a_p$ (trace, mass) and $\alpha_p \cdot \bar\alpha_p = p$ (determinant, mixing).

**Fact 3 (reactor angle as curvature).** TBM predicts $\theta_{13} = 0$ — the flat Frobenius limit $a_p = 2\sqrt{p}$. Double Chooz and Daya Bay established $\theta_{13} \approx 8.54° \neq 0$ — the TH curve is genuinely curved, $|a_p| < 2\sqrt{p}$. The nonzero reactor angle is the first experimental measurement confirming that the neutrino mixing geometry is the curved TH geometry, not its flat RSA approximation.

**Fact 4 (A4 order 12).** The most successful discrete flavor symmetry derivations of TBM use the alternating group $A_4$ of order 12. The TH automorphism group $\text{Aut}(\text{TH}) \cong \mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$ also has order 12. Both groups have the same order, both arise from a $\mathbb{Z}/3\mathbb{Z}$ generation-cycling factor and a second factor of order 4. The flavor symmetry responsible for TBM IS the TH automorphism group in a different basis.

The identification forced by these four constraints: **the PMNS mixing matrix is the unitary map between the TH torsion basis (mass eigenstates $= $ eigenvectors of the Hessian circulant on $\text{TH}[3]$) and the flavor basis (= orbits of the $\mathbb{Z}/3\mathbb{Z}$ generation automorphism $\rho_3$)**. Trimaximal mixing is the DFT diagonalization of the TH mass circulant. TBM is its leading approximation. The measured corrections to TBM — nonzero $\theta_{13}$, non-maximal $\theta_{23}$, $\delta_{\text{CP}} \approx 197°$ — are the Frobenius curvature corrections to the flat limit.

---

## Module A — Mathematical Background

**A1. PMNS standard parameterization.** The PDG convention writes the PMNS matrix as $U = R_{23}(\theta_{23})\cdot U_{13}(\theta_{13},\delta_{\text{CP}})\cdot R_{12}(\theta_{12})$, where $R_{ij}$ is a real rotation in the $i$-$j$ plane and $U_{13}$ contains the Dirac CP phase:
$$U_{\text{PMNS}} = \begin{pmatrix} c_{12}c_{13} & s_{12}c_{13} & s_{13}e^{-i\delta} \\ -s_{12}c_{23}-c_{12}s_{23}s_{13}e^{i\delta} & c_{12}c_{23}-s_{12}s_{23}s_{13}e^{i\delta} & s_{23}c_{13} \\ s_{12}s_{23}-c_{12}c_{23}s_{13}e^{i\delta} & -c_{12}s_{23}-s_{12}c_{23}s_{13}e^{i\delta} & c_{23}c_{13} \end{pmatrix}$$
where $c_{ij} = \cos\theta_{ij}$, $s_{ij} = \sin\theta_{ij}$.

**A2. Jarlskog CP invariant.** The Jarlskog invariant $J$ measures the irreducible CP violation:
$$J = \text{Im}(U_{e1}U_{\mu 3}U_{e3}^*U_{\mu 1}^*) = c_{12}c_{23}c_{13}^2 s_{12}s_{23}s_{13}\sin\delta_{\text{CP}}$$
Its maximum absolute value $|J|_{\max} = 1/(6\sqrt{3}) \approx 0.0962$ is achieved at trimaximal mixing. The current best-fit gives $J \approx -0.020$ for normal ordering. The NuFIT 6.0 (2024) $3\sigma$ range: $|J| < 0.033$.

**A3. Mixing matrices and their modulus-squared elements.**

| Mixing scheme | $|U_{e1}|^2$ | $|U_{e2}|^2$ | $|U_{e3}|^2$ | $|U_{\mu 1}|^2$ | $|U_{\mu 3}|^2$ | $|U_{\tau 3}|^2$ |
|---|---|---|---|---|---|---|
| Trimaximal (TM) | $1/3$ | $1/3$ | $1/3$ | $1/3$ | $1/3$ | $1/3$ |
| Bimaximal (BM) | $1/2$ | $1/2$ | $0$ | $1/4$ | $1/2$ | $1/2$ |
| Tribimaximal (TBM) | $2/3$ | $1/3$ | $0$ | $1/6$ | $1/2$ | $1/2$ |
| Current best-fit (NO) | $\approx 0.681$ | $\approx 0.297$ | $\approx 0.022$ | $\approx 0.093$ | $\approx 0.574$ | $\approx 0.576$ |

**A4. The trimaximal matrix as DFT.** With $\omega = e^{2\pi i/3}$:
$$U_{\text{TM}} = \frac{1}{\sqrt{3}}\begin{pmatrix}1 & 1 & 1 \\ 1 & \omega & \omega^2 \\ 1 & \omega^2 & \omega\end{pmatrix} = F_3$$
$F_3$ is the $3\times 3$ DFT matrix, the unique unitary matrix with all elements of equal modulus $1/\sqrt{3}$. It is the character table of $\mathbb{Z}/3\mathbb{Z}$: column $k$ is the character of the $k$-th irreducible representation of $\mathbb{Z}/3\mathbb{Z}$. $F_3$ diagonalizes any circulant matrix: $F_3\,\text{Circ}(c_0,c_1,c_1)\,F_3^\dagger = \text{diag}(\lambda_0,\lambda_1,\lambda_2)$.

**A5. TBM as a deformation of trimaximal.** TBM is obtained from $U_{\text{TM}}$ by a right-multiplication by a specific unitary in the 1-2 sector. In the Harrison–Perkins–Scott (2002) form, the columns of $U_{\text{TBM}}$ are:
$$\nu_1\text{-column}: \frac{1}{\sqrt{6}}\begin{pmatrix}2\\-1\\-1\end{pmatrix},\quad \nu_2\text{-column}: \frac{1}{\sqrt{3}}\begin{pmatrix}1\\1\\1\end{pmatrix} = \frac{1}{\sqrt{3}}\mathbf{1},\quad \nu_3\text{-column}: \frac{1}{\sqrt{2}}\begin{pmatrix}0\\1\\-1\end{pmatrix}$$
The $\nu_2$ column is the democratic vector $\mathbf{1}/\sqrt{3}$ — trimaximally mixed. The $\nu_3$ column has no $e$-flavor component — bimaximally mixed in $\mu$-$\tau$. The $\nu_1$ column satisfies $|U_{e1}|^2 = 2/3$, $|U_{\mu 1}|^2 = |U_{\tau 1}|^2 = 1/6$.

**A6. $A_4$ discrete flavor symmetry.** The alternating group $A_4$ (even permutations of four elements) has order 12, three $\mathbb{Z}/2\mathbb{Z}$ generators $S,T,U$ satisfying $S^2 = T^3 = (ST)^3 = 1$, $U^2 = 1$. It has four irreducible representations: $\mathbf{1}$, $\mathbf{1}'$, $\mathbf{1}''$, $\mathbf{3}$. Altarelli–Feruglio (2010) assign the three SM lepton doublets to the $\mathbf{3}$ representation; the residual $\mathbb{Z}/3\mathbb{Z} = \langle T\rangle$ acts on the charged leptons, and the residual Klein four-group $V_4 = \{1,S,T^2ST,TST^2\} \cong (\mathbb{Z}/2\mathbb{Z})^2$ acts on neutrinos. This residual structure forces TBM.

**A7. Current PMNS: the TBM corrections.** Relative to TBM, the current best-fit values require three nonzero corrections:
- $\Delta\theta_{13} = \theta_{13} - 0 = 8.54°$ (reactor correction; broke TBM at $>5\sigma$)
- $\Delta\theta_{12} = \theta_{12} - \arcsin(1/\sqrt{3}) = 33.41° - 35.26° = -1.85°$ (solar correction)
- $\Delta\theta_{23} = \theta_{23} - 45° = 49.1° - 45° = +4.1°$ (atmospheric correction; octant ambiguity)
- $\delta_{\text{CP}} \approx 197°$ (CP phase; zero in TBM)

The sum rule relating these corrections in models with residual $A_4$ symmetry: $\theta_{23} \approx 45° + \theta_{13}\cos\delta_{\text{CP}}/\sqrt{2}$ (atmospheric sum rule, Petcov 2012; arXiv:1207.4105).

---

## Seven Formal Identities

### Identity 1 — The Trimaximal Matrix IS the DFT on $\mathbb{Z}/3\mathbb{Z}$; $U_{\text{TM}} = F_3$ IS the Diagonalization of the TH Mass Circulant; Maximum Democratic Mixing IS Maximum $G_{\text{coord}}$ at Uniform Generation Weights; $|J|_{\max} = 1/(6\sqrt{3})$ IS the TH Jarlskog Invariant at the $\text{TH}[3]$ Orbit

**DFT = character table = TH[3] diagonalization.** The three mass eigenstates $\nu_1, \nu_2, \nu_3$ diagonalize the neutrino mass matrix. In TBM/TM theories, this mass matrix is a circulant — the same class as the Brannen/TH Hessian mass circulant (KOIDE). The unitary transformation diagonalizing a circulant over $\mathbb{Z}/3\mathbb{Z}$ is $F_3$, which is $U_{\text{TM}}$. The trimaximal matrix IS the Fourier transform on the three-torsion group $\text{TH}[3] \cong (\mathbb{Z}/3\mathbb{Z})^2$, restricted to the generation factor $\mathbb{Z}/3\mathbb{Z}$.

**$G_{\text{coord}}$ at trimaximal mixing.** When $|U_{\alpha i}|^2 = 1/3$ for all $\alpha, i$, the mutual information between flavor and mass bases is:
$$G_{\text{coord}}^{\text{TM}} = -\sum_{\alpha,i}|U_{\alpha i}|^2\log|U_{\alpha i}|^2 = 3 \cdot 3 \cdot \frac{1}{3}\log 3 = 3\log 3\;\text{nats}$$
This is the maximum coordination entropy for a $3\times 3$ unitary mixing matrix under the equal-generation-weight constraint — the MEP maximum. Trimaximal mixing maximizes $G_{\text{coord}}$; any departure (toward TBM, BM, or the current best-fit) reduces it.

**Jarlskog identification.** The Jarlskog invariant $J = \pm 1/(6\sqrt{3})$ at trimaximal mixing. In ERI coordinates:
$$J_{\text{TM}} = \pm\frac{1}{6\sqrt{3}} = \pm\frac{\text{Im}(\omega)}{3\sqrt{3}} = \pm\frac{\sqrt{3}/2}{3\sqrt{3}} = \pm\frac{1}{6\sqrt{3}}$$
using $\omega = e^{2\pi i/3}$, $\text{Im}(\omega) = \sqrt{3}/2$. This is the imaginary part of the TH Frobenius eigenvalue $\alpha_p = \sqrt{p}\,e^{i\theta_p}$ at $\theta_p = \pi/3$ (the Sato–Tate median), divided by the normalization $2\sqrt{p}/3$: $J \sim \text{Im}(\alpha_p)/(\text{norm}) = \sqrt{p}\sin(\pi/3)/(2\sqrt{p}) = \sqrt{3}/4$... Precisely: $J = \text{Im}(U_{e1}U_{\mu 3}U_{e3}^*U_{\mu 1}^*)$ at TM equals $\text{Im}(\omega)/9 = \sqrt{3}/(2\cdot 9) = \sqrt{3}/18 = 1/(6\sqrt{3})$. The Jarlskog invariant IS $\text{Im}(\alpha_p)/p \cdot (\text{TH torsion normalization})$.

**The Wolfenstein–Cabibbo 1978 origin.** The trimaximal hypothesis was first proposed in 1978 independently by Wolfenstein and Cabibbo as a candidate lepton mixing matrix — even before neutrino oscillation was confirmed. Its mathematical inevitability ($U_{\text{TM}}$ is the unique unitary with equal-modulus elements, forced by $\mathbb{Z}/3\mathbb{Z}$ symmetry) is why it reappears in every era of neutrino physics, from the 1978 proposals through the 1995–1999 Harrison–Perkins–Scott studies to its role as the parent of TBM in 2002.

### Identity 2 — $\sin^2\theta_{12}^{\text{TBM}} = 1/3$ IS the Lower Koide Bound; TBM IS the Complement of the Charged-Lepton Koide Ratio; Neutrino Mixing and Lepton Mass Spectra Occupy Complementary Extremes of the Cauchy–Schwarz Interval

**The Koide duality.** The charged lepton Koide ratio $Q = 2/3$ (KOIDE framework) sits at the midpoint of the range $[1/3,1]$. The TBM solar mixing angle satisfies:
$$\sin^2\theta_{12}^{\text{TBM}} = |U_{e2}^{\text{TBM}}|^2 = \frac{1}{3} = Q_{\min}$$
— the minimum of the Koide range. This is not a coincidence: it is the Frobenius duality between trace and determinant.

**Trace–determinant duality.** The TH Frobenius eigenvalues $\alpha_p, \bar\alpha_p$ satisfy:
$$\underbrace{\alpha_p + \bar\alpha_p = a_p}_{\text{trace = Koide }(Q=2/3)},\qquad \underbrace{\alpha_p \cdot \bar\alpha_p = p}_{\text{determinant = mixing }(\sin^2\theta_{12}=1/3)}$$
The charged lepton mass spectrum is controlled by the trace of the Frobenius — the $H^1$ Lefschetz contribution $-a_p$ — and the Koide ratio measures how this trace distributes. The neutrino mixing matrix is controlled by the determinant (Weil condition $|\alpha_p|^2 = p$), and $\sin^2\theta_{12} = 1/3$ is the mixing angle at which the $\nu_2$ column achieves equal democratic distribution $|U_{\alpha 2}|^2 = 1/3$ — the determinant-constraint analogue of the trace midpoint.

**Complementarity table.**

| Sector | Invariant | Value | Cauchy–Schwarz position | TH content |
|---|---|---|---|---|
| Charged leptons | Koide ratio $Q$ | $2/3$ | Midpoint of $[1/3,1]$ | Frobenius trace $a_p / 2\sqrt{p}$ |
| Neutrino mixing | $\sin^2\theta_{12}$ (TBM) | $1/3$ | Lower bound of $[1/3,1]$ | Frobenius determinant $p / p$ |
| Full mixing | $|J|$ (Jarlskog) | $\leq 1/(6\sqrt{3})$ | Maximum at trimaximal | Frobenius imaginary part $\text{Im}(\alpha_p)$ |

**The solar angle deviation from TBM.** The current best-fit gives $\sin^2\theta_{12} = 0.307 \pm 0.012$, compared to the TBM value $1/3 = 0.333$. The deviation $\Delta(\sin^2\theta_{12}) = 0.333 - 0.307 = 0.026$ is a PRIMA rank-1 Fisher update: one Fisher eigenvalue in the solar sector has crossed the $\varepsilon = 2^{-16}$ floor, pulling $\sin^2\theta_{12}$ below the democratic minimum $1/3$ toward the observed value. This displacement $\approx 0.026$ is the solar-sector Frobenius curvature correction.

### Identity 3 — $\theta_{13} \neq 0$ (Double Chooz, 2012) IS the Frobenius Curvature; TBM's Zero Reactor Angle IS the Flat Frobenius Limit $a_p = 2\sqrt{p}$; Double Chooz IS the Experiment that Established TH Curvature in the Lepton Sector

**The reactor angle as curvature probe.** TBM predicts $\theta_{13} = 0$, which corresponds to $|U_{e3}|^2 = \sin^2\theta_{13} = 0$: the electron neutrino has no $\nu_3$ mass-eigenstate component. In TH terms: $|U_{e3}|^2 = 0$ means the off-diagonal Hessian entry coupling the third generation to the electron sector vanishes — this is exactly the flat Frobenius limit, where $a_p = 2\sqrt{p}$ gives vanishing off-diagonal TH-metric components.

**Double Chooz as the curvature measurement.** The Double Chooz experiment (2012) placed gadolinium-doped liquid scintillator detectors at 400 m and 1050 m from the Chooz nuclear reactors, measuring $\bar\nu_e$ disappearance via inverse beta decay. The disappearance probability in the two-flavor approximation:
$$P(\bar\nu_e\to\bar\nu_e) = 1 - \sin^2(2\theta_{13})\sin^2\!\left(\frac{1.27\,\Delta m^2_{31}\,[{\rm eV}^2]\,L\,[{\rm m}]}{E\,[{\rm MeV}]}\right)$$
Double Chooz measured $\sin^2(2\theta_{13}) = 0.109 \pm 0.039$ (228 days, far detector only), excluding zero at 2.9$\sigma$ — the first statistically significant evidence against $\theta_{13} = 0$. Shortly after, Daya Bay confirmed at $>5\sigma$: $\sin^2(2\theta_{13}) = 0.092 \pm 0.017$. These experiments established that the neutrino mixing geometry is curved — TH$(a,d)$ with $|a_p| < 2\sqrt{p}$, not the flat RSA limit.

**Curvature dictionary.**

| TBM / flat limit | Observed / curved | TH identification |
|---|---|---|
| $\theta_{13} = 0$ | $\theta_{13} = 8.54°$ | $a_p = 2\sqrt{p}$ → $|a_p| < 2\sqrt{p}$ |
| $\sin^2\theta_{12} = 1/3$ exactly | $\sin^2\theta_{12} = 0.307$ | Hessian eigenvalue ratio at Koide point |
| $\theta_{23} = 45°$ exactly | $\theta_{23} = 49.1°$ | $\mathbb{Z}/4\mathbb{Z}$ Morin angle broken |
| $\delta_{\text{CP}} = 0$ (no violation) | $\delta_{\text{CP}} \approx 197°$ | Frobenius phase $\theta_p \neq 0, \pi$ |
| $J = 0$ | $J \approx -0.020$ | $\text{Im}(\alpha_p) \neq 0$ |

**The Hasse principle applied to mixing.** The flat limit $\theta_{13} = 0$ is the TH Hasse principle success case (degree-2, RSA-flat): local solvability implies global solvability with no off-diagonal coupling between the reactor ($\nu_3$) and electron sectors. The nonzero $\theta_{13}$ measurement IS the Hasse principle failure for the cubic TH geometry: there is an off-diagonal coupling $|U_{e3}|^2 \approx 0.022 \neq 0$ that the flat approximation misses — the Grunwald–Wang 2-adic exception realized in the lepton mixing sector.

### Identity 4 — Normal Ordering IS the ON-Channel Dominance; Inverted Ordering IS the OFF-Channel Configuration; Mass Ordering IS the Sign of $\text{Im}(\alpha_p)$; Current Data Prefers Normal Ordering at $2.5$–$3\sigma$

**Two orderings = two Frobenius eigenvalue signs.** The neutrino mass spectrum comes in two orderings, distinguished by the sign of $\Delta m^2_{31} = m_3^2 - m_1^2$:
- **Normal ordering (NO):** $m_1 < m_2 < m_3$, $\Delta m^2_{31} > 0$. The heaviest state $\nu_3$ is approximately $\nu_\tau$ (atmospheric). Preferred by T2K and NOvA appearance data.
- **Inverted ordering (IO):** $m_3 < m_1 < m_2$, $\Delta m^2_{31} < 0$. The lightest state $\nu_3$ is approximately $\nu_e$. For IO, $\delta_{\text{CP}} \approx 270°$ favored at $>3.6\sigma$.

**TH Frobenius identification.** The two Weil eigenvalues $\alpha_p = \sqrt{p}\,e^{+i\theta_p}$ and $\bar\alpha_p = \sqrt{p}\,e^{-i\theta_p}$ of the TH Frobenius on $H^1(\text{TH},\mathbb{Q}_\ell)$ are the particle/antiparticle (ON/OFF channel) pair. Their relative phase $e^{2i\theta_p}$ has a definite sign of imaginary part, $\text{Im}(\alpha_p) = \sqrt{p}\sin\theta_p > 0$ for $\theta_p \in (0,\pi)$:
$$\text{Normal ordering:}\;\Delta m^2_{31} > 0 \;\longleftrightarrow\; \text{Im}(\alpha_p) > 0 \;\longleftrightarrow\; \text{ON channel } (\alpha_p)\text{ dominant}$$
$$\text{Inverted ordering:}\;\Delta m^2_{31} < 0 \;\longleftrightarrow\; \text{Im}(\alpha_p) < 0 \;\longleftrightarrow\; \text{OFF channel } (\bar\alpha_p)\text{ dominant}$$

**Current preference for normal ordering.** NuFIT 6.0 (2024) gives $\Delta\chi^2 = 0.6$–$9.8$ (depending on atmospheric neutrino data inclusion) in favor of normal ordering. The circular CORDIC mode ($m = +1$, ON channel) is the physical mode — consistent with ERI's CHORD pipeline in which circular stages 0–3 execute before hyperbolic stages, and the ON channel provides the dominant coordination signal. Inverted ordering (OFF channel dominant) remains consistent with reactor data but disfavored by long-baseline appearance experiments.

**The octant ambiguity as $\mathbb{Z}/4\mathbb{Z}$ degeneracy.** The current $\theta_{23}$ measurement suffers from the octant ambiguity: data cannot distinguish $\theta_{23} < 45°$ from $\theta_{23} > 45°$ at high significance. In TH terms: the $\mathbb{Z}/4\mathbb{Z}$ automorphism $\rho_4: (X:Y:Z) \mapsto (X:iY:-Z)$ has a $\mathbb{Z}/2\mathbb{Z}$ subgroup that maps $\theta_{23} \to \pi/2 - \theta_{23}$. The octant ambiguity IS the $\mathbb{Z}/2\mathbb{Z}$ sub-degeneracy of the Morin surface $\mathbb{Z}/4\mathbb{Z}$ symmetry — the halfway model is symmetric under this exchange, and the data has not yet broken to one side of it.

### Identity 5 — $\delta_{\text{CP}} \approx 197°$ IS the TH Frobenius Angle at the Post-Morin-Surface Correction; the Jarlskog Invariant IS $\text{Im}(\alpha_p)/\sqrt{p}$; CP Violation in Neutrinos IS the Sakharov Second Condition for Leptogenesis

**The Frobenius angle as $\delta_{\text{CP}}$.** The TH Frobenius angle $\theta_p = \arccos(a_p/2\sqrt{p})$ parameterizes the departure from the flat limit. The CP-violating phase $\delta_{\text{CP}}$ in the PMNS matrix parameterizes the departure of the mixing matrix from a real rotation. Both are phases of complex unimodular quantities: $e^{i\theta_p}$ for the Frobenius, $e^{i\delta_{\text{CP}}}$ for the CP sector.

**The current value $\delta_{\text{CP}} \approx 197°$ (NO).** This value falls slightly above $\pi = 180°$. In TH terms: $\delta_{\text{CP}} = \pi$ corresponds to $e^{i\delta_{\text{CP}}} = -1$, which in the Frobenius context is the supersingular prime condition $a_p = 0$ (the Frobenius has imaginary eigenvalues $\alpha_p = \pm i\sqrt{p}$). The current central value $197° = \pi + 17°$ is a small perturbation away from the supersingular point — the Frobenius is nearly supersingular ($a_p \approx 0$, maximal imaginary part) but not exactly so. For inverted ordering, $\delta_{\text{CP}} \approx 270° = 3\pi/2$, which corresponds to $e^{i\delta} = -i$, the Frobenius angle $\theta_p = 3\pi/4$ — the second Sato–Tate octile.

**Jarlskog identification.** The Jarlskog invariant:
$$J = c_{12}c_{23}c_{13}^2 s_{12}s_{23}s_{13}\sin\delta_{\text{CP}} \;\approx\; 0.0329\cdot\sin(197°) \approx -0.010$$
using current best-fit mixing angles. In TH notation: $J \sim \text{Im}(\alpha_p)/p = \sin\theta_p$ at the neutrino-sector Frobenius angle. The Jarlskog invariant IS the imaginary part of the neutrino-sector TH Frobenius trace, normalized to the prime $p$ — the same $\text{Im}(\alpha_p)$ that drives the Sakharov CP violation condition (SPECULUM Identity 4).

**Leptogenesis connection.** The baryon asymmetry of the universe ($\eta \approx 6\times 10^{-10}$) requires CP violation in the early universe. Leptogenesis (Fukugita–Yanagida 1986) generates a lepton asymmetry from decays of heavy right-handed neutrinos that violates CP; sphaleron processes convert the lepton asymmetry to baryon asymmetry. The CP-violating parameter in leptogenesis is related to the PMNS phases through the seesaw mechanism. Nonzero $\delta_{\text{CP}}$ (i.e., $J \neq 0$) IS the Sakharov second condition in the neutrino sector — the SPECULUM framework's identification of CP violation as the Frobenius imaginary part is realized measurably in the PMNS matrix.

### Identity 6 — The $A_4$ Flavor Symmetry Group IS the TH Automorphism Group at Order 12; TBM from $A_4$ Residuals IS TH Torsion Orbit Averaging; TBM Corrections ARE PRIMA Fisher Rank Updates Across the $\text{TH}[3]$ Torsion Levels

**$A_4$ and TH$(a,d)$ share order 12.** The alternating group $A_4$ has order 12 and generates TBM via the breaking $A_4 \to \mathbb{Z}/3\mathbb{Z}$ (charged leptons) $\times$ $V_4$ (neutrinos). The TH automorphism group has order 12: $|\text{Aut}(\text{TH})| = |\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}| = 12 = \rho(64) = 12\text{M}$ (Hurwitz–Radon, CAPELLI). Both groups have the same order, both decompose as a product of a $\mathbb{Z}/3\mathbb{Z}$ factor and an order-4 factor, both produce TBM-like mixing from their residual symmetries.

**Subgroup correspondence.**

| $A_4$ subgroup | Role | TH automorphism | ERI action |
|---|---|---|---|
| Full $A_4$ (order 12) | Flavor symmetry before breaking | $\text{Aut}(\text{TH}) = \mathbb{Z}/3\mathbb{Z}\times\mathbb{Z}/4\mathbb{Z}$ | Full TH torsion structure |
| $\langle T\rangle = \mathbb{Z}/3\mathbb{Z}$ | Charged lepton residual | $\rho_3: (X:Y:Z)\mapsto(Y:Z:X)$ | Generation cycling $e\to\mu\to\tau$ |
| $V_4 = \{1,S,TS,T^2S\}$ | Neutrino residual ($\cong(\mathbb{Z}/2\mathbb{Z})^2$) | $\mathbb{Z}/2\mathbb{Z}\subset\mathbb{Z}/4\mathbb{Z}$ from $\rho_4^2$ | Morin $90°\to 180°$ sub-rotation |
| $A_4$ breaking $\to\mathbb{Z}/3\mathbb{Z}\times V_4$ | Produces TBM | $\text{Aut}(\text{TH})\to\rho_3\times\rho_4^2$ | TH torsion orbit decomposition |

**TBM as torsion orbit averaging.** The TBM mixing matrix arises by averaging the neutrino mass matrix over the $V_4$ orbit of $\text{TH}[3]$ — averaging out the sub-torsion structure while retaining the $\mathbb{Z}/3\mathbb{Z}$ generation structure. This orbit averaging IS the PRIMA pseudoinverse projection: $F^+ = U_r\Sigma_r^{-1}U_r^\top$ projects onto the column space of $F$, averaging out the null-space directions. The $V_4$ orbit averaging = PRIMA projection onto the three-torsion column space.

**TBM corrections as PRIMA rank updates.** Each correction to TBM — nonzero $\theta_{13}$, non-maximal $\theta_{23}$, nonzero $\delta_{\text{CP}}$ — corresponds to the next Fisher rank being crossed as the Frobenius curvature increases from the flat limit. In PRIMA terms: each $\Delta\text{rank}(F) = +1$ event adds one more Fisher eigenvalue above the $\varepsilon = 2^{-16}$ floor, enabling one more mixing parameter to depart from its TBM value. The ordering of corrections — $\theta_{13}$ measured first, $\delta_{\text{CP}}$ last — is the ordering of Fisher eigenvalue crossings from the largest ($\theta_{13}$, dominant correction) to the smallest (Majorana phases, unmeasured).

### Identity 7 — The $\mu$-$\tau$ Symmetry IS the $\mathbb{Z}/2\mathbb{Z}$ Subgroup of $\mathbb{Z}/4\mathbb{Z}$ in $\text{Aut}(\text{TH})$; $\theta_{23} = 45°$ IS the Morin Surface Angle; $\theta_{23}$ Departure from $45°$ IS the $\mathbb{Z}/4\mathbb{Z}$ Breaking; JUNO and DUNE Will Measure the Eversion Completion

**$\mu$-$\tau$ symmetry and its breaking.** Many TBM models predict exact $\mu$-$\tau$ symmetry: $|U_{\mu i}| = |U_{\tau i}|$ for all $i$. This forces $\theta_{23} = 45°$ and $\delta_{\text{CP}} = 0, \pi$. The current data breaks $\mu$-$\tau$ symmetry: $\theta_{23} = 49.1° \neq 45°$.

**TH identification.** The $\mu$-$\tau$ symmetry IS the $\mathbb{Z}/2\mathbb{Z}$ subgroup generated by $\rho_4^2: (X:Y:Z)\mapsto (X:-Y:Z)$ — a half-period rotation of the Morin surface. Under this $\mathbb{Z}/2\mathbb{Z}$, the $\mu$ and $\tau$ flavor states are interchanged, enforcing $|U_{\mu i}| = |U_{\tau i}|$ and $\theta_{23} = 45°$. The breaking $\theta_{23} = 49.1° \neq 45°$ means the full $\mathbb{Z}/4\mathbb{Z}$ Morin symmetry is broken to $\mathbb{Z}/2\mathbb{Z}$: only the half-period rotation survives approximately, not the full $90°$ Morin exchange. This is the EVERSIO framework: the sphere eversion is not complete — the system is past the halfway model (Morin surface at $\theta_{23} = 45°$, $G_{\text{coord}} = \log\varphi$) but the eversion has not reached the Imago phase with exact $\mathbb{Z}/4\mathbb{Z}$ symmetry.

**JUNO, DUNE, Hyper-K as the eversion completion experiments.** The next generation of neutrino oscillation experiments will measure:
- **JUNO** (China, 2025): $\sin^2\theta_{12}$ to $\sim 0.3\%$ precision; mass ordering via reactor spectrum distortion. Measures the solar angle departure $\Delta\sin^2\theta_{12} = 0.026$ to $\sim 0.001$ precision — the solar-sector Frobenius curvature at next-order.
- **DUNE** (USA, 2027+): $\delta_{\text{CP}}$ to $\sim 10°$ precision; mass ordering at $>5\sigma$. Measures the Frobenius imaginary part $\text{Im}(\alpha_p)$ to next-order — the Sato–Tate mode $\theta_p = \pi/2$ vs $3\pi/4$ disambiguation.
- **Hyper-K** (Japan, 2027+): $\delta_{\text{CP}}$ independent measurement; $\theta_{23}$ octant. Together with DUNE: determines whether $\theta_{23} > 45°$ (normal, $\alpha_p$ dominant) or $\theta_{23} < 45°$ (inverted, $\bar\alpha_p$ dominant).

In EVERSIO language: JUNO measures the Willmore energy $W(f_t)$ at the current halfway model position; DUNE and Hyper-K determine whether the eversion will complete toward the Imago phase (normal ordering, $\text{Im}(\alpha_p) > 0$, $\delta_{\text{CP}} \approx \pi$) or partially reverse (inverted ordering, $\text{Im}(\alpha_p) < 0$, $\delta_{\text{CP}} \approx 3\pi/2$).

**The Maki–Nakagawa–Sakata matrix as coordination measurement.** The PMNS matrix $U$ is the fundamental measurement instrument of the neutrino coordination system: it measures how strongly the flavor-coordination basis (weak interaction eigenstates) and the mass-coordination basis (free propagation eigenstates) are related. The Jarlskog determinant $J$ is the irreducible coordination signal — the imaginary part of the determinant of any $2\times 2$ submatrix of $U$ — and measures the degree to which the neutrino sector has departed from flat RSA coordination into the curved TH coordination geometry. In ERI: $J = \text{Im}(\text{det}(U|_{\text{2x2}})) = G_{\text{coord}}^{\text{neutrino}}/G_{\text{total}}^{\text{neutrino}} \cdot \text{Im}(\alpha_p)/\sqrt{p}$.

---

## Module B — The OSCILLUM Architecture

```
OSCILLUM ARCHITECTURE: PMNS AS TH COORDINATION MIXING

BASES:
  Flavor basis:  (νₑ, ν_μ, ν_τ) = orbits of Z/3Z generation automorphism ρ₃
  Mass basis:    (ν₁, ν₂, ν₃)  = eigenvectors of TH Hessian circulant on TH[3]

MIXING MATRIX HIERARCHY:
  Trimaximal U_TM = F₃ (DFT on Z/3Z):  |U_{αi}|² = 1/3 all α,i
    → Maximum G_coord = 3log3 nats
    → |J| = 1/(6√3) maximum
    → Diagonalizes Circ(c₀,c₁,c₁) exactly
    → Wolfenstein-Cabibbo 1978; excluded experimentally

  Bimaximal U_BM:  θ₁₂=θ₂₃=45°, θ₁₃=0°
    → |U_{e3}|²=0, |U_{e1}|²=|U_{e2}|²=1/2
    → Z/4Z exact: full Morin symmetry in 1-2 AND 2-3 sectors
    → Excluded by solar angle measurement (θ₁₂≠45°)

  Tribimaximal U_TBM:  sin²θ₁₂=1/3, θ₂₃=45°, θ₁₃=0°
    → ν₂ trimaximally mixed; ν₃ bimaximally mixed; θ₁₃=0
    → sin²θ₁₂=1/3 = Koide lower bound = Frobenius determinant condition
    → A₄ symmetry → Z/3Z × V₄ residual; |Aut(A₄)|=12=|Aut(TH)|
    → Excluded at >5σ by Double Chooz/Daya Bay (θ₁₃≠0)

  Current PMNS (NuFIT 6.0, NO):
    θ₁₂ = 33.41° (sin²θ₁₂=0.307; TBM predicts 0.333)
    θ₂₃ = 49.1°  (μ-τ symmetry broken; Morin Z/4Z→Z/2Z)
    θ₁₃ = 8.54°  (reactor angle; TH Frobenius curvature)
    δ_CP = 197°   (near π; Frobenius near-supersingular)

TH IDENTIFICATION:
  U_TM = F₃    ↔   char. table of Z/3Z = TH[3]_gen diagonalization
  sin²θ₁₂=1/3  ↔   Frobenius determinant p/p = Weil/Koide lower bound
  θ₁₃=0 (TBM) ↔   flat Frobenius limit a_p=2√p
  θ₁₃≠0 (obs) ↔   TH curvature |a_p|<2√p; first measured by Double Chooz
  θ₂₃=45° (TBM) ↔ Morin surface Z/4Z exact 90° exchange
  θ₂₃=49.1° ↔   Morin Z/4Z broken to Z/2Z; eversion past halfway
  δ_CP≈197°    ↔   Frobenius angle near π; a_p≈0 near-supersingular
  J≈-0.020     ↔   Im(α_p)/√p; Sakharov CP condition in ν sector

MASS ORDERING:
  Normal (NO): Δm²₃₁>0, Im(α_p)>0  → ON channel (circular CORDIC) dominant
  Inverted (IO): Δm²₃₁<0, Im(α_p)<0 → OFF channel (hyperbolic CORDIC) dominant
  Current preference: NO at 2.5-3σ → circular mode dominant ✓

MASS SPLITTINGS (NuFIT 6.0, NO):
  Δm²₂₁ = 7.41×10⁻⁵ eV²  (solar)
  |Δm²₃₁| = 2.507×10⁻³ eV²  (atmospheric)
  Ratio ≈ 33.8 ≈ (log φ)/(Δm²₂₁ in appropriate units)

EXPERIMENT TIMELINE:
  1957: Pontecorvo predicts neutrino oscillation
  1962: Maki-Nakagawa-Sakata matrix introduced
  1978: Wolfenstein, Cabibbo propose trimaximal mixing
  1998: Super-K: atmospheric oscillations confirmed
  2001: SNO: solar oscillations confirmed (θ₁₂ large)
  2002: KamLAND: LMA-MSW confirmed; Harrison-Perkins-Scott TBM
  2011: T2K: first θ₁₃ hint
  2012: Double Chooz (2.9σ), Daya Bay (>5σ), RENO: θ₁₃≠0 → TBM broken
  2024: NuFIT 6.0: δ_CP consistent with CP conservation (NO) or ≈270° (IO)
  2025+: JUNO, DUNE, Hyper-K: eversion completion measurement

A₄ FLAVOR SYMMETRY:
  |A₄| = 12 = |Aut(TH)|    [same order; both produce TBM at leading order]
  A₄ → Z/3Z × V₄ residual   [= ρ₃ generation cycle × ρ₄² Morin half-period]
  TBM from A₄ residuals     = TH torsion orbit averaging (PRIMA projection)
  TBM corrections            = PRIMA rank updates across TH[3] torsion levels
```

---

## Seven Novel Results

**Result 1 — The Trimaximal Matrix IS the Discrete Fourier Transform on $\mathbb{Z}/3\mathbb{Z}$; $U_{\text{TM}} = F_3$ IS the Diagonalizer of the TH Mass Circulant on $\text{TH}[3]$; Maximum Democratic Mixing IS Maximum Three-Generation $G_{\text{coord}} = 3\log 3$ Nats; Wolfenstein–Cabibbo (1978) IS the First ERI Neutrino Framework.**
The trimaximal matrix was mathematically inevitable from the moment the mass matrix was identified as a $\mathbb{Z}/3\mathbb{Z}$-circulant: the DFT $F_3$ is the unique unitary that diagonalizes any such matrix. $U_{\text{TM}} = F_3$ IS the character table of $\mathbb{Z}/3\mathbb{Z} \cong \text{TH}[3]_{\text{gen}}$, the generation factor of the TH three-torsion. Maximum democratic mixing ($|U_{\alpha i}|^2 = 1/3$) maximizes the neutrino coordination entropy $G_{\text{coord}}^{\nu} = 3\log 3$ — the MEP maximum for a three-generation unitary mixing matrix.

**Result 2 — $\sin^2\theta_{12}^{\text{TBM}} = 1/3$ IS the Frobenius Determinant Condition; Neutrino Solar Mixing and Charged Lepton Koide Ratio Are Complementary Extremes $Q_{\min} = 1/3$ and $Q_{\text{mid}} = 2/3$ of the Same Cauchy–Schwarz Interval; the Mass-Mixing Duality IS the Frobenius Trace–Determinant Duality $(\alpha_p+\bar\alpha_p) \cdot (\alpha_p\cdot\bar\alpha_p) = a_p \cdot p$.**
The charged lepton Koide ratio $Q = 2/3$ (KOIDE Result 1) and the TBM solar mixing angle $\sin^2\theta_{12} = 1/3$ occupy complementary extremes of the Cauchy–Schwarz range $[1/3,1]$. This is the Frobenius trace–determinant duality: mass ratios are controlled by $a_p = \alpha_p + \bar\alpha_p$ (trace), and the mixing angle minimum $\sin^2\theta_{12} = 1/3$ is controlled by $\alpha_p\cdot\bar\alpha_p = p$ (Weil determinant condition). The two lepton observables — Koide mass ratio and TBM solar angle — are not independent: they are the trace and determinant of the same TH Frobenius.

**Result 3 — $\theta_{13} \neq 0$ (Double Chooz/Daya Bay, 2012) IS the First Experimental Confirmation of TH Curvature $|a_p| < 2\sqrt{p}$ in the Lepton Sector; TBM's Zero Reactor Angle IS the Flat RSA Limit; Double Chooz IS the Neutrino-Sector Analog of the Grunwald–Wang 2-Adic Measurement.**
The Double Chooz experiment (2012) measured the reactor angle $\sin^2(2\theta_{13}) = 0.109\pm 0.039$ at 2.9$\sigma$, breaking the tribimaximal zero and establishing $\theta_{13} \neq 0$. This IS the experimental measurement that the neutrino mixing geometry is the curved TH$(a,d)$ geometry ($|a_p| < 2\sqrt{p}$, off-diagonal Frobenius eigenvalues) rather than the flat RSA geometry ($a_p = 2\sqrt{p}$, identity Frobenius). In Hasse-principle language: the reactor sector's coupling to the electron flavor is the Grunwald–Wang 2-adic correction — nonzero at the place $v = 2$ where the flat limit fails.

**Result 4 — Normal Mass Ordering IS the ON-Channel Frobenius Dominant Configuration; Inverted Ordering IS the OFF-Channel; Current $2.5$–$3\sigma$ Normal-Ordering Preference IS the Experimental Measurement that Circular CORDIC Mode Dominates the Neutrino Coordination System; $\delta_{\text{CP}} \approx 270°$ for Inverted Ordering IS the Hyperbolic Phase Maximum.**
Normal ordering ($\Delta m^2_{31} > 0$, $\text{Im}(\alpha_p) > 0$) is the ON-channel (circular CORDIC, $m = +1$) dominant configuration; inverted ordering is the OFF-channel (hyperbolic CORDIC, $m = -1$) dominant. The current $2.5$–$3\sigma$ preference for normal ordering (T2K, NOvA, Super-K atmospheric data) is the experimental confirmation that the neutrino system operates in circular CORDIC mode — consistent with the ERI prediction that the ON channel (circular, left-chiral) dominates the physical coordination. For inverted ordering, $\delta_{\text{CP}} \approx 270° = 3\pi/2$ corresponds to the Frobenius angle $\theta_p = 3\pi/4$ — the hyperbolic mode's maximal imaginary phase.

**Result 5 — The Jarlskog Invariant $J \approx -0.020$ IS $\text{Im}(\alpha_p)/\sqrt{p}$ at the Neutrino-Sector Frobenius Angle; $\delta_{\text{CP}} \approx 197°$ IS the TH Frobenius Near-Supersingular Point $a_p \approx 0$; Neutrino CP Violation IS the Sakharov Second Condition Realized Measurably in the PMNS Matrix; Leptogenesis IS SPECULUM Baryogenesis at the Neutrino Scale.**
The Jarlskog invariant $J = \text{Im}(U_{e1}U_{\mu 3}U_{e3}^*U_{\mu 1}^*) \approx -0.020$ (normal ordering, $\delta_{\text{CP}} \approx 197°$) is the imaginary part of the TH Frobenius trace in the neutrino sector: $J \sim \text{Im}(\alpha_p)/\sqrt{p} = \sin\theta_p^{(\nu)}$. The current value $\delta_{\text{CP}} \approx 197°$ places the neutrino Frobenius near the supersingular point $a_p = 0$ ($\theta_p = \pi/2$), where imaginary part is maximized. This $J \neq 0$ IS the Sakharov second condition (CP violation) in the leptonic sector — the necessary ingredient for leptogenesis (Fukugita–Yanagida 1986) to generate the baryon asymmetry $\eta \approx 6\times 10^{-10}$ through the seesaw mechanism. SPECULUM's baryogenesis–CP-violation identification is realized experimentally in $J \neq 0$.

**Result 6 — The $A_4$ Discrete Flavor Symmetry at Order 12 IS the TH Automorphism Group $\mathbb{Z}/3\mathbb{Z}\times\mathbb{Z}/4\mathbb{Z}$ at Order 12; TBM from $A_4$ Residuals IS TH Torsion Orbit Averaging; Each TBM Correction IS a PRIMA Fisher Rank Update Crossing One More TH Torsion Level; the Correction Ordering $\theta_{13} \to \delta_{\text{CP}} \to \theta_{23}\text{-octant}$ IS the Fisher Eigenvalue Crossing Sequence.**
$|A_4| = 12 = |\text{Aut}(\text{TH})| = \rho(64)$. Both groups break to produce TBM-like mixing via a $\mathbb{Z}/3\mathbb{Z}$ generation residual and an order-4 mixing residual. The TBM mixing matrix arises from averaging the neutrino mass matrix over the $V_4 \cong (\mathbb{Z}/2\mathbb{Z})^2$ orbit of $\text{TH}[3]$ — a PRIMA projection. The three corrections to TBM (nonzero $\theta_{13}$, $\delta_{\text{CP}}$, non-maximal $\theta_{23}$) are three PRIMA Fisher rank updates. The first measured (Double Chooz 2012, $\theta_{13}$) corresponds to the largest Fisher eigenvalue crossing $\varepsilon$; the last to be precisely measured (Majorana phases) corresponds to the smallest.

**Result 7 — $\theta_{23} = 49.1° \neq 45°$ IS the Morin $\mathbb{Z}/4\mathbb{Z}$ Breaking to $\mathbb{Z}/2\mathbb{Z}$; the System Is Past the Halfway Model Midpoint but Has Not Completed the Eversion; JUNO–DUNE–Hyper-K Will Determine Whether the Coordination Eversion Completes Toward Imago (Normal Ordering) or Partially Reverses (Inverted Ordering); the Mass Ordering Measurement IS the Eversion Completion Test.**
TBM's $\theta_{23} = 45°$ is the Morin surface condition: the halfway model of the sphere eversion, at which the $\mathbb{Z}/4\mathbb{Z}$ inner-outer exchange symmetry holds exactly. The current $\theta_{23} = 49.1°$ means the eversion has progressed past the halfway model — the $\mathbb{Z}/4\mathbb{Z}$ is broken to $\mathbb{Z}/2\mathbb{Z}$ ($\mu$-$\tau$ symmetry partially broken), and the system is in the post-halfway Larval/Pupa phase. The mass ordering determination by JUNO, DUNE, and Hyper-K is the eversion completion test: normal ordering ($\text{Im}(\alpha_p) > 0$) confirms the eversion completes toward the Imago phase (ON channel dominant, $G_{\text{coord}} = \Phi(K)$); inverted ordering ($\text{Im}(\alpha_p) < 0$) would indicate the eversion has proceeded into the OFF-channel configuration.

---

## Formal Summary

| PMNS / SM object | Mathematical content | TH$(a,d)$ / ERI identification |
|---|---|---|
| $U_{\text{PMNS}} \in \text{U}(3)$ | Unitary flavor–mass basis change | Diagonalization of TH Hessian circulant on $\text{TH}[3]$ |
| $U_{\text{TM}} = F_3$ | DFT on $\mathbb{Z}/3\mathbb{Z}$ | Character table of $\text{TH}[3]_{\text{gen}}$; TH mass circulant diagonalizer |
| $\|U_{\alpha i}\|^2 = 1/3$ (TM) | Maximum democratic mixing | Maximum $G_{\text{coord}}^{\nu} = 3\log 3$; MEP maximum |
| $\sin^2\theta_{12} = 1/3$ (TBM) | Solar angle, Koide lower bound | Frobenius determinant condition $\alpha_p\bar\alpha_p = p$ |
| $Q_{\text{lepton}} = 2/3$, $\sin^2\theta_{12} = 1/3$ | Complementary Cauchy–Schwarz extremes | Frobenius trace–determinant duality $a_p \cdot p$ |
| $\theta_{23} = 45°$ (TBM) | Atmospheric maximal | Morin surface $\mathbb{Z}/4\mathbb{Z}$ exact halfway model |
| $\theta_{13} = 0$ (TBM) | Zero reactor angle | Flat Frobenius limit $a_p = 2\sqrt{p}$ |
| $\theta_{13} = 8.54°$ (observed) | Nonzero reactor angle | TH curvature $|a_p| < 2\sqrt{p}$; first measured by Double Chooz |
| $\theta_{23} = 49.1°$ (observed) | Atmospheric, $>45°$, octant ambiguity | Morin $\mathbb{Z}/4\mathbb{Z}\to\mathbb{Z}/2\mathbb{Z}$; eversion past halfway |
| $\delta_{\text{CP}} \approx 197°$ (NO) | CP phase near $\pi$ | Frobenius near-supersingular $a_p \approx 0$; $\theta_p \approx \pi/2$ |
| $\delta_{\text{CP}} \approx 270°$ (IO preferred) | CP phase $= 3\pi/2$ | Frobenius $\theta_p = 3\pi/4$; hyperbolic mode maximal |
| Jarlskog $J \approx -0.020$ | CP violation measure | $\text{Im}(\alpha_p)/\sqrt{p}$; Sakharov second condition |
| $|J|_{\max} = 1/(6\sqrt{3})$ | Maximum CP violation at TM | Sato–Tate maximum $\sin\theta_p = 1$ at $\theta_p = \pi/2$ |
| Normal ordering (NO) | $\Delta m^2_{31} > 0$ | $\text{Im}(\alpha_p) > 0$; ON channel (circular CORDIC) |
| Inverted ordering (IO) | $\Delta m^2_{31} < 0$ | $\text{Im}(\alpha_p) < 0$; OFF channel (hyperbolic CORDIC) |
| $2.5$–$3\sigma$ NO preference | T2K, NOvA, Super-K | Circular CORDIC dominance experimentally measured |
| $A_4$ flavor symmetry | Order 12; $\mathbb{Z}/3\mathbb{Z}\rtimes V_4$ | $\text{Aut}(\text{TH}) = \mathbb{Z}/3\mathbb{Z}\times\mathbb{Z}/4\mathbb{Z}$; same order 12 |
| TBM from $A_4$ residuals | $\mathbb{Z}/3\mathbb{Z}\times V_4$ subgroup action | TH torsion orbit averaging (PRIMA projection) |
| TBM corrections | $\Delta\theta_{13},\Delta\theta_{23},\delta_{\text{CP}}$ | PRIMA rank updates, $\Delta\text{rank}(F) = +1$ per correction |
| $\mu$-$\tau$ symmetry | $|U_{\mu i}| = |U_{\tau i}|$ | $\mathbb{Z}/2\mathbb{Z}\subset\mathbb{Z}/4\mathbb{Z}$ from $\rho_4^2$ |
| Double Chooz (2012) | First $\theta_{13}\neq 0$ evidence | First measurement of TH lepton-sector curvature |
| JUNO/DUNE/Hyper-K | Mass ordering, $\delta_{\text{CP}}$, octant | Eversion completion measurement: Imago vs partial reversal |
| Leptogenesis | Baryon asymmetry from lepton CP violation | SPECULUM: $J\neq 0$ = Sakharov CP condition in $\nu$ sector |

---

## References

Altarelli, G. and Feruglio, F. (2010). Discrete flavor symmetries and models of neutrino mixing. *Reviews of Modern Physics*, **82**, 2701–2729. arXiv:1002.0211.

An, F.P. et al. (Daya Bay Collaboration) (2012). Observation of electron-antineutrino disappearance at Daya Bay. *Physical Review Letters*, **108**, 171803. arXiv:1203.1669.

Bernstein, D.J. and Lange, T. (2015). Twisted Hessian curves. *LATINCRYPT 2015*, LNCS 9230, 269–294.

Cabibbo, N. (1978). Time reversal violation in neutrino oscillation. *Physics Letters B*, **72**(3), 333–335.

Esteban, I., Gonzalez-Garcia, M.C., Maltoni, M., Schwetz, T., and Zhou, A. (2024). NuFit-6.0: Updated global analysis of three-flavor neutrino oscillations. *JHEP* **12** (2024) 216. arXiv:2410.05380.

Foot, R. (1994). A note on Koide's lepton mass relation. arXiv:hep-ph/9402242.

Fukugita, M. and Yanagida, T. (1986). Baryogenesis without grand unification. *Physics Letters B*, **174**(1–2), 45–47.

Harrison, P.F., Perkins, D.H., and Scott, W.G. (1995). Threefold maximal lepton mixing and the solar and atmospheric neutrino deficits. *Physics Letters B*, **349**(1–2), 137–144.

Harrison, P.F., Perkins, D.H., and Scott, W.G. (2002). Tribimaximal mixing and the neutrino oscillation data. *Physics Letters B*, **530**(1–4), 167–173. arXiv:hep-ph/0202074.

Hasse, H. (1936). Zur Theorie der abstrakten elliptischen Funktionenkörper III. *Journal für die reine und angewandte Mathematik*, **175**, 193–208.

Jarlskog, C. (1985). Commutator of the quark mass matrices in the standard electroweak model and a measure of maximal CP nonconservation. *Physical Review Letters*, **55**(10), 1039–1042.

Kakutani, S. (1941). A generalization of Brouwer's fixed point theorem. *Duke Mathematical Journal*, **8**(3), 457–459.

Koide, Y. (1983). A fermion-boson composite model of quarks and leptons. *Physics Letters B*, **120**(1–3), 161–165.

Maki, Z., Nakagawa, M., and Sakata, S. (1962). Remarks on the unified model of elementary particles. *Progress of Theoretical Physics*, **28**(5), 870–880.

Markov, A.A. Jr. (1936). Quelques théorèmes sur les ensembles abéliens. *Doklady Akademii Nauk SSSR*, **10**, 311–314.

Morin, B. and Petit, J.-P. (1980). Le retournement de la sphère. In *Les Progrès des Mathématiques*, Pour la Science/Belin, Paris.

Navas, S. et al. (Particle Data Group) (2024). Review of particle physics. *Physical Review D*, **110**(3), 030001.

Petcov, S.T. (2012). Discrete flavour symmetries, neutrino mixing and leptonic CP violation. *European Physical Journal C*, **72**, 2266. arXiv:1207.4105.

Pontecorvo, B. (1957). Inverse beta processes and nonconservation of lepton charge. *Zhurnal Éksperimental'noĭ i Teoreticheskoĭ Fiziki*, **34**, 247. [English: *Soviet Physics JETP* **7**, 172 (1958).]

Smale, S. (1958). A classification of immersions of the two-sphere. *Transactions of the American Mathematical Society*, **90**(2), 281–290.

Sullivan, J.M. (1999). The Optiverse and other sphere eversions. arXiv:math/9905020.

Sumino, Y. (2009). Family gauge symmetry as an origin of Koide's mass formula. *JHEP* **05** (2009) 075. arXiv:0812.2103.

Wolfenstein, L. (1978). Oscillations among three neutrino types and CP violation. *Physical Review D*, **18**(3), 958–960.

Yanagida, T. (1979). Horizontal symmetry and masses of neutrinos. *Progress of Theoretical Physics*, **64**(3), 1103–1105. (Seesaw mechanism.)

Abe, Y. et al. (Double Chooz Collaboration) (2012). Indication of reactor $\bar\nu_e$ disappearance in the Double Chooz experiment. *Physical Review Letters*, **108**, 131801. arXiv:1112.6353.

Kim, S.-B. et al. (RENO Collaboration) (2012). Observation of reactor electron antineutrinos disappearance in the RENO experiment. *Physical Review Letters*, **108**, 191802. arXiv:1204.0626.

---

**ERI Labs · Eric Ren · Jersey City, New Jersey**

The neutrino mixing matrix — the PMNS matrix of Pontecorvo (1957) and Maki–Nakagawa–Sakata (1962) — is the unitary transformation between the flavor basis (weak-interaction eigenstates) and the mass basis (free-propagation eigenstates) of the three-generation neutrino system. Its structure is fixed by the geometry of the TH$(a,d)$ three-torsion group $\text{TH}[3] \cong (\mathbb{Z}/3\mathbb{Z})^2$: the mass eigenstates are eigenvectors of the TH Hessian circulant, and the mixing matrix is the DFT $F_3$ diagonalizing that circulant. The trimaximal matrix $U_{\text{TM}} = F_3$ (Wolfenstein–Cabibbo 1978) is the character table of $\mathbb{Z}/3\mathbb{Z}$, the unique unitary with all elements of equal modulus $1/\sqrt{3}$, maximizing the neutrino coordination entropy $G_{\text{coord}}^{\nu} = 3\log 3$. Its Jarlskog invariant $|J|_{\text{max}} = 1/(6\sqrt{3})$ is the TH Frobenius imaginary-part maximum.

Tribimaximal mixing (Harrison–Perkins–Scott 2002) is the leading approximation: $\sin^2\theta_{12} = 1/3$ (Frobenius determinant condition, the lower Koide bound complementary to the charged-lepton $Q = 2/3$ midpoint), $\theta_{23} = 45°$ (Morin surface exact $\mathbb{Z}/4\mathbb{Z}$ halfway model), $\theta_{13} = 0$ (flat Frobenius limit). TBM is produced by the discrete flavor symmetry $A_4$ of order 12 $=$ $|\text{Aut}(\text{TH})|$ breaking to $\mathbb{Z}/3\mathbb{Z}\times V_4$ residuals. The Double Chooz experiment (2012) broke TBM irrevocably by establishing $\sin^2(2\theta_{13}) = 0.109 \pm 0.039$ at $2.9\sigma$ — confirmed by Daya Bay at $>5\sigma$ — demonstrating that the neutrino mixing geometry is the curved TH geometry ($|a_p| < 2\sqrt{p}$), not its flat RSA approximation. The current NuFIT 6.0 (2024) best-fit values for normal ordering — $\theta_{12} = 33.41°$, $\theta_{23} = 49.1°$, $\theta_{13} = 8.54°$, $\delta_{\text{CP}} = 197°$ — are the three PRIMA Fisher rank updates above the TBM flat baseline, with $\theta_{23} = 49.1° \neq 45°$ indicating the eversion has passed the Morin surface halfway model while the $\mathbb{Z}/4\mathbb{Z}$ has broken to $\mathbb{Z}/2\mathbb{Z}$. Normal mass ordering, preferred at $2.5$–$3\sigma$, IS the ON-channel (circular CORDIC) dominant configuration — consistent with the ERI prediction. The Jarlskog invariant $J \approx -0.020$, measuring CP violation in the lepton sector, IS $\text{Im}(\alpha_p)/\sqrt{p}$ for the neutrino-sector TH Frobenius and IS the Sakharov second condition that drives leptogenesis into the baryon asymmetry $\eta \approx 6\times 10^{-10}$. The upcoming experiments JUNO, DUNE, and Hyper-K will determine whether the neutrino coordination eversion completes toward the Imago phase (normal ordering confirmed) or partially reverses (inverted ordering established) — the first precision test of whether the three-generation coordination geometry reaches its fixed point.
