# International-Debt-Statistics

Analysis of international debt data from The World Bank, exploring total debt, repayments, and key insights for developing countries to understand global debt patterns and trends.


## Project Overwiew 

Humans not only take on debts to manage necessities, but countries also rely on debt to support and grow their economies. For instance, infrastructure spending is one of the costly requirements for improving the quality of life of citizens. The World Bank plays a significant role by providing loans and financial support to countries in need.

In this project, we analyze ```international_debt``` data collected by The World Bank. The dataset contains information about the amount of debt (in USD) owed by developing countries across various categories.

The purpose of this analysis is to answer important questions such as:
* How many distinct countries are included in the dataset?
* Which country has the highest total debt?
* Which country has the lowest repayment of principal debt?

This project demonstrates how SQL can be used to extract meaningful insights from large datasets.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Objectives / Key Questions

* Find the number of distinct countries present in the dataset.
* Identify the country with the highest total debt.
* Identify the country with the lowest principal repayment.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Dataset

* **Source**: The World Bank International Debt Statistics
* **Table**: ```international_debt```
* **Structure**:
  
| Column         | Definition                                   | Data Type |  
|----------------|----------------------------------------------|-----------|  
| country_name   | Name of the country                          | varchar   |  
| country_code   | Code representing the country                | varchar   |  
| indicator_name | Description of the debt indicator            | varchar   |  
| indicator_code | Code representing the debt indicator         | varchar   |  
| debt           | Value of the debt indicator (in current USD) | float     |  

* **Sample Preview**:
  ```
  sql
  
  SELECT *
  FROM international_debt
  LIMIT 10;
  ```
This query displays the first 10 rows from the **international_debt** table to understand the kind of values present in each column and verify that the dataset has been loaded correctly. It helps us get an initial feel for how users interact with charging stations.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Tools & Skills Used

* **SQL (PostgreSQL) Concepts**: SELECT, DISTINCT, COUNT, SUM, MIN, GROUP BY, ORDER BY, LIMIT
* **Techniques Used**: Data exploration, filtering, aggregation, pattern recognition

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Analysis / Approach

### 1. Exploring the Data

```
sql

SELECT *
FROM international_debt;
```
This query retrieves the entire dataset from the ```international_debt table```. It provides a complete view of all records and columns, helping us verify data quality, understand column values, and get an overall sense of the dataset before analysis.

<img width="1220" height="624" alt="image" src="https://github.com/user-attachments/assets/22d6b689-2147-49b0-a1aa-8ea4c9bd3b89" />


### 2. Understanding Datatypes

```
sql

SELECT column_name, data_type
FROM information_schema.columns
WHERE table_name = 'international_debt';
```
This query lists every column in the ```international_debt``` table along with its associated data type. It helps validate that numeric values, such as debt, are stored correctly and categorical values, like country_name or indicator_code, are properly structured.

<img width="1214" height="255" alt="image" src="https://github.com/user-attachments/assets/12ac1029-79a8-48dc-81bf-c30b22cb9fc9" />


### 3. Listing Distinct Countries

```
sql

SELECT DISTINCT country_name AS total_distinct_countries
FROM international_debt
ORDER BY country_name;
```
This query lists all the distinct countries in the dataset in alphabetical order. It ensures that we are aware of the total scope of countries represented and allows us to identify if there are any duplicate or missing country names.

<img width="971" height="627" alt="image" src="https://github.com/user-attachments/assets/63815b54-c379-4a8d-ad92-0732e1a8901f" />


### 4. Counting Total Distinct Countries

```
sql

SELECT COUNT(DISTINCT country_name) AS total_distinct_countries
FROM international_debt;
```
This query counts the total number of unique countries in the dataset. The result shows **124** distinct countries, confirming the global coverage of the dataset.

<img width="964" height="120" alt="image" src="https://github.com/user-attachments/assets/c8116be3-e077-4a3f-96c0-771f2e16f90d" />


### 5. Country with the Highest Debt

```
sql

SELECT country_name, SUM(debt) AS total_debt
FROM international_debt
GROUP BY country_name
ORDER BY total_debt DESC
LIMIT 1;
```
This query aggregates the debt values for each country and ranks them in descending order. The top result shows that **China** has the highest total debt amounting to **0.286 trillion USD**, highlighting its large-scale borrowing and financial obligations.

<img width="977" height="123" alt="image" src="https://github.com/user-attachments/assets/7b44bc7c-489a-46fa-939c-a67ce07f7890" />


### 6. Country with the lowest Principal Repayment

```
sql

SELECT country_name, indicator_name, MIN(debt) AS lowest_repayment
FROM international_debt
WHERE indicator_code = 'DT.AMT.DLXF.CD'
GROUP BY country_name, indicator_name
ORDER BY lowest_repayment ASC
LIMIT 1;
```
This query filters the dataset specifically for the **DT.AMT.DLXF.CD** indicator (principal repayments) finds the minimum repayment amount and identifies the country associated with it. The result shows that **Timor-Leste** has the lowest principal repayment of **825K USD**, indicating minimal repayment activity.

<img width="971" height="75" alt="image" src="https://github.com/user-attachments/assets/cb86c752-73d0-4e65-b89b-7e6d81795496" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Insights & Findings

* The dataset includes **124** distinct developing countries, providing a broad representation of ```international_debt``` data.
* **China** owes the highest total debt **(0.286 trillion USD)**, reflecting its extensive borrowing, likely for infrastructure and development projects.
* **Timor-Leste** recorded the lowest principal repayment **(825K USD**), suggesting limited debt repayment in this category.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Final Notes

This project highlights how structured SQL queries can uncover meaningful insights from global financial datasets. By analyzing ```international_debt``` patterns, we not only identify countries with the highest financial burdens but also recognize smaller nations with minimal repayment activity. Such insights can support economists, policymakers, and international organizations in assessing debt sustainability and global economic health.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------









