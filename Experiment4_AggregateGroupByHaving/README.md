# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
<img width="471" height="545" alt="image" src="https://github.com/user-attachments/assets/fe98d8ee-69cb-4269-a461-c120f9105ce4" />


```
SELECT STRFTIME('%H',AppointmentDateTime) AS 'HourOfDay',COUNT(AppointmentID) AS TotalAppointments 
FROM Appointments GROUP BY HourOfDay;
```

**Output:**

<img width="597" height="860" alt="image" src="https://github.com/user-attachments/assets/657cc320-f204-4834-9595-f2ff8a4d60df" />


**Question 2**
---
<img width="960" height="607" alt="image" src="https://github.com/user-attachments/assets/b9cd564d-b6b4-4b12-a91a-9151e55c5c49" />


```
SELECT DoctorID,COUNT(RecordID) AS 'TotalRecords' FROM MedicalRecords GROUP BY DoctorID;
```

**Output:**

<img width="466" height="852" alt="image" src="https://github.com/user-attachments/assets/8295c0e0-92ff-471c-ba78-2fd2161ccb61" />


**Question 3**
---
 <img width="750" height="570" alt="image" src="https://github.com/user-attachments/assets/275c2b3d-0127-46a9-8804-f9480cc653b9" />


```
SELECT DoctorID,COUNT(PrescriptionID) AS 'TotalPrescriptions' FROM Prescriptions GROUP BY DoctorID;
```

**Output:**

<img width="565" height="862" alt="image" src="https://github.com/user-attachments/assets/43d690e1-facf-4f96-ae9c-ed30f845240e" />


**Question 4**
---
<img width="665" height="512" alt="image" src="https://github.com/user-attachments/assets/8896d546-af61-4d43-a87a-9b4d45118449" />


```
SELECT COUNT(age) AS 'COUNT' FROM employee WHERE age>32;
```

**Output:**

<img width="510" height="820" alt="image" src="https://github.com/user-attachments/assets/ed8b57bd-3131-47ec-9bac-ffce2c8a0cd7" />


**Question 5**
---
<img width="637" height="547" alt="image" src="https://github.com/user-attachments/assets/ea9ca2d9-3e4c-4479-8557-3a6e550a9179" />


```
SELECT SUM(inventory) AS 'total' FROM fruits WHERE unit='LB';
```

**Output:**

<img width="726" height="817" alt="image" src="https://github.com/user-attachments/assets/3a57b36c-6838-440f-bcbe-b4d2b3e43356" />


**Question 6**
---
<img width="547" height="547" alt="image" src="https://github.com/user-attachments/assets/25e52255-1471-488d-bdbe-58d401c6f010" />


```
SELECT name AS 'fruit_name',MIN(inventory) AS 'lowest_quantity' FROM fruits;
```

**Output:**

<img width="693" height="817" alt="image" src="https://github.com/user-attachments/assets/eab74693-be42-4a81-9bbd-fb4b099e2336" />


**Question 7**
---
<img width="737" height="528" alt="image" src="https://github.com/user-attachments/assets/878142b6-b5ba-486f-8947-14422aab1f51" />


```
SELECT COUNT(DISTINCT salesman_id) AS 'COUNT' FROM orders;
```

**Output:**

<img width="583" height="816" alt="image" src="https://github.com/user-attachments/assets/f50bffd6-e8bb-419a-bc28-76a98dfeaf83" />


**Question 8**
---
<img width="900" height="493" alt="image" src="https://github.com/user-attachments/assets/d5b38a59-e155-4db9-850f-93da31ab50f4" />


```
SELECT age,AVG(income) AS 'AVG(income)' FROM employee GROUP BY age HAVING AVG(income) BETWEEN 300000 AND 500000;
```

**Output:**

<img width="926" height="831" alt="image" src="https://github.com/user-attachments/assets/00cbb662-26ae-44d2-8b11-926e409e3adb" />


**Question 9**
---
<img width="700" height="457" alt="image" src="https://github.com/user-attachments/assets/de8db3ec-05ff-488a-925b-6422b09392ab" />


```
SELECT address,AVG(salary) AS 'AVG(salary)' FROM customer1 GROUP BY address 
HAVING AVG(salary)<15000;
```

**Output:**

<img width="447" height="867" alt="image" src="https://github.com/user-attachments/assets/86b6365c-3bfc-498d-ba24-ceef369aadd9" />


**Question 10**
---
<img width="822" height="460" alt="image" src="https://github.com/user-attachments/assets/1d20cd59-137b-41de-a1a2-a480ca841c2f" />


```
SELECT category_id,MIN(price) AS 'Price' FROM products GROUP BY category_id HAVING MIN(price)<10; 
```

**Output:**

 <img width="753" height="778" alt="image" src="https://github.com/user-attachments/assets/943e72c3-4219-4050-a4fd-d729fab079d1" />

## MODULE COMPLETION SCREENSHOT

<img width="893" height="172" alt="image" src="https://github.com/user-attachments/assets/9330d74c-7863-4962-9a1b-0f141254bd9b" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
