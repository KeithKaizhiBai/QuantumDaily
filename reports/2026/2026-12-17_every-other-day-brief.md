---
issue_date: 2026-12-17
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-15
coverage_end: 2026-12-17
research_cutoff: "2026-12-17T09:20:27+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 028**

December 17, 2026 · December 15 at 09:17:42 to December 17 at 09:20:27, Beijing time (UTC+8) · 5–7 min read

**In focus: A 44-qubit state vector tests a 64-qubit echo**

A classical simulation kept 44 qubits in its state vector. It predicted −0.1363 for a 64-qubit echo that measured −0.058 ± 0.043 (1σ). The run took about 410 GPU-hours. Residual truncation bias is unknown.

**1. Follow the qubit paths that carry the echo**

A December 16 arXiv preprint from Yale, the University of Texas at Austin, the Flatiron Institute and NVIDIA recalculates scrambling signals from Google, IBM and Algorithmiq, and BlueQubit. An out-of-time-order correlator measures how a perturbation changes an observable after forward and reverse circuits. The reduced quantum register method stores a state vector only for the selected qubit paths. When a gate exchanges qubit labels, the simulator can follow the labels instead of treating the exchange as a quantum interaction. For paths outside the register, it samples classical bit trajectories and applies the resulting phases to the retained qubits. It reuses each trajectory across the forward and reverse segments so that phases cancel where the perturbation has not spread. [Preprint, §§II–III](https://arxiv.org/html/2612.25068v1)

For BlueQubit’s 64-qubit, 14-cycle Helios-1 circuit, the lead comparison uses an initial occupation of 50 excitations and the full second-order correlator. The simulated value falls within two reported experimental standard deviations once the experimental uncertainty combines shot noise, calibration uncertainty and an allowance for hardware scatter. The classical Monte Carlo standard error was 0.0018 from 32 samples. At this occupation, the exact reference was out of reach, and varying the register from 40 to 44 qubits shifted the estimate by less than 0.002. The authors also report a 32-qubit estimate within 3% of their 44-qubit result in under two GPU-hours. The larger run took about 410 GPU-hours on NVIDIA B200 processors. Across the five easier occupations with exact references, the 44-qubit register’s largest absolute error was 0.0012. [Classical comparison, §IV.3](https://arxiv.org/html/2612.25068v1) · [Original trapped-ion experiment](https://arxiv.org/html/2612.10163v1)

The same preprint recalculates the interference contribution for all 50 circuits of Google’s 65-qubit Willow experiment. Across those circuits the Pearson correlation with the hardware reaches about 0.925 at 34 retained paths and then levels off. This is a different signal from the full correlator on Helios-1. Correlation describes agreement across circuits, while the change with register size gives a separate diagnostic for each circuit. [Preprint, Fig. 2](https://arxiv.org/html/2612.25068v1) · [Google circuit data](https://doi.org/10.5281/zenodo.15640503)

**A two-qubit register check**

We used NumPy to calculate the second-order echo ⟨(U† X₁ U Z₁)²⟩ in the input |0+⟩. The circuit U applies a Hadamard on qubit 1 followed by a controlled phase of π/3 between the two qubits. The circuit preserves both computational-basis sectors of qubit 2. A one-qubit calculation with qubit 2 fixed to 0 or 1 gives branch values 1 and −0.5. Their equally weighted mean and the exact two-qubit result both equal 0.25 within 10⁻¹². Adding an exchange after the controlled phase changes the exact result to −0.3191. The exchange acts on |01⟩ and |10⟩ with diagonal cos α and off-diagonal −i sin α, at α = π/8. It leaves |00⟩ and |11⟩ fixed. The one-qubit model that drops this exchange stays at 0.25, giving an absolute error of 0.5691. This local test isolates one boundary approximation. The preprint’s trapped-ion calculation also corrects for omitted hopping.

For a device test, sweep the exchange angle from zero and compare the real echo with the exact two-qubit curve. An ancilla Hadamard test uses two forward and two inverse copies of U and two controlled applications each of X₁ and Z₁. Choose connected data qubits and an ancilla that can address qubit 1. Record compiled two-qubit depth after decomposing the controlled phase, exchange and controlled Pauli gates. At 10,000 independent ancilla measurements per angle, the shot-noise standard error of the signed mean is at most 0.01. The device test is proposed. The numbers above come from exact local state-vector calculations.

**2. Learn local dynamics from the early part of a quantum run**

A preprint submitted December 14 UTC and listed December 16 uses hardware data from an 85-qubit Willow simulation of a two-dimensional spin model. Researchers at Harvard, the University of Chicago and Google Quantum AI, with collaborators, fit short-time quantum channels for one- and two-qubit subsystems with a fixed environment preparation. They extract transfer tensors, which summarize how previous states affect the next state, and truncate the memory after the training cutoff. On held-out late-time data, the root-mean-square prediction error across measured state–observable pairs fell from about 0.09 and 0.11 at cutoffs of about 32 and 36 ns to about 0.02 for both at 68 and 82 ns. The experiment measured up to 160 ns at 2 ns intervals. It used 12 and 240 pairs per time point, with one million and 500,000 shots per pair at positive times, respectively. The reference was the device’s measured dynamics. [Preprint, Fig. 2, Fig. A5 and §C.6](https://arxiv.org/html/2612.23226v1)

**3. Reuse measured overlaps for different spectral functions**

IBM and Lawrence Berkeley National Laboratory published a quantum Krylov algorithm in *Quantum* on December 16. The method measures overlaps after successive powers of a unitary, such as short-time evolution. Classical post-processing uses those moments to build a small projected matrix. Its eigenvalues and weights give a quadrature rule that can evaluate different spectral functions on the same input using the same measured data. With exact moments, the diagonal matrix element of a Laurent polynomial with powers from −(d−1) to d−1 is exact for a d-node rule. In an experiment, a larger d requires deeper controlled evolution circuits. The paper regularizes noisy moments to deal with an ill-conditioned overlap matrix. [Published paper](https://quantum-journal.org/papers/q-2026-12-16-2309/) · [Algorithm and numerical tests](https://arxiv.org/html/2509.19195v3)

**4. Send uncertain error syndromes to a slower decoder**

A University of Science and Technology of China preprint submitted December 13 and listed December 15 uses the cost gap between competing graph-matching corrections as a confidence score. A cascade sends uncertain syndrome records to more expensive decoding stages. In an offline comparison on distance-seven Willow surface-code records, the fitted logical error per cycle was 0.179 ± 0.001% for the cascade and 0.221 ± 0.001% for correlated PyMatching, with 95% bootstrap half-widths. On a separate timing comparison using the distance-seven, ten-cycle Z-basis run, single-core mean and 99th-percentile times were 515 and 11,738 microseconds for the cascade, compared with 52 and 126 microseconds for PyMatching. The timing tail matters for any streaming implementation. [Preprint, Supplementary Table S9](https://arxiv.org/html/2612.20553v1)

**5. D-Wave signs its first gate-model sale**

D-Wave said on December 16 that its first 17-qubit superconducting dual-rail gate-model system was operational and that QuantumCT had signed a $15 million purchase agreement. The agreement calls for D-Wave to deploy and maintain a system in New Haven. The company reports calibrated single- and two-qubit gates and says it is benchmarking error-detected and error-corrected operations. The announcement gives no logical performance figures or customer access date. [Company announcement](https://www.dwavequantum.com/news/quantumct-enters-15m-purchase-agreement-d-wave-gate-model-quantum-computer) · [SEC filing](https://www.sec.gov/Archives/edgar/data/1907982/000190798226000196/qbts-20261216.htm)

**6. Kiutra appoints Peter Kraemer to lead commercial operations**

On December 16, Munich cryogenics supplier kiutra announced Peter Kraemer as chief commercial officer. He will lead global sales, marketing and partnerships. Kraemer previously led attocube systems, and the appointment release gives no separate effective date. A LinkedIn search matched his public professional profile, and the company release establishes the appointment. [Company-issued release](https://www.einnews.com/pr_news/962920038/kiutra-appoints-peter-kraemer-as-cco-to-drive-commercial-growth-as-demand-for-quantum-cooling-takes-off) · [Former employer](https://www.attocube.com/application/files/9017/2855/1971/202410_Press_release_Quantum_Effects_Award_2024_attocube.pdf)

**Source coverage**

This issue checked the December 15 and 16 arXiv quantum physics listings, the published-paper index at *Quantum*, and the university and company watchlist. Alternate laboratory, department and author searches supplemented incomplete pages at Caltech, ETH Zürich, the University of Macau and Google Quantum AI. The company search found no further corroborated senior appointments or departures at the firms on the fixed watchlist.
