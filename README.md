# AI & Data Science Job Market Analysis

An exploratory data analysis (EDA) project that examines the AI and Data Science job market using Python. The project explores job demand, salary patterns, required experience, in-demand skills, work arrangements, industries, and job-posting trends to derive meaningful insights from job-posting data.

## Project Overview

The objective of this project is to understand the current landscape represented in the job-posting dataset and identify patterns that may help job seekers, aspiring data professionals, and analysts better understand the AI and Data Science employment market.

The analysis covers **8,000 job postings**, **15 job roles**, **12 industries**, and **10 countries**, with posting dates ranging from **January 2024 to September 2026**.

## Objectives

- Identify the most frequently advertised AI and Data Science roles.
- Explore salary distributions and compare median salaries across job titles and levels.
- Identify the most frequently requested technical skills.
- Examine required experience across different job roles.
- Compare remote, hybrid, and on-site opportunities.
- Explore job postings across industries, company sizes, and countries.
- Analyze job-posting patterns over time.
- Present findings through visualizations and summary metrics.

## Tools & Technologies

- **Python** — analysis and data manipulation
- **Pandas** — data cleaning, transformation, grouping, and analysis
- **NumPy** — numerical operations and statistical analysis
- **Matplotlib** — data visualization
- **Seaborn** — statistical charts and visual exploration
- **Jupyter Notebook** — interactive analysis environment

## Dataset Overview

The notebook works with a job-market dataset containing 25 columns, including:

| Column | Description |
|---|---|
| `job_id` | Unique job-posting identifier |
| `posting_date` | Date the job was posted |
| `job_title` | Advertised job role |
| `job_level` | Seniority level |
| `industry` | Industry of the hiring company |
| `company_size` | Company size category |
| `company_country` | Country of the company |
| `job_location` | Job location |
| `work_mode` | Remote, hybrid, or on-site |
| `employment_type` | Full-time, contract, internship, etc. |
| `education_required` | Education requirement |
| `education_level` | Education level |
| `years_experience_required` | Required years of experience |
| `candidate_experience_years` | Candidate experience value in the dataset |
| `salary_usd` | Salary represented in USD |
| `salary_currency` | Original salary currency field |
| `remote_ratio` | Remote-work ratio field |
| `skills` | Skills mentioned in the posting |
| `skill_count` | Number of listed skills |
| `ai_tools_mentioned` | AI-tools indicator |
| `applications_estimated` | Estimated applications |
| `job_source` | Job-posting source |
| `demand_score` | Job-demand score |
| `posting_month` | Posting month derived from the date |
| `posting_year` | Posting year derived from the date |

> **Dataset note:** The notebook loads `AI_Data_Science_Job_Market_Intelligence_Raw.csv`. Add the dataset to the repository in the location used by your notebook, or update the notebook's file path. The dataset source and licensing details are not specified in the notebook; add them here if known and permitted to share.

## Project Workflow

### 1. Data Loading & Understanding
- Imported the required Python libraries.
- Loaded the raw CSV dataset.
- Examined rows, columns, data types, dimensions, descriptive statistics, and category values.

### 2. Data Quality Assessment
- Checked missing values and their percentages.
- Identified exact duplicate records and repeated job IDs.
- Reviewed date ranges, salary values, experience values, and skill fields.
- Investigated potential salary outliers using the IQR method.

### 3. Data Cleaning & Preprocessing
- Created a working copy of the original dataset.
- Standardized blank values, text formatting, and category labels.
- Corrected known job-title spelling inconsistencies.
- Converted salary values to numeric format.
- Converted posting dates to datetime format and extracted month and year.
- Handled invalid negative experience values as missing.
- Reviewed repeated job IDs and resolved confirmed duplicate records.
- Rechecked the cleaned dataset for data-quality issues.

The final cleaned dataset contains **8,000 records and 25 columns**, with no exact duplicate rows or repeated job IDs. Some fields, such as salary and skills, still contain missing values; these were not all removed because missingness can be meaningful and should not be hidden.

### 4. NumPy Analysis
- Converted selected Pandas columns into NumPy arrays.
- Explored array properties and performed numerical calculations.
- Calculated salary statistics and percentiles.
- Applied boolean filtering.
- Identified potential salary outliers using IQR.

### 5. Pandas EDA
- Analyzed the most common job titles and job levels.
- Compared salary statistics by job title and country.
- Explored industries, company sizes, and work modes.
- Examined experience requirements.
- Identified frequently mentioned skills and explored skills by role.
- Analyzed job-posting trends over time.
- Used filtering, sorting, indexing, and cross-tabulation.

### 6. Data Visualization
The notebook includes visualizations such as:

- Most common AI and Data Science job roles
- Salary distribution
- Median salary by job role
- Top 10 in-demand skills
- Job postings by work mode
- Required experience distribution
- Job postings by industry
- Salary distribution by job level (box plot)
- Candidate experience versus salary (scatter plot)
- Correlation heatmap of numerical variables

### 7. Key Findings

The following metrics are calculated from the cleaned dataset in the notebook:

| Metric | Result |
|---|---:|
| Total job postings | 8,000 |
| Unique job roles | 15 |
| Average salary | $75,618.38 |
| Median salary | $74,200 |
| Average required experience | 4.64 years |
| Remote job postings | 26.6% |
| Most common job role | Data Analyst |
| Highest median-salary role | Senior Data Engineer |
| Median salary of Senior Data Engineer | $108,800 |
| Most frequently mentioned skill | Python |

Other observations from the analysis:

- Python and SQL are the two most frequently mentioned skills overall.
- Hybrid work is the most common work arrangement in the cleaned dataset.
- Salary and experience patterns vary across job titles and seniority levels.
- The analysis also compares skill requirements for Data Analyst and Data Scientist roles.

> These findings describe the dataset analyzed in this project. They should not be interpreted as a complete or live representation of the global job market.

## Repository Structure

A suggested structure for publishing the project:

```text
ai-data-science-job-market-analysis/
│
├── data/
│   ├── raw/
│   │   └── AI_Data_Science_Job_Market_Intelligence_Raw.csv
│   └── processed/
│       └── AI_Data_Science_Job_Market_Cleaned.csv
│
├── notebooks/
│   └── AI Data Science Job Market Intelligence.ipynb
│
├── outputs/
│   └── Job_Market_EDA_Summary.csv
│
├── README.md
└── requirements.txt
```

The structure above is a suggested organization. Move your notebook and CSV files into these folders and update relative paths in the notebook if necessary.

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/ai-data-science-job-market-analysis.git
cd ai-data-science-job-market-analysis
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If you do not have a `requirements.txt` yet, install the libraries directly:

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run the cells in order after placing the raw dataset at the expected path.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation with Pandas
- Numerical Analysis with NumPy
- Statistical Analysis
- Data Visualization
- Missing-Value and Duplicate Analysis
- Outlier Detection using IQR
- GroupBy, Filtering, Sorting, and Cross-Tabulation
- Insight Generation and Analytical Reporting

## Future Improvements

- Add an interactive dashboard using Power BI or Streamlit.
- Explore salary differences by country, job level, and employment type in greater depth.
- Add more focused analysis of skills required for individual job roles.
- Document the dataset source, collection method, and licensing information.
- Add a reproducible data-cleaning script and automated validation checks.

## Author

**Samarth Jadhav**

Aspiring Data Analyst | Data Science Enthusiast

---

If you find this project useful, feel free to star the repository.
