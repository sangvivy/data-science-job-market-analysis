# Data Science Job Market Analysis

## Project Overview

This project explores data science-related job postings to understand trends in the job market, including the most frequently requested skills, job locations, seniority levels, and employment arrangements.

The goal is to use data analysis and visualization to identify patterns in employer requirements and gain insights into the skills and opportunities shaping the data science job market.

## Objectives

- Identify the most frequently requested skills in job postings.
- Explore the distribution of job opportunities across locations and countries.
- Examine the seniority levels represented in the dataset.
- Analyze the distribution of remote, hybrid, and onsite opportunities.
- Identify patterns and trends that can help job seekers understand employer expectations.

## Dataset

**Source:** [Data Science Job Postings and Skills – Kaggle](https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills)

The dataset contains three CSV files:

| File | Description |
|---|---|
| `job_postings.csv` | Job titles, companies, locations, seniority levels, and job types. |
| `job_skills.csv` | Skills associated with individual job postings. |
| `job_summary.csv` | Descriptions and summaries of job postings. |

The three files contain 12,217 records each and are linked using the `job_link` identifier.

## Tools and Technologies

- **Python** – Data analysis and processing.
- **Pandas** – Data cleaning, manipulation, and exploration.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Jupyter Notebook** – Interactive analysis and documentation.
- **VS Code** – Development environment.

## Project Structure

```text
data-science-job-market-analysis/
│
├── data/
│   ├── raw/
│   │   ├── job_postings.csv
│   │   ├── job_skills.csv
│   │   └── job_summary.csv
│   │
│   └── processed/
│
├── notebooks/
│   └── week1_data_exploration.ipynb
│
├── visuals/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Methodology

The analysis follows these stages:

1. **Data loading:** Import the three datasets into Pandas DataFrames.
2. **Data inspection:** Examine dataset dimensions, column names, data types, and sample records.
3. **Data validation:** Check missing values, duplicate records, and consistency of job identifiers across datasets.
4. **Data integration:** Combine the datasets using `job_link` as the common identifier.
5. **Data cleaning:** Handle missing values, standardize selected text fields, and prepare job skills for analysis.
6. **Exploratory data analysis:** Investigate job titles, skills, locations, seniority levels, countries, and job types.
7. **Visualization:** Create charts to communicate important patterns and findings.

## Key Research Questions

- Which technical and professional skills appear most frequently in job postings?
- Which job titles are most common?
- Which locations and countries have the highest number of postings?
- What seniority levels are most represented?
- How are opportunities distributed across onsite, remote, and hybrid arrangements?
- What patterns can be observed in the dates jobs were first recorded?

## Data Quality Observations

Initial validation established that:

- Each dataset contains 12,217 records.
- There are no duplicate `job_link` identifiers within the individual datasets.
- The job identifiers match across all three datasets.
- There is one missing job location and five missing skill entries.
- The datasets can be combined using a one-to-one merge on `job_link`.

## Project Outputs

The analysis produces:

- A merged job postings dataset.
- A cleaned skills dataset suitable for frequency analysis.
- Exploratory visualizations.
- A documented summary of data quality and job market patterns.

## How to Run the Project

1. Clone or download this repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Download the dataset from Kaggle and place the three CSV files in `data/raw/`.
4. Open `notebooks/week1_data_exploration.ipynb` in Jupyter Notebook or VS Code.
5. Select the appropriate Python environment.
6. Run all notebook cells to reproduce the analysis and generate the outputs.

## Limitations

The dataset represents a particular collection of job postings and may not capture the entire global data science job market. The analysis also relies on the information available in the original postings. Job titles and descriptions may vary across employers, and not every posting necessarily represents a strictly data science position.

## Project Status

**Week 1: Data Loading, Validation, Cleaning, and Exploratory Data Analysis**

Further analysis will build on the initial findings to develop a deeper understanding of job market requirements and emerging skill patterns.

---

*This project is part of an ongoing data science portfolio project.*