# TS-academy-1.1
 EDA on student performance dataset exploring how gender, parental education, lunch type, and test preparation affect Math, Reading, and Writing scores.
#  Student Performance — Exploratory Data Analysis

##  Overview
This project performs an exploratory data analysis (EDA) on a student
performance dataset to uncover patterns and factors that influence
student scores in Math, Reading, and Writing. The analysis examines
how demographic and socioeconomic factors such as gender, race/ethnicity,
parental education level, lunch type, and test preparation affect
academic performance.

---

## Dataset
- **Dataset:** Students Performance
- **Rows:** 1000 
- **Features:** 8 columns

| Column | Description | Type |
|---|---|---|
| `gender` | Student gender | object |
| `race/ethnicity` | Student race/ethnicity group | object |
| `parental level of education` | Highest education level of parent | object |
| `lunch` | Type of lunch (standard / free or reduced) | object |
| `test preparation course` | Whether student completed prep course | object |
| `math score` | Student math exam score (0–100) | int |
| `reading score` | Student reading exam score (0–100) | int |
| `writing score` | Student writing exam score (0–100) | int |

---

##  Objectives
- Understand the distribution of student scores across subjects
- Identify how gender affects performance in Math, Reading, and Writing
- Analyse the impact of parental education level on student scores
- Examine whether test preparation courses improve performance
- Explore the effect of lunch type on academic results

---

## Tech Stack
| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computing |
| Matplotlib / Seaborn | Data visualization |
| Jupyter Notebook | Development environment |

---

##  EDA Highlights
-  Distribution of Math, Reading, and Writing scores
-  Gender-based score comparison
-  Impact of parental education on student performance
-  Lunch type vs average scores
-  Test preparation course vs score improvement

---

## Data Cleaning
- Checked for missing values
- Standardised column names
- Verified data types for all columns


---

## Key Findings
- Female students scored higher in reading and Writing
- Students who completed the test prep course scored significantly higher

---

## Future Work
- Build a regression model to predict student scores
- Perform feature engineering 
- Classify students as pass/fail based on score thresholds
