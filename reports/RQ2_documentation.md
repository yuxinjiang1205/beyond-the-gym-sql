# RQ2: Long Travel vs Non-Travel Periods — Daily Active Calorie Expenditure on Non-Gym Days

**Version:** 4  
**Author:** Peter Jiang  
**Last Updated:** 02/12/2026  

---

## 1. Research Question

**Do non-gym days during long travel periods have higher daily activity levels than ordinary non-gym days?**

This analysis investigates the relationship between long travel periods and daily active calorie expenditure. The primary hypothesis is that Non-Gym Days during long travel periods are associated with higher daily active calorie expenditure than Non-Gym Days outside those periods. Unlike RQ1, which compared Gym Days and Non-Gym Days, RQ2 focuses exclusively on days without recorded Traditional Strength Training activity.

Objectives:

1. Identifying Non-Gym Days within predefined long travel periods.
2. Comparing mean and median daily active calorie expenditure between travel and non-travel groups.
3. Examining how travel-related activities may contribute to differences in daily physical activity.

---

## 2. Data Preparation and Classification

### 2.1 Analysis Period

The analysis covers: **28 September 2024 – 27 October 2026 (inclusive)**

According to RQ1:

- Expected calendar days: **760**
- Recorded daily activity observations: **759**
- Missing daily activity date: **14 April 2025**

### 2.2 Defining long Travel Periods

Three long travel periods were identified using personal travel dates.

| Travel Period | Start Date | End Date | Calendar Days |
|---|---|---|---:|
| France and London | 2024-12-04 | 2024-12-17 | 14 |
| Italy | 2025-04-06 | 2025-04-22 | 17 |
| UK travel with family | 2026-09-25 | 2026-10-08 | 14 |
| **Total** | | | **45** |

Both departure and return dates were included in each travel period.

| travel_day | Classification |
|---|---|
| 0 | Outside the predefined long travel periods |
| 1 | Within a predefined long travel period |

### 2.3 Gym Day Classification

The Gym Day classification remained consistent with RQ1, and only Non-Gym Days (`gym_day = 0`) were included in the RQ2 analysis.

### 2.4 Data Integration

Travel Day and Gym Day classifications were integrated with the daily activity dataset using SQL. All 759 daily observations were retained, and the classification results remained consistent with RQ1 (479 Gym Days and 280 Non-Gym Days).

### 2.5 Comparison Groups

The 280 Non-Gym Days were divided into two groups:

| Group | travel_day | Observations |
|---|---|---:|
| Non-Gym Non-Travel Days | 0 | 237 |
| Non-Gym Travel Days | 1 | 43 |
| **Total** | | **280** |

The three selected travel periods covered 45 calendar days, including one missing daily activity observation and one recorded Gym Day. Neither was included in the comparison.

### 2.6 Measurement

The analysis used the same measurement as RQ1: daily active calorie expenditure (`activeEnergyBurned`), measured in kcal.

---

## 3. Descriptive Statistical Analysis

The analysis compared the two Non-Gym groups using:

- **Observation Count:** Number of recor## 3. Overall Statistics

The analysis compared the number of observations, mean, and median daily active calorie expenditure between the two Non-Gym groups. The same statistical methods established in RQ1 were applied. Mean and median values were rounded to two decimal places for presentation.

---

## 4. Results

### 4.1 Overall Statistics

| Measurement | Non-Gym Non-Travel Days | Non-Gym Travel Days |
|---|---:|---:|
| Number of Days | 237 | 43 |
| Mean Daily Active Calories | 440.12 kcal | **539.31 kcal** |
| Median Daily Active Calories | 393.62 kcal | **541.09 kcal** |

### 4.2 Mean and Median Comparison

Non-Gym Travel Days recorded approximately **99.18 kcal (22.5%)** higher mean daily active calorie expenditure than Non-Gym Non-Travel Days.

The median comparison showed a similar pattern, with a difference of approximately **147.47 kcal (37.5%)**. The median difference was proportionally larger than the mean difference.

---

## 5. Discussion

One possible explanation for the higher daily active calorie expenditure during the selected travel periods is increased walking. From my personal experience, exploring cities, visiting attractions, and moving between destinations involved frequent walking. These activities may help explain the observed differences, although their individual contributions were not measured.

While RQ1 showed that Gym Days generally recorded higher daily active calories, RQ2 further demonstrated that activity levels also varied among Non-Gym Days depending on the circumstances. These findings suggest that travelling and other everyday activities can contribute substantially to my overall physical activity outside structured exercise.

---

## 6. Limitations

### 6.1 Travel Classification

The analysis focused on three selected long travel periods rather than all travel-related activities. Shorter trips may still have occurred on days classified as Non-Travel Days.

### 6.2 Missing Data

One daily activity record was missing on 14 April 2025 during the Italy trip.

### 6.3 Observational Study Design and Generalisability

The findings are based on my personal Apple Health data and cannot be directly generalised to other individuals. Daily observations within the same trip may not be independent.

---

## 7. Conclusion

RQ2 showed that Non-Gym Days during the three selected long travel periods recorded **22.5% higher mean daily active calories and 37.5% higher median daily active calories** than other Non-Gym Days, supporting my original hypothesis.

Together with RQ1, these findings made me realise that gym attendance alone could not fully reflect my overall daily activity levels.
