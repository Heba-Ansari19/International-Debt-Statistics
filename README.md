# International-Debt-Statistics

Analysis of international debt data from The World Bank, exploring total debt, repayments, and key insights for developing countries to understand global debt patterns and trends.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Introduction 

Humans not only take on debts to manage necessities, but countries also take on debt to manage their economies. For example, infrastructure spending is one costly ingredient required for a country's citizens to lead comfortable lives. The World Bank provides debt to countries.

In this project, we analyze international debt data collected by The World Bank. The dataset contains information about the amount of debt (in USD) owed by developing countries across several categories.

**The goal is to extract insights about:**
  * The number of distinct countries in the database.
  * The country with the highest total debt.
  * The country with the lowest amount of principal repayments.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Objectives / Questions

* Find the number of distinct countries present in the dataset.
* Identify the country with the highest total debt.
* Identify the country with the lowest principal repayment.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Dataset

* **Source**: The World Bank International Debt Statistics dataset
* **Columns**: country_name, indicator_name, indicator_code, debt, year, etc.
* **Sample Preview**:
  ```
  sql
  
  SELECT *
  FROM international_debt
  LIMIT 5;
  ```

<img width="978" height="235" alt="image" src="https://github.com/user-attachments/assets/b2e845fb-a464-4a06-b1c6-a487dc59aba7" />


-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Tools & Skills Used

**SQL Concepts**: ``` SELECT, DISTINCT, COUNT, SUM, MIN, GROUP BY, ORDER BY, LIMIT ```

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Analysis / Approach

### 1. Listing Distinct Countries

```
sql

SELECT DISTINCT country_name AS total_distinct_countries
FROM international_debt
ORDER BY country_name;
```
Observed all the countries in the dataset to understand the scope of analysis.

<img width="971" height="627" alt="image" src="https://github.com/user-attachments/assets/63815b54-c379-4a8d-ad92-0732e1a8901f" />


### 2. Counting Total Distinct Countries

```
sql

SELECT COUNT(DISTINCT country_name) AS total_distinct_countries
FROM international_debt;
```
Result: **124** distinct countries in the dataset.

<img width="964" height="120" alt="image" src="https://github.com/user-attachments/assets/c8116be3-e077-4a3f-96c0-771f2e16f90d" />


### 3. Country with the Highest Debt

```
sql

SELECT country_name, SUM(debt) AS total_debt
FROM international_debt
GROUP BY country_name
ORDER BY total_debt DESC
LIMIT 1;
```
Result: **China** has the highest total debt of **0.286 trillion USD**.

<img width="977" height="123" alt="image" src="https://github.com/user-attachments/assets/7b44bc7c-489a-46fa-939c-a67ce07f7890" />


### 4. Country with the lowest Principal Repayment

```
sql

SELECT country_name, indicator_name, MIN(debt) AS lowest_repayment
FROM international_debt
WHERE indicator_code = 'DT.AMT.DLXF.CD'
GROUP BY country_name, indicator_name
ORDER BY lowest_repayment ASC
LIMIT 1;
```
Result: **Timor-Leste** has the lowest repayment of **825K USD**.

<img width="971" height="75" alt="image" src="https://github.com/user-attachments/assets/cb86c752-73d0-4e65-b89b-7e6d81795496" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Insights & Findings

* There are **124** distinct countries in the dataset.
* **China** owes the highest total debt, indicating high borrowing or large-scale projects.
* **Timor-Leste** has the lowest principal repayment, suggesting minimal repayments in this category.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------












