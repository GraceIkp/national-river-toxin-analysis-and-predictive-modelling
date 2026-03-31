# EcoGuard: National River Toxin Analysis and Predictive Modelling

EcoGuard is a data analytics project focused on monitoring environmental pollution in major river systems. This project analyses toxin concentrations and environmental factors to identify pollution patterns and build predictive models for river health assessment.

---

## Project Overview

The aim of this project is to:

- Analyse toxin levels across major rivers
- Identify pollution trends and patterns
- Examine relationships between environmental variables
- Perform statistical and correlation analysis
- Build predictive models for toxin concentration
- Support environmental monitoring and decision-making

---

## Dataset

The dataset contains environmental measurements for multiple river systems.

### Key Features

- River system
- Date
- pH level
- Temperature (°C)
- Lead concentration
- Mercury concentration
- Arsenic concentration
- Nitrate levels
- Phosphate levels

The dataset includes **1,305 observations** across multiple environmental indicators.

---

## Project Workflow

### 1. Data Loading
- Imported dataset using Pandas
- Inspected dataset structure
- Checked column types

### 2. Data Cleaning
- Checked for missing values
- Verified duplicates
- Validated data consistency

### 3. Exploratory Data Analysis
- Summary statistics
- Distribution of toxin levels
- River comparison
- Trend analysis
- Environmental variable relationships

### 4. Correlation Analysis
- Examined relationships between toxin concentrations
- Identified positively correlated pollutants
- Analysed environmental factor influence

### 5. Predictive Modelling
- Built Linear Regression model
- Predicted Lead concentration
- Evaluated model relationship

---

## Summary Statistics

| Metric | Mean | Min | Max |
|--------|------|-----|-----|
| pH Level | 7.35 | 6.47 | 8.39 |
| Temperature (°C) | 20.04 | 9.89 | 30.75 |
| Lead | 3.01 | 0.55 | 5.80 |

---

## Most Polluted Rivers

Based on average lead levels:

1. Yangtze – 4.01  
2. Mississippi – 3.48  
3. Nile – 2.99  

These rivers consistently show higher toxin concentrations.

---

## Visualisation: Average Lead Levels by River

<Figure size 1000x600 with 1 Axes><img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/5fa02574-1105-48b1-afd2-7ff2b8152169" />


---

## Correlation Findings

- Lead vs Mercury: 0.54 (moderate positive)
- Lead vs Arsenic: 0.57 (strong positive)
- Temperature vs Phosphates: 0.31 (weak positive)

These relationships suggest pollutants may increase together.

---

## Predictive Modelling

A Linear Regression model was built to predict Lead concentration using pH level.

### Model Equation

Lead Level = 0.80 × pH Level − 2.89

This indicates a positive relationship between pH and lead concentration.

---

## Visualisation: Regression Model (pH vs Lead)

<Figure size 1000x600 with 1 Axes><img width="833" height="545" alt="image" src="https://github.com/user-attachments/assets/15b9e30d-6e44-44ce-9043-f1e524ba8055" />


---

## Key Insights

- Pollution varies significantly across rivers
- Yangtze river shows consistently higher lead levels
- Lead correlates with mercury and arsenic
- Environmental factors influence toxin levels
- Regression modelling can predict pollution levels

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Correlation analysis
- Data visualisation
- Linear regression modelling
- Environmental data analytics

---

## How to Run

1. Open notebook in Jupyter Notebook or Google Colab  
2. Ensure dataset file is available  
3. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Run all cells sequentially  

---

## Future Improvements

- Multiple regression modelling
- Time-series forecasting
- Machine learning models
- Interactive dashboard
- Automated pollution alerts

---

## Author

**Grace Ikpeme**  
Data Scientist | Machine Learning | Data Analytics  
MSc Management with Data Analytics  
CompTIA Data+ Certified  
BCS Professional Member (MBCS)
