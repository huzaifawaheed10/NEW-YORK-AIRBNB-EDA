## NEW YORK AIR BNB DATA ANALYSIS - EDA
---
## PROJECT OVERVIEW:
This project performs a full **Exploratory Data Analysis (EDA)** on the New York City Airbnb dataset. The goal is to uncover meaningful patterns and insights about Airbnb listings across New York's five boroughs — Manhattan, Brooklyn, Queens, the Bronx, and Staten Island — using Python's data analysis and visualization libraries.

![NYC Airbnb EDA](./NEW-YORK-AIRBNB.png)

---

## OBJECTIVES:
- Understand the structure and quality of the dataset
- Clean and preprocess raw data for analysis
- Explore pricing trends across different neighbourhoods and room types
- Analyze geographical distribution of listings across NYC
- Identify relationships between key variables such as price, reviews, and availability

---

## DATASET:
THE DATASET CONTAIN 22770 ROWS AND  22 COLUMNS
- `neighbourhood_group` — NYC borough (Manhattan, Brooklyn, etc.)
- `room_type` — Type of listing (Private room, Entire home/apt, Hotel room, Shared room)
- `price` — Nightly price in USD
- `minimum_nights` — Minimum stay required
- `number_of_reviews` — Total reviews received
- `availability_365` — Days available per year
- `latitude` / `longitude` — Geographical coordinates
- `rating` — Guest rating score
- `license` — Listing license status
---

## Project Workflow:

```
1. Import Libraries
       ↓
2. Load Dataset
       ↓
3. Initial Exploration
       ↓
4. Data Cleaning
       ↓
5. Exploratory Data Analysis & Visualization
```

---

## 📊 Step 1 — Initial Exploration

Performed an initial inspection of the dataset to understand its structure:

```python
df.shape      # (20770, 22)
df.head()     # First 5 rows
df.tail()     # Last 5 rows
df.info()     # Data types & non-null counts
df.describe() # Statistical summary
```

### Key Findings:
- Dataset contains **20,770 listings** with **22 features**
- Mix of numerical (float64, int64) and categorical (str) columns
- Average nightly price: **$187.71**
- Median nightly price: **$125.00**
- Price range: **$10 to $100,000** (extreme outliers present)
- Minimum nights range: **1 to 1,250 nights**

---

## 🧹 Step 2 — Data Cleaning

### Missing Values Detected:

| Column | Missing Values |
|--------|---------------|
| neighbourhood | 7 |
| latitude | 7 |
| longitude | 7 |
| room_type | 7 |
| price | 34 |
| minimum_nights | 7 |
| number_of_reviews | 7 |

### Actions Taken:
- Dropped all rows with missing values using `df.dropna(inplace=True)`
- Identified and removed duplicate records
- Dataset after cleaning: **20,736 rows** (34 rows removed)
- Verified zero null values after cleaning

```python
df.dropna(inplace=True)
df.duplicated().sum()
df.drop_duplicates(inplace=True)
```

---
## Step 3 — Exploratory Data Analysis:

### 3.1 Price Distribution by Room Type & Neighbourhood

Analyzed average pricing across NYC boroughs and room types using bar plots:

- **Manhattan** has the highest average prices across all room types
- **Hotel rooms** command premium pricing in Manhattan (~$300/night)
- **Bronx** and **Queens** offer the most affordable listings
- **Entire home/apt** consistently costs more than private or shared rooms

### 3.2 Geographical Distribution

Created a scatter plot using latitude and longitude coordinates colored by room type:

- Listings are densely concentrated in **Manhattan and Brooklyn**
- The scatter plot visually resembles the **NYC map shape**
- **Staten Island** has significantly fewer listings
- **Entire home/apt** dominates Manhattan; **Private rooms** are spread across all boroughs

### 3.3 Price vs Number of Reviews (Locality Dependency)

Analyzed the relationship between price and review count by neighbourhood:

- Higher-priced listings tend to have **fewer reviews**
- Budget listings ($0–$200) attract the **most reviews and bookings**
- Significant price outliers exist across all neighbourhoods
- **Manhattan** shows the widest price spread

### 3.4 Pairplot Analysis

Explored relationships between key numerical variables:
- `price`, `minimum_nights`, `number_of_reviews`, `availability_365`
- Colored by `room_type` for deeper segmentation
- Revealed strong right-skewed distributions due to outliers

---

## Key Insights:

| # | Insight |
|---|---------|
| 1 | **Manhattan is the most expensive** borough with average prices nearly double other areas |
| 2 | **Entire home/apt** listings are the most common and most expensive room type |
| 3 | **Most listings are priced between $80–$199** per night (25th–75th percentile) |
| 4 | **High-priced listings get fewer reviews** — budget listings are more frequently booked |
| 5 | **Brooklyn** is the second most popular borough with competitive pricing |
| 6 | **Availability varies widely** — some listings are available year-round, others barely at all |
| 7 | **Extreme outliers exist** in price (up to $100,000) and minimum nights (up to 1,250) |
| 8 | Most hosts manage **1–2 listings**, but some manage up to **713 listings** |

---

##  How to Run:

1. Clone the repository:
```bash
git clone https://github.com/huzaifawaheed10/NEW-YORK-AIRBNB-EDA
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the notebook:
```bash
jupyter notebook NEW YORK AIRBNB EDA.ipynb
```

4. Run all cells from top to bottom ✅

---
## Contact:
For any queries, feel free to reach out at:

GitHub: https://github.com/huzaifawaheed10/NEW-YORK-AIRBNB-EDA

LinkedIn:www.linkedin.com/in/malak-huzaifa-waheed-5654a2384

---

## ⭐ If you found this project helpful, please give it a star!