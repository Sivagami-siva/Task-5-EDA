# 📘 README – Titanic Dataset EDA

## 📌 Project Overview
This project performs **Exploratory Data Analysis (EDA)** on the Titanic dataset.  
The goal is to extract meaningful insights about passenger survival using **statistical analysis** and **data visualizations**.

---

## 🎯 Objectives
- Explore the dataset to understand its structure and features.  
- Identify missing values and handle them if needed.  
- Visualize distributions of numerical and categorical variables.  
- Analyze relationships between features and survival.  
- Summarize key findings and patterns.  

---

## 🛠️ Tools & Libraries
- **Python 3.x**  
- **Jupyter Notebook**  
- **Libraries:**  
  - pandas  
  - numpy  
  - matplotlib  
  - seaborn  

---

## 📂 Files in this Repository
- `task5.ipynb` → Jupyter Notebook with code, plots, and observations.  
- `train.csv` → Titanic dataset (used for analysis).  
- `task5.pdf` → Exported report with findings (generated from the notebook).  
- `README.md` → Project documentation (this file).  

---

## 🚀 Steps Performed
1. **Load & Inspect Data**  
   - Used `.head()`, `.info()`, `.describe()`, `.value_counts()`.  
   - Checked missing values and basic statistics.  

2. **Correlation & Pairwise Analysis**  
   - Heatmap of numeric features.  
   - Pairplot of Age, Fare, Pclass, Survived.  

3. **Univariate & Bivariate Analysis**  
   - Plots of survival by `Sex`, `Pclass`, `Embarked`.  
   - Distribution plots of `Age` and `Fare`.  

4. **Visualizations**  
   - Histograms, boxplots, and scatterplots.  
   - Observations written for each plot.  

5. **Summary of Findings**  
   - Gender and class strongly influenced survival.  
   - Wealthier (higher fare) passengers had better chances.  
   - Children and women had higher survival rates.  

---

## 📊 Key Insights
- **Sex**: Females survived at a much higher rate than males.  
- **Pclass**: First-class passengers had better survival chances.  
- **Fare**: Higher fares were positively correlated with survival.  
- **Age**: Children had better survival rates than adults.  
- **Embarked**: Passengers from Cherbourg survived more compared to Southampton.  

---

## 📤 Deliverables
- Jupyter Notebook (`task5.ipynb`)  
- PDF Report (`report.pdf`)  
- README Documentation (`README.md`)  

---

## 🔖 How to Run
1. Clone/download this repository.  
2. Open `task5.ipynb` in Jupyter Notebook.  
3. Install required libraries if not already installed:  
   ```bash
   pip install pandas numpy matplotlib seaborn
