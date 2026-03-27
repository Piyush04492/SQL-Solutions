# 🧠 LeetCode SQL Solutions

This repository contains my solutions to SQL problems from LeetCode. It is aimed at improving problem-solving skills and strengthening concepts in database querying and data analysis.

---

## 📌 Topics Covered

* Basic SELECT queries
* Joins (INNER, LEFT, RIGHT)
* Aggregations (COUNT, SUM, AVG)
* Subqueries
* Window Functions
* Group By & Having

---


## 🛠️ Tools Used

* SQL (MySQL / SQL Server syntax)
* LeetCode platform

---

## 📈 Purpose of This Repository

* Practice SQL for coding interviews
* Build strong database fundamentals
* Prepare for data analyst / backend roles

---

## 🚀 How to Use

1. Open any `.sql` file
2. Run queries on your preferred SQL environment

---

## 🔗 Example Problem

**Problem:** Replace Employee ID with Unique Identifier
**Link:** https://leetcode.com/

```sql
SELECT eu.unique_id, e.name
FROM Employees e
LEFT JOIN EmployeeUNI eu
ON e.id = eu.id;
```

---

## 📌 Future Improvements

* Add explanations for each query
* Add optimized solutions
* Include real-world dataset problems

---
