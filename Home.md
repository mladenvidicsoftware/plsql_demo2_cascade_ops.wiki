# PLSQL demo of APIs to support non declarative cascade update and delete constraints in a RDBMS
## Introduction
Demo solution for cascade delete and update triggers for semi-automatic and ddl trigger-driven automatic creation/update
           of CASCADE DELETE and CASCADE UPDATE triggers with single column constraints, string list constraints or comma 
		   separated list of columns in constraint.
<br> <br>
This demo gives complete evolution path and final solution for solving task 2 to create APIs and DDL triggers in Oracle 
for non-declarative cascade update and cascade delete constraints implemented by DML triggers.

## Task description
Create DDL trigger, which implements automatic cascade update of dependent 
tables in a schema.

Task description
Any table with Foreign Key (FK) column, which is created by commands CREATE TABLE or 
ALTER TABLE … ADD CONSTRAINT, 
must have value in FK column updated automatically, when the value in referenced Primary 
Key (PK) column of a 
parent table is changed. 
FK values update shall work if several PK values are updated in single UPDATE statement. 
In short, create a DDL Trigger that will create DML triggers. Use dynamic SQL and DB Jobs 
to avoid recursive loop in DDL trigger, when creating DML triggers.

## Solution 

Evolution of the solution is through three versions: manual, semi-automatic and automatic.
The third solution is complete solution requested by task 2. specification.

## APIs for task 2 demo solution
 
Solving this task needs following scripts in the order:
1. _demo_message.sql_
1. _MV_StringList_Type.sql_
1. _MV_StringList_utils_pkg.sql_
1. MV_StringList_utils_pkgb.sql wrapped to _MV_StringList_utils_pkgb.plb_
1. _Solution2_ver2_procs_pkg.sql_ . 

Start them by typing @file.sql or @file.plb in SQL Plus connected as some schema owner with connect and resource roles.
All privileges will get through scripts when needed.

Three levels of solving the cascade update and delete triggers in database:
1. Manually by DDL commands, what is demonstrated in _Solution2_ver1_manually.sql_
1. Semi-automatic by calling APIs which do complete task, what is demonstrated in _Solution2_ver2_semiautomatic_by_procs.sql_
1. Automatic by schema based DDL triggers, what is demonstrated in **_Solution2_ver3_automatic_by_ddl_triggers.sql_** .

## Conclusion 

Important conclusion about usage of non-declarative cascade update and/or cascade delete triggers 
is in **_Solution2_Important_Conclusion.txt_** .

## LICENCE: 
The licensing rules from the 'license.txt' or '..\license.txt' file apply to this file, solution and its parts.
<br> <br>
MV