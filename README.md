
# 🎬 Amazon Prime Video – Exploratory Data Analysis (EDA)
![Amazon Prime Video EDA Banner](./amazon-prime-banner.png.webp)
**Turning streaming content data into meaningful insights using Python.**

## 📌 Project Overview

Amazon Prime Video offers a large collection of movies and TV shows across different genres, countries and languages. Understanding the structure and characteristics of this content library can help identify trends and support data-driven business decisions.

This project performs **Exploratory Data Analysis (EDA)** on Amazon Prime Video's content dataset using Python. It explores content distribution, genre patterns, production countries, release trends, ratings, popularity and relationships between different variables.

The analysis uses two datasets — `titles.csv` and `credits.csv` — to explore both content-level information and cast and crew details.

## 🎯 Project Objectives

- Analyse the distribution of Movies and TV Shows.
- Identify popular genres and production countries.
- Explore content release trends over the years.
- Examine IMDb ratings and TMDB scores.
- Understand the relationship between popularity and ratings.
- Analyse movie runtime and TV Show seasons.
- Explore actors and directors associated with titles.
- Identify patterns and relationships through data visualisation.
- Generate insights that can support content strategy and decision-making.

## 📂 Dataset Description

This project uses two CSV datasets:

| Dataset | Description |
|---|---|
| `titles.csv` | Contains information about movies and TV shows |
| `credits.csv` | Contains information about actors, directors, roles and characters |

**Dataset size:**

| Dataset | Records | Columns |
|---|---:|---:|
| Titles | 9,871 | 15 |
| Credits | 124,235 | 5 |

### Important Features

- `title` – Name of the movie or TV show
- `type` – Movie or TV Show
- `release_year` – Year of release
- `runtime` – Duration of the content
- `genres` – Genre categories
- `production_countries` – Production country information
- `imdb_score` – IMDb rating
- `imdb_votes` – Number of IMDb votes
- `tmdb_popularity` – TMDb popularity score
- `tmdb_score` – TMDb rating
- `age_certification` – Content age certification
- `seasons` – Number of seasons

## 🛠️ Tools & Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Programming and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook / Google Colab | Development environment |
| GitHub | Project hosting and version control |

## 🔍 Project Workflow

### 1. Data Understanding
- Loaded both datasets.
- Examined dataset dimensions and structure.
- Reviewed column names and data types.
- Generated statistical summaries.
- Identified unique values.

### 2. Data Quality Assessment
- Checked duplicate records.
- Identified missing values.
- Examined missing-value patterns.
- Reviewed data consistency.

### 3. Data Cleaning & Preparation
- Created a working copy of the titles dataset.
- Removed duplicate records.
- Converted data types where required.
- Handled missing values in relevant columns.
- Prepared data for exploratory analysis.

### 4. Exploratory Data Analysis
Performed univariate, bivariate and multivariate analysis to investigate patterns and relationships across the dataset.

### 5. Data Visualisation
Used charts and statistical visualisations to communicate findings and make patterns easier to understand.

## 📊 Key Areas of Analysis

The project explores questions such as:

1. What is the distribution of Movies and TV Shows?
2. Which genres appear most frequently?
3. How has content release changed over the years?
4. Which production countries contribute the most titles?
5. How are IMDb ratings distributed?
6. How do TMDB ratings and popularity vary?
7. Is there a relationship between IMDb scores and TMDB scores?
8. How does runtime vary across content?
9. How are age certifications distributed?
10. Which actors and directors appear in the dataset most frequently?
11. How do content characteristics differ between Movies and TV Shows?
12. What relationships can be identified between numerical and categorical variables?

## 📈 Analysis Techniques

- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- Descriptive Statistics
- Correlation Analysis
- Missing Value Analysis
- Data Visualisation

## 📁 Repository Structure

```text
Amazon-Prime-Video-EDA/
│
├── Taniya_Tiwari_(EDA).ipynb
├── titles.csv.zip
├── credits.csv.zip
└── README.md
```

## 🚀 How to Explore This Project

**Option 1: Google Colab**

1. Open the Jupyter Notebook in this repository.
2. Download the two dataset files.
3. Upload the notebook and datasets to Google Colab.
4. Update the dataset paths if necessary.
5. Run the notebook cells to explore the analysis.

**Option 2: Run Locally**

1. Clone this repository.
2. Install the required Python libraries.
3. Extract or access the CSV datasets.
4. Update the file paths in the notebook.
5. Open the notebook in Jupyter and execute the cells.

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 💡 Key Learning Outcomes

Through this project, I strengthened my understanding of:

- Data cleaning and preprocessing using Pandas.
- Handling missing and duplicate values.
- Exploratory Data Analysis techniques.
- Statistical summaries and correlation analysis.
- Creating meaningful data visualisations.
- Identifying patterns and interpreting relationships.
- Communicating analytical findings through visual storytelling.

## 👩‍💻 About Me

Hi! I'm **Taniya Kishor Tiwari**, a B.Sc. Physics graduate and aspiring Data Analyst.

I'm passionate about working with data, discovering patterns and transforming raw information into meaningful insights.

I'm continuously developing my skills in **SQL, Python, Excel and Power BI** through hands-on projects and practical learning.

This project represents another step in my journey towards becoming a Data Analyst.

---

⭐ If you find this project interesting, feel free to explore the notebook and star the repository!

**Explore. Analyse. Learn.**
