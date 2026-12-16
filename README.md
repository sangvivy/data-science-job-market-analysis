# Data Science Job Market Analysis

## 1. Project Overview

The data science field continues to evolve, with organizations seeking professionals who can work with data, develop analytical solutions, and support data-driven decision-making. Understanding the skills employers request and the types of opportunities available is important for individuals preparing to enter or advance in this field.

This project explores data science-related job postings to identify patterns in employer requirements, job titles, geographical distribution, seniority levels, and employment arrangements.

Using Python, the project combines three datasets, performs data cleaning and validation, conducts exploratory data analysis (EDA), and develops visualizations to communicate the findings.

The analysis focuses on understanding what skills frequently appear in job postings, where opportunities are concentrated, and what characteristics define the available roles.

**Dataset period:** January 12–17, 2024  
**Number of job postings:** 12,217

## 2. Project Objectives

The main objectives are to:

- Identify the most frequently requested technical and professional skills.
- Examine the most common job titles within the dataset.
- Explore the geographical distribution of job opportunities.
- Analyze the distribution of job postings by seniority level.
- Compare onsite, remote, and hybrid employment arrangements.
- Examine the countries contributing the largest number of postings.
- Explore the distribution of postings across their first-seen dates.
- Identify patterns that can help job seekers understand employer expectations.

## 3. Dataset Description

The dataset was obtained from Kaggle:

**Source:** [Data Science Job Postings and Skills](https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills)

It contains three CSV files that provide complementary information about job postings.

| Dataset | Records | Columns | Description |
|---|---:|---:|---|
| `job_postings.csv` | 12,217 | 15 | Job titles, companies, locations, dates, seniority, and employment type. |
| `job_skills.csv` | 12,217 | 2 | Skills associated with each job posting. |
| `job_summary.csv` | 12,217 | 2 | Descriptions and summaries of the job postings. |

The three datasets share a common identifier, `job_link`, which was used to integrate the information.

### Important dataset consideration

The records were first observed between January 12 and January 17, 2024. Therefore, the findings describe the dataset snapshot and should not be interpreted as a representation of current vacancies or the entire global job market.

## 4. Tools and Technologies

The project uses the following technologies:

| Tool | Application |
|---|---|
| Python 3.12.7 | Main programming language for the analysis. |
| Pandas | Data loading, cleaning, transformation, and analysis. |
| NumPy | Numerical operations and data processing. |
| Matplotlib | Creation of data visualizations. |
| Seaborn | Statistical visualization and chart styling. |
| Jupyter Notebook | Interactive analysis and documentation. |
| Visual Studio Code | Development environment. |

## 5. Project Structure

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
│       ├── master_job_postings.csv
│       └── job_skills_long.csv
│
├── notebooks/
│   ├── week1_data_exploration.ipynb
│   └── week1_output_interpretation.ipynb
│
├── visuals/
│   ├── top_10_skills.png
│   ├── top_10_locations.png
│   └── postings_by_seniority.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

The `data/raw/` directory contains the original datasets, while `data/processed/` contains the transformed and merged outputs.

The `notebooks/` directory contains the analysis notebook and a companion notebook explaining the results. The `visuals/` directory stores the generated charts.

*Note: The folder structure above represents the intended project organization. Confirm that the exported files and charts are in these locations before committing the project.*

## 6. Methodology

The analysis was conducted through a series of data preparation and exploration stages.

### 6.1 Data Loading

The three CSV files were imported into Pandas DataFrames.

The initial inspection examined:

- Number of rows and columns.
- Column names.
- Data types.
- First five records.
- General structure of each dataset.

Each dataset contained 12,217 records.

### 6.2 Data Validation

Before merging the datasets, `job_link` was examined to establish whether it could serve as a reliable identifier.

The validation included checking:

- Missing identifiers.
- Duplicate identifiers.
- Number of unique identifiers.
- Consistency of identifiers across the three files.

All three datasets contained 12,217 unique job links, with no missing or duplicated identifiers.

The identifiers also matched across all three datasets.

This confirmed that each job posting had a corresponding skills record and job summary.

### 6.3 Data Integration

The three datasets were combined using `job_link` as the common key.

A one-to-one merge validation was applied to ensure that each job identifier corresponded to exactly one record in each source dataset.

The resulting master dataset contained:

- **12,217 rows**
- **17 columns**
- **0 duplicate job links**

The original number of job postings was preserved after merging.

### 6.4 Data Cleaning

The cleaning process included:

- Checking missing values across the merged dataset.
- Checking complete duplicate records.
- Converting date columns into appropriate datetime formats.
- Standardizing selected text fields.
- Preserving original job titles and location values while creating cleaned versions.
- Splitting comma-separated skills into individual records.
- Removing duplicate skill entries within individual postings.

The date fields `first_seen` and `last_processed_time` were converted to datetime formats to support date-based exploration.

### 6.5 Skills Transformation

The original skills dataset stored multiple skills in a single comma-separated field.

To make skill-frequency analysis possible, the skills were separated into individual records.

The resulting long-format dataset contained:

- 12,212 postings with available skill information.
- 312,246 job-skill records.
- 64,957 distinct normalized skill labels.

This transformation made it possible to count how many job postings mentioned each skill.

### 6.6 Exploratory Data Analysis

Exploratory analysis was conducted to answer seven main research questions:

1. Which skills appear most frequently in job postings?
2. Which job titles occur most frequently?
3. Which locations have the highest number of postings?
4. Which seniority levels are most represented?
5. How are postings distributed by employment type?
6. Which countries contribute the most postings?
7. When were the job postings first observed?

### 6.7 Data Visualization

Three visualizations were developed to communicate important findings:

- Top 10 most frequently requested skills.
- Top 10 job locations.
- Distribution of job postings by seniority level.

## 7. Research Questions and Findings

### 7.1 Which skills are most frequently requested by employers?

The analysis identified Python and SQL as the two most frequently recorded skills.

The top 15 skills were:

| Rank | Skill | Number of postings |
|---:|---|---:|
| 1 | Python | 4,755 |
| 2 | SQL | 4,520 |
| 3 | Data analysis | 3,227 |
| 4 | Machine learning | 2,632 |
| 5 | Communication | 2,489 |
| 6 | Data visualization | 2,267 |
| 7 | Project management | 1,715 |
| 8 | AWS | 1,714 |
| 9 | Communication skills | 1,708 |
| 10 | Data engineering | 1,698 |
| 11 | Tableau | 1,671 |
| 12 | Data science | 1,656 |
| 13 | R | 1,528 |
| 14 | Data modeling | 1,498 |
| 15 | Data management | 1,457 |

**Interpretation**

Python appeared in 4,755 postings, making it the most frequently recorded skill. SQL followed closely with 4,520 postings.

The prominence of these two skills suggests that programming and database querying are important capabilities across the roles represented in the dataset.

Data analysis and machine learning also feature prominently, highlighting the importance of analytical and predictive modelling capabilities.

Communication, project management, and data visualization demonstrate that employers also mention professional and information-presentation skills.

An interesting observation is that communication and communication skills appear as separate labels. These may represent similar capabilities, but they were not combined in this analysis.

**Key takeaway:** Programming, database querying, data analysis, and machine learning are prominent skill requirements in the sampled job postings.

### 7.2 Which job titles are most common?

The most frequently occurring job titles include:

| Rank | Job title | Number of postings |
|---:|---|---:|
| 1 | Senior Data Engineer | 285 |
| 2 | Senior Data Analyst | 163 |
| 3 | Data Engineer | 149 |
| 4 | Senior MLOps Engineer | 138 |
| 5 | Data Analyst | 137 |
| 6 | Data Scientist | 128 |
| 7 | Lead Data Engineer | 123 |
| 8 | Senior Data Scientist | 119 |
| 9 | Data Architect | 111 |
| 10 | Staff Machine Learning Engineer, Series A | 101 |

**Interpretation**

Senior Data Engineer was the most frequently occurring exact job title, with 285 postings.

Data engineering and data analyst positions feature strongly among the most common roles. Machine learning engineering and MLOps positions are also represented.

This indicates that the dataset covers a broad range of occupations within the data and technology landscape rather than focusing exclusively on Data Scientist positions.

**Key takeaway:** Data engineering, analytics, and machine learning-related roles are prominent in the job postings examined.

### 7.3 Which locations have the highest number of job postings?

The leading job locations were:

| Rank | Location | Number of postings |
|---:|---|---:|
| 1 | New York, NY | 280 |
| 2 | Chicago, IL | 232 |
| 3 | London, England, United Kingdom | 232 |
| 4 | San Francisco, CA | 199 |
| 5 | Washington, DC | 173 |
| 6 | Austin, TX | 169 |
| 7 | Seattle, WA | 164 |
| 8 | Dallas, TX | 158 |
| 9 | Boston, MA | 153 |
| 10 | Atlanta, GA | 151 |

**Interpretation**

New York, NY recorded the highest number of postings, with 280. Chicago and London followed with 232 postings each.

Several major US cities appear among the leading locations, while London is also strongly represented.

This geographical distribution is consistent with the large proportion of postings originating from the United States.

**Key takeaway:** Job postings in this sample are concentrated in major urban locations, particularly in the United States.

### 7.4 Which seniority levels are most represented?

| Seniority level | Number of postings | Percentage |
|---|---:|---:|
| Mid senior | 10,919 | 89.38% |
| Associate | 1,298 | 10.62% |
| **Total** | **12,217** | **100%** |

**Interpretation**

Mid senior positions account for approximately 89.38% of the dataset, while associate positions account for 10.62%.

This shows a considerable imbalance between the two seniority categories.

For individuals beginning their careers, this finding is important because the dataset contains substantially fewer associate-level opportunities than mid-seniority roles.

However, the available categories are limited to Associate and Mid senior. The findings should not be interpreted as a complete distribution of all career levels.

**Key takeaway:** The dataset is heavily weighted towards mid-seniority positions, with comparatively fewer associate-level opportunities.

### 7.5 How are job opportunities distributed by employment type?

| Job type | Number of postings | Percentage |
|---|---:|---:|
| Onsite | 12,188 | 99.76% |
| Remote | 18 | 0.15% |
| Hybrid | 11 | 0.09% |
| **Total** | **12,217** | **100%** |

**Interpretation**

Onsite opportunities dominate the dataset, accounting for 99.76% of all postings.

Remote and hybrid positions represent a very small proportion of the records.

This is an important characteristic of the dataset because it suggests that the sampled postings provide very limited information about remote and hybrid opportunities.

The finding should be interpreted cautiously. It may reflect the dataset's collection process, search criteria, or observation period rather than the actual distribution of working arrangements across the wider labour market.

**Key takeaway:** The dataset is overwhelmingly dominated by onsite job postings.

### 7.6 Which countries have the highest number of postings?

| Rank | Country | Number of postings | Percentage |
|---:|---|---:|---:|
| 1 | United States | 10,291 | 84.24% |
| 2 | United Kingdom | 995 | 8.14% |
| 3 | Canada | 630 | 5.16% |
| 4 | Australia | 301 | 2.46% |

**Interpretation**

The United States accounts for 84.24% of the job postings, making it the largest contributor by a considerable margin.

The United Kingdom follows with 8.14%, while Canada and Australia contribute smaller proportions.

This demonstrates a strong geographical imbalance in the dataset.

Consequently, the findings are more representative of the sampled US job market than of the global data science employment landscape.

**Key takeaway:** The United States dominates the dataset, which should be considered when interpreting geographical comparisons and overall findings.

### 7.7 When were the job postings first observed?

The `first_seen` field records when a job posting was first observed in the dataset.

| First-seen date | Number of postings |
|---|---:|
| January 12, 2024 | 1,722 |
| January 13, 2024 | 4,946 |
| January 14, 2024 | 3,194 |
| January 15, 2024 | 871 |
| January 16, 2024 | 1,211 |
| January 17, 2024 | 273 |

**Interpretation**

January 13 recorded the highest number of first-seen postings, with 4,946. January 14 followed with 3,194, while January 17 recorded the lowest number.

The results show that the number of records varied across the six-day observation period.

However, `first_seen` does not necessarily represent the original publication date of a job vacancy. It indicates when the dataset first recorded the posting.

The observation period is also too short to establish long-term hiring patterns or seasonal trends.

**Key takeaway:** January 13 had the highest number of postings first observed in the dataset, but the short observation window limits further temporal conclusions.

## 8. Data Quality Assessment

Data quality checks were conducted to assess the reliability and consistency of the source datasets.

### Summary of validation results

| Validation check | Result |
|---|---|
| Total records per source dataset | 12,217 |
| Missing `job_link` values | 0 |
| Duplicate `job_link` values | 0 |
| Matching identifiers across datasets | Yes |
| Complete duplicate rows after merging | 0 |
| Duplicate job links after merging | 0 |
| Missing job locations | 1 |
| Missing job skills | 5 |
| Missing job summaries | 0 |
| Final merged dataset | 12,217 rows × 17 columns |

**Interpretation**

The validation results indicate that the three source datasets were structurally consistent and could be integrated without losing or duplicating job records.

Only a small number of missing values were identified in the location and skills fields.

Although the dataset is suitable for the exploratory analysis conducted, the missing values and potential inconsistencies in text labels should be considered in subsequent analysis.

## 9. Visualization and Interpretation

The project produced three main visualizations.

### 9.1 Top 10 Most Frequently Requested Skills

![Top 10 Skills](visuals/top_10_skills.png)

The chart compares the ten most frequently recorded skills across job postings.

Python and SQL appear at the top, followed by data analysis and machine learning.

The visualization reinforces the importance of programming, querying, and analytical skills in the sampled job postings.

### 9.2 Top 10 Job Locations

![Top 10 Job Locations](visuals/top_10_locations.png)

The chart highlights the ten locations with the highest numbers of job postings.

New York, NY leads the ranking, followed by Chicago and London.

The visualization makes the geographical concentration of opportunities easier to compare.

### 9.3 Job Postings by Seniority Level

![Job Postings by Seniority](visuals/postings_by_seniority.png)

The chart illustrates the difference between Mid senior and Associate positions.

The large difference in bar heights demonstrates that the dataset is strongly weighted towards mid-seniority roles.

This is important when interpreting the job market findings from the perspective of individuals entering the profession.

## 10. Overall Findings

The exploratory analysis produced several important observations.

**1. Technical skills are prominent.**

Python and SQL are the most frequently recorded skills. Data analysis, machine learning, and data visualization also feature prominently, indicating the importance of technical and analytical capabilities.

**2. Data engineering and analytics roles are strongly represented.**

Senior Data Engineer is the most frequently occurring exact job title. Data Analyst, Data Engineer, MLOps Engineer, and Data Scientist positions also appear among the leading titles.

**3. Job opportunities are geographically concentrated.**

The United States accounts for 84.24% of the postings. New York, NY has the highest number of postings among the locations examined.

**4. The dataset contains considerably more mid-seniority positions.**

Mid senior roles represent 89.38% of the records, compared with 10.62% for Associate positions.

**5. Onsite work dominates the sample.**

Almost all postings are classified as onsite, with remote and hybrid positions accounting for less than 1% combined.

**6. The observation period is limited.**

The records were first observed over six days in January 2024. This limits the ability to identify long-term changes in employer demand.

### What these findings mean

Taken together, the findings suggest that individuals preparing for data-related careers should develop a combination of programming, database, analytical, and communication skills.

They also highlight the importance of looking beyond the traditional Data Scientist title, since the dataset includes a substantial representation of data engineering, analytics, and machine learning-related occupations.

However, the geographical and seniority imbalances mean that these findings should be interpreted within the context of the sampled postings.

## 11. Limitations

Several limitations should be considered when interpreting the results.

- **Age of the dataset:** The records were first observed in January 2024 and may not reflect current employer requirements.
- **Geographical imbalance:** The United States contributes 84.24% of the postings, limiting global representativeness.
- **Employment-type imbalance:** Remote and hybrid roles are significantly underrepresented.
- **Seniority imbalance:** Associate-level roles account for only 10.62% of the records.
- **Short observation period:** Six days of first-seen records are insufficient for identifying long-term hiring trends.
- **Skill-label variation:** Similar skills may appear under different names, affecting frequency counts.
- **Job-title variation:** Exact text matching treats differently worded but similar job titles as separate categories.
- **Scope of job roles:** Not every posting necessarily represents a strictly data science occupation.

These limitations do not invalidate the analysis. They define the scope within which the findings can reasonably be interpreted.

## 12. Project Outputs

The project generates the following outputs:

| Output | Description |
|---|---|
| `master_job_postings.csv` | Integrated dataset containing job details, skills, and summaries. |
| `job_skills_long.csv` | Transformed dataset containing individual job-skill records. |
| `top_10_skills.png` | Visualization of the most frequently recorded skills. |
| `top_10_locations.png` | Visualization of locations with the most postings. |
| `postings_by_seniority.png` | Visualization of postings by seniority level. |

## 13. How to Run the Project

### Step 1: Clone the repository

```bash
git clone <your-repository-url>
cd data-science-job-market-analysis
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

### Step 3: Activate the environment

For Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 4: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Download the dataset

Download the three CSV files from the Kaggle dataset:

https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills

Place them in the following directory:

```text
data/raw/
```

The files should be named:

- `job_postings.csv`
- `job_skills.csv`
- `job_summary.csv`

### Step 6: Open the notebook

Open the following notebook in Visual Studio Code or Jupyter:

```text
notebooks/week1_data_exploration.ipynb
```

Select the Python environment and execute all cells.

The notebook will load the data, perform validation and cleaning, conduct exploratory analysis, and generate the outputs.

The companion notebook, `week1_output_interpretation.ipynb`, provides written explanations of the results.

## 14. Future Work

The initial exploration establishes a foundation for further analysis.

Possible next steps include:

- Comparing required skills across different job titles.
- Investigating how skill requirements differ between Associate and Mid senior roles.
- Examining differences in job requirements across countries.
- Grouping related skill labels to improve skill-frequency analysis.
- Exploring relationships between job titles, seniority, and employment arrangements.
- Applying text analysis to job summaries to identify recurring employer requirements.

These extensions would provide a deeper understanding of how technical and professional requirements vary across data-related occupations.

## 15. Conclusion

This project successfully established a data foundation for exploring the data science job market.

The three source datasets were inspected, validated, and integrated into a master dataset containing 12,217 job postings. Data quality checks identified only a small number of missing values and no duplicate job identifiers. The skills data was also transformed into a long-format structure to support frequency analysis.

The exploratory findings highlight the prominence of Python and SQL, the strong representation of data engineering and analytics roles, and the concentration of postings in the United States. The analysis also reveals that the sample is heavily weighted towards onsite and mid-seniority positions.

Overall, the project demonstrates how data cleaning, integration, exploratory analysis, and visualization can be used to extract meaningful insights from job market data.

---

**Project:** Data Science Job Market Analysis  
**Stage:** Week 1 – Data Loading, Validation, Cleaning, and Exploratory Data Analysis  
**Dataset source:** Kaggle – Data Science Job Postings and Skills