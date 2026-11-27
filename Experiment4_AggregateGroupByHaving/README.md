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

<img width="815" height="638" alt="image" src="https://github.com/user-attachments/assets/ee8088ef-72ad-42f6-8cfb-2bb331259bd8" />


**Output:**


<img width="660" height="625" alt="image" src="https://github.com/user-attachments/assets/3af542c8-d668-45c0-9801-99b8a67ae6a4" />


**Question 2**

<img width="785" height="535" alt="image" src="https://github.com/user-attachments/assets/06bf22a5-2190-480d-aa09-ecc51ef9acdb" />


**Output:**


<img width="785" height="535" alt="image" src="https://github.com/user-attachments/assets/d87e0498-0cfa-4725-9782-695b2a8bedc1" />


**Question 3**

<img width="750" height="516" alt="image" src="https://github.com/user-attachments/assets/e0dae769-3ca1-4092-a9f0-521a5add6f77" />

**Output:**


<img width="578" height="482" alt="image" src="https://github.com/user-attachments/assets/a1b1b74e-835b-4b71-90b7-c0fbea84e739" />


**Question 4**

<img width="578" height="482" alt="image" src="https://github.com/user-attachments/assets/b8e1ea9d-8c7f-4553-b68a-5f9559e4bac7" />


**Output:**

<img width="275" height="226" alt="image" src="https://github.com/user-attachments/assets/dec790fb-384c-4fbc-8f8e-6c0e506c38e0" />


**Question 5**

<img width="703" height="460" alt="image" src="https://github.com/user-attachments/assets/c027256f-f8df-4abc-953e-977aa594d93d" />


**Output:**


<img width="703" height="460" alt="image" src="https://github.com/user-attachments/assets/af6ed62c-dcb0-4b92-8a5c-69993d634406" />


**Question 6**

<img width="426" height="463" alt="image" src="https://github.com/user-attachments/assets/7b9addc9-1512-433f-b75e-c53b7ce78ff3" />


**Output:**


<img width="306" height="296" alt="image" src="https://github.com/user-attachments/assets/c5d05c86-4f90-469f-8e10-a29677fa9b6a" />


**Question 7**


<img width="699" height="463" alt="image" src="https://github.com/user-attachments/assets/1cc5dc3a-94d9-4b79-97bc-1fd4778fe242" />

**Output:**


<img width="249" height="284" alt="image" src="https://github.com/user-attachments/assets/472f627d-c0f5-46cb-9ea3-2b3c840b3153" />


**Question 8**

<img width="249" height="284" alt="image" src="https://github.com/user-attachments/assets/492a08b9-7e8b-4ff9-8fee-c68e485d64ef" />


**Output:**


<img width="588" height="515" alt="image" src="https://github.com/user-attachments/assets/b9de9ace-c91e-41b7-8bf4-5329a706e370" />


**Question 9**

<img width="588" height="515" alt="image" src="https://github.com/user-attachments/assets/b97b59c7-9e76-4d8f-ae7f-a397d2012589" />

**Output:**


<img width="563" height="421" alt="image" src="https://github.com/user-attachments/assets/b490bf43-348a-40ce-8547-96883e4eff9f" />

**Question 10**

<img width="1710" height="717" alt="image" src="https://github.com/user-attachments/assets/ea3327c6-a361-4ebd-951f-7302a47866f7" />

**Output:**


<img width="547" height="514" alt="image" src="https://github.com/user-attachments/assets/15ff81a7-55d8-4133-9986-80a00880145d" />

## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
