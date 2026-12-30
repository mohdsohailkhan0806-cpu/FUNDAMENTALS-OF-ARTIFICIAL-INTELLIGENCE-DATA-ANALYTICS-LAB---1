# Fundamentals of Artificial Intelligence & Data Analytics Lab

## Experiment – 01: Student Report Generation Using Python

### Student Details
- **Name:** Mohammed Sohail Ahmed
- **Roll Number:** 25MVCSER0410
- **Year & Semester:** II-II
- **Section:** CSE-B
- **Subject:** Fundamentals of Artificial Intelligence & Data Analytics Lab

---

## Aim

To develop a Python program that reads student details and marks from a CSV file, calculates totals and grades, fetches additional student information using an API, and generates a final student report in JSON format.

## Software Requirements
- Python 3.x
- VS Code / Python IDLE
- CSV file
- Internet connection (for API access)

## Libraries Used

| Library | Purpose |
|---|---|
| argparse | Handles command-line arguments. |
| csv | Reads student records from CSV files. |
| json | Stores the final report in JSON format. |
| sys | Handles system operations and errors. |
| pathlib | Checks file paths. |
| requests | Fetches additional information from an API. |

## Project Files

```text
Experiment-01/
│
├── student_report.py
├── students.csv
├── sample_extra.json
└── report.json
```

## Steps Performed

### 1. Read Student Data
- Read student information from `students.csv`.
- Extract student ID, name, and subject marks.
- Store the information using Python dictionaries.

### 2. Calculate Total and Grades
- Calculate total marks in four subjects.
- Calculate average marks.
- Assign grades based on percentage.
- Identify the best subject for each student.

### 3. Fetch Additional Data Using API
Used JSONPlaceholder API to retrieve additional student information.

API URL:
https://jsonplaceholder.typicode.com/users

### 4. Combine Student Information
Combined student marks and grades with additional information such as email, city, and company name.

### 5. Generate Summary
Calculated:
- Total number of students.
- Class average.
- Grade distribution.
- Topper name.

### 6. Save JSON Report
Saved the final student report in `report.json`.

## Student CSV Data

```csv
id,name,math,science,english,history
1,Asha Rao,88,92,79,85
2,Vikram Singh,67,58,72,64
3,Meera Nair,95,98,91,89
4,Rohan Das,45,52,48,40
5,Priya Iyer,76,81,84,78
```

## How to Run the Program

Install the required library:

```bash
pip install requests
```

Run the Python program:

```bash
python student_report.py
```

Run in offline mode:

```bash
python student_report.py --csv students.csv --out report.json --offline
```

## Output

The program successfully generated the student report.

| Student Name | Total | Average | Grade |
|---|---:|---:|---|
| Sohail | 344 | 86.00 | A |
| Vikram Singh | 261 | 65.25 | C |
| Meera Nair | 373 | 93.25 | A+ |
| Rohan Das | 185 | 46.25 | F |
| Priya Iyer | 319 | 79.75 | B |

**Output message:**
```text
Fetched data from API: https://jsonplaceholder.typicode.com/users
Saved report.json
```

## Result

Successfully developed and executed a Python-based student report generation program using CSV handling, dictionaries, grade calculation, API integration, and JSON file generation.

---

**Student Name:** Mohammed Sohail Ahmed

**Roll Number:** 25MVCSER0410

**Experiment Number:** 01
