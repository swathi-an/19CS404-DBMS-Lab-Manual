# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
<img width="1000" height="693" alt="image" src="https://github.com/user-attachments/assets/b054706c-b9fa-4d08-8195-c132408df67e" />


**Output:**

<img width="1621" height="494" alt="image" src="https://github.com/user-attachments/assets/a8cd6fd9-c37d-4ede-94f2-267617c31d8b" />


**Question 2**
<img width="1624" height="719" alt="image" src="https://github.com/user-attachments/assets/54d00a56-1a3d-4c43-8f0e-7289494a2ec5" />


**Output:**
<img width="1604" height="414" alt="image" src="https://github.com/user-attachments/assets/5070824c-5dfe-4d8c-85d5-d7545dde7f33" />


**Question 3**

<img width="1142" height="668" alt="image" src="https://github.com/user-attachments/assets/a41ecabc-64ed-4b1e-8b53-b9fc7812b32d" />

**Output:**

<img width="1321" height="395" alt="image" src="https://github.com/user-attachments/assets/cbfbdcc0-5c35-4f89-b0f1-a9e86c291996" />


**Question 4**

<img width="1349" height="581" alt="image" src="https://github.com/user-attachments/assets/438d6c8d-1369-4e56-bfd9-d79f2f80b98a" />


**Output:**


<img width="1331" height="333" alt="image" src="https://github.com/user-attachments/assets/a5d28eeb-9596-4c39-80c1-5472f4f7d982" />


**Question 5**

<img width="1152" height="791" alt="image" src="https://github.com/user-attachments/assets/ec0869f1-eae7-4836-ba21-fef86f6611b6" />


**Output:**

<img width="1520" height="553" alt="image" src="https://github.com/user-attachments/assets/1b50f839-cf64-45b8-85a9-d3de3ad9f373" />


**Question 6**


<img width="897" height="722" alt="image" src="https://github.com/user-attachments/assets/82c5ef6f-4085-4977-90a3-e8d1ce027f6f" />


**Output:**


<img width="1515" height="375" alt="image" src="https://github.com/user-attachments/assets/2e8ed45f-a708-4738-b63c-1ac333dad613" />


**Question 7**

<img width="1522" height="731" alt="image" src="https://github.com/user-attachments/assets/faeda73a-4035-4a4f-8cbf-2a80768bde6b" />


**Output:**

<img width="1498" height="380" alt="image" src="https://github.com/user-attachments/assets/5b32fc25-f468-417d-bddc-c6c964d0f957" />


**Question 8**

<img width="1064" height="561" alt="image" src="https://github.com/user-attachments/assets/b320054f-6f08-47c8-9515-f2eaf769db63" />


**Output:**

<img width="1511" height="388" alt="image" src="https://github.com/user-attachments/assets/9059d6c8-2146-4959-aef4-e3a52f257365" />


**Question 9**

<img width="1066" height="559" alt="image" src="https://github.com/user-attachments/assets/73b48452-5188-4377-a01c-30ae10d2a351" />


**Output:**

<img width="1487" height="451" alt="image" src="https://github.com/user-attachments/assets/78b77e87-49d6-410e-84ca-4c9c8710b825" />



**Question 10**

<img width="1311" height="390" alt="image" src="https://github.com/user-attachments/assets/77599e38-554c-4ab6-a3df-cd18f89246f5" />


**Output:**


<img width="1483" height="301" alt="image" src="https://github.com/user-attachments/assets/2aabfe4d-c1fe-45ce-b53b-02bd4f8de9d9" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
