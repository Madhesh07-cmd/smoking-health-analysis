# Smoking and Health Analysis Dashboard

**Domain:** Healthcare Analytics | **Tool:** Microsoft Power BI Desktop | **Company brief:** Sapphire IQ

An interactive Power BI dashboard that explores patient-level data on smoking habits, health conditions, cholesterol and blood pressure. It is built for educational and exploratory analysis. It does not make medical diagnoses and does not show that smoking causes any health condition.

## Repository contents

```
smoking-health-analysis/
├── README.md
├── Smoking_Health_Analysis.pbix
├── data/Smoking_Health_Analysis.csv
└── screenshots/
    ├── 1_overview.png
    ├── 2_smoking_patterns.png
    ├── 3_demographics.png
    └── 4_ai_insight.png
```

## Dataset

- 10,000 patient records, 15 columns, diagnosis dates from January 2021 to September 2026.
- Columns: Patient_ID, Age, Gender, Region, Diagnosis_Date, Smoking_Status, Cigarettes_Per_Day, Years_Smoking, Diagnosed_Organ, Health_Condition, BMI, Total_Cholesterol_mg_dL, Systolic_BP_mmHg, Diastolic_BP_mmHg, Resting_Heart_Rate_bpm.
- No missing values and no duplicate rows. Patient IDs are anonymised and the file contains no names.
- "Missing" information is stored as text, not blanks: `No Recorded Organ Condition` and `No Diagnosed Condition`. The KPIs exclude these values on purpose.

## Data model

- `Patients` (the CSV) linked to a `DateTable` calendar through `Diagnosis_Date` (many-to-one, single direction).
- **Calculated columns (DAX):**
  - `Age Group`: 18-29, 30-44, 45-59, 60+
  - `BP Risk Category`: Lower Range, Elevated, High
  - `Pack Years`: (cigarettes per day / 20) x years smoked, for current smokers only
  - `Smoking Exposure Level`: Never smoked, Former (dose unknown), Light (up to 5), Moderate (5-15), Heavy (over 15)
  - `Has Condition`: Yes or No, used by the Key Influencers visual
- **Measures (DAX):** Total Patients, Current Smokers, Patients With Organ Recorded, Patients With Condition, Avg Cigarettes Per Day, Avg Cholesterol, Smoker Share, Condition Rate, and a self-updating headline sentence.
- **BP cut-offs (my own choice, as the brief gave none):** High = systolic 140+ or diastolic 90+; Elevated = systolic 120+ or diastolic 80+; Lower Range = everything else.

## Dashboard pages

| Page | What it shows |
|---|---|
| Overview | Four KPI cards (10,000 patients, 3,015 current smokers, 7,227 with an organ recorded, 5,772 with a condition), a live headline and slicers for gender, region and age group |
| Smoking Patterns | Average cigarettes per day by smoking status, smoking status split, organ-wise condition distribution, average cholesterol by BP category |
| Demographics | Current smokers by age group, and condition rate across smoking exposure levels |
| AI Insight | Key Influencers analysis of what is linked to having a recorded condition |

Slicers are synced across all pages, and a page navigator sits at the top of each one.

## Key findings

- 30% of patients are current smokers, and 58% have a recorded health condition.
- Current smokers average about 17 cigarettes per day. Former smokers and never-smokers appear as 0 because their daily amount was not recorded.
- Lung conditions are the largest group among recorded diagnoses (1,956 of 5,772), led by COPD, Reduced Lung Function and Asthma.
- About 3 in 10 patients currently smoke in every age group (28.6% to 31.4%). The 60+ group has the most smokers only because it is the largest group.
- Average cholesterol is nearly the same across BP categories (195.4, 197.2 and 197.9 mg/dL).
- The share with a recorded condition stays between 55% and 60% at every exposure level.
- Key Influencers found no strong predictor of a recorded condition. Only Region = North appeared, with a small effect (about 60% against 57% overall).

**In short:** in this dataset, condition rates are very similar across smoking status, age, exposure and BP groups. I report this as it is and do not claim a link the data does not show.

## Data notes and limitations

- Former smokers' past cigarettes per day was not recorded, so pack-years can only be estimated for current smokers.
- 49 patients have diastolic BP at or above systolic BP, which is implausible. They were kept and flagged.
- 2026 contains only data up to 30 September.
- The "Other" gender group has only 189 patients, so its percentages are unreliable.
- A "recorded condition" reflects who was diagnosed, not necessarily who is unwell.

## How to open

Open `Smoking_Health_Analysis.pbix` in Power BI Desktop. If it asks for the data source, point it to `data/Smoking_Health_Analysis.csv`.

## Author

Madheshwaran S, AI/ML Intern
