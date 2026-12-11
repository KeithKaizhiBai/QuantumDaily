# QuantumDaily current state

Updated 2026-12-11 (Asia/Shanghai).

## Scope and schedule

Every-other-day briefs and Monday weeklies start at 09:15 Beijing time. Both follow [project rules](AGENTS.md), [source watchlist](README.md#source-watchlist), [LinkedIn-assisted personnel tracking](README.md#personnel-tracking) and independent coverage windows. Tools follow the chosen task; QFI, PennyLane and PyTorch have no independent tracking requirement.

## Current issues

- [Brief 025](reports/2026/2026-12-11_every-other-day-brief.md) covers December 9 17:24:50 through 2026-12-11T09:17:59+08:00. Focus: non-Markovian pseudomode/collision dynamics and independent small matrix verification; other items QuMUSE, MIT QPA, Infleqtion 30-logical-qubit IQP, Xanadu catalytic rotation synthesis, Horizon Carbon, MIT/Google system and IBM business plans. No verified new senior personnel transitions; a LinkedIn candidate's dated announcement preceded the coverage window. Generated, saved to GitHub and verified online.
- [Weekly 008](reports/2026/2026-12-07_weekly-report.md) remains published and unchanged; November 30–December 6, cutoff 2026-12-07T09:21:06+08:00. Next weekly December 14 covers December 7–13.
- [Brief 024](reports/2026/2026-12-09_every-other-day-brief.md) remains verified online, cutoff 2026-12-09T17:24:50+08:00. Both October 27 recovery files remain local-only.

## Verification and next action

Final source SHA256 adf882299c8b9d2f2706eda978f7d54b8a1e0ce7dec826fd1917b05acec42358. NumPy RK4 (step-halving) verified single-pseudomode d=2/d=4 truncation versus d=8, exact 8×8 dilation and independent Pauli Strang product at collision steps 0.2/0.1/0.05; independent Taylor matrix exponentiation confirms the reported values. No QPU job or large computation. Isolated site build generated 33 archive entries, 32 historical pages and assets unchanged; checked 638 internal links/fragments, 13 cited URLs, 11 article headings, 3 emphasis spans, source metadata, title/focus/excerpt. Asset version 79bbaf014fd5 unchanged. See [TASK_LOG.md](TASK_LOG.md). 

[Release 39add0d2b399](https://github.com/KeithKaizhiBai/QuantumDaily/commit/39add0d2b39983aa5d06753b2c62f046700ef1f8) passed guarded main update, all 80 tree blobs and exact six-file readback. [Pages run 48689491973](https://github.com/KeithKaizhiBai/QuantumDaily/actions/runs/48689491973) succeeded; public article/homepage HTTP200, report fingerprint, 13 source URLs, headings/emphasis, 33 archive rows, focus/excerpt and preserved asset version verified. No recovery remains. December 13 brief resumes from 2026-12-11T09:17:59+08:00.
