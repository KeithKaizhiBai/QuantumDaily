---
issue_date: 2026-12-19
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-17
coverage_end: 2026-12-19
research_cutoff: "2026-12-19T09:22:19+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 029**

December 19, 2026 · December 17 at 09:20:27 to December 19 at 09:22:19, Beijing time (UTC+8) · 5–7 min read

**In focus: Transferring ten magic states into a distance-17 code**

At 0.1% circuit depolarization, simulated mean T-state infidelity was 1.009 × 10⁻¹⁰ at 18,933 qubit-layers per output. Excluding ideal terminal checks from acceptance raised cost to 36,405; decoding still used them.

**1. Fudan and Freie Universität Berlin: in-place escape into a high-distance code**

*Academia · science and engineering | Preprint, December 18 arXiv listing; simulation*

The Fudan and Freie Universität Berlin authors start with ten distance-five two-dimensional color-code patches and switch to a quantum low-density parity-check (qLDPC) code with parameters [[170,10,17]] (170 physical qubits, ten logical qubits, distance 17). The two codes share logical Pauli representatives. Measuring the target stabilizers and correcting their signs transfers the encoded information, including entanglement with a reference. With ideal target measurements, the proposed escape has distance five against incoming data errors.

The authors simulate T-state preparation using three-dimensional color codes followed by five escape rounds under uniform circuit-level depolarization with probability 0.001, including idles. Their closed acceptance rule uses the complete detector record, including ideal terminal checks. Across 45.1 billion accepted ten-state blocks, the estimated mean per-output T-state infidelity is 1.009 × 10⁻¹⁰ (approximate 95% interval 0.736–1.350 × 10⁻¹⁰), at 18,933 qubit-layers per delivered state including retries. Conditional on all input patches being ready, 18% of escape attempts are accepted.

The open rule accepts 9% of escape attempts under the same condition. Across 22.4 billion accepted blocks, the estimated infidelity is 1.092 × 10⁻¹⁰ (0.624–1.773 × 10⁻¹⁰) at 36,405 qubit-layers per delivered state. Its acceptance decision excludes ideal terminal checks and belief-propagation certification. The simulated decoding still uses the full detector record with ideal terminal checks. An incremental decoder using only available noisy measurements is therefore an important next implementation test.

[Original preprint and simulation methodology](https://arxiv.org/html/2612.29389v1)

**2. ETH Zurich and Quantinuum: adaptive compilation on Helios**

*Academia and industry · engineering | Preprint, December 17 listing; hardware experiment*

Quantum Universal Adaptive Circuits (QUAC) uses ancillary qubits, intermediate measurements and classical feedforward to implement Pauli rotations. On Quantinuum's 98-qubit trapped-ion Helios processor, the authors benchmark random Pauli-exponential evolution on 64 data qubits with eight ancillary qubits. From mirror-circuit measurements, fitted infidelity per exponential decreases from 0.070(5) with ancilla-free pytket compilation to 0.0332(14) with QUAC. Parentheses give the reported uncertainty in the last digits.

The compilation and scheduling estimates give approximately half the execution time at the largest depth tested. Hardware with slow readout or limited feedforward may change that balance. An implementation benchmark should record measurement latency, the number of entangling gates and transport or routing overhead alongside fidelity.

[Preprint, Section III.2 and Figure 8](https://arxiv.org/html/2612.27216v1)

**3. Shenzhen and South China Normal University: randomized benchmarking at arbitrary rotation angles**

*Academia · engineering | Preprint, December 17 listing; superconducting hardware*

Control-assisted interleaved randomized benchmarking pairs a target operation with an auxiliary gate so their product is a Clifford. With approximately matched gate noise and weak, effectively Markovian errors, half the inferred composite-pair error estimates the target error. This extends the familiar Clifford benchmarking workflow to continuously variable rotations.

For 50 ns single-qubit pulses, the authors report error rates of 2.9(2) × 10⁻⁴ for X(π/4) and 2.9(3) × 10⁻⁴ for X(π/2). The reported parentheses denote estimated 95% fit intervals. Conventional interleaved randomized benchmarking gives 2.8(4) × 10⁻⁴ for X(π/2). The agreement at the Clifford angle tests the method on this device. For a new pulse family, repeat the comparison at a Clifford angle and check the auxiliary gate's noise before interpreting the non-Clifford decay.

[Preprint and hardware results](https://arxiv.org/html/2612.26147v1)

**4. Quantum: characterizing the state after a mid-circuit measurement**

*Academia and national laboratories · science and engineering | Peer-reviewed, December 18; superconducting hardware*

Sandia, MIT Lincoln Laboratory and University of New Mexico researchers characterize mid-circuit measurements as quantum instruments: a map from the input state to a classical outcome and its corresponding post-measurement state. Their dataset tests whether a fitted model predicts sequences containing such measurements. At nominal readout strength, in the dataset with 40,000 shots per circuit (128 circuits), a complete Markovian model with 59 total fitted parameters has a model-violation statistic of 8.5 standard deviations. Adding a measurement-history-dependent AC Stark phase term for gates following the measurement gives 1.6 with 60 parameters. A reduced measure-and-prepare model with readout error and that term gives 2.0 with 43 parameters and an evidence ratio of 1.5 relative to the 60-parameter model, below the paper’s Akaike criterion threshold of 2.

The fitted correction describes additional phase evolution around measurement. The authors discuss residual readout photons as a possible mechanism. For adaptive circuits, characterize the conditional output state and inter-measurement evolution as well as the readout assignment probabilities.

[Quantum publication](https://quantum-journal.org/papers/q-2026-12-18-2312/) · [Full text, Table 1](https://arxiv.org/html/2602.03938v4)

**5. IBM: manufacturing Falcon processors for an open testbed**

*Industry · engineering | December 17 announcements*

IBM announced a limited new production run of its 27-qubit Falcon processor. Elevate Quantum and Quantum Machines plan an open testbed in Albuquerque with access to the control stack. Quantum Machines expects services to begin in January 2027. Falcon offers a platform for calibrating pulses and comparing control components on an established superconducting architecture. The announcement describes the planned access model and components.

[IBM announcement](https://www.ibm.com/quantum/blog/falcon-2026) · [Quantum Machines announcement](https://www.quantum-machines.co/press-release/quantum-machines-to-be-the-first-control-provider-for-an-ibm-quantum-falcon-chip-in-planned-elevate-quantum-open-testbed/)

**6. People and teams**

- **Peter Shor** joined QuSecure's newly formed Scientific Advisory Board, announced December 17. The MIT applied mathematics professor will advise on quantum error correction and fault-tolerant resource estimates. [QuSecure](https://www.qusecure.com/peter-shor-joins-qusecure-scientific-advisory-board/) · [MIT profile](https://www-math.mit.edu/directory/profile.html?pid=247)
- **Graham Cairns** was announced as ORCA Computing's chief technology officer on December 17. He will lead research and development and full-stack product engineering across photonics, electronics, control and software. He previously served as managing director of Sharp Devices Europe and led production work at Envisics. [ORCA release](https://orcacomputing.com/orca-computing-secures-32m-series-b-appoints-new-cto-and-wins-landmark-government-investment/) · [Envisics team](https://envisics.com/company/)

Both named candidates were checked through LinkedIn people search. The dated announcements establish the new roles. Separate effective dates were unavailable.

**Priority exercise: verify logical information transfer**

A local NumPy calculation tests the smallest shared-logical-operator example. Encode one logical qubit with stabilizers Z₁Z₂ and Z₂Z₃, then measure X₁X₂ and X₂X₃. The even-weight Z corrections for the four outcomes restore the target stabilizer signs while commuting with the shared logical operators XXX and ZZZ.

The calculation constructs the two-column encoding isometry and all four projectors. Each corrected branch has probability 1/4 for an arbitrary logical input. The four normalized branch maps agree exactly in the computed matrix representation (maximum entry error 0, acceptance tolerance 10⁻¹²). An encoded T state has unity ideal fidelity. This three-qubit toy checks the transfer mechanism; both codes have distance one against general Pauli errors.

For a hardware test, prepare a GHZ-encoded T state and measure each XX parity using an ancilla and two controlled-NOT gates. This requires four such gates for parity extraction, plus two to encode the state, with either two ancillas or a reset and reuse operation. The connectivity must support both XX checks. Track the sign corrections in a Pauli frame and collect, for example, 1,000 samples per logical tomography basis. At the ideal corrected expectations, the independent-shot standard errors are about 0.022 for X and Y and 0.032 for Z. Compare all corrected branches against retaining only the ++ branch (ideal acceptance 25%). Check XXX, −YYY and ZZZ against 1/√2, 1/√2 and 0, respectively, with sampling uncertainty and observed branch frequencies.

**Verification and coverage**

The reporting window extends from December 17, 09:20:27, to the research cutoff shown above (Beijing time). The search covered the December 17–18 arXiv quant-ph lists, the accessible Quantum volume listing, the full institutional and company watchlist, and dated personnel announcements. Some dynamic news and team pages and the direct Quantum papers index were incompletely accessible; alternative official sites, dated affiliation searches and the linked original papers provided the evidence used here. The local calculation checks ideal logical transfer. The larger simulations and hardware experiments are the authors' results; the proposed hardware exercise remains a plan.
