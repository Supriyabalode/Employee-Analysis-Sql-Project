# SQL HR Database Analysis

This project contains SQL analysis using an HR database.

## Tables Used

* employees
* departments
* jobs
* locations
* job_history

## SQL Concepts Used

* Joins
* Aggregations
* Window Functions
* Group By
* Filtering

## Example Query

```sql
SELECT e.first_name, d.department_name
FROM employees e
JOIN departments d
ON e.department_id = d.department_id;
```
