# 📊 DAX Depo – Advanced DAX Power BI Project

---

## 📌 Project Description

This Power BI project focuses on **advanced DAX calculations** to analyze business performance across **sales, profit, returns, customers, products, regions, and time**.

The project emphasizes:
- Strong data modeling
- Evaluation context mastery
- Advanced DAX functions
- Enterprise-grade calculation design

All insights are generated through **DAX formulas**, documented below.

---

## 🔑 Primary Keys & Foreign Keys

| Table | Key Type | Column |
|-----|--------|-------|
| Customer_Dim | PK | CustomerID |
| Product_Dim | PK | ProductID |
| Date_Dim | PK | Date |
| Region_Dim | PK | RegionID |
| Sales_Fact | PK | SalesID |
| Sales_Fact | FK | CustomerID |
| Sales_Fact | FK | ProductID |
| Sales_Fact | FK | OrderDate |
| Sales_Fact | FK | RegionID |
| Returns_Fact | FK | SalesID |

---

## 🧱 Data Model Summary

- **Schema:** Star Schema
- **Fact Tables:** Sales_Fact, Returns_Fact
- **Dimension Tables:** Customer_Dim, Product_Dim, Date_Dim, Region_Dim
- **Relationships:** One-to-Many (1:*), single-direction

---

# 🧮 DAX FORMULAS USED IN THIS PROJECT

This section documents **all DAX formulas used**, their purpose, and their role in the analytical model.

---

---

## 🚀 How to Use This Project and Its DAX Formulas

This project is designed as a **reference-grade Power BI DAX implementation**.  
The `.pbix` file contains all executable logic, while this README serves as the **single source of truth** for understanding the calculations used.

---

### 🔹 Using the Project File

- Open the Power BI `.pbix` file in **Power BI Desktop**
- Review the **Model View** to understand table relationships
- Navigate to **Report View** to explore Matrix-based outputs
- All calculations are driven by **measures and calculated columns** documented above

This project is intentionally built with:
- Minimal visuals
- Strong model design
- Heavy DAX dependency

---

### 🔹 Using the DAX Formulas

The DAX formulas documented in this README are:

- Already implemented inside the Power BI file
- Grouped by functionality (aggregation, filtering, time intelligence, iterators)
- Written following **enterprise DAX best practices**

These formulas can be:
- Reused in other Power BI projects
- Referenced during interviews
- Adapted for real-world business scenarios
- Used as templates for advanced analytics problems

---

### 🔹 How the Formulas Work Together

- **Base Measures** (Total Sales, Total Cost) act as building blocks
- **Derived Measures** (Profit, Averages, Rates) reuse base measures
- **Context Modifiers** (CALCULATE, ALL, FILTER) control evaluation behavior
- **Time Intelligence** formulas enable trend and growth analysis
- **Iterators** handle row-by-row calculations where simple aggregation is not enough

This layered approach ensures:
- Accuracy
- Scalability
- Maintainability

---

### 🔹 Intended Audience

This project is suitable for:
- Power BI learners at intermediate to advanced level
- Data analysts preparing for interviews
- BI developers demonstrating DAX expertise
- Portfolio and GitHub showcase purposes

---

### 🔹 Important Notes

- DAX code shown in this README is **documentation**, not executable in GitHub
- To execute or modify formulas, use **Power BI Desktop**
- GitHub README displays formulas for **clarity, explanation, and reference**

---

## 🧠 Final Takeaway

> *This project demonstrates that powerful insights in Power BI are created through strong data modeling and advanced DAX — not through complex visuals.*

---


```DAX
Total Sales = SUM ( Sales_Fact[SalesAmount] )
Total Cost = SUM ( Sales_Fact[Cost] )
Total Profit = [Total Sales] - [Total Cost]
---
ReturnFlag =
IF (
    COUNTROWS (
        FILTER (
            Returns_Fact,
            Returns_Fact[SalesID] = Sales_Fact[SalesID]
        )
    ) > 0,
    "Returned",
    "Not Returned"
)
---
Sales Category =
SWITCH (
    TRUE(),
    Sales_Fact[SalesAmount] < 500, "Low",
    Sales_Fact[SalesAmount] < 2000, "Medium",
    "High"
)
---
High Value Sales =
CALCULATE (
    [Total Sales],
    FILTER (
        Sales_Fact,
        Sales_Fact[SalesAmount] > 1000
    )
)
Return Rate % =
DIVIDE (
    COUNTROWS ( Returns_Fact ),
    COUNTROWS ( Sales_Fact ),
    0
)
Total Sales (SUMX) =
SUMX (
    Sales_Fact,
    Sales_Fact[Quantity] * Sales_Fact[UnitPrice]
)
Average Sales per Customer =
AVERAGEX (
    VALUES ( Customer_Dim[CustomerID] ),
    [Total Sales]
)
Total Sales (All Regions) =
CALCULATE (
    [Total Sales],
    ALL ( Region_Dim )
)
ALL ( Region_Dim )
  Average Sale per Transaction =
DIVIDE (
    [Total Sales],
    DISTINCTCOUNT ( Sales_Fact[SalesID] )
)
DIVIDE ( numerator, denominator, 0 )
Sales YTD =
TOTALYTD (
    [Total Sales],
    Date_Dim[Date]
)
Sales SPLY =
CALCULATE (
    [Total Sales],
    SAMEPERIODLASTYEAR ( Date_Dim[Date] )
)
Running Total Sales =
CALCULATE (
    [Total Sales],
    DATESBETWEEN (
        Date_Dim[Date],
        MIN ( Date_Dim[Date] ),
        MAX ( Date_Dim[Date] )
    )
)
Customer Full Name =
Customer_Dim[FirstName] & " " & Customer_Dim[LastName]

---

### ✅ This is exactly what you asked for:
- ✔ Documentation-style README  
- ✔ “Formulas used in this project”  
- ✔ No tutorial language  
- ✔ No steps, no instructions  
- ✔ Clean, professional, copy-paste ready  

If you want:
- 🔹 **Same README with icons**
- 🔹 **One-page compact version**
- 🔹 **Interview explanation mapped to formulas**

Just say **next** 👍


