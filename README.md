# Datascience-internship-
Data Science internship project at Cognifyz Technologies analyzing restaurant data. Includes data cleaning, EDA, feature engineering, visualization, and machine learning models (Linear Regression, Decision Tree, Random Forest) to predict ratings and uncover insights.
# 🍽️ Restaurant Data Analysis & Predictive Modeling

## 📌 Project Overview

This project performs **end-to-end data analysis and machine learning** on a restaurant dataset. It includes data cleaning, exploratory data analysis (EDA), geospatial visualization, feature engineering, and predictive modeling to gain insights and predict restaurant ratings.

---

## 🎯 Objectives

* Perform descriptive and statistical analysis
* Visualize restaurant distribution geographically
* Analyze customer services like table booking and online delivery
* Explore price range impact on ratings
* Engineer new features for better insights
* Build machine learning models to predict restaurant ratings

---

## 🛠️ Tech Stack

* Python 🐍
* Pandas & NumPy
* Matplotlib & Seaborn
* Folium (for maps)
* Scikit-learn (ML models)
* Jupyter Notebook

---

## 📊 Tasks Performed

### 🔹 1. Descriptive Analysis

* Calculated statistical measures: mean, median, standard deviation
* Explored distributions of:

  * Country Code
  * City
  * Cuisines
* Identified:

  * Top cities with most restaurants
  * Most popular cuisines

---

### 🌍 2. Geospatial Analysis

* Plotted restaurant locations using **latitude & longitude**
* Visualized restaurant clusters on interactive maps
* Analyzed distribution across cities and countries
* Studied correlation between location and ratings

---

### 🍽️ 3. Table Booking & Online Delivery Analysis

* Calculated percentage of restaurants offering:

  * Table booking
  * Online delivery
* Compared ratings:

  * With vs without table booking
* Analyzed delivery availability across price ranges

---

### 💰 4. Price Range Analysis

* Identified most common price range
* Calculated average rating per price range
* Determined rating color associated with highest ratings

---

### ⚙️ 5. Feature Engineering

Created new features to improve analysis:

* Name Length
* Address Length
* Number of Cuisines
* Cost per Person
* Encoded features:

  * Table Booking (0/1)
  * Online Delivery (0/1)

---

### 🤖 6. Predictive Modeling

* Built regression models to predict **Aggregate Rating**
* Models used:

  * Linear Regression
  * Decision Tree Regressor
  * Random Forest Regressor

#### 📊 Evaluation Metrics:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

#### 🏆 Result:

* **Random Forest performed best** with highest accuracy

---

## 📁 Project Structure

```
📦 Restaurant-Analysis
 ┣ 📜 Dataset.csv
 ┣ 📜 notebook.ipynb
 ┣ 📜 feature_engineered_data.csv
 ┣ 📜 README.md
```

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/restaurant-analysis.git
```

2. Open Jupyter Notebook:

```bash
jupyter notebook
```

3. Run all cells in the notebook

---

## 📈 Key Insights

* Majority of restaurants fall in lower price ranges
* Online delivery is more common in affordable restaurants
* High-rated restaurants are distributed across multiple locations
* Table booking is less common but linked with slightly better ratings
* Random Forest model provides the most accurate predictions

---

## 🔮 Future Improvements

* Hyperparameter tuning for better ML performance
* Use advanced models (XGBoost, LightGBM)
* Deploy model using Flask/Streamlit
* Build interactive dashboards

---

## 👩‍💻 Author

**Twisha Nandha**

---

## ⭐ Acknowledgment

This project was completed as part of a data analysis internship task.

---

## 📌 Note

This project is for educational purposes and demonstrates practical data science workflow from analysis to modeling.
