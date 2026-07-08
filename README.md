# Resume Screening & Candidate Ranking System

## Overview

This project was developed as part of the Future Interns Machine Learning Internship.

The system automatically screens and ranks candidates based on how well their skills match a given job description. It identifies missing skills, calculates a match percentage, and ranks candidates accordingly.

---

## Features

- Candidate Data Cleaning
- Skill Extraction
- Job Description Matching
- Resume Ranking
- Match Percentage Calculation
- Skill Gap Identification
- Candidate Ranking Visualization
- CSV Export of Results

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- NLTK
- spaCy

---

## Project Structure

```
FUTURE_ML_03/
│
├── data/
│   ├── candidates.csv
│   └── job_description.txt
│
├── models/
├── outputs/
├── src/
│   ├── preprocess.py
│   ├── skill_extractor.py
│   ├── rank_resume.py
│   └── visualize.py
│
├── main.py
├── requirements.txt
└── README.md
```

---

## Dataset

The project uses:

- Candidate dataset (`candidates.csv`)
- Job description (`job_description.txt`)

---

## Workflow

1. Load candidate dataset
2. Clean candidate data
3. Read job description
4. Extract required skills
5. Compare candidate skills with required skills
6. Calculate match percentage
7. Identify missing skills
8. Rank candidates
9. Generate visualization
10. Save ranking results

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Run the Project

```bash
python main.py
```

---

## Outputs

The project generates:

- `outputs/candidate_rankings.csv`
- `outputs/candidate_ranking.png`

---

