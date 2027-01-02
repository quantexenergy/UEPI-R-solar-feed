# UEPI-R Solar Flare Risk Monitor

Continuous M/X-Class Flare Risk Assessment (GOES XRS Only)

```
2027-01-02 16:01 UTC | Status: QUIET | P(M1.0+ within 24h): 27.9%
```

---

## Scientific Validation

Castillo, A. (2026). *UEPI-R: Real-Time Early Warning for M- and X-Class Solar Flares Using Causal Regime Detection on GOES XRS Data.*
DOI: [10.22541/essoar.177177373.33605226/v1](https://doi.org/10.22541/essoar.177177373.33605226/v1)

**16-year backtest** (2010-2025 NOAA GOES XRS data; the run cited in the paper). These are in-sample figures: the detector and its probability calibration were tuned on this same period. They are not directly comparable to live operation — see the live track record below.

| Metric | Backtest value (in-sample) |
|--------|-------|
| X-class detection | **97.2%** (137/141) |
| M/X detection | 64-71% (matching dependent) |
| Precision | 39.6% |
| False alert rate | 0.36/day |
| Day-level TSS | 0.69 |
| Brier skill score | 0.38 (calibrated probability) |

**Live performance (independently audited, Feb 21 - Sep 23, 2026):** probability Brier skill 0.17 (hourly scoring; 0.13 scored across all published snapshots), vs 0.08 for NOAA's official daily M-class forecast scored over the same days. The difference was not statistically significant (95% CI -0.01 to +0.20 on ~7 months of live data). Tier calibration verified live against NOAA's science-grade flare list — see the probability table below.

**Out-of-sample check (pre-registered, October 2026):** on Solar Cycle 23 (2002-2008, 2,449 days), a period outside the 2010-2025 tuning window, the daily probability did not beat NOAA's official forecast (Brier skill 0.24 vs 0.29; a statistical tie, 95% CI of the difference -0.11 to +0.02) and scored below a plain recent-X-ray-flux baseline (0.31). The live-period lead over NOAA above should therefore not be read as an established advantage.

UEPI-R identifies elevated flare-risk periods using causal regime detection on GOES XRS flux. During active periods, the system maintains elevated risk state and calibrated probability output. It is not a point-in-time onset predictor.

---

## Live Operational Track Record

All alerts are automatically verified against [NOAA's official flare list](https://services.swpc.noaa.gov/json/goes/primary/xray-flares-7-day.json) after a 24-hour hazard window.

A baseline-window bug inflated false alerts before March 21, 2026 (see note below).
The **Since Fix** column reflects corrected performance.

| Metric | Lifetime | Since Fix (Mar 21) |
|--------|:--------:|:------------------:|
| M-class coverage (at onset) | 54.4% (80/147) | **55.6%** (79/142) |
| M-class advance-notice rate¹ | 90.5% (133/147) | **90.8%** (129/142) |
| Misses: expired-early / late / blind | 55/15/0 | **52/14/0** |
| X-class coverage | 50% (3/6) | **50%** (3/6) |
| X-class hits | 3 | **3** |
| Precision | 37.5% | **43.7%** |
| False alerts/day | 0.53 | **0.44** |
| Median lead time | 6.3h | **6.1h** |
| Alerts | 272 | 222 |
| Distinct flares behind the hits³ | 75 | |
| Time on alert | 18% | |
| Reference rule⁴: M/X coverage at onset | 73.2% (112/153) at 21% time on | |
| Pending | 1 | |

³ *One flare can validate several alerts (the hit rule does not claim flares), so hits exceed the number of different flares behind them.*

⁴ *Reference rule with no detector: stay on alert for 24 hours after the start of every M1.0+ flare. Scored with the same at-onset rule over the same live period, it covers 112/153 M/X flares while on 21% of the time; the UEPI-R alert covers 83/153 while on 18% of the time. The reference rule cannot cover the first flare after a quiet day; it is shown so the alert can be judged against simple flare persistence.*

### Verification Rules

- **Flare threshold:** GOES class >= M1.0 (NOAA classification)
- **Hazard window:** 24 hours from alert onset
- **Hit:** First >= M1.0 flare within hazard window
- **False alert:** No >= M1.0 flare within 24h
- **Miss:** Flare with no active alert at onset
- **Coverage (primary):** Fraction of flares whose onset fell within an active alert window
- **Advance-notice rate¹:** Fraction of flares covered at onset OR preceded by an alert start within 24h
- **Miss mechanisms:** expired-early (alert started ≤24h before onset, window closed too soon) / late (alert ≤6h after) / blind (neither)
- **Pending:** Hazard window not yet expired

Flare onsets through 2026-12-06T22:21:00Z are taken from the NCEI GOES flare summary list. Onsets after that are read from NOAA's 7-day list and saved in the flare log, so they stay in these totals after they leave the 7-day list.

Live alerts (onset on/after 2026-02-12) are timestamped via Git commits prior to flare occurrence; earlier backfilled alerts are excluded from live statistics.

> **Methodology v3 (2026-09-06):** Added the advance-notice rate and miss-mechanism
> breakdown. Live operation through the declining solar cycle showed at-onset coverage
> falling in isolated-flare regimes while advance warnings stayed stable — the misses are
> overwhelmingly early warnings whose alert windows expired before the flare arrived, not
> blind spots. The two metrics separate warning skill from alert-window timing. ¹Advance
> notice uses the same 24h window as the hit rule and is NOT comparable to the preprint's
> 1:1 hazard-window coverage (64–71%).
>
> **Methodology v2 (2026-07-07):** Coverage and miss determination implement the documented
> rules directly (alert active at flare onset), replacing greedy 1:1 matching that
> undercounted storms. Historical `verified.jsonl` records preserved unchanged in all versions.

Full log: [`TRACK_RECORD.md`](TRACK_RECORD.md)

```diff
- FALSE Alert: 2027-01-01 10:16 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-31 01:15 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-30 21:15 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-30 13:15 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-29 05:27 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-28 17:00 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-13 16:00 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-12 21:15 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-12-12 00:30 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-12-03 05:31 UTC  |  No M1.0+ (C8.9 at 09:18)
! MISS Flare: M1.0 at 2026-12-03 05:03 UTC  |  No alert active at onset
+ HIT  Alert: 2026-12-02 11:30 UTC  |  Flare: M1.1 at 2026-12-02 14:58 UTC  |  Lead: 3h 27m
! C-ASSOCIATED Alert: 2026-11-27 19:00 UTC  |  No M1.0+ (C2.1 at 04:19)
- FALSE Alert: 2026-11-20 11:31 UTC  |  No M1.0+ flare within 24h
+ HIT  Alert: 2026-11-19 13:30 UTC  |  Flare: M1.1 at 2026-11-19 13:56 UTC  |  Lead: 25min
! MISS Flare: M2.4 at 2026-11-19 13:14 UTC  |  No alert active at onset
+ HIT  Alert: 2026-11-19 09:00 UTC  |  Flare: M2.4 at 2026-11-19 13:14 UTC  |  Lead: 4h 13m
+ HIT  Alert: 2026-11-19 01:00 UTC  |  Flare: M2.4 at 2026-11-19 13:14 UTC  |  Lead: 12h 13m
+ HIT  Alert: 2026-11-18 13:30 UTC  |  Flare: M2.4 at 2026-11-19 13:14 UTC  |  Lead: 23h 43m
! C-ASSOCIATED Alert: 2026-11-18 05:45 UTC  |  No M1.0+ (C6.6 at 06:12)
! C-ASSOCIATED Alert: 2026-11-17 21:45 UTC  |  No M1.0+ (C7.2 at 00:22)
! MISS Flare: M1.7 at 2026-11-17 21:34 UTC  |  No alert active at onset
+ HIT  Alert: 2026-11-17 16:00 UTC  |  Flare: M1.7 at 2026-11-17 21:34 UTC  |  Lead: 5h 33m
! MISS Flare: M1.1 at 2026-11-17 15:39 UTC  |  No alert active at onset
+ HIT  Alert: 2026-11-17 06:00 UTC  |  Flare: M1.1 at 2026-11-17 15:39 UTC  |  Lead: 9h 38m
+ HIT  Alert: 2026-11-16 16:46 UTC  |  Flare: M1.1 at 2026-11-17 15:39 UTC  |  Lead: 22h 52m
! C-ASSOCIATED Alert: 2026-11-16 07:01 UTC  |  No M1.0+ (C5.3 at 16:23)
! C-ASSOCIATED Alert: 2026-11-13 18:30 UTC  |  No M1.0+ (C4.4 at 06:02)
! C-ASSOCIATED Alert: 2026-11-12 11:30 UTC  |  No M1.0+ (C2.7 at 12:23)
! C-ASSOCIATED Alert: 2026-11-12 03:45 UTC  |  No M1.0+ (C4.9 at 11:03)
! C-ASSOCIATED Alert: 2026-11-11 21:15 UTC  |  No M1.0+ (C7.0 at 03:23)
! MISS Flare: M1.7 at 2026-11-11 21:06 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-11-10 08:31 UTC  |  No M1.0+ (C8.4 at 09:41)
! C-ASSOCIATED Alert: 2026-11-10 00:01 UTC  |  No M1.0+ (C9.3 at 08:11)
! C-ASSOCIATED Alert: 2026-11-09 14:31 UTC  |  No M1.0+ (C9.3 at 08:11)
! C-ASSOCIATED Alert: 2026-11-09 01:16 UTC  |  No M1.0+ (C5.7 at 04:03)
+ HIT  Alert: 2026-11-08 15:46 UTC  |  Flare: M1.1 at 2026-11-08 18:15 UTC  |  Lead: 2h 28m
! MISS Flare: M1.1 at 2026-11-08 15:29 UTC  |  No alert active at onset
+ HIT  Alert: 2026-11-08 08:01 UTC  |  Flare: M1.1 at 2026-11-08 15:29 UTC  |  Lead: 7h 27m
! MISS Flare: M1.7 at 2026-11-08 07:33 UTC  |  No alert active at onset
+ HIT  Alert: 2026-11-07 17:01 UTC  |  Flare: M1.4 at 2026-11-07 17:11 UTC  |  Lead: 10min
+ HIT  Alert: 2026-11-07 12:16 UTC  |  Flare: M1.2 at 2026-11-07 12:26 UTC  |  Lead: 10min
+ HIT  Alert: 2026-11-07 07:46 UTC  |  Flare: M1.2 at 2026-11-07 12:26 UTC  |  Lead: 4h 39m
+ HIT  Alert: 2026-11-07 01:01 UTC  |  Flare: M1.2 at 2026-11-07 12:26 UTC  |  Lead: 11h 24m
! C-ASSOCIATED Alert: 2026-11-06 03:01 UTC  |  No M1.0+ (C5.9 at 00:47)
! C-ASSOCIATED Alert: 2026-11-05 18:46 UTC  |  No M1.0+ (C5.6 at 02:30)
! MISS Flare: M3.5 at 2026-11-05 18:21 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-10-19 09:16 UTC  |  No M1.0+ (C3.5 at 02:36)
! MISS Flare: M1.6 at 2026-10-19 08:54 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-10-18 04:00 UTC  |  No M1.0+ (C3.7 at 06:27)
! C-ASSOCIATED Alert: 2026-10-16 15:49 UTC  |  No M1.0+ (C6.0 at 19:11)
! MISS Flare: M1.3 at 2026-10-16 15:38 UTC  |  No alert active at onset
+ HIT  Alert: 2026-10-16 00:31 UTC  |  Flare: M1.3 at 2026-10-16 15:38 UTC  |  Lead: 15h 06m
+ HIT  Alert: 2026-10-15 16:01 UTC  |  Flare: M1.3 at 2026-10-16 15:38 UTC  |  Lead: 23h 36m
! C-ASSOCIATED Alert: 2026-10-14 02:16 UTC  |  No M1.0+ (C2.8 at 02:00)
! C-ASSOCIATED Alert: 2026-10-13 16:46 UTC  |  No M1.0+ (C6.9 at 01:59)
+ HIT  Alert: 2026-10-10 14:15 UTC  |  Flare: M6.4 at 2026-10-10 14:58 UTC  |  Lead: 42min
! MISS Flare: M1.2 at 2026-10-10 13:56 UTC  |  No alert active at onset
+ HIT  Alert: 2026-10-10 04:45 UTC  |  Flare: M1.2 at 2026-10-10 13:56 UTC  |  Lead: 9h 10m
+ HIT  Alert: 2026-10-10 00:00 UTC  |  Flare: M1.2 at 2026-10-10 13:56 UTC  |  Lead: 13h 55m
+ HIT  Alert: 2026-10-09 13:30 UTC  |  Flare: M1.3 at 2026-10-09 13:55 UTC  |  Lead: 24min
+ HIT  Alert: 2026-10-09 05:45 UTC  |  Flare: M1.3 at 2026-10-09 13:55 UTC  |  Lead: 8h 09m
+ HIT  Alert: 2026-10-08 22:51 UTC  |  Flare: M1.3 at 2026-10-09 13:55 UTC  |  Lead: 15h 03m
+ HIT  Alert: 2026-10-08 15:46 UTC  |  Flare: M1.3 at 2026-10-09 13:55 UTC  |  Lead: 22h 09m
! MISS Flare: M6.7 at 2026-10-08 15:29 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-10-07 13:13 UTC  |  No M1.0+ (C1.6 at 00:45)
! C-ASSOCIATED Alert: 2026-10-06 15:16 UTC  |  No M1.0+ (C7.9 at 12:49)
+ HIT  Alert: 2026-10-05 18:57 UTC  |  Flare: M1.4 at 2026-10-06 05:38 UTC  |  Lead: 10h 40m
! MISS Flare: M1.0 at 2026-10-05 18:36 UTC  |  No alert active at onset
- FALSE Alert: 2026-09-30 03:01 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-09-20 23:15 UTC  |  No M1.0+ (C1.2 at 06:21)
- FALSE Alert: 2026-09-19 19:28 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-09-12 17:33 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-09-08 23:47 UTC  |  No M1.0+ (C3.2 at 10:23)
! C-ASSOCIATED Alert: 2026-09-06 10:47 UTC  |  No M1.0+ (C1.1 at 13:15)
! C-ASSOCIATED Alert: 2026-09-05 15:20 UTC  |  No M1.0+ (C8.5 at 17:31)
! MISS Flare: M1.0 at 2026-09-05 15:04 UTC  |  No alert active at onset
+ HIT  Alert: 2026-09-05 10:47 UTC  |  Flare: M1.0 at 2026-09-05 15:04 UTC  |  Lead: 4h 16m
+ HIT  Alert: 2026-09-04 19:18 UTC  |  Flare: M1.0 at 2026-09-05 15:04 UTC  |  Lead: 19h 45m
! C-ASSOCIATED Alert: 2026-09-04 08:12 UTC  |  No M1.0+ (C7.1 at 11:11)
! MISS Flare: M1.2 at 2026-09-04 07:45 UTC  |  No alert active at onset
+ HIT  Alert: 2026-09-03 12:15 UTC  |  Flare: M1.2 at 2026-09-04 07:45 UTC  |  Lead: 19h 29m
! C-ASSOCIATED Alert: 2026-09-02 19:21 UTC  |  No M1.0+ (C7.7 at 16:14)
! MISS Flare: M3.0 at 2026-09-02 18:57 UTC  |  No alert active at onset
+ HIT  Alert: 2026-09-01 21:22 UTC  |  Flare: M3.0 at 2026-09-02 18:57 UTC  |  Lead: 21h 34m
! C-ASSOCIATED Alert: 2026-08-30 01:34 UTC  |  No M1.0+ (C2.1 at 16:42)
! C-ASSOCIATED Alert: 2026-08-27 02:15 UTC  |  No M1.0+ (C1.3 at 03:41)
! C-ASSOCIATED Alert: 2026-08-26 12:25 UTC  |  No M1.0+ (C5.2 at 01:32)
! MISS Flare: M1.0 at 2026-08-26 12:06 UTC  |  No alert active at onset
+ HIT  Alert: 2026-08-26 06:50 UTC  |  Flare: M1.0 at 2026-08-26 12:06 UTC  |  Lead: 5h 15m
! MISS Flare: M2.2 at 2026-08-26 06:29 UTC  |  No alert active at onset
+ HIT  Alert: 2026-08-24 19:27 UTC  |  Flare: M1.9 at 2026-08-25 01:04 UTC  |  Lead: 5h 36m
! MISS Flare: M1.7 at 2026-08-24 18:51 UTC  |  No alert active at onset
+ HIT  Alert: 2026-08-23 22:23 UTC  |  Flare: M1.7 at 2026-08-24 18:51 UTC  |  Lead: 20h 27m
! C-ASSOCIATED Alert: 2026-08-23 07:14 UTC  |  No M1.0+ (C3.5 at 21:47)
! C-ASSOCIATED Alert: 2026-08-21 21:06 UTC  |  No M1.0+ (C1.4 at 18:14)
+ HIT  Alert: 2026-08-21 02:13 UTC  |  Flare: M1.6 at 2026-08-21 09:09 UTC  |  Lead: 6h 55m
+ HIT  Alert: 2026-08-20 08:02 UTC  |  Flare: M8.1 at 2026-08-20 11:32 UTC  |  Lead: 3h 29m
! MISS Flare: M1.8 at 2026-08-20 07:31 UTC  |  No alert active at onset
+ HIT  Alert: 2026-08-19 13:45 UTC  |  Flare: M1.0 at 2026-08-19 18:24 UTC  |  Lead: 4h 38m
+ HIT  Alert: 2026-08-19 00:50 UTC  |  Flare: M1.0 at 2026-08-19 18:24 UTC  |  Lead: 17h 33m
! C-ASSOCIATED Alert: 2026-08-16 19:19 UTC  |  No M1.0+ (C3.2 at 17:42)
! C-ASSOCIATED Alert: 2026-08-16 03:32 UTC  |  No M1.0+ (C8.2 at 19:02)
! C-ASSOCIATED Alert: 2026-08-15 15:15 UTC  |  No M1.0+ (C3.7 at 03:13)
! C-ASSOCIATED Alert: 2026-08-14 22:18 UTC  |  No M1.0+ (C3.3 at 08:09)
! C-ASSOCIATED Alert: 2026-08-14 07:18 UTC  |  No M1.0+ (C4.3 at 21:45)
- FALSE Alert: 2026-08-02 06:14 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-08-02 01:38 UTC  |  No M1.0+ (C6.3 at 05:19)
! C-ASSOCIATED Alert: 2026-07-31 12:11 UTC  |  No M1.0+ (C1.7 at 13:47)
! C-ASSOCIATED Alert: 2026-07-31 03:56 UTC  |  No M1.0+ (C3.9 at 11:43)
! C-ASSOCIATED Alert: 2026-07-30 16:15 UTC  |  No M1.0+ (C3.9 at 11:43)
! MISS Flare: M1.9 at 2026-07-30 15:53 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-30 06:08 UTC  |  Flare: M1.9 at 2026-07-30 15:53 UTC  |  Lead: 9h 44m
! C-ASSOCIATED Alert: 2026-07-28 04:20 UTC  |  No M1.0+ (C1.7 at 23:36)
! C-ASSOCIATED Alert: 2026-07-27 20:11 UTC  |  No M1.0+ (C5.1 at 03:07)
! C-ASSOCIATED Alert: 2026-07-27 03:45 UTC  |  No M1.0+ (C5.1 at 03:07)
! MISS Flare: M1.0 at 2026-07-27 02:32 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-26 15:49 UTC  |  Flare: M1.0 at 2026-07-27 02:32 UTC  |  Lead: 10h 42m
! MISS Flare: M3.2 at 2026-07-26 15:17 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-07-24 22:07 UTC  |  No M1.0+ (C2.0 at 03:44)
! C-ASSOCIATED Alert: 2026-07-22 19:12 UTC  |  No M1.0+ (C5.3 at 03:24)
+ HIT  Alert: 2026-07-22 04:22 UTC  |  Flare: M3.5 at 2026-07-22 06:27 UTC  |  Lead: 2h 04m
+ HIT  Alert: 2026-07-21 17:56 UTC  |  Flare: M3.5 at 2026-07-22 06:27 UTC  |  Lead: 12h 30m
! MISS Flare: M1.9 at 2026-07-21 17:16 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-21 10:05 UTC  |  Flare: M1.8 at 2026-07-21 17:16 UTC  |  Lead: 7h 10m
+ HIT  Alert: 2026-07-20 20:02 UTC  |  Flare: M3.4 at 2026-07-20 22:15 UTC  |  Lead: 2h 12m
+ HIT  Alert: 2026-07-20 14:58 UTC  |  Flare: M1.1 at 2026-07-20 19:08 UTC  |  Lead: 4h 09m
! MISS Flare: M2.5 at 2026-07-20 14:29 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-07-16 22:07 UTC  |  No M1.0+ (C1.6 at 23:51)
- FALSE Alert: 2026-07-15 21:07 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-07-15 09:25 UTC  |  No M1.0+ (C8.9 at 20:46)
! C-ASSOCIATED Alert: 2026-07-14 12:42 UTC  |  No M1.0+ (C3.3 at 08:35)
! C-ASSOCIATED Alert: 2026-07-12 08:31 UTC  |  No M1.0+ (C2.6 at 13:46)
! MISS Flare: M1.1 at 2026-07-12 07:17 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-12 01:13 UTC  |  Flare: M1.1 at 2026-07-12 07:17 UTC  |  Lead: 6h 03m
! C-ASSOCIATED Alert: 2026-07-10 15:21 UTC  |  No M1.0+ (C1.0 at 03:32)
! C-ASSOCIATED Alert: 2026-07-09 02:42 UTC  |  No M1.0+ (C2.7 at 06:51)
! MISS Flare: M1.1 at 2026-07-09 02:17 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-08 18:11 UTC  |  Flare: M1.1 at 2026-07-09 02:17 UTC  |  Lead: 8h 05m
! MISS Flare: M1.5 at 2026-07-08 17:49 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-07-07 15:29 UTC  |  No M1.0+ (C2.1 at 09:40)
! MISS Flare: M4.0 at 2026-07-07 14:09 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-07-06 03:10 UTC  |  No M1.0+ (C6.1 at 04:55)
+ HIT  Alert: 2026-07-05 16:36 UTC  |  Flare: M1.4 at 2026-07-05 16:41 UTC  |  Lead: 4min
! MISS Flare: M1.4 at 2026-07-05 16:21 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-05 11:31 UTC  |  Flare: M1.4 at 2026-07-05 16:21 UTC  |  Lead: 4h 49m
! MISS Flare: M1.4 at 2026-07-05 10:56 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-05 05:20 UTC  |  Flare: M2.7 at 2026-07-05 05:21 UTC  |  Lead: 0min
! MISS Flare: M1.0 at 2026-07-05 04:41 UTC  |  No alert active at onset
! MISS Flare: M1.3 at 2026-07-05 04:19 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-04 19:29 UTC  |  Flare: X1.2 at 2026-07-04 20:29 UTC  |  Lead: 59min
! MISS Flare: M1.5 at 2026-07-04 19:23 UTC  |  No alert active at onset
! MISS Flare: M1.9 at 2026-07-04 18:36 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-04 08:38 UTC  |  Flare: M1.0 at 2026-07-04 08:41 UTC  |  Lead: 2min
! MISS Flare: M1.8 at 2026-07-04 07:48 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-03 18:29 UTC  |  Flare: M6.3 at 2026-07-03 18:57 UTC  |  Lead: 28min
! MISS Flare: M6.7 at 2026-07-03 17:49 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-03 13:21 UTC  |  Flare: M6.7 at 2026-07-03 17:49 UTC  |  Lead: 4h 27m
! MISS Flare: M1.4 at 2026-07-03 13:03 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-02 23:38 UTC  |  Flare: M1.4 at 2026-07-03 13:03 UTC  |  Lead: 13h 24m
! MISS Flare: M1.2 at 2026-07-02 23:03 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-02 11:12 UTC  |  Flare: M1.2 at 2026-07-02 23:03 UTC  |  Lead: 11h 50m
! MISS Flare: M2.8 at 2026-07-02 10:21 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-01 23:35 UTC  |  Flare: M1.1 at 2026-07-01 23:49 UTC  |  Lead: 14min
! MISS Flare: M8.5 at 2026-07-01 22:57 UTC  |  No alert active at onset
! MISS Flare: M1.8 at 2026-07-01 20:15 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-01 15:25 UTC  |  Flare: M3.5 at 2026-07-01 18:44 UTC  |  Lead: 3h 18m
! MISS Flare: M2.6 at 2026-07-01 14:39 UTC  |  No alert active at onset
! MISS Flare: M1.1 at 2026-07-01 14:22 UTC  |  No alert active at onset
+ HIT  Alert: 2026-07-01 05:34 UTC  |  Flare: M1.1 at 2026-07-01 06:19 UTC  |  Lead: 44min
+ HIT  Alert: 2026-06-30 20:39 UTC  |  Flare: M1.1 at 2026-07-01 06:19 UTC  |  Lead: 9h 39m
! MISS Flare: X1.1 at 2026-06-30 20:34 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-30 13:14 UTC  |  Flare: X1.1 at 2026-06-30 20:34 UTC  |  Lead: 7h 19m
! MISS Flare: M5.8 at 2026-06-30 12:37 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-29 18:15 UTC  |  Flare: M1.4 at 2026-06-29 21:13 UTC  |  Lead: 2h 57m
+ HIT  Alert: 2026-06-29 08:28 UTC  |  Flare: M1.4 at 2026-06-29 21:13 UTC  |  Lead: 12h 44m
+ HIT  Alert: 2026-06-28 21:49 UTC  |  Flare: M1.4 at 2026-06-29 21:13 UTC  |  Lead: 23h 23m
! C-ASSOCIATED Alert: 2026-06-27 09:33 UTC  |  No M1.0+ (C7.4 at 20:53)
! C-ASSOCIATED Alert: 2026-06-26 13:17 UTC  |  No M1.0+ (C3.9 at 09:08)
! C-ASSOCIATED Alert: 2026-06-25 23:59 UTC  |  No M1.0+ (C5.7 at 12:23)
! C-ASSOCIATED Alert: 2026-06-25 15:28 UTC  |  No M1.0+ (C5.7 at 12:23)
! C-ASSOCIATED Alert: 2026-06-25 01:18 UTC  |  No M1.0+ (C6.5 at 14:53)
! C-ASSOCIATED Alert: 2026-06-24 15:24 UTC  |  No M1.0+ (C6.5 at 14:53)
! C-ASSOCIATED Alert: 2026-06-23 22:28 UTC  |  No M1.0+ (C8.7 at 23:18)
! C-ASSOCIATED Alert: 2026-06-21 19:32 UTC  |  No M1.0+ (C2.6 at 22:30)
! MISS Flare: M6.8 at 2026-06-21 19:17 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-21 03:11 UTC  |  Flare: M6.8 at 2026-06-21 19:17 UTC  |  Lead: 16h 05m
! MISS Flare: M2.6 at 2026-06-21 02:25 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-20 21:46 UTC  |  Flare: M2.6 at 2026-06-21 02:25 UTC  |  Lead: 4h 38m
+ HIT  Alert: 2026-06-20 15:34 UTC  |  Flare: M2.6 at 2026-06-21 02:25 UTC  |  Lead: 10h 50m
! MISS Flare: M1.0 at 2026-06-20 14:50 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-20 02:45 UTC  |  Flare: M1.0 at 2026-06-20 14:50 UTC  |  Lead: 12h 04m
! MISS Flare: M1.3 at 2026-06-20 01:26 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-19 20:19 UTC  |  Flare: M1.3 at 2026-06-20 01:26 UTC  |  Lead: 5h 06m
! C-ASSOCIATED Alert: 2026-06-10 23:49 UTC  |  No M1.0+ (C9.0 at 08:22)
! C-ASSOCIATED Alert: 2026-06-09 05:51 UTC  |  No M1.0+ (C3.2 at 06:57)
! C-ASSOCIATED Alert: 2026-06-08 06:55 UTC  |  No M1.0+ (C4.5 at 04:16)
! C-ASSOCIATED Alert: 2026-06-06 14:27 UTC  |  No M1.0+ (C3.3 at 04:10)
! MISS Flare: M1.8 at 2026-06-06 13:40 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-05 16:18 UTC  |  Flare: M1.8 at 2026-06-06 13:40 UTC  |  Lead: 21h 22m
! C-ASSOCIATED Alert: 2026-06-04 00:28 UTC  |  No M1.0+ (C2.6 at 03:41)
+ HIT  Alert: 2026-06-02 17:00 UTC  |  Flare: M9.3 at 2026-06-03 01:22 UTC  |  Lead: 8h 21m
! MISS Flare: M3.3 at 2026-06-02 16:31 UTC  |  No alert active at onset
+ HIT  Alert: 2026-06-02 05:00 UTC  |  Flare: M1.2 at 2026-06-02 09:51 UTC  |  Lead: 4h 50m
! MISS Flare: M1.2 at 2026-06-02 04:42 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-05-30 07:45 UTC  |  No M1.0+ (C4.7 at 11:45)
! C-ASSOCIATED Alert: 2026-05-29 20:00 UTC  |  No M1.0+ (C4.7 at 11:45)
+ HIT  Alert: 2026-05-29 05:15 UTC  |  Flare: M1.1 at 2026-05-29 06:40 UTC  |  Lead: 1h 24m
! C-ASSOCIATED Alert: 2026-05-27 00:00 UTC  |  No M1.0+ (C3.4 at 12:07)
! C-ASSOCIATED Alert: 2026-05-26 12:45 UTC  |  No M1.0+ (C4.7 at 23:39)
! C-ASSOCIATED Alert: 2026-05-25 01:15 UTC  |  No M1.0+ (C1.7 at 06:41)
! C-ASSOCIATED Alert: 2026-05-23 22:15 UTC  |  No M1.0+ (C4.7 at 23:43)
! C-ASSOCIATED Alert: 2026-05-23 05:55 UTC  |  No M1.0+ (C5.5 at 21:57)
! C-ASSOCIATED Alert: 2026-05-22 10:15 UTC  |  No M1.0+ (C3.6 at 05:35)
! MISS Flare: M2.3 at 2026-05-22 10:03 UTC  |  No alert active at onset
+ HIT  Alert: 2026-05-21 18:30 UTC  |  Flare: M2.3 at 2026-05-22 10:03 UTC  |  Lead: 15h 32m
+ HIT  Alert: 2026-05-21 13:30 UTC  |  Flare: M2.3 at 2026-05-22 10:03 UTC  |  Lead: 20h 32m
! C-ASSOCIATED Alert: 2026-05-17 21:00 UTC  |  No M1.0+ (C1.9 at 18:10)
! C-ASSOCIATED Alert: 2026-05-17 03:45 UTC  |  No M1.0+ (C9.7 at 20:42)
+ HIT  Alert: 2026-05-16 16:08 UTC  |  Flare: M1.3 at 2026-05-16 16:22 UTC  |  Lead: 13min
! MISS Flare: M1.9 at 2026-05-16 15:50 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-05-15 12:00 UTC  |  No M1.0+ (C9.4 at 16:05)
! C-ASSOCIATED Alert: 2026-05-15 03:15 UTC  |  No M1.0+ (C9.4 at 16:05)
! C-ASSOCIATED Alert: 2026-05-14 17:31 UTC  |  No M1.0+ (C9.4 at 16:05)
! C-ASSOCIATED Alert: 2026-05-14 11:45 UTC  |  No M1.0+ (C5.1 at 18:21)
! C-ASSOCIATED Alert: 2026-05-14 07:01 UTC  |  No M1.0+ (C5.1 at 18:21)
! C-ASSOCIATED Alert: 2026-05-10 13:45 UTC  |  No M1.0+ (C1.4 at 23:11)
+ HIT  Alert: 2026-05-10 09:45 UTC  |  Flare: M5.7 at 2026-05-10 13:19 UTC  |  Lead: 3h 33m
! C-ASSOCIATED Alert: 2026-05-08 15:58 UTC  |  No M1.0+ (C2.6 at 20:05)
! C-ASSOCIATED Alert: 2026-05-07 14:45 UTC  |  No M1.0+ (C6.0 at 17:45)
! MISS Flare: M2.6 at 2026-05-07 14:20 UTC  |  No alert active at onset
+ HIT  Alert: 2026-05-07 02:00 UTC  |  Flare: M2.6 at 2026-05-07 14:20 UTC  |  Lead: 12h 19m
! C-ASSOCIATED Alert: 2026-05-05 05:45 UTC  |  No M1.0+ (C1.9 at 08:30)
! C-ASSOCIATED Alert: 2026-05-04 01:45 UTC  |  No M1.0+ (C1.5 at 11:33)
! MISS Flare: M1.8 at 2026-05-04 01:13 UTC  |  No alert active at onset
! MISS Flare: M1.9 at 2026-05-04 01:12 UTC  |  No alert active at onset
+ HIT  Alert: 2026-05-03 07:15 UTC  |  Flare: M1.8 at 2026-05-04 01:13 UTC  |  Lead: 17h 57m
! C-ASSOCIATED Alert: 2026-05-02 15:30 UTC  |  No M1.0+ (C8.7 at 18:30)
! C-ASSOCIATED Alert: 2026-05-02 11:07 UTC  |  No M1.0+ (C8.7 at 18:30)
! C-ASSOCIATED Alert: 2026-05-01 15:45 UTC  |  No M1.0+ (C4.2 at 15:31)
! C-ASSOCIATED Alert: 2026-04-30 09:15 UTC  |  No M1.0+ (C3.7 at 09:35)
! C-ASSOCIATED Alert: 2026-04-30 00:45 UTC  |  No M1.0+ (C3.7 at 09:35)
! C-ASSOCIATED Alert: 2026-04-29 05:00 UTC  |  No M1.0+ (C5.1 at 00:24)
! C-ASSOCIATED Alert: 2026-04-28 18:45 UTC  |  No M1.0+ (C5.1 at 04:39)
+ HIT  Alert: 2026-04-28 08:30 UTC  |  Flare: M1.0 at 2026-04-28 12:17 UTC  |  Lead: 3h 46m
+ HIT  Alert: 2026-04-27 23:30 UTC  |  Flare: M1.0 at 2026-04-28 12:17 UTC  |  Lead: 12h 46m
! C-ASSOCIATED Alert: 2026-04-27 07:00 UTC  |  No M1.0+ (C5.4 at 07:38)
! MISS Flare: M1.0 at 2026-04-27 06:39 UTC  |  No alert active at onset
+ HIT  Alert: 2026-04-26 11:30 UTC  |  Flare: M1.4 at 2026-04-26 13:54 UTC  |  Lead: 2h 23m
+ HIT  Alert: 2026-04-26 07:30 UTC  |  Flare: M1.4 at 2026-04-26 13:54 UTC  |  Lead: 6h 23m
+ HIT  Alert: 2026-04-26 00:30 UTC  |  Flare: M1.4 at 2026-04-26 13:54 UTC  |  Lead: 13h 23m
! MISS Flare: M1.3 at 2026-04-26 00:08 UTC  |  No alert active at onset
+ HIT  Alert: 2026-04-25 19:45 UTC  |  Flare: M1.3 at 2026-04-26 00:08 UTC  |  Lead: 4h 22m
+ HIT  Alert: 2026-04-25 13:30 UTC  |  Flare: M1.1 at 2026-04-25 14:22 UTC  |  Lead: 52min
+ HIT  Alert: 2026-04-25 08:15 UTC  |  Flare: M1.1 at 2026-04-25 14:22 UTC  |  Lead: 6h 06m
! MISS Flare: M1.3 at 2026-04-25 07:56 UTC  |  No alert active at onset
+ HIT  Alert: 2026-04-24 17:30 UTC  |  Flare: M6.4 at 2026-04-24 17:54 UTC  |  Lead: 23min
+ HIT  Alert: 2026-04-24 08:15 UTC  |  Flare: M1.9 at 2026-04-24 08:57 UTC  |  Lead: 42min
! MISS Flare: X2.5 at 2026-04-24 08:01 UTC  |  No alert active at onset
+ HIT  Alert: 2026-04-23 23:30 UTC  |  Flare: X2.4 at 2026-04-24 00:51 UTC  |  Lead: 1h 20m
+ HIT  Alert: 2026-04-23 14:00 UTC  |  Flare: M4.9 at 2026-04-23 17:00 UTC  |  Lead: 2h 59m
! MISS Flare: M1.7 at 2026-04-23 13:42 UTC  |  No alert active at onset
+ HIT  Alert: 2026-04-22 23:30 UTC  |  Flare: M1.6 at 2026-04-23 04:24 UTC  |  Lead: 4h 53m
+ HIT  Alert: 2026-04-22 17:30 UTC  |  Flare: M1.6 at 2026-04-23 04:24 UTC  |  Lead: 10h 53m
! C-ASSOCIATED Alert: 2026-04-21 12:01 UTC  |  No M1.0+ (C1.9 at 21:20)
! C-ASSOCIATED Alert: 2026-04-21 06:15 UTC  |  No M1.0+ (C4.0 at 11:45)
- FALSE Alert: 2026-04-17 04:45 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-04-09 08:45 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-04-08 15:52 UTC  |  No M1.0+ (C1.4 at 23:38)
! C-ASSOCIATED Alert: 2026-04-07 18:34 UTC  |  No M1.0+ (C8.7 at 15:31)
+ HIT  Alert: 2026-04-04 19:51 UTC  |  Flare: M1.0 at 2026-04-04 22:54 UTC  |  Lead: 3h 02m
+ HIT  Alert: 2026-04-04 08:00 UTC  |  Flare: M1.2 at 2026-04-04 11:57 UTC  |  Lead: 3h 56m
! MISS Flare: M1.7 at 2026-04-04 07:38 UTC  |  No alert active at onset
+ HIT  Alert: 2026-04-03 19:30 UTC  |  Flare: M7.5 at 2026-04-04 01:07 UTC  |  Lead: 5h 36m
+ HIT  Alert: 2026-04-03 06:00 UTC  |  Flare: M1.3 at 2026-04-03 07:45 UTC  |  Lead: 1h 44m
+ HIT  Alert: 2026-04-03 01:15 UTC  |  Flare: M1.3 at 2026-04-03 07:45 UTC  |  Lead: 6h 29m
+ HIT  Alert: 2026-04-02 18:15 UTC  |  Flare: M1.3 at 2026-04-03 07:45 UTC  |  Lead: 13h 29m
! MISS Flare: M3.5 at 2026-04-02 17:23 UTC  |  No alert active at onset
+ HIT  Alert: 2026-04-01 20:15 UTC  |  Flare: M3.5 at 2026-04-02 17:24 UTC  |  Lead: 21h 08m
! C-ASSOCIATED Alert: 2026-04-01 13:57 UTC  |  No M1.0+ (C8.1 at 19:47)
! C-ASSOCIATED Alert: 2026-03-30 03:15 UTC  |  No M1.0+ (C2.1 at 20:40)
! MISS Flare: X1.4 at 2026-03-30 02:47 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-03-28 03:15 UTC  |  No M1.0+ (C4.1 at 11:18)
! C-ASSOCIATED Alert: 2026-03-27 10:05 UTC  |  No M1.0+ (C3.5 at 18:17)
! C-ASSOCIATED Alert: 2026-03-26 06:30 UTC  |  No M1.0+ (C3.5 at 10:04)
! MISS Flare: M3.9 at 2026-03-26 06:11 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-03-25 00:30 UTC  |  No M1.0+ (C2.2 at 04:12)
! C-ASSOCIATED Alert: 2026-03-24 17:45 UTC  |  No M1.0+ (C3.7 at 00:14)
! C-ASSOCIATED Alert: 2026-03-23 00:00 UTC  |  No M1.0+ (C1.9 at 11:07)
! C-ASSOCIATED Alert: 2026-03-18 08:45 UTC  |  No M1.0+ (C3.6 at 12:53)
! C-ASSOCIATED Alert: 2026-03-18 01:25 UTC  |  No M1.0+ (C3.6 at 12:53)
! C-ASSOCIATED Alert: 2026-03-16 12:15 UTC  |  No M1.0+ (C5.9 at 14:40)
! MISS Flare: M2.7 at 2026-03-16 12:00 UTC  |  No alert active at onset
! C-ASSOCIATED Alert: 2026-03-15 10:00 UTC  |  No M1.0+ (C1.0 at 14:59)
! C-ASSOCIATED Alert: 2026-03-13 20:30 UTC  |  No M1.0+ (C7.5 at 20:33)
! C-ASSOCIATED Alert: 2026-03-13 15:27 UTC  |  No M1.0+ (C8.9 at 20:09)
! C-ASSOCIATED Alert: 2026-03-13 06:02 UTC  |  No M1.0+ (C8.9 at 20:09)
! C-ASSOCIATED Alert: 2026-03-12 08:45 UTC  |  No M1.0+ (C4.2 at 00:57)
! C-ASSOCIATED Alert: 2026-03-10 19:00 UTC  |  No M1.0+ (C1.1 at 00:56)
! C-ASSOCIATED Alert: 2026-03-09 20:45 UTC  |  No M1.0+ (C4.6 at 18:32)
- FALSE Alert: 2026-03-04 05:34 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-03-03 16:51 UTC  |  No M1.0+ (C4.1 at 02:57)
! C-ASSOCIATED Alert: 2026-03-03 10:04 UTC  |  No M1.0+ (C4.1 at 02:57)
! C-ASSOCIATED Alert: 2026-03-03 01:22 UTC  |  No M1.0+ (C2.0 at 15:45)
! C-ASSOCIATED Alert: 2026-03-02 08:56 UTC  |  No M1.0+ (C3.0 at 00:17)
! C-ASSOCIATED Alert: 2026-03-02 04:56 UTC  |  No M1.0+ (C3.0 at 00:17)
! C-ASSOCIATED Alert: 2026-03-01 22:10 UTC  |  No M1.0+ (C4.5 at 04:29)
! C-ASSOCIATED Alert: 2026-03-01 17:16 UTC  |  No M1.0+ (C4.5 at 04:29)
! C-ASSOCIATED Alert: 2026-03-01 09:38 UTC  |  No M1.0+ (C4.5 at 04:29)
! C-ASSOCIATED Alert: 2026-03-01 02:22 UTC  |  No M1.0+ (C5.9 at 07:30)
! C-ASSOCIATED Alert: 2026-02-28 21:38 UTC  |  No M1.0+ (C6.1 at 01:55)
! C-ASSOCIATED Alert: 2026-02-28 09:42 UTC  |  No M1.0+ (C6.1 at 01:55)
! C-ASSOCIATED Alert: 2026-02-28 03:32 UTC  |  No M1.0+ (C6.1 at 01:55)
! C-ASSOCIATED Alert: 2026-02-27 19:53 UTC  |  No M1.0+ (C6.4 at 02:56)
! C-ASSOCIATED Alert: 2026-02-27 09:29 UTC  |  No M1.0+ (C6.4 at 02:56)
! C-ASSOCIATED Alert: 2026-02-26 19:24 UTC  |  No M1.0+ (C3.5 at 12:46)
! C-ASSOCIATED Alert: 2026-02-26 09:21 UTC  |  No M1.0+ (C6.3 at 18:56)
- FALSE Alert: 2026-02-25 15:59 UTC  |  No M1.0+ flare within 24h
! MISS Flare: M2.3 at 2026-02-25 15:35 UTC  |  No alert active at onset
+ HIT  Alert: 2026-02-25 05:27 UTC  |  Flare: M2.3 at 2026-02-25 15:35 UTC  |  Lead: 10h 07m
- FALSE Alert: 2026-02-23 11:53 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-02-22 07:06 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-02-22 01:47 UTC  |  No M1.0+ (C2.2 at 06:20)
! C-ASSOCIATED Alert: 2026-02-21 09:56 UTC  |  No M1.0+ (C2.2 at 06:20)
! C-ASSOCIATED Alert: 2026-02-21 04:53 UTC  |  No M1.0+ (C1.2 at 00:26)
- FALSE Alert: 2026-02-20 14:24 UTC  |  No M1.0+ flare within 24h
- FALSE Alert: 2026-02-20 05:07 UTC  |  No M1.0+ flare within 24h
! C-ASSOCIATED Alert: 2026-02-19 19:53 UTC  |  No M1.0+ (C2.9 at 02:52)
! C-ASSOCIATED Alert: 2026-02-19 07:55 UTC  |  No M1.0+ (C2.9 at 02:52)
! C-ASSOCIATED Alert: 2026-02-18 20:03 UTC  |  No M1.0+ (C2.2 at 20:17)
! C-ASSOCIATED Alert: 2026-02-18 00:00 UTC  |  No M1.0+ (C2.2 at 20:17)
! C-ASSOCIATED Alert: 2026-02-17 18:08 UTC  |  No M1.0+ (C1.8 at 23:07)
! C-ASSOCIATED Alert: 2026-02-17 10:32 UTC  |  No M1.0+ (C1.8 at 23:07)
! C-ASSOCIATED Alert: 2026-02-17 05:14 UTC  |  No M1.0+ (C1.8 at 23:07)
! C-ASSOCIATED Alert: 2026-02-16 14:13 UTC  |  No M1.0+ (C1.0 at 04:43)
+ HIT  Alert: 2026-02-15 21:49 UTC  |  Flare: M2.4 at 2026-02-16 04:03 UTC  |  Lead: 6h 13m
+ HIT  Alert: 2026-02-15 08:02 UTC  |  Flare: M2.4 at 2026-02-16 04:03 UTC  |  Lead: 20h
! C-ASSOCIATED Alert: 2026-02-14 11:45 UTC  |  No M1.0+ (C1.2 at 07:19)
! C-ASSOCIATED Alert: 2026-02-13 11:49 UTC  |  No M1.0+ (C6.0 at 11:02)
! MISS Flare: M1.0 at 2026-02-13 08:28 UTC  |  No alert active at onset
+ HIT  Alert: 2026-02-13 00:00 UTC  |  Flare: M1.0 at 2026-02-13 08:28 UTC  |  Lead: 8h 27m
+ HIT  Alert: 2026-02-12 18:10 UTC  |  Flare: M1.0 at 2026-02-13 08:28 UTC  |  Lead: 14h 17m
! MISS Flare: M1.4 at 2026-02-12 02:29 UTC  |  No alert active at onset
! MISS Flare: M1.4 at 2026-02-11 12:47 UTC  |  No alert active at onset
! MISS Flare: M1.3 at 2026-02-11 00:50 UTC  |  No alert active at onset
! MISS Flare: M1.1 at 2026-02-11 00:29 UTC  |  No alert active at onset
! MISS Flare: M1.2 at 2026-02-10 23:56 UTC  |  No alert active at onset
! MISS Flare: M1.8 at 2026-02-08 11:13 UTC  |  No alert active at onset
```

---

## What UEPI-R Does

UEPI-R monitors GOES XRS irradiance to identify periods of elevated solar flare risk.

- Detects elevated-risk regimes from XRS flux alone (no magnetograms)
- Fully causal (no future data)
- Calibrated P(M1.0+ within 24h) updated every 15 minutes
- Binary risk flag (`red_alert`) for automated downstream triggers
- 97% of X-class flares in the 2010-2025 backtest occurred during flagged risk periods (live: see table above)

Runs automatically every 15 minutes via GitHub Actions.

## Probability Interpretation

The climatological base rate is ~20%: roughly one in five 15-minute samples falls within 24 hours of an M1.0+ flare. Probabilities are isotonically calibrated against 2010-2025 GOES data (backtest Brier skill 0.38, in-sample; independently audited live: 0.17 hourly / 0.13 all-snapshots, Feb-Sep 2026).

| P(M1.0+ 24h) | Level | Observed rate (backtest / live²) | Time in tier (backtest / live²) |
|---|---|---|---|
| < 5% | Low | ~2% / ~5% | ~54% / ~2% |
| 5-20% | Elevated | ~10% / ~11% | ~10% / ~45% |
| 20-50% | Moderate | ~30% / ~33% | ~21% / ~46% |
| 50-80% | High | ~65% / ~54% | ~11% / ~5% |
| > 80% | Very High | ~90% / ~80% | ~4% / ~1% |

² *Live figures from the September 2026 independent audit (Feb 21 - Sep 23, 2026; ~15,300 snapshots scored against NOAA's science-grade GOES flare list). Live time-in-tier differs sharply from the 16-year backtest — in live operation the detector rarely reads below 5%. Calibration nonetheless holds: observed flare rates track the predicted rates in both columns.*

- The 20% base rate means "Moderate" starts at above-average risk.
- `red_alert: true` typically corresponds to probabilities above 20-30%.
- Probabilities are calibrated: a 40% reading means ~40% of similar moments in 2010-2025 were followed by an M1.0+ flare within 24 hours.

**`red_alert` vs `flare_probability`:** The probability reflects overall environmental risk (dominated by background flux level). The `red_alert` flag triggers when the system detects an elevated-risk regime (rising flux + spectral hardening + sustained activity). During active periods, `red_alert` may remain true for hours to days. The probability provides finer granularity within that risk window.

---

## API Access

```bash
curl -s https://raw.githubusercontent.com/quantexenergy/UEPI-R-solar-feed/main/uepi_r_public.json
```

| File | Description |
|------|-------------|
| [`uepi_r_public.json`](uepi_r_public.json) | Current alert state |
| [`uepi_r_public_transitions.json`](uepi_r_public_transitions.json) | Recent transitions |
| [`verified_scorecard.json`](verified_scorecard.json) | Live verification stats |
| [`history/transitions.jsonl`](history/transitions.jsonl) | Full alert history |
| [`history/verified_v4.1.jsonl`](history/verified_v4.1.jsonl) | Verification log (current) |
| [`history/verified_v4.jsonl`](history/verified_v4.jsonl) | Previous verification log (kept unchanged) |
| [`history/verified.jsonl`](history/verified.jsonl) | Pre-v4 verification log (kept unchanged) |
| [`history/noaa_flares.jsonl`](history/noaa_flares.jsonl) | M/X flare log used for the miss list |

---

**Data source:** [NOAA GOES X-Ray Sensor (XRS)](https://www.swpc.noaa.gov/products/goes-x-ray-flux) — GOES-16/17/18 satellites

**Intellectual Property:** U.S. Provisional Application No. 63/949,419 (Dec 28, 2025)

**[Quantex Energy](https://github.com/quantexenergy)**
