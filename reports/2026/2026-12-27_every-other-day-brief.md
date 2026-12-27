---
issue_date: 2026-12-27
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-25
coverage_end: 2026-12-27
research_cutoff: "2026-12-27T09:18:47+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 033**

December 27, 2026 · December 25 at 09:22:39 to December 27 at 09:18:47, Beijing time (UTC+8) · 5 min read

**In focus: A five-qubit circuit exposes a missing feedback step**

In an ideal five-qubit simulation, adaptive angles gave the target output with 100% probability. Fixing the angles cut that to 49.27%, even with final corrections. The test covers one input state.

**1. Check the angle before you check the final bit**

On December 26, the Munich Quantum Toolkit team [merged a benchmark for measurement-based quantum computation](https://github.com/munich-quantum-toolkit/core/pull/4032). It tests whether a program can use a measurement result to change a later operation while the remaining qubits hold quantum information. The program returns one bit. Zero signals success.

The shortest instance uses five qubits in a line. The first carries the input. Four controlled-Z gates connect neighboring sites. Measuring the first four sites in order moves the logical state down the line and rotates it. Each measurement also introduces a known random change to the state. The controller has two jobs. It adjusts the next rotation angles and corrects the final qubit.

Why do both? An X correction changes the sign of a Z rotation when you commute it through the rotation. A controller that postpones the X must account for that sign along the way. Applying X at the end leaves any intervening angle error in place.

**Reproduce the five-site case**

The [merged implementation](https://github.com/munich-quantum-toolkit/core/blob/3499896b25c3795779ba38de3bdb873e7796ed33/mlir/bench/programs/MBQC.cpp) starts the first qubit in the positive Y eigenstate and the other four in the positive X eigenstate. The target applies an X rotation of π/4, a Z rotation of π/3 and an X rotation of π/6, in that order.

Call the four measurement bits a, b, c and d. Before each measurement, apply the listed Z rotation and then a Hadamard gate. Measure in the computational basis. A true condition reverses the sign of the angle.

| Site | Base angle | Reverse the sign when |
| --- | --- | --- |
| 1 | 0 | Never |
| 2 | π/4 | a is 1 |
| 3 | π/3 | b is 1 |
| 4 | π/6 | a and c differ |

On site five, apply X if b and d differ, then Z if a and c differ. Undo the target rotations in reverse order and measure Y. The positive outcome maps to zero.

I checked all 16 measurement histories in NumPy. The calculation keeps a two-component state vector as the logical qubit moves. For a bit s and signed angle θ, apply the Z rotation, then the Hadamard, then X if s is one. Divide the vector by √2 at each step to retain the branch weight. The squared norm after four steps must be 1/16. After the corrections, divide the squared overlap with the target by that weight to get the conditional success probability.

Every adaptive branch met both checks within an absolute tolerance of 1e−12. For a control, I kept all three nonzero angles positive and retained the same final corrections. The weighted success probability fell to 0.492748. The all-zero history still passed perfectly. Testing only that path would miss the fault.

**Next test on a device**

Choose a connected five-site path on a backend that supports mid-circuit readout, classical parity and conditional rotations. The four controlled-Z gates fit in two disjoint-edge layers if the backend can schedule them in parallel. The four measurements form a sequential feedback chain. Check the compiled schedule for extra routing gates and record the wait from each readout to the operation it controls.

Run 4,096 shots per version, or 8,192 total. Save the four intermediate bits as well as the output. In the ideal model each history gets 256 samples on average. Report counts with each conditional success rate. At exactly 256 independent samples, the worst-case standard error is 3.125 percentage points per history, compared with 0.78125 points for a full 4,096-shot run. Start by comparing histories that require different signs at site two. A discrepancy there gives you a specific conditional instruction to inspect.

**2. Freeze the calibration before comparing compilers**

The Qiskit ecosystem directory [added NoiseVault](https://github.com/Qiskit/ecosystem/pull/1526) on December 26 Beijing time. [NoiseVault](https://github.com/dvgyl/noisevault) stores dated device calibrations in portable profiles and describes the approximations used to construct a Qiskit Aer noise model.

For the five-site test, save the profile fingerprint, physical path and compiled circuit together. Compare the model’s gate and readout coverage with the operations that actually appear in the schedule. If the model omits controller latency, measure that delay separately before attributing a gap between simulation and hardware to feedback logic.

**3. Track where the compiler puts the result**

On December 27 Beijing time, the same directory [added Quantum Circuit Compiler](https://github.com/Qiskit/ecosystem/pull/1529). The [project](https://github.com/000jitendra000/QCC_Quantum_Circuit_Compiler) provides Rust compilation tools and Qiskit passes for mapping and routing circuits onto hardware. Both directory entries record catalog updates. The projects maintain their own package versions.

A small routing check can isolate a different cause of wrong answers. Prepare three qubits in 100, with bits written in site order. Apply a controlled-NOT from site one to site three. The ideal output is 101. Compile for a line with a fixed initial layout. Compare the decoded result with 101 after applying the compiler’s final mapping exactly once. If the program already measures into logical classical bits, read those bits directly. Save the physical gate sequence so you can see how the compiler handled the distant pair.

**From the December 25 listing**

Yang-Guang He and colleagues at the University of Science and Technology of China [submitted a preprint on December 24](https://arxiv.org/abs/2612.40601). It appeared in the December 25 quant-ph list, which became visible to this review after the previous brief. [Figure 2b](https://arxiv.org/html/2612.40601v1) reports 98.4% mean occupancy across 1,080 ytterbium tweezer sites over loading cycles 100 through 1,000. Each cycle took 246.6 milliseconds. That average leaves about 17 sites vacant. To estimate how often a particular circuit will fit, use the occupancy map from each cycle to count usable connected paths.

**People and verification**

No new senior move could be dated to this window after checking company announcements, leadership pages, filings and named LinkedIn searches. The latest visible [quant-ph list](https://arxiv.org/list/quant-ph/recent) was December 25 and the latest [Quantum article](https://quantum-journal.org/papers/q-2026-12-22-2316/) was December 22. Some Caltech, ETH Zürich, Oak Ridge, University of Macau, Quantinuum and filing pages required alternate pages or indexed searches. Local execution covered the ideal feedback calculation. Package integration, routing and device tests remain proposed.
