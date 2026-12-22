# Medical Insurance Data Analysis 📊

## Project Overview

This project focuses on analysing medical insurance data using Python. The main goal is to explore how different factors, such as age, BMI, smoking habits, gender, number of children and residential region, are associated with medical insurance charges.

I used Python libraries to clean the dataset, perform exploratory data analysis (EDA), calculate statistics and create visualisations to understand patterns in the data.

## Project Objectives

- Understand the structure of medical insurance data.
- Clean and prepare the dataset for analysis.
- Explore the relationship between age and insurance charges.
- Compare insurance charges between smokers and non-smokers.
- Analyse the relationship between BMI and insurance charges.
- Compare average insurance charges across different regions.
- Identify correlations between numerical variables.
- Present findings through data visualisations.

## Dataset Information

The dataset contains information about individuals and their medical insurance charges.

**Dataset size:** 1,338 records and 7 columns before cleaning.

| Column | Description |
|---|---|
| age | Age of the individual |
| sex | Gender |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status (yes/no) |
| region | Residential region |
| charges | Medical insurance charges |

**Data cleaning:** One duplicate record was identified and removed, leaving 1,337 records.

The dataset contains no missing values.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git and GitHub

## Project Structure

```text
insurance-data-analysis/
│
├── data/
│   ├── raw/
│   │   └── insurance.csv
│   └── processed/
│
├── notebooks/
│   └── insurance_analysis.ipynb
│
├── reports/
│   ├── 01_charges_distribution.png
│   ├── 02_charges_by_smoker.png
│   ├── 03_age_vs_charges.png
│   ├── 04_region_vs_charges.png
│   ├── 05_bmi_vs_charges.png
│   ├── 06_correlation_heatmap.png
│   └── final_report.md
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Data Analysis and Visualizations

### 1. Distribution of Medical Insurance Charges

This histogram shows the distribution of medical insurance charges across individuals.

![Insurance Charges Distribution](reports/01_charges_distribution.png)

### 2. Insurance Charges by Smoking Status

This box plot compares insurance charges between smokers and non-smokers.

![Charges by Smoking Status](reports/02_charges_by_smoker.png)

### 3. Age vs Insurance Charges

This scatter plot explores the relationship between an individual's age and insurance charges.

![Age vs Charges](reports/03_age_vs_charges.png)

### 4. Average Insurance Charges by Region

This chart compares average medical insurance charges across different regions.

![Region vs Charges](reports/04_region_vs_charges.png)

### 5. BMI vs Insurance Charges

This scatter plot explores the relationship between BMI and medical insurance charges.

![BMI vs Charges](reports/05_bmi_vs_charges.png)

### 6. Correlation Heatmap

The heatmap shows the correlation between numerical variables in the dataset.

![Correlation Heatmap](reports/06_correlation_heatmap.png)

## Key Findings

The project investigates the following areas:

- Average medical insurance charges.
- Differences in charges between smokers and non-smokers.
- Relationship between age and insurance charges.
- Relationship between BMI and insurance charges.
- Regional differences in average charges.
- Differences in charges by gender.
- Relationship between the number of children and charges.
- Correlations between numerical variables.

For the exact numerical findings, refer to the analysis notebook and the final project report.

## How to Run This Project

Follow these steps to run the project on your computer.

**1. Clone the repository**

```bash
git clone https://github.com/gaveshpareek/insurance-data-analysis.git
```

**2. Open the project folder**

```bash
cd insurance-data-analysis
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment (Windows)**

```powershell
.\venv\Scripts\Activate.ps1
```

**5. Install the required libraries**

```bash
pip install -r requirements.txt
```

**6. Open Jupyter Notebook**

```bash
jupyter notebook
```

Open `notebooks/insurance_analysis.ipynb` and run the notebook cells.

## Project Report

For a detailed explanation of the project, data cleaning process, analysis and limitations, see:

[View Final Project Report](reports/final_report.md)

## Limitations

- The analysis is based on the available dataset and its selected variables.
- Other factors, such as medical history and insurance policy details, are not included.
- The results show