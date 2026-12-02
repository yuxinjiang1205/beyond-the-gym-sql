# Beyond the Gym: A SQL-Based Analysis of Personal Physical Activity Across Different Life Stages

**Project Proposal Version 5 — 02/12/2026**

| Project Detail | Description |
|---|---|
| Project Type | Personal Data Analytics Portfolio |
| Author | Peter Jiang |
| Primary Tool | SQL (SQLite / DBeaver) |
| Data Source | Apple Health |
| Study Period | 6 September 2024 – 27 October 2026 |

## 1. Project Background and Motivation

Beyond the Gym is my first independent SQL project, exploring my physical activity patterns across different life stages in Canada, Taiwan, and Scotland using personal Apple Health data.

Fitness has always been an important part of my lifestyle. I usually trained five to seven times per week. However, I began to notice some negative aspects of my training habits. Mentally, I felt guilty whenever I skipped a gym session. Physically, I frequently experienced illness following periods of intense training, particularly during my MSc studies.

These experiences made me question how much my regular strength training contributed to my overall daily physical activity and whether I had underestimated the importance of activities outside the gym.

To investigate these questions, I designed four research questions focusing on strength training, travel, different life stages, and dissertation periods.

The SQL queries were written independently, with GitHub Copilot and ChatGPT used to support learning, syntax understanding, documentation, and language refinement.

## 2. Research Questions

### RQ1 — Gym Attendance and Daily Active Calories

**Do gym days have higher average daily active calorie expenditure than non-gym days?**

The analysis will examine:

- Differences in mean and median daily active calories.
- Variation in daily active calories between the two groups.
- Whether some Non-Gym Days exceed the median daily active calories of Gym Days.

**Hypothesis:** Gym Days are associated with higher average daily active calorie expenditure than Non-Gym Days.

Traditional Strength Training records will be used as an indicator of gym attendance, and the analysis will begin on 28 September 2024, when I approximately began attending the gym in Canada.

### RQ2 — Travel and Physical Activity

**Do non-gym days during long travel periods have higher daily activity levels than ordinary non-gym days?**

Three travel periods will be examined:

| Travel Period | Destination |
|---|---|
| 4–17 December 2024 | France and London |
| 6–22 April 2025 | Italy |
| 25 September–8 October 2026 | London and other UK destinations |

The analysis will compare mean and median daily active calories between Non-Gym Days within these travel periods and ordinary Non-Gym Days. Short day trips during my MSc studies will be excluded.

### RQ3 — Physical Activity Across Different Life Stages

**How did physical activity patterns differ across periods of living in Canada, Taiwan, and Scotland?**

| Life Stage | Main Circumstances |
|---|---|
| Canada | Full-time retail employment and IELTS preparation |
| Taiwan | Part-time English teaching and postgraduate preparation |
| Scotland | MSc studies, dissertation work, and relocation |

The analysis will examine:

1. Mean and median daily active calories.
2. Recorded strength-training frequency.
3. Mean and median strength-training duration per training day.
4. Monthly variations in these activity measurements.

### RQ4 — Dissertation and Physical Activity

**How did strength-training behaviour and daily physical activity differ between the early and intensive dissertation periods?**

| Dissertation Period | Start Date | End Date | Calendar Days |
|---|---|---|---:|
| Early Dissertation | 2026-05-01 | 2026-06-29 | 60 |
| Intensive Dissertation | 2026-06-30 | 2026-08-28 | 60 |

The periods were defined based on academic milestones, with the Intensive Dissertation period beginning on 30 June 2026, when I received substantial feedback on my research methodology.

The analysis will examine:

1. Recorded strength-training frequency.
2. Mean and median training duration per training day.
3. Mean and median workout-specific active calories per training day.
4. Mean and median daily active calories across all recorded days.

## 3. Available Data

Two datasets have been extracted from Apple Health:

| Dataset | Main Measurements |
|---|---|
| Workout Dataset | Workout date, activity type, duration, and workout-specific active calories |
| Daily Activity Dataset | Date, daily active calories, exercise minutes, and stand hours |

The XML inspection, variable selection, and extraction procedures are documented separately in the Data Understanding documentation.

## 4. Proposed Analytical Workflow

The project will follow an analytical workflow adapted from CRISP-DM (Cross-Industry Standard Process for Data Mining).

| Stage | Main Activities |
|---|---|
| 1. Data Understanding | Examine the dataset structure and select relevant variables. |
| 2. Data Quality Assessment | Identify missing values, duplicates, inconsistent measurements, and potential anomalies. |
| 3. Data Preparation and Integration | Aggregate workout records where necessary, integrate datasets, and define analytical classifications. |
| 4. Research-Driven Exploratory Analysis | Investigate the four research questions using SQL. |
| 5. Interpretation and Documentation | Interpret findings, acknowledge limitations, and document the analytical process. |

## 5. Expected Deliverables

- SQL analysis scripts.
- Data understanding and quality assessment documentation.
- Research question documentation, including methodology, results, discussion, and limitations.
- An overall project conclusion.
- A GitHub repository presenting the analytical workflow and findings.
