---
issue_date: 2027-01-02
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-31
coverage_end: 2027-01-02
research_cutoff: "2027-01-02T09:15:00+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 036**

January 2, 2027 · December 31, 2026 at 09:17:05 to January 2, 2027 at 09:15:00, Beijing time (UTC+8) · 5 min read

**In focus: A quantum walk can take logarithmic depth at a busy vertex**

Stein and colleagues proved that one exact Grover walk step takes logarithmic depth in the maximum degree, versus a previous linear schedule. The proof assumes one qubit per directed edge and all-to-all connectivity.

**1. A short quantum walk that tests interference**

Imagine a particle arriving at a junction with many exits. A quantum walk assigns an amplitude to each direction. A local operation called the coin mixes those amplitudes. A shift then carries each amplitude across its edge and reverses its direction. Every vertex can apply its coin in parallel because each owns a separate set of outgoing directions.

In a [December 31 preprint](https://arxiv.org/abs/2612.51063), Jonas Stein and colleagues show how to implement the Grover coin without extra qubits. The coin reflects the amplitudes about their uniform superposition. A tree of two-qubit rotations can distribute one excitation over all the exits. Run the tree backwards, change the relative phase of the distinguished direction and run the tree forwards. This implements the reflection on the single-excitation subspace.

The depth bound also has a simple physical explanation. Trace one output backwards through a layer of disjoint two-qubit gates. The number of inputs that can affect it can at most double per layer. At a high-degree vertex the reflection needs information from all the directions. Even unlimited spare qubits leave that logarithmic lower bound intact. The linear comparison in the paper applies to a particular earlier decomposition of a controlled phase.

**Try a star with three leaves**

[Figure 1](https://arxiv.org/html/2612.51063v1) suggests a useful check. A star with three edges needs six qubits in this encoding. Three represent directions from the hub to the leaves. The other three point back. Start with the first outgoing qubit excited. Each leaf has only one exit, so its coin acts as the identity.

The hub coin doubles the mean of the three amplitudes and subtracts each original amplitude from that number. Starting from (1, 0, 0), the result is (−1/3, 2/3, 2/3). After two steps those amplitudes are back at the hub. The minus sign determines what the next reflection does.

I compared two ideal calculations in NumPy. The first keeps the amplitudes coherent. The second measures the direction after step two and averages over the outcomes. Both use the same subsequent walk.

| Check | Coherent walk | Direction measured after step two |
| --- | --- | --- |
| Direction probabilities at step two | 1/9, 4/9, 4/9 | 1/9, 4/9, 4/9 |
| Return to the initial directed edge at step four | 1 | 11/27 |

The coherent walk applies the same reflection twice, so it returns exactly. With the intermediate measurement, the three return probabilities add with weights given by the first distribution. The sum of its squared entries is 33/81, or about 40.74%. The first distribution alone cannot distinguish the two experiments.

**Build the smallest device test**

The local calculation used six amplitudes. I checked that four steps give the identity on all six directions and that a rotation circuit reproduces the three-dimensional reflection, both to an absolute tolerance of 1e−12.

To test just the hub, use three connected qubits in a line. Prepare 100. Define a rotation on two sites that sends a single excitation on the first site to amplitudes cos θ and sin θ on the pair. Apply it to sites 1–2 at θ = arccos(1/√3), then to 2–3 at π/4. Call that preparation P. For each reflection, run the inverse of P, apply Z to sites 2 and 3, then run P.

Two reflections take eight sequential pair rotations before native decomposition. Preserve the boundary between them so the compiler cannot cancel the test. Run one version with the boundary idle and one with a computational-basis measurement there, retaining the measured state without reset. Match the idle duration to the readout delay. This compressed experiment omits the shift gates and requires a backend with mid-circuit readout.

Use 4,096 shots per version. Count 100 against all shots and report how often the output has zero or multiple excitations. The worst-case standard error of each return fraction is 0.78 percentage points for independent shots. The ideal contrast is about 59.26 points.

**2. A simulator can produce more records while fewer survive**

Riling Li and Xiaoming Sun’s [SOFT v3 preprint](https://arxiv.org/html/2612.51020v1) reports steady-state simulation rates for circuits that can be rewritten as commuting X-type rotations with measurements deferred. The simulator reuses conditional states and contracts a tensor network. Long runs spread the setup cost across many attempts.

For distance-five magic state cultivation on 64 physical CPU cores, Table V reports 1.34 million complete records per second versus about 4,190 for Clifft. The authors report a 321-fold ratio using unrounded rates. Both runs used 0.1% stochastic Pauli noise and coherent rotations exp(iθZZ) with θ = 0.02 radians.

The fraction of attempts that survive the protocol matters separately. At the same distance and stochastic noise level, increasing θ from 0.01 to 0.02 radians raised the simulated discard rate from 93.553% to 99.162%. That leaves roughly 84 accepted records per 10,000 attempts at the larger angle. Budget a rare-error study by accepted samples and include setup time for short runs.

**3. A 145-qubit inference run has a small classical reference**

Hussain Billah and colleagues [reported a hardware evaluation](https://arxiv.org/html/2612.50810v1) on IBM’s ibm_fez. Each measured Z expectation depends on at most seven qubits in their shallow circuit. That small region of influence lets the authors compute an exact reference for each output.

The team submitted the run on December 19 and posted the preprint on December 31. They fixed the trained angles and ran 900 circuits at 1,024 shots each. Across 130,500 expectation values, the mean absolute deviation from simulation fell from 0.085 to 0.074 after readout correction.

Training took place in simulation. The control froze only the 312 entangling angles and kept single-qubit rotations trainable. Across 18 tasks and three training seeds, the full model improved the mean test score by 0.0108, with a seed-level 95% interval from −0.026 to +0.047. More independent training runs would help resolve the sign of that effect. Repeating shots on the same trained circuit addresses a different uncertainty.

**People and verification**

All three preprints appeared on the [January 1 quant-ph list](https://arxiv.org/list/quant-ph/recent). Direct access to Quantum failed. Indexed results identified [article 2319](https://quantum-journal.org/papers/q-2026-12-31-2319/), dated December 31. We used alternate pages or indexed searches for Caltech, ETH Zürich, the University of Macau, Quantinuum and several company rosters. Company announcements, filings and named LinkedIn checks yielded no new senior move with a confirmed date in this window. Local execution covered the star calculation only. The device test remains proposed.
