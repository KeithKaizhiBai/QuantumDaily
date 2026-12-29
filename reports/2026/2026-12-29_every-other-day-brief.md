---
issue_date: 2026-12-29
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-27
coverage_end: 2026-12-29
research_cutoff: "2026-12-29T09:15:05+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 034**

December 29, 2026 · December 27 at 09:18:47 to December 29 at 09:15:05, Beijing time (UTC+8) · 5 min read

**In focus: A cached propagator can give the right end time and the wrong phase**

QuTiP fixed a start-time error in its propagator cache. In a separate one-qubit calculation, dropping the first time unit raised the chance of measuring X positive from 0.15% to 46.08% for one input and drive.

**1. Ask the same question twice, with different histories**

A propagator U(t, s) takes a quantum state from time s to time t. When a simulation needs many nearby end times, the solver can save work by keeping a propagator at an intermediate time. The trick is to remember where that propagator started.

The [QuTiP fix](https://github.com/qutip/qutip/pull/3204) addresses a specific sequence of calls. First ask Dysolve to propagate from 1 to 2. Then ask the same solver to propagate from 0 to 2.05. The old code could extend the saved answer by the final 0.05 time units. That gives U(2.05, 1). The missing factor is U(1, 0), which belongs on the right of that product.

Both answers can be unitary. Checking whether the final state has norm one will pass in either case. The new code reserves the cache for calls that start at zero. The [regression test](https://github.com/qutip/qutip/blob/ba689c659183fff19889fd53017e9b69802c9385/tests/solver/test_dysolve.py) compares a reused solver against a fresh instance for three sequences, including one with a negative starting time.

**A one-qubit reference with a visible difference**

I used NumPy to isolate the effect of the missing interval. Start in the positive X eigenstate and rotate about Z at π/2 radians per time unit. After an elapsed time t, the probability of a positive X measurement is (1 + cos(πt/2))/2. Measuring in the computational basis alone would give equal probabilities throughout.

| Evolution | Elapsed time | Positive X probability |
| --- | --- | --- |
| Requested interval, 0 to 2.05 | 2.05 | 0.001541 |
| Reused interval, 1 to 2.05 | 1.05 | 0.460770 |

For each row I multiplied the two-by-two rotation matrix for the last 0.05 units by the matrix ending at time 2. The product matched the direct rotation, and the probability matched the cosine formula, both within 1e−12 absolute error. This calculation models the two time intervals. The upstream test uses a driven Hamiltonian and exercises the cache itself.

**Next test on a device**

Prepare a single qubit with a Hadamard gate, apply a Z rotation of 1.025π or 0.525π, then apply another Hadamard and measure. A zero records the positive X outcome. On a backend supporting these gates, each setting takes three logical layers before readout, with no entangling gates or routing. Record the native decomposition and readout calibration.

At 4,096 shots per setting, the ideal means are about 6 and 1,887 zeros. The worst-case standard error of either fraction is 0.78 percentage points for independent shots. This proposed experiment checks the phase signature. To diagnose the software, run the two call sequences on the same installed version and compare the returned matrices.

**2. One sparse row moves a population term**

A [second QuTiP change](https://github.com/qutip/qutip/pull/3192) fixes the Floquet–Markov solver for open quantum systems with periodic dynamics. The contributor reported a damped oscillator that appeared stuck in the first excited state with eight levels. Seven and ten levels gave the expected relaxation. The choice of basis size exposed an indexing error.

When an N-by-N density matrix is flattened into a vector, its diagonal entries sit N + 1 positions apart. The solver builds a sparse matrix that places population terms at those positions. Its old row pointers came from a floating-point grid converted to integers. A value just below an integer could move an entry to the next row.

I compared the two pointer formulas in NumPy 2.3.5. At N = 8, the old matrix put its fourth entry at zero-based row 28. The diagonal requires row 27. The old formula also missed rows at sizes 9 and 20. Integer arithmetic gave the expected positions at all five sizes tested, including 7 and 10.

The [new test](https://github.com/qutip/qutip/blob/889be9cb271f38ef253e43da5a1a788bf64096ca/tests/solver/test_floquet.py) checks the physics one level at a time. It applies the generator to each number-state projector and requires the absolute trace of the resulting derivative to stay below 1e−10. That catches a loss of total probability before a long relaxation run.

**3. A conditional can delay a gate on another qubit**

The Munich Quantum Toolkit [updated circuit depth inspection](https://github.com/munich-quantum-toolkit/core/pull/4175) for classical branches. In its [worked example](https://github.com/munich-quantum-toolkit/core/blob/3c5aa54494aa8eaf15fa3a339fec3fe0c5fbd71c/docs/mlir/mqt_compiler_collection.md), a conditional measurement writes a bit in layer three. An X gate on another qubit reads that bit and must wait until layer four.

The depth counter assigns one layer to the conditional across the resources used by either branch. This convention exposes the dependency. A device schedule must also account for the time it takes to read the bit and deliver it to the controller. For the five-site feedback circuit in Brief 033, save both the reported layer count and the scheduled delay after each measurement.

**4. A better site assignment can keep the same gates**

[Another toolkit change](https://github.com/munich-quantum-toolkit/core/pull/4178) searches for better calibrated sites after routing and native gate synthesis. For eligible straight-line circuits, the compiler considers up to 4,096 candidate sites across the search while preserving the native gate sequence, operand order and logical readout.

The [placement score](https://github.com/munich-quantum-toolkit/core/blob/024528cacd52ac525b87f6b3897ea52532935252/docs/mlir/target_compilation.md) multiplies reported gate and readout fidelities. A new calibration can move the circuit even with a fixed random seed. To test the ranking, save the original and selected maps, alternate them on the same device and compare the measured target observable. Keep the calibration snapshot with both maps so a later run can explain why the compiler chose those sites.

**People and verification**

All four changes merged on December 29 Beijing time. The links identify source changes and tests. Local execution covered the rotation and row-pointer calculations. Package test suites and hardware runs remain open.

No new senior transition could be dated to this window after company, filing and named LinkedIn checks. The latest visible [quant-ph list](https://arxiv.org/list/quant-ph/recent) was December 25 and the latest visible [Quantum paper](https://quantum-journal.org/papers/q-2026-12-22-2316/) was December 22. We checked the institutional watchlist and used alternate pages or indexed searches for Caltech, ETH Zürich, the University of Macau, several company rosters and parts of the filings database.
