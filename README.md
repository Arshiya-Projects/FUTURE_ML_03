# 📄 Resume / Candidate Screening System using NLP & Machine Learning

## Future Interns — Machine Learning Task 3 (2026)

> An NLP-based Resume / Candidate Screening System that analyzes resumes against a Data Analyst job description, extracts relevant skills, calculates resume-to-job similarity, generates a role-fit score, ranks candidates, and identifies skill gaps.

---

## 📌 Project Overview

Recruitment teams can receive hundreds of resumes for a single job opening. Manually reviewing every resume can be time-consuming and inconsistent.

This project develops a **Resume / Candidate Screening System** using Natural Language Processing (NLP) and machine learning techniques to assist with the initial candidate screening process.

The system processes resume text and compares it with a target **Data Analyst job description**.

The complete workflow includes:

- Resume text cleaning
- NLP preprocessing
- Skill extraction
- Job description processing
- TF-IDF vectorization
- Cosine similarity
- Required skill matching
- Resume-to-role scoring
- Candidate ranking
- Skill-gap identification
- Candidate screening status
- Result visualization
- CSV export

The project is designed as a **decision-support prototype** for recruitment and HR analytics.

---

# 🎯 Objectives

The main objectives of this project are:

1. Read and process unstructured resume text.
2. Clean and preprocess resume data using NLP techniques.
3. Extract relevant technical and professional skills.
4. Process a target job description.
5. Convert resume and job-description text into numerical representations.
6. Calculate resume-to-job similarity using TF-IDF and Cosine Similarity.
7. Compare candidate skills with required job skills.
8. Generate a combined Resume-to-Role Fit Score.
9. Rank candidates based on their overall role fit.
10. Identify matched and missing skills.
11. Classify candidates into Strong, Moderate, and Low Match groups.
12. Export screening results for recruiter analysis.

---

# 💼 Business Problem

Recruitment teams commonly face:

- Large numbers of applications
- Time-consuming manual resume screening
- Difficulty comparing candidates consistently
- Difficulty identifying required skills
- Repetitive resume review
- Difficulty prioritizing candidates for further review

This project demonstrates how NLP and machine learning techniques can assist with the **initial stage of resume screening**.

The system provides a structured way to compare candidates against a specific job description.

> **Important:** This is a decision-support prototype. It should not be used as the sole basis for making real hiring decisions.

---

# 🧠 Project Workflow

```text
                    Resume Dataset
                          │
                          ▼
                Data Loading & Cleaning
                          │
                          ▼
                 NLP Text Preprocessing
                          │
                          ▼
                   Skill Extraction
                          │
                          ▼
                  Job Description
                          │
                          ▼
                  TF-IDF Vectorization
                          │
                          ▼
                  Cosine Similarity
                          │
                          ▼
                  Skill Match Score
                          │
                          ▼
               Resume-to-Role Fit Score
                          │
                          ▼
                   Candidate Ranking
                          │
                          ▼
                  Skill Gap Analysis
                          │
                          ▼
                Screening Classification
                          │
                          ▼
                  Recruiter Insights
```

---

# 📊 Dataset

## Resume Dataset

The project uses the **Resume Dataset by Sneha Anbhawal**, available through Kaggle.

**Dataset:** Resume Dataset

**Source:** Kaggle

**Dataset URL:**

https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset
### Dataset Statistics

| Property | Value |
|---|---:|
| Total Resumes | **2,484** |
| Professional Categories | **24** |
| Main Resume Text Column | `Resume_str` |
| Category Column | `Category` |
| Unique ID Column | `ID` |
| HTML Column | `Resume_html` |

The dataset contains resume text together with professional/job categories. Public descriptions of this dataset report 2,484 resumes across 24 categories.

### Main Columns

| Column | Description |
|---|---|
| `ID` | Unique resume identifier |
| `Resume_str` | Text version of the resume |
| `Resume_html` | HTML version of the resume |
| `Category` | Professional/job category |

The project uses:

```text
ID
Resume_str
Category
```

The `Resume_html` column is not required for the screening calculations.

---

# 🗂️ Resume Categories

The dataset contains **24 professional categories**, including:

```text
HR
DESIGNER
INFORMATION-TECHNOLOGY
TEACHER
ADVOCATE
BUSINESS-DEVELOPMENT
HEALTHCARE
FITNESS
AGRICULTURE
BPO
SALES
CONSULTANT
DIGITAL-MEDIA
AUTOMOBILE
CHEF
FINANCE
APPAREL
ENGINEERING
ACCOUNTANT
CONSTRUCTION
PUBLIC-RELATIONS
BANKING
ARTS
AVIATION
```

---

# 🛠️ Technology Stack

## Programming Language

- Python

## Development Tools

- Google Colab
- Jupyter Notebook
- VS Code
- GitHub

## Libraries

- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn

---

# 🔧 NLP Techniques

## 1. Text Cleaning

The project cleans resume text using:

- Lowercase conversion
- URL removal
- Email removal
- Punctuation removal
- Number removal
- Extra-space removal

---

## 2. Stopword Removal

English stopwords are removed using NLTK.

Examples include common words such as:

```text
the
is
and
of
to
in
```

This helps focus the analysis on more meaningful terms.

---

## 3. Lemmatization

NLTK's `WordNetLemmatizer` is used to normalize words.

This helps convert different word forms into a common base form.

---

# 🎯 Target Job Role

For this implementation, the target role is:

## Data Analyst

The sample job description focuses on:

- Python
- SQL
- Excel
- Power BI
- Tableau
- Pandas
- NumPy
- Data Visualization
- Statistics
- Machine Learning
- Data Cleaning
- Exploratory Data Analysis
- Reporting
- Communication

---

# 🧩 Skill Extraction

A predefined skill dictionary is used to identify relevant skills.

The implementation contains **27 possible skills**, including:

```text
Python
SQL
Excel
Power BI
Tableau
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Machine Learning
Deep Learning
Statistics
Data Analysis
Data Visualization
Dashboard
Data Cleaning
Data Preprocessing
NLP
TensorFlow
Keras
R
AWS
Azure
Communication
Reporting
PowerPoint
```

---

# ⭐ Required Skills

For the Data Analyst job description, the system evaluates **10 required skills**:

```text
Python
SQL
Excel
Power BI
Tableau
Pandas
NumPy
Data Visualization
Statistics
Machine Learning
```

Therefore, the maximum skill-match score is based on:

```text
10 required skills = 100% skill match
```

For example:

```text
10/10 skills = 100%
8/10 skills  = 80%
5/10 skills  = 50%
```

---

# 🔢 TF-IDF Vectorization

The project uses **TF-IDF (Term Frequency-Inverse Document Frequency)** to transform resume text and the job description into numerical feature vectors.

### Configuration

```python
TfidfVectorizer(
    max_features=10000,
    ngram_range=(1, 2),
    stop_words="english"
)
```

### Configuration Details

| Parameter | Value |
|---|---:|
| Maximum Features | **10,000** |
| N-gram Range | **(1, 2)** |
| Stopwords | English |

The `(1, 2)` configuration uses:

- Unigrams
- Bigrams

Examples:

```text
python
sql
machine learning
data analysis
power bi
```

---

# 🔗 Cosine Similarity

Cosine Similarity is used to calculate how closely each resume matches the target Data Analyst job description.

The similarity score is converted into a percentage:

```text
Similarity Score = Cosine Similarity × 100
```

A higher score indicates greater textual similarity between the resume and job description.

---

# 🧮 Skill Match Score

For each candidate, the system compares:

```text
Candidate Skills
        VS
Required Job Skills
```

The formula is:

```text
Skill Match Score =
(Number of Matched Required Skills /
Total Required Skills) × 100
```

Since the project uses 10 required skills:

```text
Skill Match Score =
Matched Skills / 10 × 100
```

---

# 🏆 Resume-to-Role Fit Score

The final screening score combines:

- Resume-to-job textual similarity
- Required skill matching

The exact formula implemented in the notebook is:

```text
Final Score =
(70% × Similarity Score)
+
(30% × Skill Match Score)
```

In Python:

```python
skill_results["Final_Score"] = (
    skill_results["Similarity_Score"] * 0.70
    + skill_results["Skill_Match_Score"] * 0.30
)
```

### Weighting

| Component | Weight |
|---|---:|
| Text Similarity | **70%** |
| Skill Match | **30%** |
| Total | **100%** |

> **Note:** This is a project-defined Resume-to-Role Fit Score. It is not an official ATS score.

---

# 📊 Candidate Ranking

Candidates are sorted in descending order using:

```text
Final_Score
```

The candidate with the highest final score receives:

```text
Rank = 1
```

The ranking output contains:

| Field | Description |
|---|---|
| `Rank` | Candidate ranking |
| `Candidate_ID` | Generated candidate identifier |
| `Category` | Original resume category |
| `Similarity_Score` | Resume-job similarity |
| `Skill_Match_Score` | Required skill match |
| `Final_Score` | Overall role-fit score |
| `Matched_Skills` | Skills found in both resume and job requirements |
| `Missing_Skills` | Required skills not found in the resume |
| `Status` | Candidate screening category |

---

# 🚦 Candidate Screening Status

The notebook uses the following thresholds:

| Final Score | Screening Status |
|---:|---|
| **75% or above** | 🟢 Strong Match |
| **55% – 74.99%** | 🟡 Moderate Match |
| **Below 55%** | 🔴 Low Match |

These thresholds are defined by the project and can be adjusted for different recruitment requirements.

---

# 🔍 Skill Gap Analysis

The system identifies both:

### Matched Skills

Skills found in the candidate resume and required by the job description.

### Missing Skills

Required job skills that were not detected in the candidate's resume.

Example:

```text
Required:
Python, SQL, Excel, Power BI, Tableau

Candidate:
Python, SQL, Excel

Matched:
Python, SQL, Excel

Missing:
Power BI, Tableau
```

This allows recruiters to understand potential skill gaps instead of looking only at the final score.

---

# 📈 Visualizations

The project generates two main visualizations.

## 1. Top 10 Candidate Ranking

```text
visualizations/candidate_ranking.png
```

This chart displays the top 10 candidates according to their final Resume-to-Role Fit Score.

```markdown
![Candidate Ranking](FUTURE_ML_03/visualizations/candidate_ranking.png)
```

---

## 2. Required Skill Coverage

```text
visualizations/skill_match.png
```

This visualization shows how frequently each required Data Analyst skill appears across the resumes.

```markdown
![Skill Coverage](FUTURE_ML_03/visualizations/skill_match.png)
```

---

# 📁 Project Structure

```text
FUTURE_ML_03/
│
├── README.md
├── requirements.txt
├── .gitignore
│
└── Resume_Candidate_Screening/
    │
    ├── resume_screening.ipynb
    │
    ├── data/
    │   └── README.md
    │
    ├── outputs/
    │   ├── candidate_ranking.csv
    │   └── skill_gap_analysis.csv
    │
    ├── visualizations/
    │   ├── candidate_ranking.png
    │   └── skill_match.png
    │
    └── src/
        └── resume_screening.py
```

---

# 📓 Main Notebook

The complete implementation is available in:

```text
Resume_Candidate_Screening/resume_screening.ipynb
```

### Notebook Workflow

```text
1. Install Libraries
2. Import Libraries
3. Upload Resume Dataset
4. Load Dataset
5. Explore Dataset
6. Select Required Columns
7. Remove Missing Resume Text
8. Generate Candidate IDs
9. Clean Resume Text
10. Create Data Analyst Job Description
11. Clean Job Description
12. Define Skill Dictionary
13. Extract Resume Skills
14. Extract Job Skills
15. Calculate Skill Match
16. Apply TF-IDF
17. Calculate Cosine Similarity
18. Calculate Final Score
19. Rank Candidates
20. Assign Screening Status
21. Display Top 10 Candidates
22. Generate Candidate Ranking Visualization
23. Generate Skill Coverage Visualization
24. Perform Skill Gap Analysis
25. Export Results
26. Display Final Summary
```

---

# 📤 Output Files

## `candidate_ranking.csv`

Contains the complete candidate ranking.

Columns include:

```text
Rank
Candidate_ID
Category
Similarity_Score
Skill_Match_Score
Final_Score
Matched_Skills
Missing_Skills
Status
```

---

## `skill_gap_analysis.csv`

Contains the candidate skill-gap information.

Columns include:

```text
Rank
Candidate_ID
Final_Score
Matched_Skills
Missing_Skills
Status
```

---

# 📊 Project Results

## Dataset Results

| Metric | Actual Value |
|---|---:|
| Total Resumes | **2,484** |
| Professional Categories | **24** |
| Required Job Skills | **10** |
| Skill Dictionary Size | **27** |
| TF-IDF Maximum Features | **10,000** |
| TF-IDF N-grams | **1–2** |
| Similarity Weight | **70%** |
| Skill Match Weight | **30%** |

---

## Candidate Screening Results

The final candidate-level values are generated when the notebook is executed with `Resume.csv`.

### Final Output

```text
Total Candidates: 2,484
```

The following values should be taken directly from the final notebook output:

```text
Average Similarity Score: [GENERATED BY NOTEBOOK]
Average Skill Match Score: [GENERATED BY NOTEBOOK]
Average Final Screening Score: [GENERATED BY NOTEBOOK]
```

### Top Candidate

```text
Candidate ID: [GENERATED BY NOTEBOOK]
Similarity Score: [GENERATED BY NOTEBOOK]
Skill Match Score: [GENERATED BY NOTEBOOK]
Final Score: [GENERATED BY NOTEBOOK]
Status: [GENERATED BY NOTEBOOK]
```

> **Why are these values not manually filled in?**  
> The uploaded notebook contains the calculation code but does not contain the saved execution output for these cells. Filling them with guessed numbers would make the GitHub README inconsistent with the actual project.

---

# 💡 Key Findings

Based on the implemented methodology:

### 1. Resume similarity is the primary scoring factor

The project gives **70% weight** to resume-to-job textual similarity.

This means the overall score primarily reflects how closely the candidate's resume language aligns with the Data Analyst job description.

### 2. Skills provide an additional screening signal

The remaining **30%** comes from the required skill match.

This helps distinguish candidates who have explicitly mentioned important Data Analyst skills.

### 3. Skill gaps are explainable

The system doesn't only provide a numerical score.

It also reports:

```text
Matched Skills
Missing Skills
```

This makes the result easier to interpret.

### 4. Candidate ranking is automated

Instead of manually comparing every resume, the system sorts candidates according to their calculated Resume-to-Role Fit Score.

---

# 🏢 Real-World Applications

This type of system can support:

### Recruitment Platforms

Prioritizing resumes for recruiter review.

### HR Analytics

Comparing candidate profiles with job requirements.

### Talent Acquisition

Identifying candidates with stronger skill alignment.

### Skill Gap Analysis

Identifying missing skills in candidate profiles.

### Initial Candidate Screening

Supporting recruiters during the first stage of resume review.

---

# ⚠️ Limitations

## 1. Predefined Skill Dictionary

The current system uses a predefined list of 27 skills.

A production system would require a much larger and dynamically maintained skill ontology.

## 2. Keyword-Based Skill Extraction

The current skill extraction method checks whether predefined skill terms appear in the resume text.

Therefore, it may miss:

- Synonyms
- Abbreviations
- Related skills
- Skills expressed differently
- Context-dependent skills

## 3. Fixed Scoring Weights

The project uses:

```text
70% Similarity
30% Skill Match
```

These weights are manually defined for this project and have not been optimized using a labeled hiring dataset.

## 4. No Ground-Truth Hiring Labels

The project does not contain actual recruiter decisions such as:

```text
Hired
Rejected
Shortlisted
```

Therefore, the Resume-to-Role Fit Score should not be interpreted as an accuracy metric.

## 5. No Official ATS Score

The project generates a custom:

```text
Resume-to-Role Fit Score
```

It does not reproduce the proprietary scoring mechanism of commercial Applicant Tracking Systems.

## 6. Human Review Is Still Required

The system should support—not replace—human recruitment decisions.

---

# 🚀 Future Improvements

The system can be improved by adding:

- spaCy-based skill/entity extraction
- Skill synonym mapping
- Skill ontology
- Sentence Transformers
- BERT-based embeddings
- Semantic similarity
- Experience matching
- Education matching
- Location matching
- Job-specific skill weighting
- Experience scoring
- Resume PDF upload
- Job description PDF upload
- Streamlit dashboard
- Interactive recruiter interface
- Explainable candidate recommendations
- Human-in-the-loop screening
- Fairness and bias evaluation

---

# 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming
- Natural Language Processing
- Text preprocessing
- Resume text analysis
- Skill extraction
- TF-IDF vectorization
- Cosine Similarity
- Feature engineering
- Candidate scoring
- Candidate ranking
- Skill-gap analysis
- Data visualization
- Machine learning workflows
- GitHub project organization

---

# 🧑‍💻 Skills Demonstrated

```text
Python
Pandas
NumPy
NLP
NLTK
Scikit-learn
TF-IDF
Cosine Similarity
Text Processing
Skill Extraction
Feature Engineering
Candidate Ranking
Skill Gap Analysis
Data Analysis
Data Visualization
Machine Learning
Git
GitHub
```

---

# 📋 Requirements

Create a `requirements.txt` file containing:

```text
pandas
numpy
scikit-learn
nltk
matplotlib
seaborn
jupyter
```

Install dependencies with:

```bash
pip install -r requirements.txt
```

---

# ▶️ How to Run

## Step 1 — Clone the Repository

```bash
git clone https://github.com/Arshiya-Projects/FUTURE_ML_03
```

```bash
cd FUTURE_ML_03
```

## Step 2 — Install Dependencies

```bash
pip install -r requirements.txt
```

## Step 3 — Download Dataset

Download:

https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

Place:

```text
Resume.csv
```

inside:

```text
Resume_Candidate_Screening/data/
```

## Step 4 — Open Notebook

Open:

```text
Resume_Candidate_Screening/resume_screening.ipynb
```

## Step 5 — Run All Cells

Execute the cells sequentially.

The notebook will generate:

```text
candidate_ranking.csv
skill_gap_analysis.csv
candidate_ranking.png
skill_match.png
```

---

# 🔐 Dataset & Privacy

The original resume dataset is **not included in this GitHub repository**.

Users should download the dataset from its original source and follow the applicable dataset terms.

The project uses resume text only for educational machine-learning experimentation.

---

# 📌 Future Interns Task Information

**Program:** Future Interns

**Track:** Machine Learning

**Task:** Task 3 — Resume / Candidate Screening System

**Year:** 2026

### Task Focus

```text
Resume Text
      ↓
NLP Processing
      ↓
Skill Extraction
      ↓
Job Description Matching
      ↓
Similarity Scoring
      ↓
Candidate Ranking
      ↓
Skill Gap Identification
```

---

# 👩‍💻 Author

## Arshiya Chaudhary

**B.Sc. Data Science Student**

**Aspiring Data Analyst**

### Areas of Interest

- Data Analytics
- Machine Learning
- Natural Language Processing
- Data Visualization
- Business Intelligence
- Python
- SQL

---

# 🔗 Project Links

### GitHub Repository

https://github.com/Arshiya-Projects/FUTURE_ML_03

### Dataset

https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

---

# ⭐ Conclusion

This project demonstrates an end-to-end **NLP-based Resume / Candidate Screening System** for assisting the initial recruitment process.

The system processes **2,484 resumes across 24 professional categories** and compares candidate resume text against a Data Analyst job description.

The project combines:

```text
NLP
   +
TF-IDF
   +
Cosine Similarity
   +
Skill Matching
   +
Resume-to-Role Scoring
   +
Candidate Ranking
   +
Skill Gap Analysis
```

The final system provides recruiters with a structured view of candidate relevance while keeping the screening logic transparent and explainable.

The project demonstrates practical application of **Python, NLP, machine learning, text processing, feature engineering, candidate ranking, and data analytics** to a real-world HR technology problem.

---

## 🏷️ Tags

`#MachineLearning` `#NLP` `#Python` `#DataScience` `#DataAnalytics` `#ResumeScreening` `#CandidateScreening` `#TFIDF` `#CosineSimilarity` `#NaturalLanguageProcessing` `#ScikitLearn` `#SkillExtraction` `#CandidateRanking` `#FutureInterns` `#MachineLearningProject`
