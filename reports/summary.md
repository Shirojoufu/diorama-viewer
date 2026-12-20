# Flaky test report

**Runs analysed:** 18 (16 on main, 2 from pull requests) · **Tests tracked:** 262 · **Flaky:** 0 (🔴 0 critical, 🟠 0 high, 🟡 0 medium, ⚪ 0 low) · **Consistently failing:** 0 · **Fixed flakes:** 0

## This run

main (merge of #4) · commit `dd21a61` · Count visits with GoatCounter (#4)

All 131 tests passed.

## Flaky tests

No flaky tests detected: no test has both passed and failed on the same code.

## Trends

```mermaid
xychart-beta
    title "First-attempt pass rate (%), last 18 runs"
    x-axis "Run" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
    y-axis "Pass rate" 0 --> 100
    line [100.0, 55.56, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0]
```

```mermaid
xychart-beta
    title "Flaky failures per run, last 18 runs"
    x-axis "Run" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
    y-axis "Flaky failures" 0 --> 1
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

<details><summary>Run key</summary>

| Run | Commit | Where | Date |
| --- | --- | --- | --- |
| 1 | `ca5a8af` | main | 2026-11-24 |
| 2 | `ca5a8af` | main | 2026-11-24 |
| 3 | `90e9544` | main | 2026-11-24 |
| 4 | `90e9544` | main | 2026-11-24 |
| 5 | `90e9544` | main (schedule) | 2026-11-25 |
| 6 | `90e9544` | main (schedule) | 2026-12-03 |
| 7 | `51229a7` | main | 2026-12-04 |
| 8 | `51229a7` | main | 2026-12-04 |
| 9 | `c154d42` | main | 2026-12-04 |
| 10 | `c154d42` | main | 2026-12-04 |
| 11 | `c154d42` | main (schedule) | 2026-12-09 |
| 12 | `c154d42` | main (schedule) | 2026-12-16 |
| 13 | `5c971b0` | main (merge of #2) | 2026-12-20 |
| 14 | `5c971b0` | main (merge of #2) | 2026-12-20 |
| 15 | `bbe2fef` | PR #3 | 2026-12-20 |
| 16 | `102eb86` | main (merge of #3) | 2026-12-20 |
| 17 | `0ed1c31` | PR #4 | 2026-12-20 |
| 18 | `dd21a61` | main (merge of #4) | 2026-12-20 |

</details>

## Coverage

No coverage data for these runs. This section needs a coverage.py JSON report: in a Python project, run pytest with `--cov --cov-context=test --cov-report=json`.

## Graph data

- `runs.csv`: one row per run: pass rate, failures, flaky failures, coverage, diff coverage
- `runs.json`: same as runs.csv, as JSON
- `test_outcomes.csv`: every test attempt in every run (long format, for heatmaps)
- `flaky_tests.json`: flaky and failing tests with stats, onset and per-run timeline
- `coverage_files.csv`: per-file coverage for the latest run with coverage
- `coverage_gaps.json`: files below threshold, never-executed files, uncovered changed lines
