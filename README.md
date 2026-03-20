# 🚴 Delivery Boy Performance Analysis Project

This project focuses on analyzing and optimizing delivery personnel performance using real-world delivery data. It includes extensive SQL-based data cleaning, transformation, integration, and KPI generation to gain insights into delivery efficiency, customer experience, and logistics.

---

## 🗂 Project Structure

├── Project_1_sql.sql # Full SQL script with cleaning, transformation, and analysis  
├── README.md # Project documentation   
├── Cleaned_test.csv , updated.csv # Dataset File (csv format)


---

## 🎯 Objective

- Clean and prepare raw delivery data.
- Merge and transform datasets for unified analysis.
- Identify top-performing and underperforming delivery persons.
- Analyze the impact of weather, traffic, and vehicle conditions on delivery time.
- Build KPIs to assess overall delivery performance.

---

## 🧰 Tools Used

- **Microsoft SQL Server**
- **SQL** (Data cleaning, joins, aggregation)
- **Excel or CSV** (data input format)

---

## 📊 Key Steps & Processes

### 1. 🧹 Data Cleaning
- Removed null and 'nan' values.
- Replaced missing values with default or calculated entries (e.g., average rating: 4.6).
- Standardized data types (e.g., `Delivery_person_Age`, `Ratings`).
- Dropped irrelevant columns (`column21`, `column22`, etc.).

### 2. 🔗 Data Integration
- Merged two primary tables (`cleaned_test` and `updated`) using `Delivery_person_ID`.
- Created a `final_table` with over **28,000** cleaned, deduplicated, and unified records.

### 3. 📌 Key Performance Indicators (KPIs)
- **Average Age** of Delivery Persons: 29 years
- **Age Range**: Youngest - 15, Oldest - 45
- **Average Rating**: 4.62
- **Top Rated Delivery Person**: `BHPRES18DEL01`
- **Lowest Rated Delivery Person**: `COIMBRES19DEL01`
- **Most Deliveries in Weather**: Sunny
- **Most Frequent Order Type**: Snacks and Beverages
- **Cities with Highest Deliveries**: Urban areas (exact city names ranked)

### 4. 🚴 Performance Highlights
- Top 5 fastest and slowest delivery persons identified by `Time_taken`.
- Multiple deliveries handled efficiently by certain delivery persons.
- Road traffic and vehicle condition correlations assessed.

---

## 📈 Insights

- Delivery time is significantly affected by **weather**, **traffic density**, and **vehicle condition**.
- Some delivery persons consistently achieve faster delivery times and higher ratings.
- Urban locations have denser delivery activity, requiring better coordination and planning.

---

## 📥 How to Use

1. Import the SQL script into SQL Server Management Studio or any SQL-compatible platform.
2. Run the queries in sequence to clean, transform, and analyze the data.
3. Use the generated KPIs for dashboarding or reporting.

---

## 🔄 Future Enhancements

- Build a Power BI or Tableau dashboard for visual insights.
- Predict delivery time using machine learning models.
- Add integration with customer feedback data for sentiment analysis.

---

## 🙌 Acknowledgments

This project is designed for academic and portfolio use to demonstrate data wrangling and SQL analytics capabilities.

---

**Thank You**  
Rohit Tiwari

