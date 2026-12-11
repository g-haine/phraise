---
title: "Learning Informed Passivity‐Based Control for Path‐Tracking of Autonomous Vehicles"
date: 2026-11-26 00:00:00 +0100
permalink: learning-informed-passivity-based-control-for-path-tracking-of-autonomous-vehicles
year: 2026
authors: Chengxing Lv, Hongzu Xu, Jian Chen, Haisheng Yu
category: articles
---
 
## Authors
[Chengxing Lv](authors/chengxing-lv), [Hongzu Xu](authors/hongzu-xu), [Jian Chen](authors/jian-chen), [Haisheng Yu](authors/haisheng-yu)
 
## Abstract
This article presents a learning informed passivity based control strategy wherein vehicle dynamics are modeled using a port‐Hamiltonian (pH) framework augmented by a neural network‐based compensatory mechanism for lateral stability control of autonomous driving systems. A passivity‐based control methodology is employed to establish the pH structure, thereby transforming the path‐tracking error dynamics into a pH system. To guarantee asymptotic stability, energy‐shaping techniques are applied, which systematically describe the vehicle's lateral dynamics through the lens of path‐tracking errors. For compensation, a recurrent high‐order neural network (RHONN) is proposed to approximate unmodeled vehicle dynamics. RHONN extends traditional recurrent neural networks (RNNs) by integrating high‐order polynomial interactions derived from neuron states, enhancing its capacity to capture nonlinear system behavior. By leveraging trajectory curvature data and real‐time lateral deviations, an optimization solver instantaneously computes the feedforward steering angle. A tunable parameter dynamically balances the contributions of the pH controller and RHONN compensation, minimizing tracking errors through adaptive weighting of their respective outputs. The proposed framework is validated via co‐simulations in MATLAB/Simulink and CarSim. Results demonstrate the robustness and efficacy of the control strategy under varying operational conditions.
 
## Citation
- **Journal:** Asian Journal of Control
- **Year:** 2026
- **Volume:** 
- **Issue:** 
- **Pages:** asjc.70281
- **Publisher:** Wiley
- **DOI:** [10.1002/asjc.70281](https://doi.org/10.1002/asjc.70281)
 
## BibTeX
{% highlight bibtex %}
{% raw %}
@article{Lv_2026,
  title={{Learning Informed Passivity‐Based Control for Path‐Tracking of Autonomous Vehicles}},
  ISSN={1934-6093},
  DOI={10.1002/asjc.70281},
  journal={Asian Journal of Control},
  publisher={Wiley},
  author={Lv, Chengxing and Xu, Hongzu and Chen, Jian and Yu, Haisheng},
  year={2026}
}
{% endraw %}
{% endhighlight %}
 
[Download the bib file]({{ site.baseurl }}/assets/bib/learning-informed-passivity-based-control-for-path-tracking-of-autonomous-vehicles.bib)
 
## References
- Chen H, Lv C (2023) Online Learning-Informed Feedforward-Feedback Controller Synthesis for Path Tracking of Autonomous Vehicles. IEEE Trans Intell Veh 8(4):2759–2769. https://doi.org/10.1109/tiv.2022.3232804 -- [10.1109/tiv.2022.3232804](https://doi.org/10.1109/tiv.2022.3232804)
- Wang H, Liu B, Ping X, An Q (2019) Path Tracking Control for Autonomous Vehicles Based on an Improved MPC. IEEE Access 7:161064–161073. https://doi.org/10.1109/access.2019.2944894 -- [10.1109/access.2019.2944894](https://doi.org/10.1109/access.2019.2944894)
- Lu L., 2023 7th CAA International Conference on Vehicular Control and Intelligence (CVCI) (2023)
- Wang F-Y, Zheng N, Li L, Xin J, Wang X, Xu L, Tian B, Wu G, Zhang Z, Wang C, Chen L (2021) China’s 12-Year Quest of Autonomous Vehicular Intelligence: The Intelligent Vehicles Future Challenge Program. IEEE Intell Transport Syst Mag 13(2):6–19. https://doi.org/10.1109/mits.2021.3058623 -- [10.1109/mits.2021.3058623](https://doi.org/10.1109/mits.2021.3058623)
- [10.1007/s12541‐010‐0083‐3](https://doi.org/10.1007/s12541‐010‐0083‐3)
- Wang J, Zhang G, Wang R, Schnelle SC, Wang J (2017) A Gain-Scheduling Driver Assistance Trajectory-Following Algorithm Considering Different Driver Steering Characteristics. IEEE Trans Intell Transport Syst 18(5):1097–1108. https://doi.org/10.1109/tits.2016.2598792 -- [10.1109/tits.2016.2598792](https://doi.org/10.1109/tits.2016.2598792)
- [Ma Y, He L, Song T, Wang D (2023) Adaptive Path-Tracking Control With Passivity-Based Observer by Port-Hamiltonian Model for Autonomous Vehicles. IEEE Trans Intell Veh 8(8):4120–4130. https://doi.org/10.1109/tiv.2023.3290556](adaptive-path-tracking-control-with-passivity-based-observer-by-port-hamiltonian-model-for-autonomous-vehicles) -- [10.1109/tiv.2023.3290556](https://doi.org/10.1109/tiv.2023.3290556)
- Cao W, Wu Y, Zhou E, Li J, Liu J (2019) Reliable Integrated ASC and DYC Control of All-Wheel-Independent-Drive Electric Vehicles Over CAN Using a Co-Design Methodology. IEEE Access 7:6047–6059. https://doi.org/10.1109/access.2018.2886994 -- [10.1109/access.2018.2886994](https://doi.org/10.1109/access.2018.2886994)
- Güvenç L, Aksun‐Güvenç B, Zhu S, Gelbal ŞY (2021) Autonomous Road Vehicle Path Planning and Tracking Control -- [10.1002/9781119747970](https://doi.org/10.1002/9781119747970)
- Liu B, Wang Z, Guo H, Zhang G (2024) Improved Model Predictive Control Path Tracking Approach Based on Online Updated Algorithm with Fuzzy Control and Variable Prediction Time Domain for Autonomous Vehicles. WEVJ 15(6):257. https://doi.org/10.3390/wevj15060257 -- [10.3390/wevj15060257](https://doi.org/10.3390/wevj15060257)
- [10.1007/s11071‐025‐11036‐z](https://doi.org/10.1007/s11071‐025‐11036‐z)
- Fekih A, Seelem S (2014) Effective fault-tolerant control paradigm for path tracking in autonomous vehicles. Systems Science & Control Engineering 3(1):177–188. https://doi.org/10.1080/21642583.2014.1002138 -- [10.1080/21642583.2014.1002138](https://doi.org/10.1080/21642583.2014.1002138)
- [10.1007/s12555‐022‐0337‐8](https://doi.org/10.1007/s12555‐022‐0337‐8)
- Wang Z, Chen L, Cai Y, Sun X, Wang H (2023) Adaptive coordinated control strategy for autonomous vehicles based on four-wheel steering. Proceedings of the Institution of Mechanical Engineers, Part D: Journal of Automobile Engineering 239(2–3):548–563. https://doi.org/10.1177/09544070231213755 -- [10.1177/09544070231213755](https://doi.org/10.1177/09544070231213755)
- Liang J, Tian Q, Feng J, Pi D, Yin G (2024) A Polytopic Model-Based Robust Predictive Control Scheme for Path Tracking of Autonomous Vehicles. IEEE Trans Intell Veh 9(2):3928–3939. https://doi.org/10.1109/tiv.2023.3340668 -- [10.1109/tiv.2023.3340668](https://doi.org/10.1109/tiv.2023.3340668)
- [10.1109/tvt.2024.3416317](https://doi.org/10.1109/tvt.2024.3416317)
- Ornelas-Tellez F, Rico-Melgoza JJ, Villafuerte AE, Zavala-Mendoza FJ (2019) Neural Networks: A Methodology for Modeling and Control Design of Dynamical Systems. Artificial Neural Networks for Engineering Applications 21–38 -- [10.1016/b978-0-12-818247-5.00012-5](https://doi.org/10.1016/b978-0-12-818247-5.00012-5)
- Chen J, Xu Y, Zheng Z (2024) Neural Network and Extended State Observer-Based Model Predictive Control for Smooth Braking at Preset Points in Autonomous Vehicles. Drones 8(6):273. https://doi.org/10.3390/drones8060273 -- [10.3390/drones8060273](https://doi.org/10.3390/drones8060273)
- Zong G, Wang Y, Niu B, Su S-F, Shi K (2025) Event-Triggered Adaptive NN Tracking Control for Nonlinear Systems With Asymmetric Time-Varying Output Constraints and Application to an AUVs. IEEE Trans Veh Technol 74(1):413–424. https://doi.org/10.1109/tvt.2024.3461669 -- [10.1109/tvt.2024.3461669](https://doi.org/10.1109/tvt.2024.3461669)
- Huang Z, Chen M, Shi P, Shen H (2025) Adaptive Neural Network Control for Fixed-Wing UAV With Disturbance Observer Under Switching Disturbance. IEEE Trans Neural Netw Learning Syst 36(6):11520–11533. https://doi.org/10.1109/tnnls.2024.3477745 -- [10.1109/tnnls.2024.3477745](https://doi.org/10.1109/tnnls.2024.3477745)
- Chen H, Zhang J, Lv C (2022) RHONN Modelling-Enabled Nonlinear Predictive Control for Lateral Dynamics Stabilization of an In-Wheel Motor Driven Vehicle. IEEE Trans Veh Technol 71(8):8296–8308. https://doi.org/10.1109/tvt.2022.3172870 -- [10.1109/tvt.2022.3172870](https://doi.org/10.1109/tvt.2022.3172870)
- Liufu Y, Jin L, Shang M, Wang X, Wang F-Y (2024) ACP-Incorporated Perturbation-Resistant Neural Dynamics Controller for Autonomous Vehicles. IEEE Trans Intell Veh 9(4):4675–4686. https://doi.org/10.1109/tiv.2023.3348632 -- [10.1109/tiv.2023.3348632](https://doi.org/10.1109/tiv.2023.3348632)
- Kosmatopoulos EB, Polycarpou MM, Christodoulou MA, Ioannou PA (1995) High-order neural network structures for identification of dynamical systems. IEEE Trans Neural Netw 6(2):422–431. https://doi.org/10.1109/72.363477 -- [10.1109/72.363477](https://doi.org/10.1109/72.363477)
- [10.1088/1751‐8121/ad5d2f](https://doi.org/10.1088/1751‐8121/ad5d2f)
- Srinivas KN, Behera L (2008) Swing-up control strategies for a reaction wheel pendulum. International Journal of Systems Science 39(12):1165–1177. https://doi.org/10.1080/00207720802095137 -- [10.1080/00207720802095137](https://doi.org/10.1080/00207720802095137)
- Rajamani R., Vehicle Dynamics and Control (2011)
- Chen Y., Adaptive Energy‐Efficient Control Allocation for Planar Motion Control of Over‐Actuated Electric Ground Vehicles. IEEE Transactions on Control Systems Technology (2013)
- [Ortega R, van der Schaft A, Castanos F, Astolfi A (2008) Control by Interconnection and Standard Passivity-Based Control of Port-Hamiltonian Systems. IEEE Trans Automat Contr 53(11):2527–2542. https://doi.org/10.1109/tac.2008.2006930](control-by-interconnection-and-standard-passivity-based-control-of-port-hamiltonian-systems) -- [10.1109/tac.2008.2006930](https://doi.org/10.1109/tac.2008.2006930)
- [Ma Y, Chen J, Wang J, Xu Y, Wang Y (2022) Path-Tracking Considering Yaw Stability With Passivity-Based Control for Autonomous Vehicles. IEEE Trans Intell Transport Syst 23(7):8736–8746. https://doi.org/10.1109/tits.2021.3085713](path-tracking-considering-yaw-stability-with-passivity-based-control-for-autonomous-vehicles) -- [10.1109/tits.2021.3085713](https://doi.org/10.1109/tits.2021.3085713)
- [10.3166/ejc.10.432‐450](https://doi.org/10.3166/ejc.10.432‐450)
- LaSalle J (1960) Some Extensions of Liapunov’s Second Method. IRE Trans Circuit Theory 7(4):520–527. https://doi.org/10.1109/tct.1960.1086720 -- [10.1109/tct.1960.1086720](https://doi.org/10.1109/tct.1960.1086720)
- Chen H, Lou S, Lv C (2023) Hybrid physics-data-driven online modelling: Framework, methodology and application to electric vehicles. Mechanical Systems and Signal Processing 185:109791. https://doi.org/10.1016/j.ymssp.2022.109791 -- [10.1016/j.ymssp.2022.109791](https://doi.org/10.1016/j.ymssp.2022.109791)
- Simon D (2006) Optimal State Estimation -- [10.1002/0470045345](https://doi.org/10.1002/0470045345)
- Ibaraki S, Suryanarayanan S, Tomizuka M (2005) Design of Luenberger State Observers Using Fixed-Structure\\(cal H_infty\\)Optimization and its Application to Fault Detection in Lane-Keeping Control of Automated Vehicles. IEEE/ASME Trans Mechatron 10(1):34–42. https://doi.org/10.1109/tmech.2004.842243 -- [10.1109/tmech.2004.842243](https://doi.org/10.1109/tmech.2004.842243)

