# Defination

* SQL Loader is an import tool in Oracle that is used to load data from external files (like CSV, TXT, Excel converted to CSV) into Oracle database tables.

# Function of SQL Loader

* Reads data from a file
* Uses control file rules to understand the data format
* Inserts the data into a table (in bulk and very fast)

# Why it is important

* Bulk data loading 
>  It is one of the fastest ways to insert millions of rows
* Automation possible 
> You can schedule and run it automatically
* Useful in data migration 
> Helps to move data from files to DB easily
* Strong error handling 
> Incorrect records go to a reject file for review


# Control file command 
<pre>load data
infile'/u02/sqlloadr/Sheet.csv'
insert
into table tom 
fields terminated by ','
(Roll,name,course,loc)</pre>


# How to import external file record's data 

* first of all we have to create a table and the column of the table should be in the same like external file record's data formate like (roll, name, course, loc)
* if we won't give the same data type then data will me mismatched and oracle initiate a bad file and stored all mismatched data there.
* if we import data with condition and the data get mismatched then that mismatched data stored in discard file.it is automatically created by oracle.



> step - 1 
* login with root and create a directory 

<pre>[oracle@localhost u02]$ su root
Password: 
ABRT has detected 1 problem(s). For more info run: abrt-cli list --since 1760783322
[root@localhost u02]# mkdir -p /u02/sqlloadr</pre>


> step - 2 
* login with root and check shared folder where you that external file  

<pre>[oracle@localhost u02]$ su root
Password: 
[root@localhost u02]# cd /media/sf_software/
[root@localhost sf_software]# ll
total 2987997
drwxrwx---. 1 root vboxsf          0 Sep 22 16:39 autobackup
drwxrwx---. 1 root vboxsf          0 Sep 22 16:40 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  8 22:39 LINUX.X64_193000_db_home.zip
-rwxrwx---. 1 root vboxsf        276 Nov  3 20:05 Sheet.csv</pre>

> step - 3 
* copy that file in sqlloadr directory then give ownership and permission 

<pre>[root@localhost sf_software]# cp Sheet.csv /u02/sqlloadr
[root@localhost sf_software]# chown -R oracle:oinstall /u02
[root@localhost sf_software]# chmod -R 775 /u02</pre>


> step - 4 
* create a control file and put that command 

<pre>[oracle@localhost u02]$ cd sqlloadr
[oracle@localhost sqlloadr]$ ll
total 4
-rwxr-x---. 1 root root 276 Nov  3 20:14 Sheet.csv
[oracle@localhost sqlloadr]$ vi control01.ctl
[oracle@localhost sqlloadr]$ ll
total 8
-rw-rw-r--. 1 oracle oracle   112 Nov  3 20:29 control01.ctl
-rwxrwxr-x. 1 oracle oinstall 276 Nov  3 20:14 Sheet.csv</pre>

> step - 5 
* now start the machine and go to os prompt and run that control file

<pre>[oracle@localhost sqlloadr]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost sqlloadr]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Nov 3 20:17:48 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  973078528 bytes
Database Buffers	  553648128 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> conn scott/oracle
Connected.
SQL> create table tom (Roll number(2),Name varchar2(5),Course varchar2(5),Loc varchar2(5));

Table created.

SQL> desc tom;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 ROLL						    NUMBER(2)
 NAME						    VARCHAR2(5)
 COURSE 					    VARCHAR2(5)
 LOC						    VARCHAR2(5)

SQL> select * from tom;

no rows selected

SQL> !
[oracle@localhost sqlloadr]$ sqlldr scott/oracle

control = /u02/sqlloadr/control01.ctl

SQL*Loader: Release 19.0.0.0.0 - Production on Mon Nov 3 20:45:23 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Path used:      Conventional
Commit point reached - logical record count 21

Table TOM:
  21 Rows successfully loaded.

Check the log file:
  control01.log
for more information about the load.
[oracle@localhost sqlloadr]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Nov 3 20:49:17 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> conn scott/oracle
Connected.
SQL> set lin 200 pages 200
select * from tom;

      ROLL NAME  COURS LOC
---------- ----- ----- -----
		       
	 1 A	 BCA   KOL
	 2 B	 BCA   KOL
	 3 C	 BCA   KOL
	 4 D	 BCA   KOL
	 5 E	 BCA   KOL
	 6 A	 BCA   LOC
	 7 B	 BCA   KOL
	 8 C	 BCA   KOL
	 9 D	 BCA   KOL
	10 E	 BCA   KOL
	11 A	 BCA   KOL
	12 B	 BCA   LOC
	13 C	 BCA   KOL
	14 D	 BCA   KOL
	15 E	 BCA   KOL
	16 A	 BCA   KOL
	17 B	 BCA   KOL
	18 C	 BCA   LOC
	19 D	 BCA   KOL
	20 E	 BCA   KOL

21 rows selected.

SQL></pre>



