Welcome to the plsql_demo2_cascade_ops wiki!

APIs for demo2 solving needs following scripts in the order:
1. _demo_message.sql_
1. _MV_StringList_Type.sql_
1. _MV_StringList_utils_pkg.sql_
1. MV_StringList_utils_pkg.sql wrapped to 
1. _Solution2_ver2_procs_pkg.sql_ . 

Start them by typing @file.sql or @file. in SQL Plus connected as some schema owner with connect and resource roles.
All privileges will get through scripts when needed.

Three levels of solving the cascade update and delete triggers in database:
1. Manually by DDL commands, what is demonstrated in _Solution2_ver1_manually.sql_ ,
1. Semi-automatic by calling APIs which do complete task, what is demonstrated in _Solution2_ver2_semiautomatic_by_procs.sql_ ,
1. Automatic by schema based DDL triggers, what is demonstrated in _Solution2_ver3_automatic_by_ddl_triggers.sql_ .




Conclusion is in: Solution2_Important_Conclusion.txt



