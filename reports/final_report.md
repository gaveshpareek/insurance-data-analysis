# Medical Insurance Data Analysis

## 1. Introduction

Medical insurance is an important part of healthcare because it helps people manage the financial cost of medical treatment. However, insurance charges are not the same for everyone. They may differ depending on several factors, such as age, BMI, smoking habits, gender, number of children and residential region.

In this project, I have analysed a medical insurance dataset using Python and its data analysis libraries. The main purpose of this project is to understand the data, identify useful patterns and explore which factors are associated with differences in medical insurance charges.

## 2. Project Objective

The main objective of this project is to analyse medical insurance data and understand the relationship between different personal characteristics and insurance charges.

The project focuses on:

- Understanding the structure of the dataset.
- Cleaning and preparing the data for analysis.
- Exploring the relationship between age, BMI, smoking status and insurance charges.
- Comparing insurance charges across different regions and genders.
- Creating meaningful visualisations.
- Identifying important observations from the analysis.

## 3. Dataset Description

For this project, I used a medical insurance dataset containing information about individuals and their insurance charges.

The dataset contains **1,338 records and 7 columns**.

The columns are:

| Column | Description |
|---|---|
| age | Age of the individual |
| sex | Gender of the individual |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status (yes/no) |
| region | Residential region |
| charges | Medical insurance charges |

The dataset contains both numerical and categorical information, which makes it useful for performing exploratory data analysis.

## 4. Tools and Technologies Used

The following tools and Python libraries were used:

- **Python:** Main programming language.
- **Pandas:** Used for data loading, cleaning and manipulation.
- **NumPy:** Used for numerical operations.
- **Matplotlib:** Used to create graphs and charts.
- **Seaborn:** Used to create statistical visualisations.
- **Jupyter Notebook:** Used to write and execute Python code.
- **GitHub:** Used to store and share the project.

## 5. Data Cleaning

Before starting the analysis, I checked the dataset to make sure the information was suitable for further processing.

The following cleaning activities were performed:

1. Checked the dataset for missing values.
2. Checked for duplicate records.
3. Removed duplicate records to avoid repeated information.
4. Checked the data types of all columns.
5. Checked numerical columns for invalid negative values.
6. Reviewed categorical columns for unexpected values.

Initially, the dataset contained 1,338 records. One duplicate record was identified and removed.

After removing the duplicate, the cleaned dataset contained **1,337 records and 7 columns**.

No missing values were found in the original dataset.

The cleaned dataset was saved as `insurance_cleaned.csv` in the `data/processed/` folder.

## 6. Exploratory Data Analysis

After cleaning the data, I performed Exploratory Data Analysis (EDA) to understand the information and identify patterns.

The analysis focused on the following questions:

### 6.1 Distribution of Insurance Charges

I analysed the distribution of insurance charges using a histogram. This helped me understand how the charges are spread across individuals and whether most records fall within a particular range.

### 6.2 Insurance Charges by Smoking Status

I compared the insurance charges of smokers and non-smokers using a box plot and grouped calculations.

This comparison helps examine whether smoking status is associated with differences in medical insurance charges.

### 6.3 Relationship Between Age and Insurance Charges

I used a scatter plot to study the relationship between age and insurance charges.

This analysis helps identify whether insurance charges tend to change as an individual's age increases.

### 6.4 Insurance Charges by Region

I compared average insurance charges across the four residential regions.

This helped me understand whether the average charges differ between regions.

### 6.5 Relationship Between BMI and Insurance Charges

I used a scatter plot to examine the relationship between BMI and insurance charges.

This helped identify possible patterns between BMI values and insurance costs.

### 6.6 Correlation Analysis

I used a correlation matrix and heatmap to understand the relationships between numerical columns.

Correlation analysis helps identify the strength and direction of linear relationships between numerical variables.

## 7. Data Visualisation

Visualisation was an important part of this project because graphs make it easier to understand patterns that may not be obvious from raw data.

The following visualisations were created:

1. Distribution of Medical Insurance Charges.
2. Insurance Charges by Smoking Status.
3. Age vs Insurance Charges.
4. Average Insurance Charges by Region.
5. BMI vs Insurance Charges.
6. Correlation Heatmap.

These visualisations help present the analysis in a clear and understandable way.

## 8. Key Findings

Based on the analysis, the following findings should be recorded using the actual results obtained from the notebook:

- **Average insurance charges:** The calculated average charge was ₹/$ [Insert your actual result and currency unit].
- **Smoking status:** The average charges for smokers were [insert result], while the average charges for non-smokers were [insert result].
- **Age:** The analysis showed [insert your observation from the age scatter plot].
- **BMI:** The relationship between BMI and insurance charges was [insert your observation].
- **Regional comparison:** The region with the highest average insurance charges was [insert region].
- **Gender comparison:** The average charges differed by [insert your actual comparison].
- **Children:** The analysis showed [insert your observation about the number of children].
- **Correlation:** The numerical variable with the strongest correlation with insurance charges was [insert your calculated result].

These findings are based on the available dataset and describe observed relationships rather than proving that one factor directly causes higher insurance charges.

## 9. Limitations

Although this project provides useful information, it also has some limitations.

- The analysis is based on a limited dataset of 1,337 records.
- The dataset contains only a few personal and demographic variables.
- Other factors, such as medical history, type of treatment and insurance policy details, are not included.
- The analysis identifies relationships but cannot establish direct cause-and-effect relationships.
- The findings may not represent every individual or insurance market.

## 10. Conclusion

This project helped me understand how Python can be used to analyse real-world data and convert raw information into meaningful insights.

During this project, I learned how to load a dataset, inspect its structure, clean duplicate records, perform exploratory data analysis and create different types of visualisations.

The analysis provided an opportunity to explore how factors such as age, BMI, smoking status, gender, number of children and region are associated with medical insurance charges.

Overall, this project improved my practical understanding of data analysis using Python, Pandas, NumPy, Matplotlib and Seaborn. It also helped me understand the importance of data cleaning and visualisation before drawing conclusions from a dataset.

**Project Status:** Completed after inserting the actual analysis results and checking all visualisations.