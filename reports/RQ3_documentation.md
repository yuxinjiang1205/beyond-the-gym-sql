# RQ3: Physical Activity Patterns Across Different Life Stages

**Version:** 2  
**Author:** Peter Jiang    
**Last Updated:** 02/12/2026  

---

## 1. Research Question and Objectives

**How did physical activity patterns differ across periods of living in Canada, Taiwan, and Scotland?**

This analysis examines physical activity patterns across three life stages between 6 September 2024 and 27 October 2026.

Objectives:

1. Compare mean and median daily active calorie expenditure.
2. Compare recorded strength-training day percentages.
3. Compare mean and median strength-training duration per training day.
4. Examine monthly variations in these three measures.

---

## 2. Data Preparation and Classification

### 2.1 Analysis Period

The analysis covers **6 September 2024 to 27 October 2026**, comprising 781 recorded daily observations across 782 calendar days. One missing observation (14 April 2025) was identified and was not imputed.

### 2.2 Life Stage Classification and Background

| Life Stage | Period | Observations |
|---|---|---:|
| Canada | 2024-09-06 – 2025-04-22 | 228 |
| Taiwan | 2025-04-23 – 2025-09-14 | 145 |
| Scotland | 2025-09-15 – 2026-10-27 | 408 |
| **Total** | | **781** |

The three stages reflected different employment, academic, and lifestyle circumstances:

**Canada:** Full-time retail employment in Banff, involved prolonged standing and movement throughout working hours. Daily routines also included walking to work, shops, the gym, and IELTS preparation.

**Taiwan:** Part-time English teaching, combined with regular gym attendance and home-based preparation for postgraduate study. Daily errands generally involved shorter journeys and public transport.

**Scotland:** Postgraduate study at the University of Stirling with daily routines, including campus activities, shopping trips, and travel to Glasgow. The stage also included dissertation work and relocation to Glasgow.

These descriptions are based on my personal recollections, and the strength-training day classification followed the methodology established in RQ1 and subsequently applied in RQ2.

### 2.3 Daily Strength-Training Duration Aggregation

The workout dataset contained 19 dates with multiple (two) recorded strength-training workouts. Durations on the same date were summed to obtain the total training duration per day. Days without recorded strength training were excluded from duration calculations.

### 2.4 Data Validation

The analysis identified **489 recorded strength-training days**: 131 in Canada, 122 in Taiwan, and 236 in Scotland. These counts were consistent with the training frequency analysis. Importantly, no NULL values were identified in daily active calories.

---

## 3. Overall Statistics

The analysis compared mean and median daily active calories, strength-training frequency, and mean and median training duration across the three life stages, using the statistical methods established in RQ1.

Strength-training frequency was calculated as the percentage of recorded days containing Traditional Strength Training activity.

Monthly statistics were calculated for daily active calories (mean), strength-training frequency, and training duration (mean per training day). Observations were grouped by life stage and calendar month, with months spanning two life stages analysed separately.

---

## 4. Results

### 4.1 Overall Statistics

| Metric | Canada | Taiwan | Scotland |
|---|---:|---:|---:|
| Daily observations | 228 | 145 | 408 |
| Mean daily active calories (kcal) | **814.29** | 430.73 | 502.13 |
| Median daily active calories (kcal) | **833.89** | 439.97 | 506.53 |
| Recorded strength-training days | 131 | 122 | 236 |
| Strength-training day percentage | 57.46% | **84.14%** | 57.84% |
| Mean training duration (min) | **83.10** | 59.26 | 55.92 |
| Median training duration (min) | **75.94** | 60.37 | 60.07 |

### 4.2 Key Findings

- **Canada:** Recorded the highest daily active calories and longest training duration, despite having a similar training frequency to Scotland.
- **Taiwan:** Recorded the highest training frequency but the lowest daily active calories.
- **Scotland:** Recorded a nearly identical median training duration to Taiwan, despite having a considerably lower training frequency.

### 4.3 Monthly Activity Patterns

**Canada:** January 2025 recorded the highest monthly mean daily active calories (960.99 kcal). April 2025 contained only three recorded strength-training days.

**Taiwan:** Between May and August 2025, training frequency remained above 80%, while mean training duration gradually decreased from 61.58 to 56.79 minutes.

**Scotland:** Mean daily active calories increased from 390.64 kcal in July 2026 to 582.25 kcal in October, despite training frequency falling to 33.33% in both September and October. October contained only 27 recorded days.

---

## 5. Discussion

### 5.1 Canada: High Daily Activity and Longer Training Duration

During my time in Canada, I worked in retail, which required frequent standing and walking. Walking was also an important part of my daily routine, including commuting to work, grocery shopping, and going to the gym. These activities may help explain the higher daily active calorie expenditure.

The longer recorded training durations were also consistent with my recollection of spending more time at the gym.

### 5.2 Taiwan: High Training Frequency but Lower Daily Activity

During this period, I worked fewer hours, spent more time studying at home, and generally had shorter daily journeys. These differences in my daily routine may help explain why I recorded the lowest daily active calories despite having the highest strength-training frequency.

### 5.3 Scotland: Changing Activity Patterns During Postgraduate Study

The lower daily active calorie expenditure in July and August 2026 coincided with my dissertation work and changes in my daily routine.

Daily active calories increased in September and October despite lower training frequency. Moving to Glasgow, travelling, and changes in everyday walking may help explain this pattern.

### 5.4 Frequency, Duration, and Overall Activity

The results suggest that strength-training frequency alone is not enough to describe my overall physical activity. Training duration and activities outside the gym should also be considered when interpreting differences in daily active calorie expenditure.

---

## 6. Limitations

**Observational Study Design:** The analysis was based on my personal Apple Health data. Explanations related to employment, study, commuting, and lifestyle changes were based on personal recollections. Therefore, the findings cannot establish causal relationships or be directly generalised to other individuals.

**Unequal Observation Periods:** The three life stages covered different lengths of time and seasons. Some monthly observations also covered incomplete calendar months.

**Measurement and Classification:** Daily active calories are estimated values. Recorded strength-training activity may not capture every gym visit, and workout duration does not directly reflect training intensity.

**Workout Duration Aggregation:** Multiple workout durations recorded on the same date were added together. Potential overlaps were not checked, which may have resulted in overestimated training durations.

**Travel Periods:** Travel days were included within their respective life stages and may have influenced the overall results.

---

## 7. Conclusion

RQ3 showed that Canada recorded the highest daily active calories and longest average strength-training duration, while Taiwan had the highest training frequency but the lowest daily active calories. Monthly results also showed that training frequency and daily active calories did not always follow the same trend.

These findings showed that attending the gym more frequently did not necessarily mean having higher daily active calorie expenditure. By considering training frequency, workout duration, and daily active calories together, I gained a clearer understanding of my physical activity patterns across different life stages.
