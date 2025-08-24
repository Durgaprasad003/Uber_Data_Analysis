## 🚖 Uber Data Analysis Project
📌 Overview

This project analyzes an Uber dataset to uncover patterns and insights about ride usage, mileage, time distribution, and trip purposes.
Using Python, Pandas, Matplotlib, and Seaborn, we perform data preprocessing, cleaning, and visualization to better understand user behavior and trip trends.

## 📂 Dataset

File: UberDataset.csv
Rows: 1156
Columns: 7

## 🛠️ Technologies Used
Python (Pandas, NumPy, Matplotlib, Seaborn)

Jupyter Notebook / Google Colab

## 📈 Key Insights

Most rides belong to Business category.

Trip purposes vary but include Meetings, Customer Visits, Errands, and Entertainment.

Mileage distribution shows most trips are short (< 40 miles).

Ride activity is time-dependent (day vs night variations).

Certain days/months show higher ride frequency.


## 🔎 Steps in Analysis

Data Loading & Inspection

Loaded CSV file into Pandas DataFrame.

Checked shape, datatypes, and missing values.

Data Cleaning & Preprocessing

Filled missing values in PURPOSE with "NOT".

Converted START_DATE and END_DATE into datetime format.

Extracted:

Date

Hour of trip

Day of week

Month

Created "day-night" feature based on time intervals.

Dropped null records for consistent analysis.

Data Visualization

📊 Count plots for categories and purposes.

🌞 Day vs Night distribution.

📅 Trips per Month (line plots).

🗓 Day of Week Analysis (bar plots).

📦 Boxplots & Distribution plots for miles traveled.


