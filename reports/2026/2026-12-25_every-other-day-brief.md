---
issue_date: 2026-12-25
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-23
coverage_end: 2026-12-25
research_cutoff: "2026-12-25T09:22:39+08:00"
language: en
---

**Quantum Algorithm Engineering Brief 032**

December 25, 2026 · December 23 at 09:15:06 to December 25 at 09:22:39, Beijing time (UTC+8) · 5 min read

**In focus: Three simulations agreed within 0.02 and missed the reference by up to 0.115**

In a 127-qubit simulation, three estimates agreed within 0.02 at all 15 angles. The last missed the numerical reference by up to 0.115. All three runs discarded terms from the same operator expansion.

**1. When should a simulator stop?**

Roberto dos Reis tested a practical decision in a [December 23 preprint](https://arxiv.org/abs/2612.39638). You want the mean value of the Pauli Z measurement on qubit 62 of an IBM Eagle lattice. Every step couples neighboring spins and rotates each spin about X. How many terms do you need to keep before you can trust the answer?

One classical algorithm works backwards. Start with the observable and propagate it through the gates in reverse order. Express the evolving operator as a sum of products of Pauli matrices. Each product has a coefficient. Keeping only the largest coefficients limits memory use. If several budgets discard the same contribution to the final mean, the answers can stay close while sharing a large error.

At ten steps, the budgets were 3,000, 5,000 and 7,000 terms. At each interior rotation angle, the largest and smallest predictions differed by at most 0.01984. The 7,000-term result still missed the reference by nearly six times the target tolerance at the worst angle.

[Section III and Table 2](https://arxiv.org/html/2612.39638v1) show how often a user would stop too early. At each depth from five through ten steps, scan the budgets in order. Stop at the first three consecutive runs whose range stays within 0.02 at every interior angle. Return the last run. One angle with absolute error above 0.02 makes the entire returned grid wrong.

| Budgets tested | Correct grids | Wrong grids | No answer |
| --- | --- | --- | --- |
| All 16 caps | 1 | 5 | 0 |
| Six caps starting at 100,000 terms | 3 | 2 | 1 |
| 10,000, 100,000 and 1,000,000 terms | 0 | 0 | 6 |

The last schedule gives the user a single chance to stop. It never passes. Report how many requests get an answer alongside the error rate among returned answers. The six depths share a circuit family, so these counts describe that benchmark.

**A two-qubit check you can repeat**

I tested the failure mechanism locally with NumPy. Start in 00. Apply a ZZ rotation of −π/2 followed by parallel X rotations of π/4. Repeat once. A rotation through angle θ about a Pauli product P uses the convention exp(−iθP/2). The four-amplitude state vector gives a first-qubit Z mean of 0.5.

For the second calculation, start with ZI and conjugate backwards through one complete step at a time. After each step, rank the 16 Pauli products by descending absolute coefficient rounded to 12 decimal places. Break ties in dictionary order using I, X, Y, Z on each qubit. Keep the original coefficients of the first K products and discard the rest.

With K set to 1, 2 and 3, all three estimates were zero. At K = 4 the mean jumped to 0.5. The full calculation also matched the state vector within 1e−12. The four surviving terms at K = 4 are XY, XZ, YI and ZI. Only ZI contributes on 00, and the tie rule ranks it last. This example isolates the effect of tie breaking at one angle. The paper tests a full angle grid on a much larger lattice.

**Next test on hardware**

Use a connected pair on a backend with calibrated controlled-NOT gates. The first ZZ rotation acts on 00 by a global phase, so omit it. Apply the first X layer, two controlled-NOT gates around a target Z rotation of −π/2, then the final X layer. This takes five logical layers before measurement, including two entangling layers and no routing swaps.

Measure the first bit 4,096 times and subtract the fraction of ones from the fraction of zeros. For independent shots the standard error is at most 0.015625. Compare the result with 0.5 and record the compiled depth and readout calibration. The shot bound covers sampling fluctuations. Device bias needs a separate check with known input states. This test is proposed.

**2. Sixty samples from ten repetitions on Fresnel**

Filip Wudarski and colleagues used Pasqal’s neutral-atom processor to forecast the chaotic Lorenz system. Their [December 23 preprint](https://arxiv.org/abs/2612.39327) reports a forecast lasting 2.31 Lyapunov times on hardware versus 3.61 on a matched noiseless emulator. A Lyapunov time measures how long a small perturbation typically takes to grow by a factor of e. The team stopped counting when normalized forecast error reached 0.3.

The computer feeds each prediction back as the next input. A sampling fluctuation can therefore affect every later prediction. The team transformed each atom’s binary outcomes along the shot index and averaged the magnitudes of the Fourier components. That gives the classical memory a nonlinear feature of the measurement record. The index labels repeated preparations, distinct from the time steps in the forecast.

[Figure 3](https://arxiv.org/html/2612.39327v1) uses six eight-atom registers on one 48-atom array. Ten repetitions supplied 60 logical samples per time step. The 1,530 warm-up and training steps alone imply 15,300 array repetitions. The researchers chose the best seed from 20 emulations for this hardware run. To estimate typical performance, repeat the comparison across seeds chosen before training and report paired differences in forecast duration.

**3. What a circuit cut hands to the scheduler**

On December 23, [Oak Ridge National Laboratory](https://www.ornl.gov/news/ornl-software-brings-quantum-computing-closer-to-the-hpc-ecosystem/) highlighted Q-IRIS, software that schedules quantum and classical tasks together. The team split a circuit preparing a four-qubit Greenberger–Horne–Zeilinger state into fragments and distributed the simulation work across 64 computing cores. The runtime could dispatch independent tasks asynchronously.

For a useful timing comparison, run the uncut circuit on the same host first. Then record the number of fragment executions, the time the slowest fragment finishes and the cost of combining the answers. Compare elapsed time at matched observable error. The laboratory reports a scheduling demonstration and leaves that comparison open.

**People and verification**

No new senior move could be dated to this window. [QuEra](https://www.quera.com/about) lists co-founder Nathan Gemelke as chief technology strategist and identifies his earlier chief technology officer role. The biography gives no transition date. LinkedIn helped check identities.

The [quant-ph listings](https://arxiv.org/list/quant-ph/recent) included both preprints on December 24. The latest [Quantum](https://quantum-journal.org/papers/) article visible at cutoff was dated December 22. We checked the institutional and company watchlist. Caltech, ETH Zürich, Quantinuum investor news and some filing pages had limited direct coverage. We supplemented them with dated searches and alternate institutional pages. Local execution covered the two-qubit calculation only.
