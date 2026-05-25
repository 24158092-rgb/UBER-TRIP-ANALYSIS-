# 🚗 Uber Trip Analysis — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Pandas](https://img.shields.io/badge/Pandas-EDA-green) ![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-orange) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-red)

---

## 📌 Project Overview

This project performs an **Exploratory Data Analysis (EDA)** on Uber business trip data to uncover patterns in travel behavior, booking trends, and trip characteristics. The goal is to extract meaningful business insights from the data using Python.

---

## 📂 Dataset Description

The dataset contains Uber trip records with the following columns:

| Column | Description |
|---|---|
| `START_DATE` | Date and time when the trip started |
| `END_DATE` | Date and time when the trip ended |
| `CATEGORY` | Type of trip — Business or Personal |
| `START` | Starting location of the trip |
| `STOP` | Ending location of the trip |
| `MILES` | Distance covered in miles |
| `PURPOSE` | Reason for the trip (Meeting, Customer Visit, etc.) |

---

## 🛠️ Tools & Libraries Used

- **Python 3.x**
- **Pandas** — Data manipulation and cleaning
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical data visualization
- **Jupyter Notebook** — Interactive development environment

---

## 🔍 Key Analysis Performed

1. **Data Cleaning**
   - Handled missing values in PURPOSE column
   - Converted START_DATE and END_DATE to datetime format
   - Created MINUTES column to calculate trip duration

2. **Monthly Analysis**
   - Identified peak and low booking months
   - January has the highest trips (20), July & September the lowest (12)

3. **Trip Purpose Analysis**
   - Meeting is the most common trip purpose
   - Analyzed Business vs Personal trip distribution

4. **Location Analysis**
   - Identified most and least booked start points
   - Fort Pierce is the most frequent starting location

5. **Miles vs Duration Analysis**
   - Explored relationship between trip distance and time taken
   - Longer trips (90 mins) cover the most miles (~180)

6. **Roundtrip Analysis**
   - Compared count of roundtrip vs non-roundtrip journeys

---

## 📊 Final Conclusions

1. 🗓️ **January** recorded the highest number of trip bookings, making it the peak travel month
2. 📍 **Fort Pierce** is the most frequent starting point, indicating it is the primary business hub in the dataset
3. 🚫 The dataset consists **entirely of Business trips** — no personal trips were recorded
4. 💼 **100% of trips are Business category** trips
5. 📈 Business activity is strongest at **year-start (January) and year-end (December)**. Mid-year travel remains stable, with **July and September** being the slowest months due to holidays and seasonal slowdowns
6. 🔄 **Round trips are present** in the data, suggesting some destinations required return journeys on the same day
7. 🤝 **Meetings and Customer Visits** are the dominant trip purposes, reflecting the corporate nature of the travel
8. ⏱️ There is a **positive relationship between trip duration and distance** — as miles increase, time taken also increases
9. 📌 **Fort Pierce** dominates as both the most common start and stop location, confirming it as the central base of operations

---

## 🚀 How to Run

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Uber-Trip-Analysis.git
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook UberAnalyticsproject.ipynb
```

---

## 📁 Project Structure

```
Uber-Trip-Analysis/
│
├── UberAnalyticsproject.ipynb   # Main analysis notebook
├── dataset.csv                  # Raw dataset
└── README.md                    # Project documentation
```

---

## 👤 Author

**SUKANYA ROY**  
📧roy.sukanya1234@gmail.com 
🔗 [LinkedIn](https://www.linkedin.com/in/sukanya-roy-4a3520366/) | [GitHub](https://github.com/24158092-rgb)

---


