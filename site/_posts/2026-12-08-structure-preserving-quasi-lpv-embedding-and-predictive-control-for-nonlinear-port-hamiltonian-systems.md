---
title: "Structure‐Preserving Quasi‐LPV Embedding and Predictive Control for Nonlinear Port‐Hamiltonian Systems"
date: 2026-12-08 00:00:00 +0100
permalink: structure-preserving-quasi-lpv-embedding-and-predictive-control-for-nonlinear-port-hamiltonian-systems
year: 2026
authors: Nikhil Pagar, Atul Kelkar, Javad Mohammadpour Velni
category: articles
---
 
## Authors
[Nikhil Pagar](authors/nikhil-pagar), [Atul Kelkar](authors/atul-kelkar), [Javad Mohammadpour Velni](authors/javad-mohammadpour-velni)
 
## Abstract
This paper proposes a structure‐preserving route from nonlinear port‐Hamiltonian (pH) models to computationally tractable constrained predictive control. We first derive a quasi‐linear parameter‐varying (qLPV) embedding for a class of nonlinear pH systems by isolating the dominant nonlinearities into a low‐dimensional set of state‐dependent coefficients, while retaining the power‐conserving interconnection structure; the resulting state update is affine in the state and input with parameter‐dependent matrices scheduled by a parameter map computed from measurable outputs. Building on this representation, we formulate a qLPV model predictive control (qLPV‐MPC) problem using a lifted prediction model with a frozen scheduling sequence and implement an iterative scheduling‐update strategy based on predicted trajectories to account for the state dependence of the scheduling parameters. The efficacy of the proposed approach is demonstrated in simulations using a DC microgrid example, where constant power load nonlinearities are captured through state‐dependent dissipation terms, and the proposed qLPV‐MPC achieves constrained voltage regulation while producing trajectories that remain consistent with the underlying pH energy interpretation.
 
## Citation
- **Journal:** ASME Letters in Dynamic Systems and Control
- **Year:** 2026
- **Volume:** 
- **Issue:** 
- **Pages:** e70017
- **Publisher:** Wiley
- **DOI:** [10.1002/alds.70017](https://doi.org/10.1002/alds.70017)
 
## BibTeX
{% highlight bibtex %}
{% raw %}
@article{Pagar_2026,
  title={{Structure‐Preserving Quasi‐LPV Embedding and Predictive Control for Nonlinear Port‐Hamiltonian Systems}},
  ISSN={2689-6125},
  DOI={10.1002/alds.70017},
  journal={ASME Letters in Dynamic Systems and Control},
  publisher={Wiley},
  author={Pagar, Nikhil and Kelkar, Atul and Mohammadpour Velni, Javad},
  year={2026}
}
{% endraw %}
{% endhighlight %}
 
[Download the bib file]({{ site.baseurl }}/assets/bib/structure-preserving-quasi-lpv-embedding-and-predictive-control-for-nonlinear-port-hamiltonian-systems.bib)
 
## References
- [Cardoso-Ribeiro FL, Haine G, Le Gorrec Y, Matignon D, Ramirez H (2024) Port-Hamiltonian formulations for the modeling, simulation and control of fluids. Computers & Fluids 283:106407. https://doi.org/10.1016/j.compfluid.2024.106407](port-hamiltonian-formulations-for-the-modeling-simulation-and-control-of-fluids) -- [10.1016/j.compfluid.2024.106407](https://doi.org/10.1016/j.compfluid.2024.106407)
- [Gugercin S, Polyuga RV, Beattie C, van der Schaft A (2012) Structure-preserving tangential interpolation for model reduction of port-Hamiltonian systems. Automatica 48(9):1963–1974. https://doi.org/10.1016/j.automatica.2012.05.052](structure-preserving-tangential-interpolation-for-model-reduction-of-port-hamiltonian-systems) -- [10.1016/j.automatica.2012.05.052](https://doi.org/10.1016/j.automatica.2012.05.052)
- [Cervera J, van der Schaft AJ, Baños A (2007) Interconnection of port-Hamiltonian systems and composition of Dirac structures. Automatica 43(2):212–225. https://doi.org/10.1016/j.automatica.2006.08.014](interconnection-of-port-hamiltonian-systems-and-composition-of-dirac-structures) -- [10.1016/j.automatica.2006.08.014](https://doi.org/10.1016/j.automatica.2006.08.014)
- [Moreschini A, Mattioni M, Monaco S, Normand-Cyrot D (2021) Stabilization of Discrete Port-Hamiltonian Dynamics via Interconnection and Damping Assignment. IEEE Control Syst Lett 5(1):103–108. https://doi.org/10.1109/lcsys.2020.3000705](stabilization-of-discrete-port-hamiltonian-dynamics-via-interconnection-and-damping-assignment) -- [10.1109/lcsys.2020.3000705](https://doi.org/10.1109/lcsys.2020.3000705)
- Allgöwer F., Nonlinear Model Predictive Control (2012)
- Mohammadpour J, Scherer CW (eds) (2012) Control of Linear Parameter Varying Systems with Applications. Springer US -- [10.1007/978-1-4614-1833-7](https://doi.org/10.1007/978-1-4614-1833-7)
- Morato MM, Normey-Rico JE, Sename O (2019) Novel qLPV MPC Design with Least-Squares Scheduling Prediction. IFAC-PapersOnLine 52(28):158–163. https://doi.org/10.1016/j.ifacol.2019.12.366 -- [10.1016/j.ifacol.2019.12.366](https://doi.org/10.1016/j.ifacol.2019.12.366)
- Rieck L, Herrmann B, Thielecke F, Werner H (2023) Efficient Quasi-Linear Model Predictive Control of a Flexible Aircraft Based on Laguerre Functions. 2023 American Control Conference (ACC) 2855–2860 -- [10.23919/acc55779.2023.10156329](https://doi.org/10.23919/acc55779.2023.10156329)
- Shi Y, Zhang Z, Chen X, Xie L, Liu X, Su H (2023) Data-Driven model identification and efficient MPC via quasi-linear parameter varying representation for ORC waste heat recovery system. Energy 271:126959. https://doi.org/10.1016/j.energy.2023.126959 -- [10.1016/j.energy.2023.126959](https://doi.org/10.1016/j.energy.2023.126959)
- Pagar N, Kelkar A, Mohammadpour Velni J (2026) Physics-informed learning and control of ionic polymer-metal composite-actuated flexible structure. Engineering Applications of Artificial Intelligence 164:113319. https://doi.org/10.1016/j.engappai.2025.113319 -- [10.1016/j.engappai.2025.113319](https://doi.org/10.1016/j.engappai.2025.113319)
- Cisneros PSG, Voss S, Werner H (2016) Efficient Nonlinear Model Predictive Control via quasi-LPV representation. 2016 IEEE 55th Conference on Decision and Control (CDC) 3216–3221 -- [10.1109/cdc.2016.7798752](https://doi.org/10.1109/cdc.2016.7798752)

