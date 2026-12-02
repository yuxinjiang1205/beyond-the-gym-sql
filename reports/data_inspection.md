# Data Understanding and Extraction

**Version:** 2  
**Author:** Peter Jiang  
**Last Updated:** 02/12/2026

---

## 1. Objective

This was my first time working with XML files. Before extracting the data into CSV files for SQL analysis, I needed to understand the structure of the original Apple Health dataset (`export.xml`) and identify which variables were relevant to my research questions.

## 2. Data Inspection

I used Python's `xml.etree.ElementTree` library to inspect the XML file. Due to its large size, I used `ET.iterparse()` to process the file incrementally. `Counter` and `defaultdict` were used to examine element counts, attributes, and parent-child relationships.

| XML Element | Count | Description |
|---|---:|---|
| `Record` | 1,946,284 | Individual health measurements |
| `Workout` | 546 | Individual workout sessions |
| `WorkoutStatistics` | 1,666 | Measurements associated with individual workouts |
| `ActivitySummary` | 1,364 | Daily activity summaries |

After examining representative records, I identified `Workout`, `WorkoutStatistics`, and `ActivitySummary` as the main sources for this project.

Step-count analysis was postponed because the interval-level records could contain overlapping measurements from different devices, requiring additional data processing.

## 3. Variable Selection

Based on the research questions, I selected the following variables.

### 3.1 Workout Dataset

| Column | Purpose |
|---|---|
| `startDate` | Workout date and time |
| `workoutActivityType` | Workout classification |
| `duration` | Workout duration |
| `durationUnit` | Duration unit |
| `active_calories` | Workout-specific active calories |
| `calorie_unit` | Energy unit |

Workout-specific active calories were extracted from the `sum` attribute of the corresponding `WorkoutStatistics` element.

### 3.2 Daily Activity Dataset

| Column | Purpose |
|---|---|
| `dateComponents` | Daily observation date |
| `activeEnergyBurned` | Daily active calories |
| `activeEnergyBurnedUnit` | Energy unit |
| `appleExerciseTime` | Daily exercise minutes |
| `appleStandHours` | Daily stand hours |

Other measurements, such as heart rate, basal energy, and activity goals, were excluded because they were not required for the research questions.

## 4. Data Extraction and Validation

I used Python's `csv.DictWriter` to extract the selected variables into two CSV files.

| Output File | Records | Columns |
|---|---:|---:|
| `workouts_full.csv` | 546 | 6 |
| `daily_activity_full.csv` | 1,364 | 5 |

Using `csv.DictReader()`, I validated the extraction by checking row counts, column names, and representative values against the original XML records. All sampled checks passed.

The datasets were then filtered according to the selected study period: **6 September 2024 to 27 October 2026 (inclusive)**.

| Output File | Records | Columns |
|---|---:|---:|
| `workouts_analysis.csv` | 545 | 6 |
| `daily_activity_analysis.csv` | 781 | 5 |

The original measurements were retained without aggregation, rounding, or missing-value replacement. Both the original XML file and the unfiltered CSV files were preserved.

## 5. SQLite Import

The extracted CSV files were imported into SQLite using DBeaver. I inspected the table structures to confirm that the selected columns and data types were appropriate for subsequent SQL analysis.

The next stage focused on assessing data quality before conducting the analyses.
