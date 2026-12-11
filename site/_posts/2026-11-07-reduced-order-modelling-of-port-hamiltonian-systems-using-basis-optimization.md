---
title: "Reduced-order modelling of port-Hamiltonian systems using basis optimization"
date: 2026-11-07 00:00:00 +0100
permalink: reduced-order-modelling-of-port-hamiltonian-systems-using-basis-optimization
year: 2026
authors: Hamad Alduaij, Jafarali Parol, Haoran Li, Yang Weng
category: articles
tags:
  - energy stability, lyapunov stability, operator inference, port-hamiltonian systems, reduced-order models, structure-preserving model reduction
---
 
## Authors
[Hamad Alduaij](authors/hamad-alduaij), [Jafarali Parol](authors/jafarali-parol), [Haoran Li](authors/haoran-li), [Yang Weng](authors/yang-weng)
 
## Abstract
Port-Hamiltonian operator inference fits an energy-stable reduced operator after fixing a proper orthogonal decomposition (POD) basis. That basis can discard dynamics needed by the constrained fit. We formulate basis selection through the distance between sampled derivatives and admissible model predictions. Exact reproduction requires the subspace to contain the sampled derivatives and admit a dissipative Hamiltonian-gradient map. Local interconnection and dissipation operators provide candidate directions. A finite search evaluates each trial after refitting its operator, subject to reconstruction and held-out residual gates. The final operator retains a nonincreasing reduced Hamiltonian, and a conditional state-error bound connects initial projection, unresolved dynamics, and constrained-fit error. On twenty independent swing–governor systems at three reduced orders, the proposed method lowers held-out residual and trajectory error relative to fixed-POD operator inference in all sixty comparisons. Starting from POD, the physical search improves both metrics in all twenty systems, and refit-aware scoring improves both over projection-only selection under equal candidates. Against the structure-oriented seed, search lowers residual in nineteen systems. Mean trajectory error differs by 0.002, with the seed lower in seventeen. On 100-state ladder and 2000-state Toda benchmarks, enriched POD and direct data-pool search cut low-order Toda state error by 53% to 90% with gains varying by order and candidate pool.
 
## Keywords
energy stability, lyapunov stability, operator inference, port-hamiltonian systems, reduced-order models, structure-preserving model reduction
 
## Citation
- **Journal:** Results in Engineering
- **Year:** 2026
- **Volume:** 32
- **Issue:** 
- **Pages:** 114007
- **Publisher:** Elsevier BV
- **DOI:** [10.1016/j.rineng.2026.114007](https://doi.org/10.1016/j.rineng.2026.114007)
 
## BibTeX
{% highlight bibtex %}
{% raw %}
@article{Alduaij_2026,
  title={{Reduced-order modelling of port-Hamiltonian systems using basis optimization}},
  volume={32},
  ISSN={2590-1230},
  DOI={10.1016/j.rineng.2026.114007},
  journal={Results in Engineering},
  publisher={Elsevier BV},
  author={Alduaij, Hamad and Parol, Jafarali and Li, Haoran and Weng, Yang},
  year={2026},
  pages={114007}
}
{% endraw %}
{% endhighlight %}
 
[Download the bib file]({{ site.baseurl }}/assets/bib/reduced-order-modelling-of-port-hamiltonian-systems-using-basis-optimization.bib)
 
## References
- Antoulas, (2005)
- Benner P, Gugercin S, Willcox K (2015) A Survey of Projection-Based Model Reduction Methods for Parametric Dynamical Systems. SIAM Rev 57(4):483–531. https://doi.org/10.1137/130932715 -- [10.1137/130932715](https://doi.org/10.1137/130932715)
- [Fiaz S, Zonetti D, Ortega R, Scherpen JMA, van der Schaft AJ (2013) A port-Hamiltonian approach to power network modeling and analysis. European Journal of Control 19(6):477–485. https://doi.org/10.1016/j.ejcon.2013.09.002](a-port-hamiltonian-approach-to-power-network-modeling-and-analysis) -- [10.1016/j.ejcon.2013.09.002](https://doi.org/10.1016/j.ejcon.2013.09.002)
- [Stegink TW, De Persis C, Van Der Schaft AJ (2019) An energy-based analysis of reduced-order models of (networked) synchronous machines. Mathematical and Computer Modelling of Dynamical Systems 25(1):1–39. https://doi.org/10.1080/13873954.2019.1566265](an-energy-based-analysis-of-reduced-order-models-of-networked-synchronous-machines) -- [10.1080/13873954.2019.1566265](https://doi.org/10.1080/13873954.2019.1566265)
- [Geng Y, Ju L, Kramer B, Wang Z (2025) Data-driven reduced-order models for port-Hamiltonian systems with operator inference. Computer Methods in Applied Mechanics and Engineering 442:118042. https://doi.org/10.1016/j.cma.2025.118042](data-driven-reduced-order-models-for-port-hamiltonian-systems-with-operator-inference) -- [10.1016/j.cma.2025.118042](https://doi.org/10.1016/j.cma.2025.118042)
- [Polyuga RV, van der Schaft A (2010) Structure preserving model reduction of port-Hamiltonian systems by moment matching at infinity. Automatica 46(4):665–672. https://doi.org/10.1016/j.automatica.2010.01.018](structure-preserving-model-reduction-of-port-hamiltonian-systems-by-moment-matching-at-infinity) -- [10.1016/j.automatica.2010.01.018](https://doi.org/10.1016/j.automatica.2010.01.018)
- [Gugercin S, Polyuga RV, Beattie C, van der Schaft A (2012) Structure-preserving tangential interpolation for model reduction of port-Hamiltonian systems. Automatica 48(9):1963–1974. https://doi.org/10.1016/j.automatica.2012.05.052](structure-preserving-tangential-interpolation-for-model-reduction-of-port-hamiltonian-systems) -- [10.1016/j.automatica.2012.05.052](https://doi.org/10.1016/j.automatica.2012.05.052)
- [Chaturantabut S, Beattie C, Gugercin S (2016) Structure-Preserving Model Reduction for Nonlinear Port-Hamiltonian Systems. SIAM J Sci Comput 38(5):B837–B865. https://doi.org/10.1137/15m1055085](structure-preserving-model-reduction-for-nonlinear-port-hamiltonian-systems) -- [10.1137/15m1055085](https://doi.org/10.1137/15m1055085)
- [Huang Y, Jiang Y, Xu K (2020) Structure‐preserving model reduction of port‐Hamiltonian systems based on projection. Asian Journal of Control 23(4):1782–1791. https://doi.org/10.1002/asjc.2332](structure-preserving-model-reduction-of-port-hamiltonian-systems-based-on-projection) -- [10.1002/asjc.2332](https://doi.org/10.1002/asjc.2332)
- [Sato K (2018) Riemannian optimal model reduction of linear port-Hamiltonian systems. Automatica 93:428–434. https://doi.org/10.1016/j.automatica.2018.03.051](riemannian-optimal-model-reduction-of-linear-port-hamiltonian-systems) -- [10.1016/j.automatica.2018.03.051](https://doi.org/10.1016/j.automatica.2018.03.051)
- [Schwerdtner P, Voigt M (2023) SOBMOR: Structured Optimization-Based Model Order Reduction. SIAM J Sci Comput 45(2):A502–A529. https://doi.org/10.1137/20m1380235](sobmor-structured-optimization-based-model-order-reduction) -- [10.1137/20m1380235](https://doi.org/10.1137/20m1380235)
- [Sarkar A, Scherpen JMA (2023) Structure-preserving generalized balanced truncation for nonlinear port-Hamiltonian systems. Systems & Control Letters 174:105501. https://doi.org/10.1016/j.sysconle.2023.105501](structure-preserving-generalized-balanced-truncation-for-nonlinear-port-hamiltonian-systems) -- [10.1016/j.sysconle.2023.105501](https://doi.org/10.1016/j.sysconle.2023.105501)
- Peherstorfer B, Willcox K (2016) Data-driven operator inference for nonintrusive projection-based model reduction. Computer Methods in Applied Mechanics and Engineering 306:196–215. https://doi.org/10.1016/j.cma.2016.03.025 -- [10.1016/j.cma.2016.03.025](https://doi.org/10.1016/j.cma.2016.03.025)
- Kramer B, Peherstorfer B, Willcox KE (2024) Learning Nonlinear Reduced Models from Data with Operator Inference. Annu Rev Fluid Mech 56(1):521–548. https://doi.org/10.1146/annurev-fluid-121021-025220 -- [10.1146/annurev-fluid-121021-025220](https://doi.org/10.1146/annurev-fluid-121021-025220)
- Sawant N, Kramer B, Peherstorfer B (2023) Physics-informed regularization and structure preservation for learning stable reduced models from data with operator inference. Computer Methods in Applied Mechanics and Engineering 404:115836. https://doi.org/10.1016/j.cma.2022.115836 -- [10.1016/j.cma.2022.115836](https://doi.org/10.1016/j.cma.2022.115836)
- Sharma H, Wang Z, Kramer B (2022) Hamiltonian operator inference: Physics-preserving learning of reduced-order models for canonical Hamiltonian systems. Physica D: Nonlinear Phenomena 431:133122. https://doi.org/10.1016/j.physd.2021.133122 -- [10.1016/j.physd.2021.133122](https://doi.org/10.1016/j.physd.2021.133122)
- Padovan A, Vollmer B, Bodony DJ (2024) Data-Driven Model Reduction via Non-intrusive Optimization of Projection Operators and Reduced-Order Dynamics. SIAM J Appl Dyn Syst 23(4):3052–3076. https://doi.org/10.1137/24m1628414 -- [10.1137/24m1628414](https://doi.org/10.1137/24m1628414)
- [Rettberg J, Kneifl J, Herb J, Buchfink P, Fehr J, Haasdonk B (2025) Data-driven identification of latent port-Hamiltonian systems. Comput Sci Eng 2(1). https://doi.org/10.1007/s44207-025-00007-2](data-driven-identification-of-latent-port-hamiltonian-systems) -- [10.1007/s44207-025-00007-2](https://doi.org/10.1007/s44207-025-00007-2)
- Lou Y, Xiao D (2026) Quantum Reduced-Order Modeling via Variational Quantum SVD and Linear-Layer-Enhanced Quantum LSTM. SIAM J Sci Comput :S1–S27. https://doi.org/10.1137/26m1844852 -- [10.1137/26m1844852](https://doi.org/10.1137/26m1844852)
- Alduaij, Structure-prescribed neural Bayesian filtering for nonlinear dynamics. (2026)
- van der Schaft, (2017)
- Khalil, (2002)
- Sirovich L (1987) Turbulence and the dynamics of coherent structures. I. Coherent structures. Quart Appl Math 45(3):561–571. https://doi.org/10.1090/qam/910462 -- [10.1090/qam/910462](https://doi.org/10.1090/qam/910462)
- Willcox K, Peraire J (2002) Balanced Model Reduction via the Proper Orthogonal Decomposition. AIAA Journal 40(11):2323–2330. https://doi.org/10.2514/2.1570 -- [10.2514/2.1570](https://doi.org/10.2514/2.1570)
- Goulart PJ, Chen Y (2026) Clarabel: An interior-point solver for conic programs with quadratic objectives. Math Prog Comp 18(4):1279–1361. https://doi.org/10.1007/s12532-026-00320-7 -- [10.1007/s12532-026-00320-7](https://doi.org/10.1007/s12532-026-00320-7)
- Kundur, (1994)
- Sauer, (2017)
- Milano, (2010)
- Pai, (1989)
- Chiang, (2011)
- Beattie, Structure-preserving model reduction for nonlinear port-Hamiltonian systems. (2011)

