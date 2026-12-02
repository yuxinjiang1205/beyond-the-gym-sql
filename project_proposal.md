# Beyond the Gym: A SQL-Based Analysis of Personal Physical Activity Across Different Life Stages

> **Project Proposal Version 5 - 02/12/2026**

| Project detail | Description |
|---|---|
| Project Type | Personal Activity Data Analytics Portfolio |
| Author | Yuxin Jiang (Peter Jiang) |
| Primary Tool | SQL (SQLite / DBeaver) |
| Data Source | Apple Health |
| Study Period | 6 September 2024 – 27 October 2026 |

## 1. Project Background and Motivation

Beyond the Gym is my personal data analytics portfolio that uses SQL to investigate my daily activity levels across different life stages in Canada, Taiwan, and Scotland.

The data used in this project was exported from the Apple Health application, covering the period from 6 September 2024 to 27 October 2026. The project explores the relationships between daily active calorie expenditure and several factors, including strength training, travelling, different life stages, and dissertation periods.

Fitness has always been an important part of my lifestyle. I maintained a high training frequency, approximately five to seven times per week, to keep myself in good shape. However, I noticed some negative signs of my training habit. Mentally, I felt guilty whenever I skipped a gym session; physically, I regularly got a cold after an intense training period. This happened multiple times, especially during my MSc program.

This background motivated me to think: in terms of maintaining muscle, how much does my high-volume training habit contribute to my average calorie expenditure? To address this, I designed four research questions to transfer the numerical data into my activity level analysis across three distinct life stages: Canada, Taiwan, and Scotland. 

This portfolio was made mainly using SQLite, and it is also my first independent SQL project. GitHub Copilot and ChatGPT were used solely as learning tools for syntax and concept understanding.

## 2. Research Questions
For this project, I propose the following 4 research questions:
### RQ1 — Gym Attendance and Daily Active Calories

**Do gym days have higher average daily active calorie expenditure than non-gym days?**

This is the primary research question of this project. The objective is to compare daily active calories between days with and without recorded gym attendance.

The analysis will investigate:

- Differences in mean and median daily active calories.
- Variation in activity levels between the two groups (gym and non-gym).
- Whether some non-gym days have higher activity levels than gym days.

**Hypothesis:** Gym days are associated with higher average daily active calorie expenditure than non-gym days.

Gym Days will be identified using Apple Health's Traditional Strength Training records as an indicator of gym attendance.
**Note: I signed up for the gym in Canada approximately on the 28th of September, 2024, so the records after on will be used for analysis.**

### RQ2 — Travel and Physical Activity

**Do non-gym days during long travel periods have higher daily activity levels than ordinary non-gym days?**

Three travel periods will be considered:

- **4–17 December 2024:** France and London.
- **6–22 April 2025:** Italy.
- **25 September–8 October 2026:** London and other travel with family.

The analysis will compare daily active calorie expenditure between Non-Gym Days during the three selected travel periods and other Non-Gym Days.
During my MSc program, I solely had day trips to Edinburgh, Glasgow, where are relatively close to Stirling (the city I lived to pursue my MSc). These trips were excluded in RQ2.

### RQ3 — Physical Activity Across Different Life Stages

**How did physical activity patterns differ across periods of living in Canada, Taiwan, and Scotland?**

The three principal life stages are:

- **Canada:** Full-time retail sales associate, prolonged standing, and frequent gym attendance.
- **Taiwan:** Part-time English teaching, followed by a period without employment, alongside regular gym attendance.
- **Scotland:** Postgraduate studies, regular gym attendance, and changing weekday and weekend routines.

The analysis examines physical activity patterns across the three life stages through four main objectives:

1. Comparing mean and median daily active calorie expenditure.
2. Comparing the percentage of recorded days containing **Traditional Strength Training activity**.
3. Comparing mean and median strength-training **duration** per training day.
4. Examining monthly variations in daily active calorie expenditure, strength-training frequency, and mean training duration.

### RQ4 — Dissertation and Physical Activity

**How did strength-training behaviour and daily physical activity differ between the early and intensive dissertation periods?**

This research question examines changes in physical activity during two stages of my MSc dissertation:

| Dissertation Period | Start Date | End Date | Calendar Days |
|---|---|---|---:|
| Early Dissertation Period | 2026-05-01 | 2026-06-29 | 60 |
| Intensive Dissertation Period | 2026-06-30 | 2026-08-28 | 60 |

I set the period boundaries based on my personal dissertation experience. On 30 June 2026, I received substantial feedback related to my modelling framework, followed by further feedback on my written report in August. During the intensive dissertation period, I devoted more time and energy to addressing this feedback and refining my dissertation.

The analysis will investigate four aspects of physical activity:

1. **Strength-Training Frequency:** Comparing the percentage of recorded days containing Traditional Strength Training activity.
2. **Workout Duration:** Comparing mean and median strength-training duration per recorded training day.
3. **Workout-specific Active Calories:** Examining differences in active calorie expenditure recorded during strength-training workouts.
4. **Daily Active Calories:** Comparing overall daily active calorie expenditure between the two periods.

## 3. Available Data

Two CSV datasets have already been extracted from Apple Health:

### 3.1 Workout Dataset

| Selected Column       | XML Source        | Purpose                                                   |
| --------------------- | ----------------- | --------------------------------------------------------- |
| `startDate`           | Workout           | Identify workout dates and times                          |
| `workoutActivityType` | Workout           | Identify workout categories                               |
| `duration`            | Workout           | Measure workout duration                                  |
| `durationUnit`        | Workout           | Identify duration units                                   |
| `active_calories`     | WorkoutStatistics | Measure active calories burned during individual workouts |
| `calorie_unit`        | WorkoutStatistics | Identify energy units                                     |

The `active_calories` value was extracted from the `sum` attribute of the `WorkoutStatistics` element with the type `HKQuantityTypeIdentifierActiveEnergyBurned`. Heart-rate and basal-energy statistics were excluded because they were not required to answer the current research questions.

### 3.2 Daily Activity Dataset

| Selected Column          | XML Source      | Purpose                                  |
| ------------------------ | --------------- | ---------------------------------------- |
| `dateComponents`         | ActivitySummary | Identify observation dates               |
| `activeEnergyBurned`     | ActivitySummary | Measure daily active calorie expenditure |
| `activeEnergyBurnedUnit` | ActivitySummary | Identify energy units                    |
| `appleExerciseTime`      | ActivitySummary | Examine daily exercise minutes           |
| `appleStandHours`        | ActivitySummary | Examine daily stand-hour patterns        |

Exercise minutes and stand hours were retained to support comparisons across different lifestyle periods. Activity goal-related attributes were excluded because the study focused on actual activity measurements rather than goal achievement.

## 4. Proposed Analytical Workflow

This project will adopt a structured, research-driven approach to analysing personal physical activity data using SQL. The workflow will prioritise understanding the dataset before making analytical decisions, ensuring that findings are supported by reliable data and clearly defined assumptions.

### Stage 1 — Data Understanding

The analysis will begin with an examination of the imported datasets to establish a clear understanding of their structure and contents.

This stage will involve:

* Identifying the available tables, columns, and data types.
* Examining representative records to understand how information is stored.
* Establishing the meaning and measurement units of relevant variables.
* Understanding the level of detail represented by each dataset, particularly the distinction between individual workout records and daily activity summaries.

**Objective:** Develop a clear understanding of the available data and determine how it can support the research questions.

### Stage 2 — Data Quality Assessment

Once the datasets are understood, their quality and suitability for analysis will be evaluated. This stage will examine potential issues such as missing values, duplicate records, inconsistent dates, unexpected numerical values, and gaps in data coverage. Particular attention will be given to the reliability of workout records as indicators of gym attendance and the availability of daily activity measurements.

**Objective:** Identify data quality issues and establish which observations can be used reliably in subsequent analyses.

### Stage 3 — Data Preparation and Integration

Following the quality assessment, the datasets will be prepared for analysis. Individual workout records will be summarised at the daily level where necessary, allowing them to be integrated appropriately with daily activity data. Additional contextual information, including travel periods and major lifestyle changes, will be incorporated using clearly defined date ranges. Any transformations, exclusions, or assumptions will be documented to maintain transparency and reproducibility.

**Objective:** Produce a consistent analytical dataset that supports comparisons between gym and non-gym days and across different lifestyle contexts.

### Stage 4 — Research-Driven Exploratory Analysis

SQL will be used to investigate the research questions established in this proposal. The analysis will focus on four areas:

1. **Gym Attendance:** Comparing daily active calorie expenditure between gym and non-gym days.
2. **Travel Behaviour:** Examining whether non-gym days during extended travel periods differ from ordinary non-gym days.
3. **Life Stages:** Exploring physical activity patterns across periods of living in Canada, Taiwan, and Scotland.
4. **Dissertation and Physical Activity:** Comparing strength-training behaviour, workout-specific active calories, and daily activity between the early and intensive dissertation periods.

Analytical methods and SQL techniques will be selected according to the requirements of each research question rather than predetermined solely to demonstrate specific SQL functions.

**Objective:** Identify meaningful patterns, differences, and trends in physical activity while remaining guided by the available evidence.

### Stage 5 — Interpretation and Documentation

The findings will be evaluated in relation to the original research questions and hypotheses. Interpretation will consider relevant limitations, including incomplete activity records, differences in lifestyle circumstances, and the inability to establish causal relationships from observational data alone. The final project will document its methodology, SQL queries, analytical findings, and limitations in a GitHub repository.

**Objective:** Present a transparent, reproducible, and clearly communicated analysis suitable for a professional data analytics portfolio.

## 5. Optional Extensions

### 5.1 Relocation and Physical Activity

A further analysis may investigate changes in strength-training behaviour and daily physical activity during the relocation from Stirling to Glasgow in August–October 2026.

This period involved several residential transitions, temporary changes in gym access, and adjustments to daily routines. Future analysis could examine changes in recorded strength-training frequency and daily active calorie expenditure during selected relocation periods.

This extension is not required to complete the four primary research questions and will only be undertaken if it provides meaningful additional insights.

### 5.2 Bayesian Analysis

A simple Bayesian analysis may be added if it provides meaningful insight beyond the SQL exploratory analysis. It is not a mandatory component of the project.

## 6. Expected Deliverables

The final portfolio will contain:

1. SQLite-based SQL analysis scripts and supporting documentation.
2. Clearly defined research questions and methodology.
3. Tables presenting the main findings.
4. A discussion of findings, limitations, and practical insights.
5. A GitHub repository demonstrating the analytical workflow.

**Project principle:** Reliable data interpretation and practical SQL skills take priority over unnecessary analytical complexity. I aim to apply technical SQL skills in real-life problems.
