---
issue_date: 2026-12-31
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-29
coverage_end: 2026-12-31
research_cutoff: "2026-12-31T09:17:05+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 035**

December 31, 2026 · December 29 at 09:15:05 to December 31 at 09:17:05, Beijing time (UTC+8) · 5 min read

**In focus: Eight extra qubits saved 14 layers of two-qubit gates**

For eight phase variables, a twisted ring used 32 qubits and 80 two-qubit layers. Binary encoding with the same cycle mixer used 24 and 94. The compiled comparison assumes all-to-all connectivity.

**1. Choose an encoding by the operations it makes cheap**

Imagine a receiver trying to recover eight transmitted symbols. Each symbol can occupy one of eight evenly spaced angles on a circle. Three bits identify the angle. The harder question is how to implement the cost of choosing two angles together, then move between neighboring angles without leaving the allowed set.

Mitchell M. Bordelon’s [December 28 preprint](https://arxiv.org/abs/2612.45580) uses four spins per symbol. Three bonds favor equal neighbors. The bond closing the ring favors opposite spins. One bond must be unsatisfied. There are four places to put that mismatch and two ways to orient the spins for each choice. The eight minimum-energy strings form a cycle under single-bit flips.

On these strings the complex phase of a symbol is a linear combination of four spin values. Multiplying one phase by the complex conjugate of another and taking the real part gives the cosine of their angular difference. Expanding that product yields only pairwise spin couplings. That is the benefit of spending a fourth qubit. Other costs, such as the cosine of twice the angular difference, can require higher-order interactions.

**Hold the mixer fixed**

In the quantum approximate optimization algorithm, a cost layer changes phases and a mixer moves amplitude between candidate answers. A binary bit flip can jump across the circle. To isolate the effect of storage, the paper also implements the same walk around the cycle in binary. The ring, one-hot and cycle-based binary circuits then implement the same ideal dynamics on the eight values.

[Table 6](https://arxiv.org/html/2612.45580v1) counts gates for one dense eight-variable instance at one cost-and-mixer round, including state preparation. The author compiled to controlled-NOT gates and single-qubit gates with Qiskit optimization level 1. Two-qubit depth counts sequential layers of entangling gates.

| Encoding | Qubits | Controlled-NOT gates | Two-qubit depth |
| --- | --- | --- | --- |
| Binary with cycle mixer | 24 | 640 | 94 |
| Twisted ring | 32 | 1,112 | 80 |
| One-hot | 64 | 3,104 | 125 |

Binary wins on gate count. The ring wins on depth because more couplings can run in parallel. In the binary circuit, several operations accumulate parity on the same target qubits. The balance changes with size. At four variables the corresponding depths are 46 for binary and 48 for the ring. On a device with limited connectivity, compare both layouts after routing and check how many simultaneous gates the controller permits.

**A four-qubit check you can repeat**

I enumerated all 16 strings in NumPy. Read the bits from left to right as sites 1 through 4. Charge one point for each unequal adjacent pair on the open chain and one point if sites 4 and 1 match. Eight strings score one. Each has exactly two single-flip neighbors among those eight, and the graph is connected.

Next I tested a single move at site 2. When sites 1 and 3 differ, flipping site 2 transfers the mismatch between its two bonds. When they agree, flipping a valid string there creates two additional mismatches. A useful mixer should distinguish those cases.

I applied an X rotation of π/2 to site 2, first unconditionally and then only when the neighbors differed. Averaged uniformly over the eight valid basis inputs, the unconditional gate put 25% of the probability on invalid strings. The conditional version kept that probability below 1e−12 for every input. This checks one move in a 16-amplitude simulation.

**Next test on hardware**

Use four qubits with links from 1 to 3 and 3 to 2. Compute the parity of 1 and 3 into site 3 with a controlled-NOT. Use it to control the rotation on 2, then undo the parity computation. A Hadamard on either side of a controlled Z-axis rotation gives the controlled X-axis rotation. Decomposing the controlled rotation into two controlled-NOT gates and opposite Z rotations of magnitude π/4 brings the total to four sequential entangling gates.

Run the conditional and unconditional versions on 0000 and 1000, with 2,048 shots per setting. The 8,192 shots all use computational-basis readout. On 0000 the conditional circuit should stay put while the unconditional one produces invalid 0100 half the time. On 1000 both should split evenly between 1000 and 1100. That second input catches a controller that simply skips every rotation.

**2. Count what a device can do in one layer**

Taiqi Zhou and colleagues at the Chinese University of Hong Kong give an [exact construction for three-qubit unitaries](https://arxiv.org/html/2612.47042v1) in a December 29 preprint. Eight entangling steps suffice without extra qubits if all three pairwise ZZ interactions can run simultaneously with independently adjustable angles.

The authors contrast this with a worst-case lower bound of eleven entangling steps using single-qubit and two-qubit controlled gates. The hardware primitive changes between the two counts. For a candidate backend, check whether a single calibrated operation can drive all three pairs with the required angles. A triangle in the connectivity graph establishes only that each pair can interact.

**3. Let different branches keep different layouts**

In their [December 29 DynaMAP preprint](https://arxiv.org/html/2612.46248v1), Mingfei Zhang and colleagues let branches of a dynamic circuit retain several logical-to-physical maps when they rejoin. A compiler can then defer swaps that would otherwise restore one common layout.

Across ten benchmarks on simulated bidirectional nearest-neighbor grids, average reductions in expected swap count ranged from 42.81% to 44.71% against LightSABRE as the mapping budget varied. Each run included 100 shots to estimate branch probabilities and 1,000 more to use those estimates. Each control point had a fixed randomly drawn probability with independent outcomes on repeat visits. A useful follow-up would replay correlated measurement histories from a real feedback circuit and include the cost of maintaining alternative layouts.

**4. A system reaches customer acceptance**

[Rigetti’s December 29 disclosure](https://www.sec.gov/Archives/edgar/data/1838359/000110465926141165/tm2632842d1_ex99-1.htm) confirms installation and customer acceptance of a 108-qubit Cepheus-class superconducting system at the Centre for Development of Advanced Computing in Bengaluru. The next information needed to assess the ring circuit there is the native gate set, coupling map and terms of access.

**People and verification**

No new senior move could be dated to this window after company, filing and named LinkedIn checks. The three preprints appeared on the [December 30 quant-ph list](https://arxiv.org/list/quant-ph/recent). We also checked [Quantum](https://quantum-journal.org/papers/) and the institutional watchlist. Caltech, ETH Zürich, the University of Macau and several corporate pages required alternate pages or indexed searches. Local work covered the four-qubit check. Full optimization and device tests remain open.
