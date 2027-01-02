# Daily audits

One report per run of the scheduled audit, `YYYY-MM-DD.md`, written by the
routine through the GitHub contents API after it has finished reading. The
audit is read-only everywhere else: it never touches `data/`, `config/`,
`src/` or `scripts/` in either repo, and a refused gate is reported, not
fixed.

The repo is public. A report carries derived numbers only: no raw watchlist
rows, no local paths, no transcript or stack-trace excerpts.

One row per day below, appended by the same run, so "what changed since
yesterday" can be read off the table. Columns: newest weekly file; series
count min/max; anchor spread in days over the two newest weeks (warn above
35, refuse above 180); SPY drawdown from the forward-test peak (alert at
-5%, trigger at -10%); forecasts on disk / evaluations on disk; checks
failed.

| Date | Newest week | Series min/max | Anchor spread (d) | SPY drawdown | Forecasts/evals | Fails |
|---|---|---|---|---|---|---|
| 2026-10-27 | 2026-10-23 | 334/338 | 0 | -2.39% | 6/0 | 1 (evaluation coverage) |
| 2026-10-28 | 2026-10-23 | 334/338 | 7 (across both weeks) | -2.39% | 6/0 | 1 (evaluation coverage) |
| 2026-10-29 | 2026-10-23 | 334/338 | 7.6 (across both weeks) | -2.39% | 7/0 | 1 (evaluation coverage) |
| 2026-10-30 | 2026-10-23 | 334/338 | 7.6 (across both weeks) | -2.39% | 7/0 | 1 (evaluation coverage) |
| 2026-10-31 | 2026-10-23 | 334/338 | 7.6 (across both weeks) | -2.39% | 7/0 | 1 (evaluation coverage) |
| 2026-11-01 | 2026-10-30 | 334/338 | 5.7 (across both weeks) | -2.93% | 7/0 | 1 (evaluation coverage) |
| 2026-11-02 | 2026-10-30 | 334/338 | 5.7 (across both weeks) | -2.93% | 7/0 | 1 (evaluation coverage) |
| 2026-11-03 | 2026-10-30 | 334/338 | 5.7 (across both weeks) | -2.93% | 7/0 | 1 (evaluation coverage) |
| 2026-11-04 | 2026-10-30 | 334/338 | 5.7 (across both weeks) | -2.93% | 7/0 | 1 (evaluation coverage) |
| 2026-11-05 | 2026-10-30 | 334/338 | 5.7 (across both weeks) | -2.93% | 7/0 | 1 (evaluation coverage) |
| 2026-11-06 | 2026-10-30 | 334/338 | 5.7 (across both weeks) | -2.93% | 7/0 | 1 (evaluation coverage) |
| 2026-11-07 | 2026-10-30 | 334/338 | 5.7 (across both weeks) | -2.93% | 7/0 | 1 (evaluation coverage) |
| 2026-11-09 | 2026-11-06 | 334/338 | 7.0 (across both weeks) | -5.56% (ALERT) | 7/0 | 1 (evaluation coverage) |
| 2026-11-10 | 2026-11-06 | 334/338 | 7.0 (across both weeks) | -5.56% (ALERT) | 7/0 | 1 (evaluation coverage) |
| 2026-11-11 | 2026-11-06 | 334/338 | 7.0 (across both weeks) | -5.56% (ALERT) | 7/0 | 1 (evaluation coverage) |
| 2026-11-12 | 2026-11-06 | 334/338 | 7.0 (across both weeks) | -5.56% (ALERT) | 7/0 | 1 (evaluation coverage) |
| 2026-11-13 | 2026-11-06 | 334/338 | 7.0 (across both weeks) | -5.56% (ALERT) | 7/0 | 1 (evaluation coverage) |
| 2026-11-14 | 2026-11-06 | 334/338 | 7.0 (across both weeks) | -5.56% (ALERT) | 7/0 | 1 (evaluation coverage) |
| 2026-11-15 | 2026-11-13 | 333/338 | 7.0 (across both weeks) | -3.11% | 7/0 | 1 (evaluation coverage) |
| 2026-11-16 | 2026-11-13 | 333/338 | 7.0 (across both weeks) | -3.11% | 7/0 | 1 (evaluation coverage) |
| 2026-11-17 | 2026-11-13 | 333/338 | 7.0 (across both weeks) | -3.11% | 7/0 | 1 (evaluation coverage) |
| 2026-11-18 | 2026-11-13 | 333/338 | 7.0 (across both weeks) | -3.11% | 7/0 | 1 (evaluation coverage) |
| 2026-11-19 | 2026-11-13 | 333/338 | 7.0 (across both weeks) | -3.11% | 7/0 | 1 (evaluation coverage) |
| 2026-11-20 | 2026-11-13 | 333/338 | 7.0 (across both weeks) | -3.11% | 7/0 | 1 (evaluation coverage) |
| 2026-11-21 | 2026-11-13 | 333/338 | 7.0 (across both weeks) | -3.11% | 7/0 | 1 (evaluation coverage) |
| 2026-11-22 | 2026-11-20 | 333/338 | 7.0 (across both weeks) | -11.40% (URGENT: trigger fired) | 7/0 | 2 (SPY trigger, evaluation coverage) |
| 2026-11-23 | 2026-11-20 | 333/338 | 7.0 (across both weeks) | -11.40% (URGENT: trigger fired) | 7/0 | 2 (SPY trigger, evaluation coverage) |
| 2026-11-24 | 2026-11-20 | 333/338 | 7.0 (across both weeks) | -11.40% (URGENT: trigger fired) | 7/0 | 2 (SPY trigger, evaluation coverage) |
| 2026-11-25 | 2026-11-20 | 333/338 | 7.0 (across both weeks) | -11.40% (URGENT: trigger fired) | 7/0 | 2 (SPY trigger, evaluation coverage) |
| 2026-11-26 | 2026-11-20 | 333/338 | 7.0 (across both weeks) | -11.40% (URGENT: trigger fired) | 7/0 | 2 (SPY trigger, evaluation coverage) |
| 2026-11-27 | 2026-11-20 | 333/338 | 7.0 (across both weeks) | -11.40% (URGENT: trigger fired) | 7/0 | 2 (SPY trigger, evaluation coverage) |
| 2026-11-28 | 2026-11-20 | 333/338 | 7.0 (across both weeks) | -11.40% (URGENT: trigger fired) | 7/0 | 2 (SPY trigger, evaluation coverage) |
| 2026-11-29 | 2026-11-27 | 333/338 | 7.0 (across both weeks) | -6.45% (ALERT; trigger fired 2026-11-20) | 7/0 | 1 (evaluation coverage) |
| 2026-11-30 | 2026-11-27 | 333/338 | 7.0 (across both weeks) | -6.45% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-01 | 2026-11-27 | 333/338 | 7.0 (across both weeks) | -6.45% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-02 | 2026-11-27 | 333/338 | 7.0 (across both weeks) | -6.45% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-03 | 2026-11-27 | 333/338 | 7.0 (across both weeks) | -6.45% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-04 | 2026-11-27 | 333/338 | 7.0 (across both weeks) | -6.45% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-05 | 2026-11-27 | 333/338 | 7.0 (across both weeks) | -6.45% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-07 | 2026-12-04 | 333/338 | 7.0 (across both weeks) | -6.48% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-08 | 2026-12-04 | 333/338 | 7.0 (across both weeks) | -6.48% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-09 | 2026-12-04 | 333/338 | 7.0 (across both weeks) | -6.48% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-10 | 2026-12-04 | 333/338 | 7.0 (across both weeks) | -6.48% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage); WARN lost daily session 2026-12-08 |
| 2026-12-11 | 2026-12-04 | 333/338 | 7.0 (across both weeks) | -6.48% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage); WARN lost daily session 2026-12-08 |
| 2026-12-12 | 2026-12-04 | 333/338 | 7.0 (across both weeks) | -6.48% (ALERT; trigger fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-13 | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-14 | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 8/0 | 1 (evaluation coverage) |
| 2026-12-14 (12:09 UTC) | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage) |
| 2026-12-15 | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage); WARN no daily file for 2026-12-14 |
| 2026-12-16 | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage); WARN no daily file for 2026-12-15 |
| 2026-12-17 | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage) |
| 2026-12-18 | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage) |
| 2026-12-19 | 2026-12-11 | 332/338 | 8.5 (across both weeks) | -9.41% (ALERT; 0.65% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage); WARN no daily tape for 2026-12-17 |
| 2026-12-20 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage); WARN no daily tape for 2026-12-17 |
| 2026-12-21 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 9/0 | 1 (evaluation coverage); WARN no daily tape for 2026-12-17 |
| 2026-12-22 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN evaluation coverage (2 held, 0/40 error_labels); WARN no daily tape for 2026-12-17 |
| 2026-12-23 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN evaluation coverage (2 held, error_labels empty); WARN no daily tape for 2026-12-17 |
| 2026-12-24 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN daily feed: 2026-12-22 settled with no file, needs a dispatched run; WARN evaluation coverage (2 held, error_labels empty); WARN no daily tape for 2026-12-17 |
| 2026-12-25 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 2 (pytest: date-bound test failed; daily tape job blocked by it); WARN daily feed: 2026-12-22 still no file, 2026-12-24 pending; WARN evaluation coverage (2 held, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23 |
| 2026-12-26 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 2 (pytest: date-bound test still failing; daily tape job failed again, no tape for 2026-12-23, 2026-12-24); WARN daily feed: 2026-12-22 still no file; WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
| 2026-12-27 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 2 (pytest: date-bound test still failing; daily tape job still red, no tape for 2026-12-23, 2026-12-24); WARN newest week 9 days old (2026-12-25 holiday held back by design); WARN daily feed: 2026-12-22 still no file; WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
| 2026-12-28 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0 (pytest green again after PR #17); WARN newest week 10 days old (2026-12-25 holiday held back by design); WARN daily feed: 2026-12-22 still no file, job red 4 runs; WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
| 2026-12-29 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN newest week 11 days old (2026-12-25 holiday held back, due 2027-01-02); WARN daily feed: 2026-12-22 still no file, job red 5 runs; WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
| 2026-12-30 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN newest week 12 days old (2026-12-25 holiday held back, due 2027-01-02); WARN daily feed: 2026-12-22 still no file, job red 7 runs, 2026-12-29 pending; WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
| 2026-12-31 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN newest week 13 days old (2026-12-25 holiday held back, due 2027-01-02); WARN daily feed: 2026-12-22 still no file, job red 9 runs, 2026-12-30 not yet written; WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
| 2027-01-01 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN newest week 14 days old (2026-12-25 holiday held back, due 2027-01-02); daily feed recovered 2026-12-22, job green; WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
| 2027-01-02 | 2026-12-18 | 332/338 | 5.5 (across both weeks) | -6.57% (ALERT; 3.81% above trigger, which fired 2026-11-20) | 10/7 | 0; WARN newest week 15 days old (2026-12-25 holiday due from today's weekly run); WARN evaluation coverage (3 unevaluated, error_labels empty); WARN no daily tape for 2026-12-17, 2026-12-22, 2026-12-23, 2026-12-24 |
