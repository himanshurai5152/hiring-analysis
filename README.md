# Hiring Analysis Project

## Overview
This project analyzes hiring trends and employee job-switching intentions within a company using data-driven insights and machine learning. It explores factors that influence whether candidates are likely to look for a new job.

## Objective
To identify patterns and trends in hiring behavior by analyzing:
- Employee experience levels and job-switching propensity
- Education levels of job seekers
- Impact of training hours on career transitions
- City development index influence on job switching
- Relevant experience as a predictor of job change intentions

## Dataset
**File:** `aug_train.csv`

The dataset contains 14 columns with candidate information including:
- **Demographic:** City, Gender
- **Professional:** Relevant Experience, Education Level, Major Discipline
- **Employment:** Company Size, Company Type, Years of Experience
- **Training:** Training Hours
- **Behavioral:** Last New Job, Enrolled University Status
- **Target:** Job Change Intention (1 = Yes, 0 = No)

## Key Questions Explored
1. ❓ What experience group is most likely to look for a new job?
2. ❓ Which education level is most common among job seekers?
3. ❓ Do candidates with relevant experience have more training hours?
4. ❓ What is the average experience for each education level?
5. ❓ Which company type has the highest percentage of people waiting to switch jobs?

## Main Insights
- **Relevant Experience:** Candidates without experience show higher job-switching rates, seeking better roles
- **Education Level:** Graduates and Master's degree holders switch more frequently; PhD holders switch less often
- **Training & Upskilling:** No experience + high training = higher switching intent (candidates preparing for better opportunities)
- **City Development:** Low city development index + high training = higher job-switch willingness (limited local opportunities driving ambition)

## Technologies & Libraries
- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical operations
- **matplotlib** - Data visualization
- **seaborn** - Statistical graphics
- **scikit-learn** - Machine learning (Logistic Regression)

## Project Structure
```
HiringAnalysis.ipynb          # Main Jupyter Notebook
└── Sections:
    ├── Data Loading & Exploration
    ├── Data Cleaning
    ├── Exploratory Data Analysis (EDA)
    ├── Visualization & Trend Analysis
    └── Logistic Regression Model
```

## Visualizations
1. **Relevant Experience vs Job Change** - Countplot showing switching intent by experience
2. **Education Level vs Job Change** - Distribution of job-switching across education levels
3. **Training Hours vs Job Change** - Boxplot analysis by experience type
4. **City Index vs Training Hours** - Scatterplot showing geographic and training correlations

## Machine Learning Model
**Algorithm:** Logistic Regression

The model predicts whether a candidate is likely to switch jobs based on their profile information.

### Model Performance Metrics:
- Accuracy (displayed after model training)
- Confusion Matrix
- Classification Report (Precision, Recall, F1-Score)

### Prediction Usage:
The notebook includes an interactive prediction feature where you can input candidate details to estimate job-switching likelihood.

## How to Use
1. **Prepare Data:** Ensure `aug_train.csv` is in the same directory as the notebook
2. **Install Dependencies:** 
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. **Run Notebook:** Open `HiringAnalysis.ipynb` in Jupyter and execute cells sequentially
4. **Make Predictions:** Use the user input section to predict job-switching for new candidates

## Summary of Findings
- **No relevant experience** → Higher switching rate (exploring better roles)
- **Graduate/Master's degrees** → More ambition, more switching options
- **PhD holders** → More stable, less switching
- **High training + low experience** → Strong indicator of job-switching intent
- **Low city development + high training** → High motivation to relocate for opportunities

## Future Enhancements
- Advanced feature engineering
- Ensemble machine learning models
- Prediction confidence scores
- A/B testing for retention strategies
- Time-series analysis for seasonal trends