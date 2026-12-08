# Python Student Performance

A beginner-friendly Python project that reads student marks from a CSV file, calculates totals and averages, assigns grades, identifies the top performer, and creates a text performance report.

## Features
- Reads student records from `student_data.csv`
- Calculates total and average marks for Math, Science, and English
- Assigns grades using the average percentage
- Calculates the class average
- Identifies the top-performing student
- Saves a report to `performance_report.txt`

## Requirements
- Python 3.8 or later
- No third-party packages required

## Run the project
```bash
python student_performance.py
```

Run the command from this repository's folder. The report is generated beside the Python script.

## Grade scale
| Average | Grade |
|---|---|
| 90–100 | A+ |
| 80–89.99 | A |
| 70–79.99 | B |
| 60–69.99 | C |
| 40–59.99 | D |
| Below 40 | F |

## CSV format
The CSV must contain `Student_ID`, `Name`, `Math`, `Science`, and `English` columns. Marks should be numeric values from 0 to 100.

## Project structure
```text
Python-Student-Performance/
├── student_performance.py
├── student_data.csv
├── README.md
├── requirements.txt
└── project-notes/
    └── README.md
```
