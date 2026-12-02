# Data Quality Assessment

**Version:** 2  
**Author:** Peter Jiang  
**Last Updated:** 02/12/2026

---

## 1. Objective

SQL was used to assess the quality of `workouts_analysis` and `daily_activity_analysis` before conducting further analysis.

The assessment focused on missing values, duplicate records, date coverage, measurement unit consistency, and unusual numerical values.

## 2. Initial Quality Checks

| Quality Check | Result |
|---|---|
| NULL values | None identified |
| Empty strings or whitespace-only values | None identified |
| Exact duplicate records | None identified |
| Duplicate daily activity dates | None identified |
| Negative numerical values | None identified |
| Inconsistent measurement units | None identified |

Workout duration was consistently recorded in minutes, while workout-specific and daily active calories were recorded in kcal.

## 3. Date Coverage

**Study Period:** 6 September 2024 – 27 October 2026 (inclusive).

| Measurement | Result |
|---|---:|
| Expected calendar days | 782 |
| Recorded daily activity dates | 781 |
| Missing dates | 1 |

The missing date was identified as **14 April 2025** by checking whether the calendar day following each recorded date existed in the dataset.

Although this method only identifies the first missing date within a consecutive gap, it was sufficient because only one date was missing.

The missing date was also absent from `daily_activity_full`, confirming that the gap was not introduced during date filtering. The reason for the missing record remains unknown.

## 4. Numerical Consistency

### 4.1 Workout Records

No zero or negative values were identified in workout duration or workout-specific active calories.

However, a Walking workout recorded on **7 November 2024** lasted approximately **1,356 minutes (22.6 hours)**. This may indicate that the workout recording was not stopped correctly, although the cause could not be confirmed.

### 4.2 Daily Activity Records

Two dates recorded zero values across all three daily activity measurements.

| Date | Active Calories (kcal) | Exercise Time (min) | Stand Hours |
|---|---:|---:|---:|
| 2025-03-21 | 0 | 0 | 0 |
| 2026-01-11 | 0 | 0 | 0 |

These records may indicate that the Apple Watch was not worn or that activity measurements were incomplete.

### 4.3 Exercise Time and Stand Hours

| Measurement | Minimum | Maximum |
|---|---:|---:|
| Exercise Time | 0 min | 214 min |
| Stand Hours | 0 | 17 |

Stand hours represent the number of hourly intervals containing at least one minute of standing and movement, rather than the total time spent standing.

There was insufficient evidence to classify the maximum recorded values as invalid.

## 5. Data Quality Decisions

| Identified Issue | Decision | Reason |
|---|---|---|
| One missing daily activity record | No imputation | Missing data do not necessarily represent zero activity. |
| Walking workout lasting approximately 1,356 minutes | Retained | The cause of the unusually long duration could not be confirmed. |
| Two dates with zero daily activity measurements | Retained | Incomplete measurements or device non-wear could not be confirmed. |

No records were removed, and no missing values were imputed during the assessment.

## 6. Conclusion

The datasets were considered suitable for further analysis, with the identified data quality issues documented and the original recorded values preserved.
