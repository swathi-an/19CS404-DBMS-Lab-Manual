# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**

<img width="715" height="561" alt="image" src="https://github.com/user-attachments/assets/61033c9c-2df9-448f-9304-c3a9e892640d" />


**Output:**

<img width="661" height="350" alt="image" src="https://github.com/user-attachments/assets/8a83d3e1-f6e8-4786-810d-2731fb10536f" />



**Question 2**

<img width="1058" height="763" alt="image" src="https://github.com/user-attachments/assets/cd8eea6e-a691-4fb6-b9b2-d83167d4b1a1" />

**Output:**


<img width="1351" height="562" alt="image" src="https://github.com/user-attachments/assets/8e1c5335-3147-4b4a-9518-82b7f7aacb71" />


**Question 3**

<img width="945" height="663" alt="image" src="https://github.com/user-attachments/assets/28ee0949-ea93-466b-be8c-d7d0020e5736" />


**Output:**


<img width="593" height="453" alt="image" src="https://github.com/user-attachments/assets/b0b73fd6-2870-4ee6-9d82-68074fff3f5e" />


**Question 4**

<img width="1081" height="863" alt="image" src="https://github.com/user-attachments/assets/493c2df1-8daa-4bad-9637-62e9665f3964" />


**Output:**


<img width="1342" height="560" alt="image" src="https://github.com/user-attachments/assets/1bf9b3c4-0e3f-4f93-a408-20c17306783b" />


**Question 5**

<img width="1344" height="808" alt="image" src="https://github.com/user-attachments/assets/1d11410b-456e-4841-bbfc-93af76347af0" />


**Output:**


<img width="740" height="500" alt="image" src="https://github.com/user-attachments/assets/322eed36-a326-4f6b-a77d-319bc8cf54b2" />


**Question 6**

<img width="1067" height="826" alt="image" src="https://github.com/user-attachments/assets/c0d3155c-3db0-4a9c-8bc7-47f5ace55958" />


**Output:**


<img width="508" height="461" alt="image" src="https://github.com/user-attachments/assets/847e13ea-d6ac-4cd6-829b-3411f9130a93" />


**Question 7**

<img width="860" height="641" alt="image" src="https://github.com/user-attachments/assets/c01b7d8e-036f-40cf-be6d-025dc62868d1" />

**Output:**


<img width="825" height="396" alt="image" src="https://github.com/user-attachments/assets/459df86e-5f59-4afb-bc0b-19164463389f" />


**Question 8**

<img width="893" height="763" alt="image" src="https://github.com/user-attachments/assets/e7d6c7bc-d090-487f-b07b-3514dadea001" />


**Output:**


<img width="1082" height="452" alt="image" src="https://github.com/user-attachments/assets/ac0cbd4a-4098-4def-b281-5abd307761c7" />


**Question 9**

<img width="1133" height="764" alt="image" src="https://github.com/user-attachments/assets/db868a33-cdc3-4716-b448-8a000b2b5426" />


**Output:**


<img width="1209" height="432" alt="image" src="https://github.com/user-attachments/assets/5bc6ba2f-8781-44ac-b247-5253df6c0c59" />


**Question 10**

<img width="1116" height="773" alt="image" src="https://github.com/user-attachments/assets/440ccf42-7ae9-4391-9ee8-d000dacddf74" />


**Output:**


<img width="1214" height="453" alt="image" src="https://github.com/user-attachments/assets/4d6ce97c-a29c-4400-9422-e7803b58b18c" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
