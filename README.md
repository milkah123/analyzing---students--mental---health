
# Analyzing Students' Mental Health (PostgreSQL)

![Illustration of silhouetted heads](mentalhealth.jpg)

## Project Overview
Does studying at a university in a foreign country impact mental health? In 2018, a Japanese international university surveyed its student body to examine how **social connectedness** and **acculturative stress** relate to **depression** among international versus domestic students.

Using **PostgreSQL**, this project explores the `students` survey dataset (`students.csv`) to evaluate whether **length of stay** influences mental health diagnostic scores among international students.

---

## Data Dictionary (Key Fields)

| Field Name | Description |
| :--- | :--- |
| `inter_dom` | Student classification (`Inter` = International, `Dom` = Domestic) |
| `stay` | Current length of stay in years |
| `todep` | Total depression score (PHQ-9 test) |
| `tosc` | Total social connectedness score (SCS test) |
| `toas` | Total acculturative stress score (ASISS test) |

---

## SQL Analysis
To evaluate how length of stay affects international students, the query filters for international respondents (`inter_dom = 'Inter'`), groups records by years of stay (`stay`), and calculates student counts alongside rounded average scores across all three psychological assessments:

```sql
SELECT
    stay,
    COUNT(*) AS count_int,
    ROUND(AVG(todep), 2) AS average_phq,
    ROUND(AVG(tosc), 2) AS average_scs,
    ROUND(AVG(toas), 2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC
LIMIT 9;
```

---

## Query Results

| stay | count_int | average_phq | average_scs | average_as |
| :---: | :---: | :---: | :---: | :---: |
| 10 | 1 | 13.00 | 32.00 | 50.00 |
| 8 | 1 | 10.00 | 44.00 | 65.00 |
| 7 | 1 | 4.00 | 48.00 | 45.00 |
| 6 | 3 | 6.00 | 38.00 | 58.67 |
| 5 | 1 | 0.00 | 34.00 | 91.00 |
| 4 | 14 | 8.57 | 33.93 | 87.71 |
| 3 | 46 | 9.09 | 37.13 | 78.00 |
| 2 | 39 | 8.28 | 37.08 | 77.67 |
| 1 | 95 | 7.48 | 38.11 | 72.80 |

---

## Key Takeaways
* **Early-Stay Cohort Concentration:** Nearly half of the surveyed international students (`95` out of `201`) are in their **first year of stay**, with sample sizes dropping sharply after year 4 (`n = 1` to `3` for stays of 5–10 years).
* **Rising Distress Across Years 1–4:** Among cohorts with larger sample sizes (years 1 through 4), average **acculturative stress** rises steadily from `72.80` (year 1) to `87.71` (year 4), while average **social connectedness** trends downward from `38.11` to `33.93`.
* **Depression Scores:** Average PHQ-9 depression scores climb from `7.48` in year 1 to `9.09` in year 3, reinforcing the study's finding that higher acculturative stress and lower social connectedness align with higher depression risk.

---

## Repository Contents
* `notebook.ipynb` — Complete DataLab SQL analysis notebook with query outputs.
* `students.csv` — Underlying survey dataset.
* `mentalhealth.jpg` — Project header illustration.
