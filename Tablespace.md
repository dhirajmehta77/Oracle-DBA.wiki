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

 <pre>***SQL> select ts#,name,bigfile from v$tablespace;

       TS# NAME 			  BIG
---------- ------------------------------ ---
	 1 SYSAUX			  NO
	 0 SYSTEM			  NO
	 2 UNDOTBS1			  NO
	 4 USERS			  NO
	 3 TEMP 			  NO

SQL> select name from v$tablespace;

NAME

SYSAUX
SYSTEM
UNDOTBS1
USERS
TEMP
SQL> alter tablespace sysaux offline;

Tablespace altered.

SQL> select file_name,tablespace_name,online_status from dba_data_files;

FILE_NAME

TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM			       SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX			       OFFLINE

/u01/app/oracle/oradata/PROD/users01.dbf
USERS			       ONLINE


FILE_NAME

TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1		       ONLINE
SQL> alter tablespace sysaux online;

Tablespace altered.

SQL> select file_name,tablespace_name,online_status from dba_data_files;

FILE_NAME

TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM			       SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX			       ONLINE

/u01/app/oracle/oradata/PROD/users01.dbf
USERS			       ONLINE


FILE_NAME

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

TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM			       SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf
SYSAUX			       ONLINE

/u01/app/oracle/oradata/PROD/users01.dbf
USERS			       OFFLINE


FILE_NAME

TABLESPACE_NAME 	       ONLINE_
------------------------------ -------
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1		       ONLINE


SQL> alter tablespace users online;

Tablespace altered.***</pre>


# How to create Tablespace/Datafile

<pre>***SQL> create tablespace zudio datafile '/u01/app/oracle/oradata/PROD/zudio01.dbf' size 100M;
	   
 create tablespace zudio datafile '/u01/app/oracle/oradata/PROD/zudio01.dbf' size 100M;


Tablespace created.


SQL> col file_name for a20
SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB" from dba_data_files;


   FILE_ID FILE_NAME		TABLESPACE_NAME 	       Size in MB
---------- -------------------- ------------------------------ ----------
	 1 /u01/app/oracle/orad SYSTEM				      910
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX				      610
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1			      340
	   ata/PROD/undotbs01.d
	   bf

	 7 /u01/app/oracle/orad USERS					5
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad MOON				       10
	   ata/PROD/moon01.dbf

	 2 /u01/app/oracle/orad SUN				       10
	   ata/PROD/moon001.dbf

	 8 /u01/app/oracle/orad DANAV				       10
	   ata/PROD/danav01.dbf

	 9 /u01/app/oracle/orad ZUDIO				      100
	   ata/PROD/zudio01.dbf


8 rows selected.

SQL> 


SQL> alter database datafile '/u01/app/oracle/oradata/PROD/zudio01.dbf' resize 200M;

Database altered.

SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB" from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME 	       Size in MB
---------- -------------------- ------------------------------ ----------
	 1 /u01/app/oracle/orad SYSTEM				      910
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX				      610
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1			      340
	   ata/PROD/undotbs01.d
	   bf

	 7 /u01/app/oracle/orad USERS					5
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad MOON				       10
	   ata/PROD/moon01.dbf

	 2 /u01/app/oracle/orad SUN				       10
	   ata/PROD/moon001.dbf

	 8 /u01/app/oracle/orad DANAV				       10
	   ata/PROD/danav01.dbf

	 9 /u01/app/oracle/orad ZUDIO				      200
	   ata/PROD/zudio01.dbf


8 rows selected.

SQL> 

SQL> alter tablespace zudio add datafile '/u01/app/oracle/oradata/PROD/zudio02.dbf' size 20m autoextend on maxsize 100M;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB" from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME 	       Size in MB
---------- -------------------- ------------------------------ ----------
	 1 /u01/app/oracle/orad SYSTEM				      910
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX				      610
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1			      340
	   ata/PROD/undotbs01.d
	   bf

	 7 /u01/app/oracle/orad USERS					5
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad MOON				       10
	   ata/PROD/moon01.dbf

	 2 /u01/app/oracle/orad SUN				       10
	   ata/PROD/moon001.dbf

	 8 /u01/app/oracle/orad DANAV				       10
	   ata/PROD/danav01.dbf

	 9 /u01/app/oracle/orad ZUDIO				      200
	   ata/PROD/zudio01.dbf

	10 /u01/app/oracle/orad ZUDIO				       20
	   ata/PROD/zudio02.dbf


9 rows selected.

SQL> 
SQL> alter tablespace zudio add datafile '/u01/app/oracle/oradata/PROD/zudio03.dbf' size 20M autoextend on next 10M maxsize 200M;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB" from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME 	       Size in MB
---------- -------------------- ------------------------------ ----------
	 1 /u01/app/oracle/orad SYSTEM				      910
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX				      610
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1			      340
	   ata/PROD/undotbs01.d
	   bf

	 7 /u01/app/oracle/orad USERS					5
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad MOON				       10
	   ata/PROD/moon01.dbf

	 2 /u01/app/oracle/orad SUN				       10
	   ata/PROD/moon001.dbf

	 8 /u01/app/oracle/orad DANAV				       10
	   ata/PROD/danav01.dbf

	 9 /u01/app/oracle/orad ZUDIO				      200
	   ata/PROD/zudio01.dbf

	10 /u01/app/oracle/orad ZUDIO				       20
	   ata/PROD/zudio02.dbf

	11 /u01/app/oracle/orad ZUDIO				       20
	   ata/PROD/zudio03.dbf


10 rows selected.

# Drop tablespace/datafiles

SQL> alter tablespace zudio drop datafile '/u01/app/oracle/oradata/PROD/zudio03.dbf';

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB" from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME 	       Size in MB
---------- -------------------- ------------------------------ ----------
	 1 /u01/app/oracle/orad SYSTEM				      910
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX				      610
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1			      340
	   ata/PROD/undotbs01.d
	   bf

	 7 /u01/app/oracle/orad USERS					5
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad MOON				       10
	   ata/PROD/moon01.dbf

	 2 /u01/app/oracle/orad SUN				       10
	   ata/PROD/moon001.dbf

	 8 /u01/app/oracle/orad DANAV				       10
	   ata/PROD/danav01.dbf

	 9 /u01/app/oracle/orad ZUDIO				      200
	   ata/PROD/zudio01.dbf

	10 /u01/app/oracle/orad ZUDIO				       20
	   ata/PROD/zudio02.dbf


9 rows selected.

SQL>***</pre>







