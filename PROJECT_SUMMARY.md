# QuantumDaily current state

Updated 2026-12-15 (Asia/Shanghai).

## Scope and schedule

Every-other-day briefs start at 09:15 Beijing time and use English from December 15. Monday weeklies start at 09:15 and use Simplified Chinese, as do delivery messages. Both follow the [project rules](AGENTS.md), [source watchlist](README.md#source-watchlist) and [LinkedIn-assisted personnel tracking](README.md#personnel-tracking). The first two English releases receive the [additional checks](README.md#writing-standard).

## Current issues

- [Brief 027](reports/2026/2026-12-15_every-other-day-brief.md) covers 2026-12-13T09:18:32+08:00 through 2026-12-15T09:17:42+08:00. First English release focuses on paired Trotter and noise extrapolation and reports offline decoding, calibration probes, chemistry sampling, IBM–Hyperion integration and Xanadu’s CFO transition. Generated, saved to GitHub and verified online.
- [Weekly 009](reports/2026/2026-12-14_weekly-report.md) covers December 7–13, cutoff 2026-12-14T09:18:52+08:00. Focus on joint measurement, simulator fidelity and logical resources. Verified online. December 21 weekly covers December 14–20.
- [Brief 026](reports/2026/2026-12-13_every-other-day-brief.md) remains verified online in Chinese. Both October 27 recovery files remain local-only.

## Verification and next action

Brief 027 source SHA256 ddf0ce7de9442aae5c25a0f5cf9679bc97acd4aaa65b61d9d1a76a9fdf8733af. Two-qubit NumPy calculation and independent reviews confirmed deterministic bias 0.02968 and 0.0000150 for raw and paired estimates, with analytical 30,000-shot RMSE 0.0301 and 0.0332. The repeated-sampling and device tests are pending. Isolated build verified 36 archive entries, 35 historical pages, 701 links and fragments, 11 source URLs, language, metadata and the complete English mobile excerpt at widths 320 and 390 CSS pixels. The second English brief starts December 17 from 2026-12-15T09:17:42+08:00. See [TASK_LOG.md](TASK_LOG.md).

[Release 99c07879dc39](https://github.com/KeithKaizhiBai/QuantumDaily/commit/99c07879dc39e6833659ed3417184d4b0ffb95fc) was read back exactly on GitHub. [Pages run 49437528952](https://github.com/KeithKaizhiBai/QuantumDaily/actions/runs/49437528952) succeeded. The live article and homepage returned HTTP 200 with matching source fingerprint, headings, cited links, language and archive excerpt.
