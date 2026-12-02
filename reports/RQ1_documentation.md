# RQ1: Gym Days vs Non-Gym Days — Daily Active Calorie Expenditure

**Version:** 5   
**Author:** Peter Jiang    
**Last Updated:** 02/12/2026  

---

## 1. Research Question

**Do gym days have higher average daily active calorie expenditure than non-gym days?**

This analysis investigates the relationship between gym attendance and daily active calorie expenditure. I wanted to examine how much recorded gym activity contributes to my overall daily activity levels and whether days without gym attendance necessarily involve lower active calorie expenditure. The primary hypothesis is that Gym Days are associated with higher average daily active calorie expenditure than Non-Gym Days.

Objectives:

1. Differences in **mean** and **median** daily active calorie expenditure between Gym Days and Non-Gym Days.
2. Differences in the **variability** of daily active calorie expenditure between the two groups.
3. The percentage of Non-Gym Day observations that exceed the Gym Day median active calorie expenditure.

---

## 2. Data Preparation and Classification

### 2.1 Analysis Period

The analysis period covers: **28 September 2024 – 27 October 2026 (inclusive)**

The starting date was selected because my gym membership in Canada began on 28 September 2024. Earlier workout records were excluded to maintain consistency with the project's gym-attendance definition.

Within the analysis period:

| Measurement | Value |
|---|---:|
| Expected Calendar Days | 760 |
| Recorded Daily Activity Observations | 759 |
| Missing Daily Activity Observations | 1 |

The missing observation occurred on **14 April 2025**, which was identified during the Data Quality Assessment and was not imputed.

### 2.2 Gym Day Classification

**Gym Days** were identified using Apple Health workout records classified as: `HKWorkoutActivityTypeTraditionalStrengthTraining`. Accordingly, dates without a corresponding strength-training record were classified as **Non-Gym Days**.

The resulting classification was:

| gym_day | Classification |
|---|---|
| 0 | Non-Gym Day |
| 1 | Gym Day |

### 2.3 Measurement

The primary variable was: `daily_activity_analysis.activeEnergyBurned`

This variable represents daily active energy expenditure, measured in kilocalories (kcal). The analysis used daily active calories rather than summing individual workout calories, avoiding double-counting energy expenditure already included in the daily activity summary.

---

## 3. Statistical Analysis

The analysis compared Gym Days and Non-Gym Days using the following statistics:

| Statistic | Purpose |
|---|---|
| Mean | Measure average daily active calorie expenditure |
| Median | Identify the middle value of each group's daily active calorie observations |
| Sample Variance | Measure squared deviations from the group mean |
| Sample Standard Deviation (SD) | Measure absolute dispersion around the mean in kcal |
| Coefficient of Variation (CV) | Compare dispersion relative to each group's mean |

---

## 4. Results

### 4.1 Overall Statistics

The analysis included **759 daily activity observations**, consisting of 479 Gym Days and 280 Non-Gym Days.

| Measurement | Non-Gym Days | Gym Days |
|---|---:|---:|
| Number of Observations | 280 | 479 |
| Mean Daily Active Calories | 455.36 kcal | **642.06 kcal** |
| Median Daily Active Calories | 415.73 kcal | **584.23 kcal** |
| Sample Variance | 46,987.18 kcal² | 57,356.45 kcal² |
| Sample Standard Deviation | 216.77 kcal | 239.49 kcal |
| Coefficient of Variation | **47.60%** | 37.30% |

### 4.2 Mean and Median Comparison

Gym Days recorded approximately **186.71 kcal (41.0%)** higher mean daily active calorie expenditure than Non-Gym Days.

The median comparison showed a similar pattern, with a difference of approximately **168.51 kcal**.

### 4.3 Variability Comparison

Gym Days had a higher standard deviation by approximately **22.73 kcal**, indicating greater absolute variability. However, Non-Gym Days had a higher coefficient of variation by **10.30 percentage points**, indicating greater relative variability.

### 4.4 High-Activity Non-Gym Days

Non-Gym Days were compared against the Gym Day median of **584.234 kcal** to examine whether substantial daily physical activity occurred without recorded strength training.

| Measurement | Result |
|---|---:|
| Total Non-Gym Days | 280 |
| Non-Gym Days Exceeding the Gym Day Median | 60 |
| Percentage of Non-Gym Days Exceeding the Threshold | **21.43%** |

Approximately **one in five Non-Gym Days** recorded higher daily active calorie expenditure than the median Gym Day.

---

## 5. Discussion

The findings show that Gym Days were associated with higher daily active calorie expenditure. Non-Gym Days showed greater relative variability, which may reflect differences in daily routines and activities.

Interestingly, **60 out of 280 Non-Gym Days (21.43%) exceeded the Gym Day median**. Activities such as walking, travelling, and commuting may contribute to daily active calorie expenditure outside structured exercise.

Before starting this project, I often assumed that missing a gym session meant having a less active day. However, these results challenged my original assumption and made me realise that gym attendance alone might not fully reflect my daily activity levels. RQ2 explores this further by comparing Non-Gym Days during selected extended travel periods with other Non-Gym Days.

---

## 6. Limitations

### 6.1 Gym Day Classification

Gym Days were classified using recorded Traditional Strength Training activity rather than confirmed gym attendance. Non-Gym Days may still include walking, other workouts, and everyday physical activities.

### 6.2 Data Quality

One daily activity observation was missing on 14 April 2025, and two Non-Gym Days recorded zero daily active calories. The original values were retained, and the missing observation was not imputed. Daily active calories are also estimates provided by Apple Health.

### 6.3 Observational Study Design

This analysis was based on my personal Apple Health data, and the findings cannot be generalised to other individuals. Daily active calories included both strength training and other everyday activities, but their individual contributions were not measured separately. Differences in daily routines were not controlled for. Therefore, the findings cannot establish a causal relationship.

---

## 7. Conclusion

RQ1 showed that Gym Days recorded approximately **41.0% higher mean daily active calorie expenditure** than Non-Gym Days, which supports my original hypothesis.

However, **60 out of 280 Non-Gym Days (21.43%) exceeded the Gym Day median**. This finding challenged my original assumption that missing a gym session necessarily meant having a less active day.

Overall, the results suggest that gym attendance alone is not enough to understand my overall daily physical activity levels.
