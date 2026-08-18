# 🍽️ Zomato Restaurant Data Analysis & EDA

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Zomato restaurant dataset to understand restaurant distribution, cuisines, ratings, customer engagement, table booking, and online delivery patterns.

The project was completed as **Project 01 of the Pluto Academy AI & Machine Learning Internship Program**.

The analysis focuses on inspecting and cleaning the dataset, exploring important patterns, creating visualizations, and extracting meaningful insights using Python.

---

## 🎯 Objectives

- Understand the structure and characteristics of the Zomato dataset.
- Identify and handle data quality issues.
- Analyze restaurant distribution across cities.
- Identify common cuisines.
- Study restaurant rating patterns.
- Analyze the relationship between ratings and customer votes.
- Compare restaurants based on table-booking availability.
- Analyze online delivery availability.
- Create meaningful visualizations.
- Generate data-driven insights from the analysis.

---

## 📊 Dataset

The project uses the **Zomato Restaurants Dataset**, originally available through Kaggle.

**Dataset:** Zomato Restaurants Data  
**Source:** Kaggle  
**Dataset link:** https://www.kaggle.com/datasets/shrutimehta/zomato-restaurants-data

The dataset contains information about restaurants such as:

- Restaurant name
- City
- Location
- Cuisines
- Average cost for two
- Table booking availability
- Online delivery availability
- Price range
- Aggregate rating
- Rating text
- Votes
- Latitude and longitude

The dataset used in this project contains **9,551 restaurant records and 21 columns**.

---

## 🛠️ Technologies & Libraries

- **Python**
- **Pandas** – Data loading, cleaning, and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Google Colab** – Development environment
- **Jupyter Notebook** – Project documentation

---

## 🔍 Project Workflow

### 1. Data Loading & Inspection

The dataset was loaded using Pandas and inspected to understand:

- Number of rows and columns
- Column names
- Data types
- Missing values
- Duplicate records
- Basic statistical information

### 2. Data Cleaning

The dataset was checked for missing values and duplicate records.

Duplicate rows were removed, and missing values were investigated, particularly in the `Cuisines` column.

The cleaning decisions were made before the main analysis so that the results were based on a cleaner dataset.

### 3. Exploratory Data Analysis

The analysis uses Pandas operations such as:

- `value_counts()`
- `groupby()`
- `mean()`
- `sort_values()`
- `describe()`

Questions explored include:

1. Which cities have the highest number of restaurants?
2. Which cuisines are most common?
3. Which cities have the highest average restaurant ratings?
4. How do ratings differ between restaurants with and without table booking?
5. How are ratings related to customer votes?

---

## 📈 Visualizations

The notebook contains multiple visualizations, including:

- **Bar Chart** – Top cities by number of restaurants
- **Line Chart** – Restaurant distribution across leading cities
- **Histogram** – Distribution of restaurant ratings
- **Scatter Plot** – Ratings vs. number of votes
- **Pie Chart** – Online delivery availability
- **Heatmap** – Correlation between numerical variables

All visualizations are included in the notebook output.

---

## 💡 Key Insights

Based on the analysis:

1. **Restaurant concentration varies by city.** Some cities contain considerably more restaurants than others.

2. **Cuisine popularity is uneven.** A smaller group of cuisines appears much more frequently than many other cuisines in the dataset.

3. **Average restaurant ratings differ across cities.** Restaurant performance is not uniform across locations.

4. **Customer engagement varies between restaurants.** The number of votes provides an indication of the level of customer interaction received by restaurants.

5. **Table-booking availability shows differences in average ratings.** The analysis compares average ratings between restaurants offering and not offering table booking.

---

## ⭐ Most Surprising Finding

One of the most interesting findings from the analysis was the **difference in average restaurant ratings across cities**.

The results show that average ratings are not identical across locations, suggesting that restaurant performance and customer ratings can vary geographically.

---

## 📁 Project Structure

```text
Zomato-Restaurant-EDA/
│
├── Zomato_Restaurant_EDA.ipynb
├── zomato.csv
└── README.md
```

### `Zomato_Restaurant_EDA.ipynb`

Contains the complete analysis:

- Data loading
- Data inspection
- Data cleaning
- Exploratory analysis
- Visualizations
- Insights
- Final observations

### `zomato.csv`

Dataset used for the analysis.

### `README.md`

Project documentation.

---

## ▶️ How to Run

### Google Colab

1. Open the notebook in Google Colab.
2. Upload `zomato.csv`.
3. Run the notebook cells sequentially.
4. Make sure the dataset is available in the working directory.

### Jupyter Notebook

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/zomato-restaurant-eda.git
```

Navigate to the project folder:

```bash
cd zomato-restaurant-eda
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

Open the notebook:

```bash
jupyter notebook
```

Then open:

```text
Zomato_Restaurant_EDA.ipynb
```

---

## 🎓 Internship Context

This project was completed as **Project 01 of the Pluto Academy AI & Machine Learning Internship Program**.

The internship requirements for Project 01 included data inspection, cleaning, exploratory analysis, at least six visualizations, five data-backed insights, and a short note describing the most surprising finding.

---

## 👩‍💻 Author

**Anjali Yadav**  
B.Tech Computer Science (AI & ML)  
G.H. Raisoni College of Engineering, Nagpur

---

## ⭐ Project Highlights

- Real-world restaurant dataset
- End-to-end EDA workflow
- Data cleaning with Pandas
- Multiple analytical questions
- 6+ visualizations
- City and cuisine analysis
- Restaurant rating analysis
- Customer engagement analysis
- Table booking and online delivery analysis
- Data-driven insights

---

## 📄 License

This project is created for educational and internship purposes.
