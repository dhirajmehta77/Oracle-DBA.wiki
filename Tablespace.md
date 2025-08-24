# Difinition

A tablespace is a logical storage area where all the database objects are stored, and it is built on top of physical datafiles.
> Different tablespaces are used for different purposes


# Types

> SYSTEM Tablespace → Stores core database dictionary objects.
> SYSAUX Tablespace → Auxiliary to SYSTEM; stores additional components.
> UNDO Tablespace → Used for undoing/rolling back transactions.
> TEMP Tablespace → Used for temporary operations (sorting, joins, etc.).
> USERS Tablespace → Stores user-created objects (tables, indexes, etc.).


# Tablespace Online/offline 

SQL> select ts#,name,bigfile from v$tablespace;

       TS# NAME 			  BIG
---------- ------------------------------ ---
	 1 SYSAUX			  NO
	 0 SYSTEM			  NO
	 2 UNDOTBS1			  NO
	 4 USERS			  NO
	 3 TEMP 			  NO

SQL> select name from v$tablespace;

NAME
------------------------------
SYSAUX
SYSTEM
UNDOTBS1
USERS
TEMP
SQL> alter tablespace sysaux offline;

Tablespace altered.

SQL> select file_name,tablespace_name,online_status from dba_data_files;

FILE_NAME
------
TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM			       SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX			       OFFLINE

/u01/app/oracle/oradata/PROD/users01.dbf
USERS			       ONLINE


FILE_NAME
-------
TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1		       ONLINE
SQL> alter tablespace sysaux online;

Tablespace altered.

SQL> select file_name,tablespace_name,online_status from dba_data_files;

FILE_NAME
---------
TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM			       SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX			       ONLINE

/u01/app/oracle/oradata/PROD/users01.dbf
USERS			       ONLINE


FILE_NAME
---------
TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1		       ONLINE
SQL> alter tablespace undotbs1 offline;
alter tablespace undotbs1 offline
*
ERROR at line 1:
ORA-30042: Cannot offline the undo tablespace

SQL> alter tablespace system offline;  
alter tablespace system offline
*
ERROR at line 1:
ORA-01541: system tablespace cannot be brought offline; shut down if necessary


SQL> alter tablespace temp offline;
alter tablespace temp offline
*
ERROR at line 1:
ORA-03217: invalid option for alter of TEMPORARY TABLESPACE
SQL> alter tablespace users offline;

Tablespace altered.

SQL> select file_name,tablespace_name,online_status from dba_data_files;

FILE_NAME
-----------------
TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM			       SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX			       ONLINE

/u01/app/oracle/oradata/PROD/users01.dbf
USERS			       OFFLINE


FILE_NAME
------------
TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1		       ONLINE


SQL> alter tablespace users online;

Tablespace altered.








