---
issue_date: 2026-12-15
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-13
coverage_end: 2026-12-15
research_cutoff: "2026-12-15T09:17:42+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 027**

December 15, 2026 · December 13 at 09:18:32 to December 15 at 09:17:42, Beijing time (UTC+8) · 5–7 min read

**In focus: Three paired settings lower Ising simulation error**

In a 100-qubit Ising simulation, three paired settings gave 2.23 × 10⁻⁴ absolute magnetization error. The nine-setting fit gave 2.81 × 10⁻³. The method needs calibrated noise gains and amplifies sampling uncertainty.

**1. Set the noise gain and Trotter step together**

A team across Peking University, Tencent Quantum Laboratory, Tsinghua and RIKEN revised its joint error-mitigation preprint in the December 14 arXiv batch. The revision updates the numerical benchmark and retains the hardware experiment reported in September. The 100-qubit test uses an open transverse-field Ising chain initialized in the all-zero state. The authors propagate the average Z magnetization backward through a noisy second-order circuit using a sparse Pauli expansion. The reference is exact noiseless evolution computed from Majorana covariance. At the reported field and coupling angles of −2 radians, the three-setting extrapolation gives an absolute error of 2.23 × 10⁻⁴, compared with 2.81 × 10⁻³ for a 3 × 3 Richardson fit and 1.53 × 10⁻³ for noiseless Trotter extrapolation. The simulation propagates channels deterministically, so the comparison counts circuit settings. [Revised preprint, Fig. 4](https://arxiv.org/html/2609.11508v2) · [September version](https://arxiv.org/html/2609.11508v1) · [Version history](https://arxiv.org/abs/2609.11508)

Let r be the number of Trotter steps and T the fixed evolution time. A symmetric second-order formula has a leading error of order (T/r)³ per step. Setting the calibrated noise strength per compiled circuit layer proportional to (T/r)³ puts both leading effects at order 1/r² over the full circuit. The team pairs r = 2, 3 and 4 with noise gains 8, 64/27 and 1. A weighted fit then estimates the limit of zero step size and noise from those three pairs. The shortest-step setting anchors the path at native noise. Each amplified setting has to lie within the range the device can realize. [Method and noise calibration](https://arxiv.org/html/2609.11508v2)

On China Mobile’s Wuyue No. 2 superconducting processor, the team ran the same paired schedule on a connected nine-qubit subgraph. At field and coupling angles of −2 radians, the same measurements gave relative intercept errors of 23.8% with a quadratic fit and 0.13% with a fit through fourth order, against exact continuous-time evolution on that subgraph. The latter 95% batch-bootstrap interval extends to zero relative error. Each setting took 393,216 observable shots. Three settings used 1,179,648 shots per Hamiltonian parameter pair, plus separate noise-model training and readout calibration. This hardware test compares two fits on the same three settings. [Hardware experiment, Fig. 3 and Supplementary Notes 3–5](https://arxiv.org/html/2609.11508v2)

**A two-qubit test you can run**

We used NumPy to propagate the density matrix for H = −X₁ − X₂ − Z₁Z₂ from |00⟩ to T = 1 in units with ℏ = 1. Each symmetric step applies an X half-step, a ZZ rotation and another X half-step. After each step we damp each qubit’s off-diagonal elements by exp(−0.002G), with G the gain at that step count. The exact noiseless average Z is −0.03744668. As checks, the extrapolation weights (4/15, −81/35, 64/21), ordered by r = 2, 3, 4, sum to one and cancel the 1/r² and 1/r⁴ terms exactly. The density matrices preserve trace and positivity to 10⁻¹². The synthetic-noise model gives absolute bias 0.02968 at the unamplified r = 4 setting and 1.50 × 10⁻⁵ at the paired intercept.

The same model predicts a standard error of 0.0332 for that intercept at 10,000 independent shots per setting. At a 30,000-shot budget the model predicts root-mean-square errors of 0.0332 for the paired fit and 0.0301 for the unamplified baseline. Test those predictions by drawing 10,000 shots at each of r = 2, 3 and 4 for the paired fit and 30,000 at native-noise r = 4 for the baseline. Compare both with the exact magnetization over repeated samples. Log calibration shots separately. A connected pair needs one ZZ rotation per step, or two controlled-NOT gates per step with a CNOT–Z-rotation–CNOT decomposition. Read both qubits in Z, average their signs and combine the three setting means. The local check used exact probabilities and analytical sampling variance. The fixed-budget sampling test and device run are pending.

**2. Eight decoder copies need fewer iterations**

Rice University and Oak Ridge National Laboratory tested an ensemble of belief-propagation decoders that start from different perturbations of the same detector-error priors. The ensemble returns the first correction that matches the syndrome. On 20,000 stored shots from a three-round, distance-three color-code memory on Quantinuum H2-1, the eight-copy ensemble reduced the mean iteration count used to estimate latency from 54.7 to 3.1, including capped failures. Per-shot logical error fell from 6.01% to 0.92% relative to plain belief propagation. Quantinuum’s lookup-table decoder reached 0.47% on this dataset. The paper ran ensemble members serially to measure iteration counts. A real-time implementation still needs to measure elapsed latency, memory and compute cost with the copies running concurrently. [December 14 arXiv preprint, §6.8](https://arxiv.org/html/2612.17800v1) · [Code and data](https://github.com/positivetechnologylab/PanDEMonium)

**3. Control dependencies set the cost of calibration**

A preprint from the Beijing Academy of Quantum Information Sciences, Tsinghua and Hefei National Laboratory groups finite-difference probes whose controls affect disjoint readouts. In simulated noiseless two-level models with eight qubits and 24 controls, one loss-and-gradient estimate took 25 vector queries with individual probes. Grouping reduced this count to 4 with uncoupled qubits and 10 with a segmented chain. The dense model still took 25. Each query returns all eight performance scores. Learning the dependency graph and running an optional 520-query audit carry separate costs. On hardware, both the readout cost per vector query and changes in the dependencies between calibrations would affect the savings. [December 14 arXiv preprint, Table 1 and §IV.3](https://arxiv.org/html/2612.18517v1)

**4. IBM tests learned recovery for chemistry samples**

Sample-based quantum diagonalization uses measured bitstrings to choose electronic configurations for a classical eigensolver. An IBM-led preprint in the December 14 batch benchmarks machine-learning methods that recover configurations from noisy samples. The dataset spans 760 molecules and circuits of 20 to 120 qubits. The authors report 2.3 billion samples from an IBM Heron r3 processor. On selected molecules using the SqDRIFT circuit method, they report roughly double the sampling efficiency of their comparison recovery methods when they directly diagonalize the recovered configurations. This metric covers sampling for those cases. Classical recovery and diagonalization also contribute to total runtime. [Preprint abstract](https://arxiv.org/abs/2612.18880)

**5. Donostia connects quantum hardware to Hyperion**

On December 14, the Basque Government presented a private fiber link between IBM Quantum System Two at Ikerbasque and Hyperion at the Donostia International Physics Center. Researchers can access the quantum system through IBM’s interface from the supercomputing environment. The team presented a sample-based diagonalization workflow for a two-center manganese complex, with quantum measurements supplying the configurations and Hyperion performing the classical calculation. The announcement establishes a deployment and a running use case. It gives no timing or accuracy comparison for the manganese calculation. [Basque Government announcement](https://www.irekia.euskadi.eus/es/news/115025-euskadi-situa-vanguardia-internacional-supercomputacion-hibrida) · [DIPC access procedure](https://dipc.ehu.eus/en/supercomputing-center/services/copy_of_hosting-housing)

**6. Xanadu appoints a chief financial officer**

Xanadu announced on December 14 that Steve Manko had become chief financial officer effective December 11. He previously held that role at semiconductor foundry SkyWater Technology and succeeds Michael Trzupek, whose departure Xanadu announced at the same time. Manko will oversee finance, financial strategy and capital allocation. LinkedIn searches helped identify both public professional profiles. Xanadu’s filing establishes the dates and the role change. [Xanadu announcement filed with the SEC](https://www.sec.gov/Archives/edgar/data/2097163/000121390026129107/ea031478203ex99-1.htm) · [SkyWater filing](https://www.sec.gov/Archives/edgar/data/1819974/000181997426000031/skyt-20260628xex322.htm)

**Source coverage**

This issue checked arXiv quantum physics (December 14 announcements and revisions), Quantum’s published-paper index, the project’s university and industry watchlist, and dated company and regulatory records. Alternate lab and author searches supplemented incomplete news or research indexes at several institutions, including Caltech, ETH Zürich, TU Delft and Google Quantum AI. The four research papers are preprints. IBM’s sampling figures come from the public abstract. The full paper was unavailable during this check. The December 14 listing date differs from their initial submission or revision dates.
