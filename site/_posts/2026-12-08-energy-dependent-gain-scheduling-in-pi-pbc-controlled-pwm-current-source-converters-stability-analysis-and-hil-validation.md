---
title: "Energy‐Dependent Gain Scheduling in PI‐PBC Controlled PWM Current‐Source Converters: Stability Analysis and HIL Validation"
date: 2026-12-08 00:00:00 +0100
permalink: energy-dependent-gain-scheduling-in-pi-pbc-controlled-pwm-current-source-converters-stability-analysis-and-hil-validation
year: 2026
authors: Angélica Mercedes Nivia Vargas, Nelson Leonardo Diaz Aldana, Walter Gil‐González, Oscar Danilo Montoya, Carlos R. Baier
category: articles
---
 
## Authors
[Angélica Mercedes Nivia Vargas](authors/angelica-mercedes-nivia-vargas), [Nelson Leonardo Diaz Aldana](authors/nelson-leonardo-diaz-aldana), [Walter Gil‐González](authors/walter-julian-gil-gonzalez), [Oscar Danilo Montoya](authors/oscar-danilo-montoya), [Carlos R. Baier](authors/carlos-r-baier)
 
## Abstract
This paper presents a stability, and performance analysis of a PI‐PBC strategy incorporating gain scheduling, as applied to a PWM‐CSC. Unlike conventional approaches that rely on fixed controller gains, the proposed control introduces state‐dependent gain scaling laws that adapt the control effort according to the converter operating condition and energy level, with the objective of improving damping characteristics and harmonic performance under varying load conditions. First, an averaged port‐Hamiltonian model of the PWM‐CSC is derived to highlight the intrinsic energy exchange between the magnetic and electric subsystems. Based on this representation, a PI‐PBC law is formulated using an incremental energy‐shaping framework. Lyapunov‐based analysis proves the global asymptotic stability of the closed‐loop system, and a small‐signal model is developed around a periodic trajectory to characterise the influence of the gain scheduling laws on the local damping behaviour. Several gain scheduling strategies, including constant, inversely scaled, polynomial, energy‐based, and proportionally scaled gains, are evaluated and compared. Among them, the proportional gain scaling law provides a favourable compromise between energy‐consistent damping adaptation, harmonic distortion, and waveform quality across the considered operating conditions. The proposed control strategy is validated through real‐time HIL experiments using an OPAL‐RT OP4510 v2 platform, enabling direct comparison with simulation results. The experimental assessment focuses on steady‐state waveform tracking, total harmonic distortion, crest‐factor behaviour, and robustness under different resistive load conditions. The results confirm accurate voltage regulation, low harmonic distortion, and stable steady‐state operation over the evaluated load range.
 
## Citation
- **Journal:** IET Energy Systems Integration
- **Year:** 2026
- **Volume:** 8
- **Issue:** 1
- **Pages:** e70060
- **Publisher:** Institution of Engineering and Technology (IET)
- **DOI:** [10.1049/esi2.70060](https://doi.org/10.1049/esi2.70060)
 
## BibTeX
{% highlight bibtex %}
{% raw %}
@article{Nivia_Vargas_2026,
  title={{Energy‐Dependent Gain Scheduling in PI‐PBC Controlled PWM Current‐Source Converters: Stability Analysis and HIL Validation}},
  volume={8},
  ISSN={2516-8401},
  DOI={10.1049/esi2.70060},
  number={1},
  journal={IET Energy Systems Integration},
  publisher={Institution of Engineering and Technology (IET)},
  author={Nivia Vargas, Angélica Mercedes and Diaz Aldana, Nelson Leonardo and Gil‐González, Walter and Montoya, Oscar Danilo and Baier, Carlos R.},
  year={2026}
}
{% endraw %}
{% endhighlight %}
 
[Download the bib file]({{ site.baseurl }}/assets/bib/energy-dependent-gain-scheduling-in-pi-pbc-controlled-pwm-current-source-converters-stability-analysis-and-hil-validation.bib)
 
## References
- Souza Junior MET, Freitas LCG (2022) Power Electronics for Modern Sustainable Power Systems: Distributed Generation, Microgrids and Smart Grids—A Review. Sustainability 14(6):3597. https://doi.org/10.3390/su14063597 -- [10.3390/su14063597](https://doi.org/10.3390/su14063597)
- Villa-Ávila E, Ochoa-Correa D, Arévalo P (2025) Advancements in Power Converter Technologies for Integrated Energy Storage Systems: Optimizing Renewable Energy Storage and Grid Integration. Processes 13(6):1819. https://doi.org/10.3390/pr13061819 -- [10.3390/pr13061819](https://doi.org/10.3390/pr13061819)
- Muzammal Islam M, Yu T, Giannoccaro G, Mi Y, la Scala M, Rajabi Nasab M, Wang J (2024) Improving Reliability and Stability of the Power Systems: A Comprehensive Review on the Role of Energy Storage Systems to Enhance Flexibility. IEEE Access 12:152738–152765. https://doi.org/10.1109/access.2024.3476959 -- [10.1109/access.2024.3476959](https://doi.org/10.1109/access.2024.3476959)
- Alajmi B. N., International Youth Conference on Radio Electronics, Electrical and Power Engineering, REEPE (2025)
- Bhukya J, Singh P (2024) Enhancing stability via coordinated control of generators, wind farms, and energy storage: Optimizing system parameters. Journal of Energy Storage 96:112513. https://doi.org/10.1016/j.est.2024.112513 -- [10.1016/j.est.2024.112513](https://doi.org/10.1016/j.est.2024.112513)
- Yang M, Wang Y, Xiao X, Li Y (2023) A Robust Damping Control for Virtual Synchronous Generators Based on Energy Reshaping. IEEE Trans Energy Convers 38(3):2146–2159. https://doi.org/10.1109/tec.2023.3260244 -- [10.1109/tec.2023.3260244](https://doi.org/10.1109/tec.2023.3260244)
- Gil-González W, Montoya OD, Riffo S, Restrepo C, Muñoz J (2023) A Global Tracking Sensorless Adaptive PI-PBC Design for Output Voltage Regulation in a Boost Converter Feeding a DC Microgrid. Energies 16(3):1106. https://doi.org/10.3390/en16031106 -- [10.3390/en16031106](https://doi.org/10.3390/en16031106)
- [10.19139/soic‐2310‐5070‐2410](https://doi.org/10.19139/soic‐2310‐5070‐2410)
- Luo J, Zou Y, Bu S, Karaagac U (2021) Converter-Driven Stability Analysis of Power Systems Integrated with Hybrid Renewable Energy Sources. Energies 14(14):4290. https://doi.org/10.3390/en14144290 -- [10.3390/en14144290](https://doi.org/10.3390/en14144290)
- Yucelen T, Sarsilmaz SB, Yildirim E (2025) Symbiotic Control of Uncertain Dynamical Systems: Harnessing Synergy Between Fixed-Gain Control and Adaptive Learning Architectures. IEEE Trans Automat Contr 70(9):6206–6213. https://doi.org/10.1109/tac.2025.3554915 -- [10.1109/tac.2025.3554915](https://doi.org/10.1109/tac.2025.3554915)
- Javed U, Mughees N, Jawad M, Azeem O, Abbas G, Ullah N, Chowdhury MdS, Techato K, Zaidi KS, Tahir U (2021) A Systematic Review of Key Challenges in Hybrid HVAC–HVDC Grids. Energies 14(17):5451. https://doi.org/10.3390/en14175451 -- [10.3390/en14175451](https://doi.org/10.3390/en14175451)
- Liu YH, Watson NR, Zhou KL, Yang BF (2013) Converter System Nonlinear Modelling and Control for Transmission Applications—Part II: CSC Systems. IEEE Trans Power Delivery 28(3):1391–1401. https://doi.org/10.1109/tpwrd.2013.2250529 -- [10.1109/tpwrd.2013.2250529](https://doi.org/10.1109/tpwrd.2013.2250529)
- Xing L, Wei Q, Li Y (2024) A PWM Current-Source Converter-Based Wind Energy Conversion System. IEEE Trans Power Electron 39(2):2787–2797. https://doi.org/10.1109/tpel.2023.3333315 -- [10.1109/tpel.2023.3333315](https://doi.org/10.1109/tpel.2023.3333315)
- [Zhong Q-C, Stefanello M (2022) A Port-Hamiltonian Control Framework to Render a Power Electronic System Passive. IEEE Trans Automat Contr 67(4):1960–1965. https://doi.org/10.1109/tac.2021.3069389](a-port-hamiltonian-control-framework-to-render-a-power-electronic-system-passive) -- [10.1109/tac.2021.3069389](https://doi.org/10.1109/tac.2021.3069389)
- Barresi M, De Simone D, Piegari L, Scalabrin R (2024) Novel Current Source Converter for Integrating Multiple Energy Storage Systems. Energies 17(11):2495. https://doi.org/10.3390/en17112495 -- [10.3390/en17112495](https://doi.org/10.3390/en17112495)
- Zhang H, Xiang W, Lin W, Wen J (2021) Grid Forming Converters in Renewable Energy Sources Dominated Power Grid: Control Strategy, Stability, Application, and Challenges. Journal of Modern Power Systems and Clean Energy 9(6):1239–1256. https://doi.org/10.35833/mpce.2021.000257 -- [10.35833/mpce.2021.000257](https://doi.org/10.35833/mpce.2021.000257)
- De Rua P, Beerten J (2022) Generalization of Harmonic State-Space Framework to Delayed Periodic Systems for Stability Analysis of the Modular Multilevel Converter. IEEE Trans Power Delivery 37(4):2661–2672. https://doi.org/10.1109/tpwrd.2021.3113702 -- [10.1109/tpwrd.2021.3113702](https://doi.org/10.1109/tpwrd.2021.3113702)
- Meegahapola L, Bu S, Gu M (2022) Hybrid AC/DC Power Grids: Stability and Control Aspects. Springer International Publishing -- [10.1007/978-3-031-06384-8](https://doi.org/10.1007/978-3-031-06384-8)
- Kumar Panda S, Subudhi B (2023) A Review on Robust and Adaptive Control Schemes for Microgrid. Journal of Modern Power Systems and Clean Energy 11(4):1027–1040. https://doi.org/10.35833/mpce.2021.000817 -- [10.35833/mpce.2021.000817](https://doi.org/10.35833/mpce.2021.000817)
- Kumar P K, Detroja KP (2024) Gain Scheduled PI controller design using Multi-Objective Reinforcement Learning. IFAC-PapersOnLine 58(7):132–137. https://doi.org/10.1016/j.ifacol.2024.08.023 -- [10.1016/j.ifacol.2024.08.023](https://doi.org/10.1016/j.ifacol.2024.08.023)
- Tang W, Chen Z, Wang Y, Wang B (2023) High-energy response activation for bistable energy harvester with variable damping control. Sensors and Actuators A: Physical 350:114110. https://doi.org/10.1016/j.sna.2022.114110 -- [10.1016/j.sna.2022.114110](https://doi.org/10.1016/j.sna.2022.114110)
- Saini PK, Pratap B, Kumar P (2024) Adaptive gain scheduling based event-triggering control design for robust performance of active magnetic bearing. Proceedings of the Institution of Mechanical Engineers, Part I: Journal of Systems and Control Engineering 238(5):791–802. https://doi.org/10.1177/09596518231210978 -- [10.1177/09596518231210978](https://doi.org/10.1177/09596518231210978)
- Derbas AA, Oshnoei A, Azzouz MA, Awad ASA, Blaabjerg F, Anvari-Moghaddam A (2023) Adaptive Damping Control to Enhance Small-Signal Stability of DC Microgrids. IEEE J Emerg Sel Topics Power Electron 11(3):2963–2978. https://doi.org/10.1109/jestpe.2023.3236809 -- [10.1109/jestpe.2023.3236809](https://doi.org/10.1109/jestpe.2023.3236809)
- Sarker MR, Saad MHM, Olazagoitia JL, Vinolas J (2021) Review of Power Converter Impact of Electromagnetic Energy Harvesting Circuits and Devices for Autonomous Sensor Applications. Electronics 10(9):1108. https://doi.org/10.3390/electronics10091108 -- [10.3390/electronics10091108](https://doi.org/10.3390/electronics10091108)

