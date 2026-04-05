# Student Performance Analysis & Prediction

## Assignment — Part 4: Data Visualization & Machine Learning

An end-to-end data science project that analyses a student performance dataset, produces meaningful visualizations using Matplotlib and Seaborn, and builds a machine learning classifier to predict whether a student will pass or fail.

---

## Features

- **Data Exploration with Pandas** — Loads the dataset, inspects shape and data types, prints summary statistics, compares average subject scores for passing vs failing students, and identifies the top-performing student.
- **Data Visualization with Matplotlib** — Produces 5 plots: a bar chart of average scores per subject, a histogram of math scores with mean line, a scatter plot of study hours vs average score (coloured by pass/fail), a box plot comparing attendance for pass vs fail groups, and a line plot of math and science scores per student.
- **Data Visualization with Seaborn** — Creates a grouped bar plot of average math and science scores split by pass/fail, and a scatter plot with regression lines for attendance vs average score.
- **Machine Learning with scikit-learn** — Trains a Logistic Regression classifier on 80/20 train-test split data (with StandardScaler), evaluates training and test accuracy, prints per-student predictions with correct/wrong indicators, extracts feature coefficients, and predicts pass/fail for a new custom student.

---

## Dataset

The dataset (`students.csv`) contains 15 student records with the following columns:

`name`, `math`, `science`, `english`, `history`, `pe`, `attendance_pct`, `study_hours_per_day`, `passed`

- `passed`: target column — `1` = Pass, `0` = Fail

---

## Folder Structure

```
python-assignment-part4/
├── part4_visualization_ml.ipynb    (strongly preferred over .py)
├── students.csv                    ← the provided dataset; must be committed
├── plot1_bar.png
├── plot2_histogram.png
├── plot3_scatter.png
├── plot4_boxplot.png
├── plot5_line.png
├── plot6_seaborn_bar.png
├── plot7_seaborn_scatter.png
└── README.md
```

---

## Tasks

| Task | Description | Marks |
|------|-------------|-------|
| 1 | Data Exploration with Pandas | 5 |
| 2 | Data Visualization with Matplotlib | 8 |
| 3 | Data Visualization with Seaborn | 4 |
| 4 | Machine Learning with scikit-learn | 8 |
| **Total** | | **25** |

---

## How to Run

1. Open `part4_visualization_ml.ipynb` in Jupyter Notebook.
2. Go to **Kernel → Restart & Run All**.
3. Save the notebook — all plots must be visible as inline outputs before committing.

> **Important:** Do not push the notebook without running all cells first, as this will result in blank plot outputs.

---

## Tech Stack

- Python 3.x
- `pandas` — data loading and exploration
- `matplotlib` — data visualization
- `seaborn` — statistical data visualization
- `scikit-learn` — machine learning (LogisticRegression, StandardScaler, train_test_split)
