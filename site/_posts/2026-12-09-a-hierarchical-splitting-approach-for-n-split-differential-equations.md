---
title: "A hierarchical splitting approach for N-split differential equations"
date: 2026-12-09 00:00:00 +0100
permalink: a-hierarchical-splitting-approach-for-n-split-differential-equations
year: 2027
authors: Kevin Schäfers, Michael Günther
category: articles
tags:
  - 65l05, 65l20, 65p10, 65y20, dynamical systems, geometric numerical integration, multirate integration, splitting methods
---
 
## Authors
[Kevin Schäfers](authors/kevin-schafers), [Michael Günther](authors/michael-gunther)
 
## Abstract
We propose a hierarchical splitting approach that constructs splitting methods for \\(  \\)N\\(  \\) N -split differential equations by iteratively applying splitting methods for two-split systems along a splitting tree. Since assigning methods of order \\(  \\)p\\(  \\) p to all nodes of the tree yields a hierarchical splitting method of order \\(  \\)p\\(  \\) p , the order theory for two-split systems carries over to any number of partitions. We derive explicit formulas for the leading-order error terms, investigate self-adjointness, and show that state-of-the-art composition approaches are contained in the resulting class as special cases. Augmenting the approach with multiple time stepping yields a framework at the intersection of geometric numerical integration and multirate integration, for which we characterize the computational order of a multirate integrator and introduce a reweighting of the multirate factors that reduces computational overhead, but can lead to an order reduction when applied within composition techniques. We further discuss principles for designing splitting trees, with particular attention to separable Hamiltonian systems and port-Hamiltonian systems. Numerical experiments for both classes demonstrate that the hierarchical splitting approach yields efficient methods for \\(  \\)N\\(  \\) N -split systems. We find that the approach is particularly efficient when commutator-based splitting methods become available and the partitions evolve on distinct time scales.
 
## Keywords
65l05, 65l20, 65p10, 65y20, dynamical systems, geometric numerical integration, multirate integration, splitting methods
 
## Citation
- **Journal:** BIT Numerical Mathematics
- **Year:** 2027
- **Volume:** 67
- **Issue:** 1
- **Pages:** 2
- **Publisher:** Springer Science and Business Media LLC
- **DOI:** [10.1007/s10543-026-01170-4](https://doi.org/10.1007/s10543-026-01170-4)
 
## BibTeX
{% highlight bibtex %}
{% raw %}
@article{Sch_fers_2026,
  title={{A hierarchical splitting approach for N-split differential equations}},
  volume={67},
  ISSN={1572-9125},
  DOI={10.1007/s10543-026-01170-4},
  number={1},
  journal={BIT Numerical Mathematics},
  publisher={Springer Science and Business Media LLC},
  author={Schäfers, Kevin and Günther, Michael},
  year={2026}
}
{% endraw %}
{% endhighlight %}
 
[Download the bib file]({{ site.baseurl }}/assets/bib/a-hierarchical-splitting-approach-for-n-split-differential-equations.bib)
 
## References
- Ascher UM, Ruuth SJ, Spiteri RJ (1997) Implicit-explicit Runge-Kutta methods for time-dependent partial differential equations. Applied Numerical Mathematics 25(2–3):151–167. https://doi.org/10.1016/s0168-9274(97)00056-1 -- [10.1016/s0168-9274(97)00056-1](https://doi.org/10.1016/s0168-9274(97)00056-1)
- Hairer E (1981) Order conditions for numerical methods for partitioned ordinary differential equations. Numer Math 36(4):431–445. https://doi.org/10.1007/bf01395956 -- [10.1007/bf01395956](https://doi.org/10.1007/bf01395956)
- Cooper GJ, Sayfy A (1983) Additive Runge-Kutta methods for stiff ordinary differential equations. Math Comp 40(161):207–218. https://doi.org/10.1090/s0025-5718-1983-0679441-1 -- [10.1090/s0025-5718-1983-0679441-1](https://doi.org/10.1090/s0025-5718-1983-0679441-1)
- Kennedy CA, Carpenter MH (2003) Additive Runge–Kutta schemes for convection–diffusion–reaction equations. Applied Numerical Mathematics 44(1–2):139–181. https://doi.org/10.1016/s0168-9274(02)00138-1 -- [10.1016/s0168-9274(02)00138-1](https://doi.org/10.1016/s0168-9274(02)00138-1)
- Sandu A, Günther M (2015) A Generalized-Structure Approach to Additive Runge--Kutta Methods. SIAM J Numer Anal 53(1):17–42. https://doi.org/10.1137/130943224 -- [10.1137/130943224](https://doi.org/10.1137/130943224)
- McLachlan RI, Quispel GRW (2002) Splitting methods. Acta Numerica 11:341–434. https://doi.org/10.1017/s0962492902000053 -- [10.1017/s0962492902000053](https://doi.org/10.1017/s0962492902000053)
- Blanes S, Casas F, Murua A (2024) Splitting methods for differential equations. Acta Numerica 33:1–161. https://doi.org/10.1017/s0962492923000077 -- [10.1017/s0962492923000077](https://doi.org/10.1017/s0962492923000077)
- El Guennouni A, Verhoeven A, ter Maten EJW, Beelen TGJ (2006) Aspects of Multirate Time Integration Methods in Circuit Simulation Problems. Mathematics in Industry 579–584 -- [10.1007/3-540-28073-1_87](https://doi.org/10.1007/3-540-28073-1_87)
- Spiteri RJ, Wei S (2023) Fractional-step Runge–Kutta methods: Representation and linear stability analysis. Journal of Computational Physics 476:111900. https://doi.org/10.1016/j.jcp.2022.111900 -- [10.1016/j.jcp.2022.111900](https://doi.org/10.1016/j.jcp.2022.111900)
- Spiteri RJ, Tavassoli A, Wei S, Smolyakov A (2023) Beyond Strang: a Practical Assessment of Some Second-Order 3-Splitting Methods. Commun Appl Math Comput 7(1):95–114. https://doi.org/10.1007/s42967-023-00314-5 -- [10.1007/s42967-023-00314-5](https://doi.org/10.1007/s42967-023-00314-5)
- Spiteri RJ, Wei S (2026) An enumeration of second-order N-split operator-splitting methods. Journal of Computational Physics 566:115271. https://doi.org/10.1016/j.jcp.2026.115271 -- [10.1016/j.jcp.2026.115271](https://doi.org/10.1016/j.jcp.2026.115271)
- Trotter HF (1959) On the product of semi-groups of operators. Proc Amer Math Soc 10(4):545–551. https://doi.org/10.1090/s0002-9939-1959-0108732-6 -- [10.2307/2033649](https://doi.org/10.2307/2033649)
- Strang G (1968) On the Construction and Comparison of Difference Schemes. SIAM J Numer Anal 5(3):506–517. https://doi.org/10.1137/0705041 -- [10.1137/0705041](https://doi.org/10.1137/0705041)
- McLachlan RI (1995) On the Numerical Integration of Ordinary Differential Equations by Symmetric Composition Methods. SIAM J Sci Comput 16(1):151–168. https://doi.org/10.1137/0916010 -- [10.1137/0916010](https://doi.org/10.1137/0916010)
- Omelyan IP, Mryglod IM, Folk R (2003) Symplectic analytically integrable decomposition algorithms: classification, derivation, and application to molecular dynamics, quantum and celestial mechanics simulations. Computer Physics Communications 151(3):272–314. https://doi.org/10.1016/s0010-4655(02)00754-3 -- [10.1016/s0010-4655(02)00754-3](https://doi.org/10.1016/s0010-4655(02)00754-3)
- (2006) Geometric Numerical Integration. Springer-Verlag -- [10.1007/3-540-30666-8](https://doi.org/10.1007/3-540-30666-8)
- Araújo AL, Murua A, Sanz-Serna JM (1997) Symplectic Methods Based on Decompositions. SIAM J Numer Anal 34(5):1926–1947. https://doi.org/10.1137/s0036142995292128 -- [10.1137/s0036142995292128](https://doi.org/10.1137/s0036142995292128)
- Tuckerman M, Berne BJ, Martyna GJ (1992) Reversible multiple time scale molecular dynamics. The Journal of Chemical Physics 97(3):1990–2001. https://doi.org/10.1063/1.463137 -- [10.1063/1.463137](https://doi.org/10.1063/1.463137)
- Sexton JC, Weingarten DH (1992) Hamiltonian evolution for the hybrid Monte Carlo algorithm. Nuclear Physics B 380(3):665–677. https://doi.org/10.1016/0550-3213(92)90263-b -- [10.1016/0550-3213(92)90263-b](https://doi.org/10.1016/0550-3213(92)90263-b)
- Urbach C, Jansen K, Shindler A, Wenger U (2006) HMC algorithm with multiple time scale integration and mass preconditioning. Computer Physics Communications 174(2):87–98. https://doi.org/10.1016/j.cpc.2005.08.006 -- [10.1016/j.cpc.2005.08.006](https://doi.org/10.1016/j.cpc.2005.08.006)
- Schäfers, K., Günther, M., Sandu, A.: Symplectic multirate generalized additive Runge-Kutta methods for Hamiltonian systems, (2023). arXiv:org/abs/2306.04389
- Ober-Blöbaum S, Wenger T, Gail T, Leyendecker S (2026) Variational multirate integrators. IMA Journal of Numerical Analysis. https://doi.org/10.1093/imanum/drag019 -- [10.1093/imanum/drag019](https://doi.org/10.1093/imanum/drag019)
- Auzinger W, Koch O, Thalhammer M (2014) Defect-based local error estimators for high-order splitting methods involving three linear operators. Numer Algor 70(1):61–91. https://doi.org/10.1007/s11075-014-9935-8 -- [10.1007/s11075-014-9935-8](https://doi.org/10.1007/s11075-014-9935-8)
- Auzinger W, Hofstätter H, Ketcheson D, Koch O (2016) Practical splitting methods for the adaptive integration of nonlinear evolution equations. Part I: Construction of optimized schemes and pairs of schemes. Bit Numer Math 57(1):55–74. https://doi.org/10.1007/s10543-016-0626-9 -- [10.1007/s10543-016-0626-9](https://doi.org/10.1007/s10543-016-0626-9)
- Wisdom J, Holman M, Touma J (1996) Symplectic correctors. Integration Algorithms and Classical Mechanics 217–244 -- [10.1090/fic/010/14](https://doi.org/10.1090/fic/010/14)
- López-Marcos MA, Sanz-Serna JM, Skeel RD (1997) Explicit Symplectic Integrators Using Hessian--Vector Products. SIAM J Sci Comput 18(1):223–238. https://doi.org/10.1137/s1064827595288085 -- [10.1137/s1064827595288085](https://doi.org/10.1137/s1064827595288085)
- Schäfers K, Finkenrath J, Günther M, Knechtli F (2025) Hessian-free force-gradient integrators. Computer Physics Communications 309:109478. https://doi.org/10.1016/j.cpc.2024.109478 -- [10.1016/j.cpc.2024.109478](https://doi.org/10.1016/j.cpc.2024.109478)
- [Mönch M, Marheineke N (2025) Commutator-based operator splitting for linear port-Hamiltonian systems. Applied Numerical Mathematics 210:25–38. https://doi.org/10.1016/j.apnum.2024.12.007](commutator-based-operator-splitting-for-linear-port-hamiltonian-systems) -- [10.1016/j.apnum.2024.12.007](https://doi.org/10.1016/j.apnum.2024.12.007)
- Biesiadecki JJ, Skeel RD (1993) Dangers of Multiple Time Step Methods. Journal of Computational Physics 109(2):318–328. https://doi.org/10.1006/jcph.1993.1220 -- [10.1006/jcph.1993.1220](https://doi.org/10.1006/jcph.1993.1220)
- Shcherbakov D, Ehrhardt M, Finkenrath J, Günther M, Knechtli F, Peardon M (2018) Adapted Nested Force-Gradient Integrators: The Schwinger Model Case. Communications in Computational Physics 21(4):1141–1153. https://doi.org/10.4208/cicp.oa-2016-0048 -- [10.4208/cicp.oa-2016-0048](https://doi.org/10.4208/cicp.oa-2016-0048)
- Butcher JC (1998) Order and effective order. Applied Numerical Mathematics 28(2–4):179–191. https://doi.org/10.1016/s0168-9274(98)00043-9 -- [10.1016/s0168-9274(98)00043-9](https://doi.org/10.1016/s0168-9274(98)00043-9)
- Blanes S, Casas F, Murua A (2006) Composition Methods for Differential Equations with Processing. SIAM J Sci Comput 27(6):1817–1843. https://doi.org/10.1137/030601223 -- [10.1137/030601223](https://doi.org/10.1137/030601223)
- Yoshida H (1990) Construction of higher order symplectic integrators. Physics Letters A 150(5–7):262–268. https://doi.org/10.1016/0375-9601(90)90092-3 -- [10.1016/0375-9601(90)90092-3](https://doi.org/10.1016/0375-9601(90)90092-3)
- McLachlan RI (2022) Tuning Symplectic Integrators is Easy and Worthwhile. Communications in Computational Physics 31(3):987–996. https://doi.org/10.4208/cicp.oa-2021-0154 -- [10.4208/cicp.oa-2021-0154](https://doi.org/10.4208/cicp.oa-2021-0154)
- Chin SA (1997) Symplectic integrators from composite operator factorizations. Physics Letters A 226(6):344–348. https://doi.org/10.1016/s0375-9601(97)00003-0 -- [10.1016/s0375-9601(97)00003-0](https://doi.org/10.1016/s0375-9601(97)00003-0)
- Blanes S, Casas F, González C, Thalhammer M (2023) Efficient Splitting Methods Based on Modified Potentials: Numerical Integration of Linear Parabolic Problems and Imaginary Time Propagation of the Schrödinger Equation. Communications in Computational Physics 33(4):937–961. https://doi.org/10.4208/cicp.oa-2022-0247 -- [10.4208/cicp.oa-2022-0247](https://doi.org/10.4208/cicp.oa-2022-0247)
- [Mönch M, Marheineke N (2026) Energy‐Associated Splitting Schemes for Closed Nonlinear Port‐Hamiltonian Systems. Proc Appl Math and Mech 26(2). https://doi.org/10.1002/pamm.70116](energy-associated-splitting-schemes-for-closed-nonlinear-port-hamiltonian-systems) -- [10.1002/pamm.70116](https://doi.org/10.1002/pamm.70116)
- [van der Schaft A, Jeltsema D (2014) Port-Hamiltonian Systems Theory: An Introductory Overview. Foundations and Trends® in Systems and Control 1(2–3):173–378. https://doi.org/10.1561/2600000002](port-hamiltonian-systems-theory-an-introductory-overview) -- [10.1561/2600000002](https://doi.org/10.1561/2600000002)
- Mönch, M., Marheineke, N., Bartel, A., Schäfers, K., Günther, M.: Energy-consistent splitting and decomposition approaches for coupled port-Hamiltonian ODEs, (2026). arXiv:abs/2609.04884
- [Kinon PL, Morandin R, Schulze P (2026) Discrete gradient methods for port-Hamiltonian differential-algebraic equations. Applied Numerical Mathematics 223:45–75. https://doi.org/10.1016/j.apnum.2025.12.006](discrete-gradient-methods-for-port-hamiltonian-differential-algebraic-equations) -- [10.1016/j.apnum.2025.12.006](https://doi.org/10.1016/j.apnum.2025.12.006)
- Karsai A, Schulze P (2026) A discrete gradient scheme for preserving QSR-dissipativity. Math commun (Osijek, Online) 31(2):305–320. https://doi.org/10.64785/mc.31.2.9 -- [10.64785/mc.31.2.9](https://doi.org/10.64785/mc.31.2.9)
- Lautwein, L., Marheineke, N., Myhr, H.N., Schäfers, K.: Fourth-order energy-consistent average vector field discrete gradient methods for dissipative Hamiltonian systems, (2026). arXiv:abs/2609.24692
- [Egger H, Habrich O, Shashkov V (2020) On the Energy Stable Approximation of Hamiltonian and Gradient Systems. Computational Methods in Applied Mathematics 21(2):335–349. https://doi.org/10.1515/cmam-2020-0025](on-the-energy-stable-approximation-of-hamiltonian-and-gradient-systems) -- [10.1515/cmam-2020-0025](https://doi.org/10.1515/cmam-2020-0025)
- [Giesselmann J, Karsai A, Tscherpel T (2025) Energy-consistent Petrov–Galerkin time discretization of port-Hamiltonian systems. The SMAI Journal of computational mathematics 11:335–367. https://doi.org/10.5802/smai-jcm.127](energy-consistent-petrov-galerkin-time-discretization-of-port-hamiltonian-systems) -- [10.5802/smai-jcm.127](https://doi.org/10.5802/smai-jcm.127)
- [Ehrhardt M, Günther M, Ševčovič D (2026) Structure-preserving coupling and decoupling of port-Hamiltonian systems. Applied Mathematics Letters 177:109894. https://doi.org/10.1016/j.aml.2026.109894](structure-preserving-coupling-and-decoupling-of-port-hamiltonian-systems) -- [10.1016/j.aml.2026.109894](https://doi.org/10.1016/j.aml.2026.109894)
- Galgani L, Giorgilli A, Martinoli A, Vanzini S (1992) On the problem of energy equipartition for large systems of the Fermi-Pasta-Ulam type: analytical and numerical estimates. Physica D: Nonlinear Phenomena 59(4):334–348. https://doi.org/10.1016/0167-2789(92)90074-w -- [10.1016/0167-2789(92)90074-w](https://doi.org/10.1016/0167-2789(92)90074-w)
- [Bartel A, Günther M, Jacob B, Reis T (2023) Operator splitting based dynamic iteration for linear differential-algebraic port-Hamiltonian systems. Numer Math 155(1–2):1–34. https://doi.org/10.1007/s00211-023-01369-5](operator-splitting-based-dynamic-iteration-for-linear-differential-algebraic-port-hamiltonian-systems) -- [10.1007/s00211-023-01369-5](https://doi.org/10.1007/s00211-023-01369-5)
- Blanes S, Casas F (2005) On the necessity of negative coefficients for operator splitting schemes of order higher than two. Applied Numerical Mathematics 54(1):23–37. https://doi.org/10.1016/j.apnum.2004.10.005 -- [10.1016/j.apnum.2004.10.005](https://doi.org/10.1016/j.apnum.2004.10.005)
- Blanes S, Casas F, Murua A (2007) On the Linear Stability of Splitting Methods. Found Comput Math 8(3):357–393. https://doi.org/10.1007/s10208-007-9007-8 -- [10.1007/s10208-007-9007-8](https://doi.org/10.1007/s10208-007-9007-8)
- Schäfers K, Finkenrath J, Günther M, Knechtli F (2026) Numerical stability of force-gradient integrators and their Hessian-free variants in lattice QCD simulations. Computer Physics Communications 321:110034. https://doi.org/10.1016/j.cpc.2026.110034 -- [10.1016/j.cpc.2026.110034](https://doi.org/10.1016/j.cpc.2026.110034)
- [Bartel A, Diab M, Frommer A, Günther M, Marheineke N (2025) Splitting techniques for DAEs with port-Hamiltonian applications. Applied Numerical Mathematics 214:28–53. https://doi.org/10.1016/j.apnum.2025.03.004](splitting-techniques-for-daes-with-port-hamiltonian-applications) -- [10.1016/j.apnum.2025.03.004](https://doi.org/10.1016/j.apnum.2025.03.004)
- Foster JM, dos Reis G, Strange C (2024) High Order Splitting Methods for SDEs Satisfying a Commutativity Condition. SIAM J Numer Anal 62(1):500–532. https://doi.org/10.1137/23m155147x -- [10.1137/23m155147x](https://doi.org/10.1137/23m155147x)
- Castella F, Chartier P, Descombes S, Vilmart G (2009) Splitting methods with complex times for parabolic equations. Bit Numer Math 49(3):487–508. https://doi.org/10.1007/s10543-009-0235-y -- [10.1007/s10543-009-0235-y](https://doi.org/10.1007/s10543-009-0235-y)
- Hansen E, Ostermann A (2009) High order splitting methods for analytic semigroups exist. Bit Numer Math 49(3):527–542. https://doi.org/10.1007/s10543-009-0236-x -- [10.1007/s10543-009-0236-x](https://doi.org/10.1007/s10543-009-0236-x)
- Blanes S, Casas F, González C, Thalhammer M (2025) Splitting Methods with Complex Coefficients for Linear and Nonlinear Evolution Equations. Recent Progress on Numerical Analysis for Nonlinear Dispersive Equations 81–110 -- [10.1142/9789819816620_0003](https://doi.org/10.1142/9789819816620_0003)
- Blanes S, Moan PC (2002) Practical symplectic partitioned Runge–Kutta and Runge–Kutta–Nyström methods. Journal of Computational and Applied Mathematics 142(2):313–330. https://doi.org/10.1016/s0377-0427(01)00492-7 -- [10.1016/s0377-0427(01)00492-7](https://doi.org/10.1016/s0377-0427(01)00492-7)

