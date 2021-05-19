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
is in **_Solution2_Important_Conclusion.txt_** . It says:
<br>
This solution 2 supports creating and dropping triggers for cascade delete or/and cascade update after adding or dropping 
	foreign (referential) constraint. It means that even in the package exists API procedures for creating triggers based on on or a list of columns,
	in Solution2 version 2 are demonstrated usages of these APIs manually.
	But in version 3 of the solution 2 are developed 2 pathways to implement DDL triggers over schema that call those APIS automatically of TABLE 
	object after CREATE or ALTER DDL commands.
	<br><br>
	In a brief description,  <br><br>
		
	If an user creates referential constraint in some schema then in version 2 user can manually, or in version 3 DDL trigger automatically	on that schema will, create delete cascade or/and update cascade triggers. There are flags to choose witch type of triggers will be created.
	<br>
        If an user drops referential constraint in some schema then DDL trigger automatically or user manually
		on that schema will drop existing delete cascade and update cascade triggers.
<br><br>
	Of course, API procedures in related package can do create or drop triggers manually by sending the lists of columns in 
	comma separated string list of the basic table and dependent table.
<br><br>
	_ATTENTION for suing UPDATE CASCADE mechanism!_
<br><br>	 
	Don't easily use these triggers without attention of RDBMS vendor's solution for options
	ON DELETE CASCADE  and ON UPDATE CASCADE in SQL DDL language. Referential constraints by
	default support ON DELETE RESTRICT and ON UPDATE RESTRICT
	in SQL command <br><br>

	alter table <schema1>.<details_table_name> add constraint <fk_constraint_name> foreign key (<column_comm_string_list2>)
	references <schema2>.<parent_table_name> (<column_comm_string_list2>) [[ON DELETE RESTRICT|CASCADE|SET NULL]|[ON UPDATE RESTRICT]];
<br><br>
	It is not without intention that some RDBMES vendors has not included ON UPDATE CASCADE. 
	Option ON UPDATE CASCADE is very danger even I have proved bz previous triggers that is possible to implement this functionality.
<br><br>
	Explanation:<br>
	ON DELETE RESTRICT  and ON UPDATE RESTRICT are usual options in all SQL standard compliant RDBMSs and represents ordinary behaviour of declarative 
	mechanism to control referential integrity in database, relation between two tables or one table to itself. 
<br><br>
	ON DELETE CASCADE option is good option for cleansing database of not needed data and its dependant data in details tables. 
	It is possible to approve deleting basic data and their dependant data in referentially connected tables.
<br><br>
	However, option ON UPDATE CASCADE is very danger option (Oracle hasn't implemented this option as standard behaviour). It 
	can be used in specific circumstances, when we have to tidying up the database and bring impure data to regular condition.
	It is usually when we need to migrate some old fashioned information system to new that was introduced new data identifiers.
<br><br>
	But the question is whether it needs a trigger. Maybe Yes, because it is the fastest way to update data identifiers through schemas of tables,
	through their relations.
<br><br>
	The permanent existence of such a mechanism, using such triggers is very controversial because it indicates that the database model is poorly designed
	and that there was a problem in the normalization of the database schema because the designer predicted that in some table
	Candidates for the table key include columns that can mutate the flow of the database system. That's not a good way to
	selection of table keys, because the principles of modelling and creating a 3NF (3rd normal database schema form) 
	scheme database are violated. 
<br><br>
	Author: Mladen Vidic


## LICENCE: 
The licensing rules from the 'license.txt' or '..\license.txt' file apply to this file, solution and its parts.
<br> <br>
MV