# 📊 Tableau de Bord Décisionnel — Établissement Scolaire (Power BI)

> A strategic Power BI report for school management — covering student performance, teacher workload, course completion, and absenteeism analysis.

---

## 📁 Project Structure

```
project/
│
├── data/
│   ├── students.csv        # 125 students — grades, absences, enrollment, class level
│   ├── teachers.csv        # 21 teachers — subject, contract type, weekly hours, rating
│   └── courses.csv         # 501 course records — scheduled/completed hours, grades, pass/fail
│
├── report/
│   └── school_dashboard.pbix   # Main Power BI file
│
└── README.md
```

---

## 🗃️ Data Sources

### `students.csv`
| Column | Description |
|---|---|
| `student_id` | Unique student identifier (e.g. STU0001) |
| `full_name` | Student full name |
| `birth_date` | Date of birth (DD/MM/YYYY) |
| `gender` | M / F |
| `enrollment_date` | Date of enrollment |
| `class_level` | School level (6ème, 5ème, 2nde, Terminale…) |
| `section` | Class section (A, B, Sciences…) |
| `status` | Actif / Diplômé / Suspendu |
| `average_grade` | Overall average grade (out of 20) |
| `absences_count` | Total number of absences |
| `teacher_id` | Linked teacher (FK → teachers) |

### `teachers.csv`
| Column | Description |
|---|---|
| `teacher_id` | Unique teacher identifier (e.g. TCH001) |
| `full_name` | Teacher full name |
| `hire_date` | Date hired |
| `subject` | Subject taught |
| `department` | Department (Sciences, Lettres…) |
| `class_level_assigned` | Assigned class level |
| `contract_type` | Titulaire / Contractuel |
| `weekly_hours` | Weekly teaching hours |
| `city` | City of assignment |
| `performance_rating` | Evaluation score (out of 5) |

### `courses.csv`
| Column | Description |
|---|---|
| `course_id` | Unique course record identifier |
| `course_name` | Subject/course name |
| `teacher_id` | FK → teachers |
| `student_id` | FK → students |
| `semester` | S1 or S2 |
| `year` | Academic year (e.g. 2022-2023) |
| `scheduled_hours` | Planned course hours |
| `completed_hours` | Actually completed hours |
| `grade` | Grade obtained (out of 20) |
| `pass_fail` | Réussi / Échoué |

---

## ✅ Tasks Overview

### Task 1 — Data Exploration & Profiling
- Import all three files into Power Query
- Enable column profiling on the full dataset
- Identify: missing values, duplicates, wrong types, outliers (grades > 20, negative hours)

### Task 2 — Cleaning & Preparation (Power Query)
- Handle missing values: drop if < 2%; median imputation for grades; `'Inconnu'` for text fields
- Standardize formats: dates → DD/MM/YYYY, title case, trim whitespace
- Fix value inconsistencies (e.g. `'F'`, `'female'`, `'Femme'` → `'F'`)
- Add calculated columns:
  - `age_eleve` — age derived from `birth_date`
  - `anciennete_enseignant` — years since `hire_date`
  - `taux_realisation_cours` — `completed_hours / scheduled_hours × 100`
  - `annee_inscription` — year extracted from `enrollment_date`

### Task 3 — Data Modeling
- Relationships:
  - `students[teacher_id]` → `teachers[teacher_id]` *(Many-to-One)*
  - `courses[student_id]` → `students[student_id]` *(Many-to-One)*
  - `courses[teacher_id]` → `teachers[teacher_id]` *(Many-to-One)*
- Create a DAX date table:
  ```dax
  DimDate = CALENDAR(DATE(2020,1,1), DATE(2025,12,31))
  ```
  Add columns: Year, Month, Quarter, Week

### Task 4 — DAX Measures
All measures stored in a `_Mesures` folder:

| Measure | Description |
|---|---|
| `Total Élèves` | Count of students |
| `Moyenne Générale` | Average grade across all students |
| `Taux de Réussite` | % of passing course records |
| `Élèves à Risque` | Students with low grades and high absences |
| `Heures Moy. par Enseignant` | Average weekly hours per teacher |
| `Top Matières` | Subjects ranked by average grade |
| `Évolution Inscriptions` | Year-over-year enrollment trend |

### Task 5 — Report Pages

**Page 1 — Vue Élèves**
- KPIs: Total students, Overall average, Pass rate, At-risk count
- Bar chart: Distribution by class level and section
- Line chart: Enrollment trends by year
- Scatter: Correlation between absences and average grade
- Donut/Treemap: Distribution by status

**Page 2 — Vue Enseignants**
- KPIs: Total teachers, Average seniority, Avg weekly hours, Avg performance rating
- Bar chart: Distribution by subject and contract type
- Histogram: Performance rating distribution
- Table: Top 5 and Bottom 5 teachers by `performance_rating`

**Page 3 — Vue Cours & Résultats**
- KPIs: Total courses, Avg completion rate, Pass rate by semester
- Stacked bar: Pass/Fail by subject
- Line chart: Average grade evolution by semester and year
- Sorted table: Subjects with average grade ≥ 12

### Task 6 — Dynamic Filters & Interactivity
- Slicers: Academic year, Class level, Subject, Contract type, Semester
- Configured visual interactions per page
- Filter reset button on each page

### Task 7 — Insights & Recommendations
- Identify subjects with highest failure rates → propose improvements
- Flag overloaded and underloaded teachers → suggest redistribution
- Profile at-risk students (absences + grades) → targeted action plan
- Write a 10–15 line conclusions summary on a dedicated **Conclusions** page

---

## 🔧 Requirements

- **Power BI Desktop** (latest version recommended)
- Data files placed in the `data/` folder before opening the `.pbix`
- No external dependencies or custom visuals required

---

## 📌 Notes

- All data is fictional and generated for educational/demo purposes
- Grades are on a scale of 0–20 (French grading system)
- Academic years follow the format `YYYY-YYYY` (e.g. `2022-2023`)
