# sub-queries-and-nested-queries

## Sub-Queries and Nested Queries – Customer & Orders 

## Overview

This project demonstrates different types of **sub-queries** in SQL using a sample database (**SALES\_DB**) containing:

* **CUSTOMERS** – basic customer details.
* **ORDERS** – order records linked to customers.

The examples include:

* Scalar sub-queries
* Correlated sub-queries
* Sub-queries with `IN`
* Sub-queries with `EXISTS`
* Sub-queries in the `FROM` clause (derived tables)

##  Tables & Sample Data

### 1. CUSTOMERS Table

| CUSTOMER\_ID | NAME    | EMAIL                                         |
| ------------ | ------- | --------------------------------------------- |
| 1            | SRAVANI | [SRAVANI@GMAIL.COM](mailto:SRAVANI@GMAIL.COM) |
| 2            | LAVANYA | [LAVANYA@GMAIL.COM](mailto:LAVANYA@GMAIL.COM) |
| 3            | SHANNI  | [SHANNI@GMAIL.COM](mailto:SHANNI@GMAIL.COM)   |
| 4            | SNEHA   | [SNEHA@GMAIL.COM](mailto:SNEHA@GMAIL.COM)     |
| 5            | SWARUPA | [SWARUPA@GMAIL.COM](mailto:SWARUPA@GMAIL.COM) |

### 2. ORDERS Table

| ORDER\_ID | CUSTOMER\_ID | ORDER\_DATE | AMOUNT |
| --------- | ------------ | ----------- | ------ |
| 101       | 1            | 2024-03-09  | 5900   |
| 102       | 2            | 2025-05-10  | 3229   |
| 103       | 1            | 2025-08-11  | 200    |
| 104       | 3            | 2024-03-09  | 890    |
| 105       | 4            | 2023-09-13  | 345    |


##  Query Types Demonstrated

### **1. Scalar Subquery**

* Finds customers whose order amount is **greater than the average order amount**.
* Example Result:

  * SRAVANI – 5900
  * LAVANYA – 3229

### **2. Correlated Subquery**

* Finds the **largest order per customer**.
* Example Result:

  * Customer 1 → 5900
  * Customer 2 → 3229
  * Customer 3 → 890
  * Customer 4 → 345

### **3. Subquery with `IN`**

* Finds customers with **orders over 400**.
* Example Result:

  * SRAVANI
  * LAVANYA
  * SHANNI

### **4. Subquery with `EXISTS`**

* Lists customers who have **placed at least one order**.
* Example Result:

  * SRAVANI
  * LAVANYA
  * SHANNI
  * SNEHA

### **5. Subquery in `FROM` (Derived Table)**

* Calculates **total spending per customer**.
* Example Result:

  * SRAVANI – 6100
  * LAVANYA – 3229
  * SHANNI – 890
  * SNEHA – 345
