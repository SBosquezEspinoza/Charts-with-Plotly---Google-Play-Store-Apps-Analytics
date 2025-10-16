# Google Play Store App Analytics

## 🧩 Project Overview

This project analyzes thousands of applications from the **Google Play Store** to extract insights about competition, pricing, and revenue potential across different app categories.  
The analysis explores both **free and paid apps**, comparing their popularity and estimating potential earnings.

## 🎯 Objectives

- Identify how competitive each app category is (e.g., Games, Lifestyle, Weather)
- Discover which categories offer better opportunities based on popularity
- Compare downloads between free and paid apps
- Estimate reasonable pricing strategies for paid apps
- Analyze which paid apps generate the highest revenues
- Determine how many paid apps likely recover their development costs

## 📊 Key Learning Outcomes

During this project, I practiced data cleaning, transformation, and visualization techniques using Python, Pandas, and Plotly.

### Main skills developed:

- Handling and cleaning large datasets
- Removing duplicates with `.duplicated()` and `.drop_duplicates()`
- Converting data types and cleaning text with `.to_numeric()` and string operations
- Working with nested or multi-value columns in Pandas
- Generating professional and interactive visualizations with Plotly:
  - Bar, pie, and donut charts
  - Box and scatter plots with color scales and log axes
- Random sampling of data with `.sample()`

## 🧠 Tools & Technologies

| Category             | Tools                           |
| -------------------- | ------------------------------- |
| Programming Language | Python                          |
| Libraries            | Pandas, NumPy, Plotly           |
| Environment          | Jupyter Notebook / Google Colab |

## 🗂️ Files in this Repository

| File                                    | Description                                                              |
| --------------------------------------- | ------------------------------------------------------------------------ |
| `Google_Play_Store_App_Analytics.ipynb` | Main notebook containing the full data analysis and visualizations       |
| `apps.csv`                              | Dataset with app details (category, installs, rating, price, type, etc.) |
| `requirements.txt`                      | Dependencies required to run the notebook                                |
| `README.md`                             | Project documentation                                                    |

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook in **Jupyter** or **Google Colab**.
4. Upload the `apps.csv` file (or update the path if necessary).
5. Run all cells to reproduce the full analysis and charts.

## 📈 Insights & Takeaways

- Free apps dominate downloads but face intense competition.
- Paid apps tend to cluster in fewer categories (e.g., productivity, tools, or education).
- Only a small portion of paid apps achieve high profitability.
- Price and popularity vary widely across categories, with clear outliers in the "Lifestyle" and "Health & Fitness" groups.

## 🧩 Author

Developed by **Santiago Bosquez**
