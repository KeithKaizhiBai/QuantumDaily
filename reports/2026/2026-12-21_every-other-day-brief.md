---
issue_date: 2026-12-21
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-19
coverage_end: 2026-12-21
research_cutoff: "2026-12-21T09:23:51+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 030**

December 21, 2026 · December 19 at 09:22:19 to December 21 at 09:23:51, Beijing time (UTC+8) · 5–6 min read

**In focus: A real density matrix can have a complex time derivative**

NetKet fixed a casting error in its evolution operator. In our one-qubit check, the initial Y slope was −1 while the Z slope was zero. A population-only test would miss the entire first-order change.

**1. Test the first step of a simulation with a phase-sensitive observable**

NetKet merged a fix on December 21 for a failure that can occur before the first integration step. Its LocalLiouvillian represents the generator of density-matrix evolution. The lazy interface applies that generator to a vector without building the full superoperator. Given a real input, it allocated real storage for the result. Adding the complex Hamiltonian contribution in place then raised a NumPy casting error. The fix chooses the output type using both the input and the Hamiltonian term. [NetKet change and regression test](https://github.com/netket/netket/pull/2341)

The project’s test starts with a qubit in |0⟩ and uses the Pauli X matrix as its Hamiltonian. It compares the lazy operation with an explicitly constructed sparse operator. It covers both dense and sparse internal representations, each with and without an extra trace component. Checking the output type matters here. A comparison that takes only the real part of each result would discard the signal that exposes the bug.

**An independent one-qubit check**

We used NumPy with H = X/2, ℏ = 1 and no dissipation. This normalization makes the elapsed time equal to the X rotation angle in radians. At time zero, the density matrix has a single nonzero entry, a 1 in its upper left corner. The equation dρ/dt = −i[H,ρ] gives an upper-right entry of +i/2 and a lower-left entry of −i/2 in the derivative. Both diagonal entries vanish.

Taking the trace against Y gives a slope of −1. Under the exact rotation, the Y expectation is −sin(t) and the Z expectation is cos(t). The initial Z slope therefore vanishes even as the state begins to rotate. Our matrix calculation matched −Y/2 for the derivative and the analytic central differences to an absolute tolerance of 10⁻¹². NetKet’s test uses twice our Hamiltonian strength, so its initial Y slope is −2 in the same convention.

**A hardware test with a fixed sampling budget**

Prepare |0⟩, apply an X rotation through +h or −h, then measure Y by applying the inverse S gate followed by a Hadamard and reading out Z. Subtract the two sample means and divide by 2h. This needs one qubit, two circuit settings per step size and no entangling gates. Record the compiled single-qubit pulses and use the same physical qubit for both signs.

For 5,000 independent shots per sign, the ideal standard error of the slope is |cos(h)| divided by 100h. The table shows analytic sampling uncertainty around the finite-difference estimate. Each row costs 10,000 shots.

| Angle h in radians | Expected slope | Absolute bias relative to −1 | Ideal standard error |
| --- | --- | --- | --- |
| 0.10 | −0.99833 | 0.00167 | 0.09950 |
| 0.30 | −0.98507 | 0.01493 | 0.03184 |

For a first device check, use 0.30 radians. Tripling the angle increases the bias by about 0.013 but cuts the sampling error by about 0.068. Compare the observed slope with −0.98507, the prediction for the circuit actually run. If the result drifts with time, interleave signs in short batches and retain the batch labels to estimate variation across runs.

**2. NetKet lets the variational solver use higher precision**

A second December 21 merge adds an sr_dtype option to VMC_SR and Infidelity_SR. Stochastic reconfiguration adjusts a variational state by solving a linear system. When two parameter changes move the state in almost the same direction, the matrix in that solve can have a very small eigenvalue. Rounding during matrix construction can erase it before the solver starts. [NetKet implementation and tests](https://github.com/netket/netket/pull/2342)

We checked this effect with two nearly parallel columns, (1, 0) and (1, 0.0001), stored in single precision. In NumPy, forming their matrix of pairwise inner products in single precision gave a smallest eigenvalue of zero. Casting the same columns to double precision before multiplication gave approximately 5 × 10⁻⁹. The lower-right entry needs to retain the difference between 1 and 1 + 10⁻⁸. Promoting the finished matrix leaves that difference lost.

The new option casts Jacobian blocks immediately before forming the metric and lets the network retain its original precision. The default also changes how a mixed-precision right-hand side enters the solve. For a reproducible comparison, save one batch and its Jacobian, hold the diagonal regularization fixed and compare the update direction and residual against a double-precision reference. Report memory use alongside the residual. The two-column example isolates rounding in the product. Training performance still depends on the spectrum and sampling noise of the actual model.

**3. Munich Quantum Toolkit expands circuit import**

On December 21, the Munich Quantum Toolkit merged support for more spellings in the Quantum Intermediate Representation (QIR). Its importer now recognizes aliases including ccnot and toffoli, additional adjoint forms such as rx__adj, and selected classical math calls. When the input omits the qubit count, the importer infers the required size from the highest static qubit used. An explicit count takes precedence. [MQT Core importer and test cases](https://github.com/munich-quantum-toolkit/core/pull/3877)

A compact interoperability test can reuse the Y measurement above. Import a positive-angle X rotation expressed as an adjoint and compare it with a direct negative-angle rotation. Both should give +sin(h) on |0⟩. A sign error would leave the Z populations identical. For a second check, address qubit 2 with the count omitted and confirm that the imported program has three qubits. Repeat with an explicit count of five to check that the unused wires survive import.

**4. Qulacs fixes access to the gates inside a linear combination**

Qulacs merged a Python binding correction on December 20. Calling get_gate_list on a linear combination previously raised a TypeError because the binding expected a probabilistic gate. The regression test retrieves X and Y from a temporary linear combination and uses them after the parent object is gone. It also exercises a gate retrieved through a circuit. This matters when inspection code extracts components for separate simulation or compilation. [Qulacs binding and tests](https://github.com/qulacs/qulacs/pull/752)

**People and verification**

We found no newly corroborated senior appointment or departure in the reporting window. LinkedIn searches helped check identities against dated company statements and filings. A weekend roundup and a repost repeated earlier announcements.

The [arXiv quantum physics listings](https://arxiv.org/list/quant-ph/recent) and [Quantum publication index](https://quantum-journal.org/papers/) available at cutoff both ended on December 18. We checked the institutional and company watchlist, using department pages and affiliation searches where access was limited at Caltech, Chicago, ETH Zürich, the University of Macau and Google Quantum AI. Dates above refer to repository merges in Beijing time. Check the installed version before relying on these changes. We inspected the patches and tests and ran the two NumPy examples. Package-level regression runs and device measurements remain open.
