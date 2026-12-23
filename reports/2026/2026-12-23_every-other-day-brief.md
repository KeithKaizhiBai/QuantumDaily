---
issue_date: 2026-12-23
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-21
coverage_end: 2026-12-23
research_cutoff: "2026-12-23T09:15:06+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 031**

December 23, 2026 · December 21 at 09:23:51 to December 23 at 09:15:06, Beijing time (UTC+8) · 5–7 min read

**In focus: A mixer can respect every constraint and still move the initial state**

On three IBM processors, two mixers produced a forbidden label less than 2% of the time. Their mean echo returns were 93.33% and 26.40%. The test measures how well each circuit preserves one prepared state at zero cost angle.

**1. Give a constrained mixer two tests**

Suppose a two-bit decision allows 00, 01 and 10. A constrained optimizer starts with an equal superposition of those three labels. A cost operation changes their relative phases, then a mixer converts those phases into changes in probability. If the cost angle is zero, we would like to know whether the mixer itself favors a label or changes the phases of the initial superposition.

Chia-Ho Ou’s preprint, submitted December 21 and listed December 22, tests this on IBM Fez, Kingston and Marrakesh. The experiments ran December 9–10 UTC. A forward circuit counts how often 11 appears. An echo circuit applies the inverse state preparation after mixing, then counts 00. With ideal gates, the second probability is the squared overlap with the prepared state. [Preprint, Sections II and VI](https://arxiv.org/html/2612.35036v1)

The eigenstate-aligned constraint-typed mixer (EACT) couples 00 first to 01 and then to 10. Each step changes the phase of the difference between the two coupled labels. The uniform input has zero overlap with both difference vectors, so each step leaves it intact. The control uses two Y rotations, each conditioned on the other bit being zero.

| Mean over six nonzero mixer angles and 24 couplers | EACT | Y control |
| --- | --- | --- |
| Forbidden 11 in the forward circuit | 1.57% | 1.29% |
| Return to 00 in the echo | 93.33% | 26.40% |

Each processor ran eight disjoint pairs in parallel, with 2,048 shots per circuit. Both designs used four controlled-Z gates per pair in the forward test and six in the echo at nonzero angles. The control’s ideal mean return was 26.34%, close to the observed 26.40%. Its low return follows largely from the intended rotation. Both the rotation axes and control phases differ between designs, so the experiment measures their combined effect. [Figure 2 and Table III](https://arxiv.org/html/2612.35036v1)

**A two-qubit check before optimization**

We built the four-dimensional matrices in NumPy. For each allowed neighbor j of 00, form the unit vector d = (|00⟩ − |j⟩)/√2. Apply I + (exp(−2iβ) − 1)|d⟩⟨d| for j = 01 and then 10. For the control, apply a rotation Ry(−2β) on each corresponding pair of labels. Start both circuits in the uniform three-label state.

At β = π/4 and π/2, both mixers gave zero probability for 11. EACT returned with probability one at both angles. The control returned with probabilities 2/9 and 1/9, respectively. We checked unitarity and the return probabilities against the analytic control expression [(cos(2β) + 2 cos β)/3]² and the EACT prediction to absolute tolerance 10⁻¹².

For a device test, choose one connected pair. Prepare the first bit with Ry(2 arcsin(1/√3)), then apply a Hadamard to the second bit conditioned on the first being zero. Use the same mapping for both designs. Run both angles, both mixers and both readouts at 2,048 shots each, for 16,384 shots plus calibration. Log native entangling depth and report a binomial interval for each measured probability. A preparation followed immediately by its inverse gives a separate baseline for the echo.

**What changes on a larger optimization problem?**

In a separate one-round experiment, joint synthesis reduced the total controlled-Z count from 2,504 to 2,060 across 36 processor–instance combinations with 156 variables. The median size of the largest connected component in the joint circuits’ entangling graphs was just five qubits. Classical reconstruction then coupled decisions across the original problem.

With 4,096 shots per configuration, the mean best normalized objective gap was 0.383 versus 0.444 for a zero-cost-angle control with matched entangling count and depth. Lower is better. In 27 of 36 configurations, the best sample satisfying the original problem violated a restriction introduced by compilation. Filtering the same records to enforce those restrictions narrowed the difference from −0.061 to −0.039. The paired 95% interval for the change, based on 12 seed averages, was −0.024 to 0.068. A useful replication should score both definitions of feasibility on the same bit strings. [Table IV and sensitivity analysis](https://arxiv.org/html/2612.35036v1)

**2. Trade global diffusion for extra oracle calls**

On December 22, Quantum published John Burke and Ciaran Mc Goldrick’s work on local diffusion, first posted in April. Their recursive construction applies a reflection to one register at a time between oracle calls. It requires the state preparation and the projector onto marked states to factor across the partition. Uniform preparation and a single marked bit string satisfy both conditions. [Peer-reviewed article](https://quantum-journal.org/papers/q-2026-12-22-2314/)

For an 18-qubit search split into three stages, the authors estimate reductions of 50%–86% in expected depth outside the oracle, depending on gate decomposition. Expected oracle calls rise by 6.7% relative to Grover search. These are circuit estimates. To decide whether the trade pays off, compile the actual oracle and multiply its depth by the extra expected calls. Compare that cost with the depth saved on diffusion, including retries on both sides. [Resource analysis](https://arxiv.org/html/2604.15435v5)

**3. Change the order of error recovery**

A December 22 arXiv listing reports a terminal recovery experiment on IBM Marrakesh using the nine-qubit Shor code. A decode-first circuit interleaves inverse encoding with coherent correction, reusing data wires. Compared with conventional coherent recovery, it reduced the compiled controlled-Z count from 317 to 76 and two-qubit depth from 150 to 42. Routing brought the physical footprint to 12 qubits, down from 17. [Preprint, Tables 2–4](https://arxiv.org/html/2612.31381v1)

The experiment paired six input states with X, Y and Z errors injected at one fixed location. Mean full-state fidelity rose from 0.6359 to 0.8529. The descriptive 95% bootstrap interval for the improvement was 0.193 to 0.240, resampling the six state blocks. The next test is to vary the injection site while tracking the physical mapping. Terminal recovery can consume the encoding, whereas a memory that must continue computing needs an encoded output.

**4. Pasqal and FPT plan a neutral-atom system in Vietnam**

On December 21, Pasqal and FPT announced a seven-year agreement to deploy a 140-qubit Orion Gamma at FPT AI Factory in Vietnam. The partners plan to integrate it with graphics processors and expect operations to begin in 2027. For hybrid workloads, the next useful evidence will be the available control interface and the measured turnaround time from submitting a batch to receiving its samples. [Company announcement](https://www.pasqal.com/newsroom/pasqal-and-fpt-to-deploy-vietnams-first-100-qubit-quantum-computer-and-advance-the-quantum-computing-ecosystem-across-asia/) · [Regulatory filing](https://www.sec.gov/Archives/edgar/data/2119292/000121390026131119/ea031610601ex99-1.htm)

**People and verification**

We found no newly corroborated senior role change in the window. LinkedIn searches helped check nine identities against dated announcements, rosters and filings. Earlier IonQ and Xanadu changes were excluded.

We checked [arXiv quant-ph](https://arxiv.org/list/quant-ph/recent), [Quantum](https://quantum-journal.org/papers/) and the institutional and company watchlist. Department pages and targeted searches supplemented gaps in Caltech’s main index, the University of Macau site, ETH’s dynamic listings and Google Quantum AI’s team page. We ran the ideal two-qubit check locally. Hardware results come from the authors, and the proposed device tests remain open.
