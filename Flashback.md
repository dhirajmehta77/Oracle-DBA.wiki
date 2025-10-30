# Defination 

* Flashback in Oracle is a powerful recovery feature that allows you to restore data to a previous state without using traditional backup and restore methods.
> It is mainly used to recover from human errors (like accidental DELETE, UPDATE, or DROP).

# Types of flashback

1. Table level flashback

* Flashback Table is an Oracle feature that allows you to restore a table to a previous point in time without restoring the whole database or using backups.
* It is mainly used when:
> Someone accidentally deletes data (DELETE)
> Someone updates wrong values (UPDATE)
> A table needs to be rolled back to an earlier state


2. Database level flashback 

* Flashback Database allows you to rewind the entire database back to a previous point in time or to a previous SCN (System Change Number) — without restoring backups.
* It is used when large or critical mistakes happen, such as:
> Wrong script executed on multiple tables
> Incorrect bulk update/delete across database
> Application error corrupting data


3. Transaction level flashback
* Transaction Level Flashback is used to identify and reverse the changes done by a specific transaction in the database.


# How to restore data through table level flashback

* first off all we check the flashback status is it on/off
> if off----
* then shutdown the database 
* start the database in mount mode 
* turn on flashback 
* then open the database

<pre>SQL> desc v$database
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 DBID						    NUMBER
 NAME						    VARCHAR2(9)
 CREATED					    DATE
 RESETLOGS_CHANGE#				    NUMBER
 RESETLOGS_TIME 				    DATE
 PRIOR_RESETLOGS_CHANGE#			    NUMBER
 PRIOR_RESETLOGS_TIME				    DATE
 LOG_MODE					    VARCHAR2(12)
 CHECKPOINT_CHANGE#				    NUMBER
 ARCHIVE_CHANGE#				    NUMBER
 CONTROLFILE_TYPE				    VARCHAR2(7)
 CONTROLFILE_CREATED				    DATE
 CONTROLFILE_SEQUENCE#				    NUMBER
 CONTROLFILE_CHANGE#				    NUMBER
 CONTROLFILE_TIME				    DATE
 OPEN_RESETLOGS 				    VARCHAR2(11)
 VERSION_TIME					    DATE
 OPEN_MODE					    VARCHAR2(20)
 PROTECTION_MODE				    VARCHAR2(20)
 PROTECTION_LEVEL				    VARCHAR2(20)
 REMOTE_ARCHIVE 				    VARCHAR2(8)
 ACTIVATION#					    NUMBER
 SWITCHOVER#					    NUMBER
 DATABASE_ROLE					    VARCHAR2(16)
 ARCHIVELOG_CHANGE#				    NUMBER
 ARCHIVELOG_COMPRESSION 			    VARCHAR2(8)
 SWITCHOVER_STATUS				    VARCHAR2(20)
 DATAGUARD_BROKER				    VARCHAR2(8)
 GUARD_STATUS					    VARCHAR2(7)
 SUPPLEMENTAL_LOG_DATA_MIN			    VARCHAR2(8)
 SUPPLEMENTAL_LOG_DATA_PK			    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_UI			    VARCHAR2(3)
 FORCE_LOGGING					    VARCHAR2(39)
 PLATFORM_ID					    NUMBER
 PLATFORM_NAME					    VARCHAR2(101)
 RECOVERY_TARGET_INCARNATION#			    NUMBER
 LAST_OPEN_INCARNATION# 			    NUMBER
 CURRENT_SCN					    NUMBER
 FLASHBACK_ON					    VARCHAR2(18)
 SUPPLEMENTAL_LOG_DATA_FK			    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_ALL			    VARCHAR2(3)
 DB_UNIQUE_NAME 				    VARCHAR2(30)
 STANDBY_BECAME_PRIMARY_SCN			    NUMBER
 FS_FAILOVER_MODE				    VARCHAR2(19)
 FS_FAILOVER_STATUS				    VARCHAR2(22)
 FS_FAILOVER_CURRENT_TARGET			    VARCHAR2(30)
 FS_FAILOVER_THRESHOLD				    NUMBER
 FS_FAILOVER_OBSERVER_PRESENT			    VARCHAR2(7)
 FS_FAILOVER_OBSERVER_HOST			    VARCHAR2(512)
 CONTROLFILE_CONVERTED				    VARCHAR2(3)
 PRIMARY_DB_UNIQUE_NAME 			    VARCHAR2(30)
 SUPPLEMENTAL_LOG_DATA_PL			    VARCHAR2(3)
 MIN_REQUIRED_CAPTURE_CHANGE#			    NUMBER
 CDB						    VARCHAR2(3)
 CON_ID 					    NUMBER
 PENDING_ROLE_CHANGE_TASKS			    VARCHAR2(512)
 CON_DBID					    NUMBER
 FORCE_FULL_DB_CACHING				    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_SR			    VARCHAR2(3)

SQL> select name,FLASHBACK_ON from v$database;

NAME	  FLASHBACK_ON
--------- ------------------
PROD	  NO

SQL> show parameter reco;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
db_recovery_file_dest		     string	 /u01/app/oracle/fast_recovery_
						 area
db_recovery_file_dest_size	     big integer 8256M
db_unrecoverable_scn_tracking	     boolean	 TRUE
recovery_parallelism		     integer	 0
remote_recovery_file_dest	     string

SQL> shutdown immediate;
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount;
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  973078528 bytes
Database Buffers	  553648128 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> alter database flashback on;

Database altered.

SQL> alter database open;

Database altered.

SQL> select name,FLASHBACK_ON from v$database;

NAME	  FLASHBACK_ON
--------- ------------------
PROD	  YES


[oracle@localhost ~]$ cd /u01/app/oracle/fast_recovery_area
[oracle@localhost fast_recovery_area]$ ll
total 4
drwxr-x---. 7 oracle oracle 4096 Sep 22 16:35 PROD
drwxr-x---. 4 oracle oracle   62 Sep 20 14:21 TEST
[oracle@localhost fast_recovery_area]$ cd PROD
[oracle@localhost PROD]$ ll
total 10356
drwxr-x---. 12 oracle oracle     4096 Oct 30 12:02 archivelog
drwxrwx---.  3 oracle oracle       24 Oct 18 16:22 autobackup
drwxrwx---.  3 oracle oracle       24 Oct 18 16:22 backupset
-rw-r-----.  1 oracle oracle 10600448 Oct 30 12:07 control02.ctl
drwxr-x---.  2 oracle oracle       33 Sep 20 09:25 controlfile
drwxr-x---.  2 oracle oracle       93 Sep 20 09:25 onlinelog
[oracle@localhost PROD]$ ll
total 10356
drwxr-x---. 12 oracle oracle     4096 Oct 30 12:02 archivelog
drwxrwx---.  3 oracle oracle       24 Oct 18 16:22 autobackup
drwxrwx---.  3 oracle oracle       24 Oct 18 16:22 backupset
-rw-r-----.  1 oracle oracle 10600448 Oct 30 12:12 control02.ctl
drwxr-x---.  2 oracle oracle       33 Sep 20 09:25 controlfile
drwxrwx---.  2 oracle oracle       60 Oct 30 12:11 flashback
drwxr-x---.  2 oracle oracle       93 Sep 20 09:25 onlinelog
<pre/>


<pre>
SQL> conn scott/oracle
Connected.
SQL> set lin 200 pages 200
SQL> select * from tab;

TNAME																 TABTYPE	CLUSTERID
-------------------------------------------------------------------------------------------------------------------------------- ------------- ----------
BONUS																 TABLE
DEPT																 TABLE
EMP																 TABLE
SALGRADE															 TABLE
T1																 TABLE

SQL> col tname for a20 
SQL> /

TNAME		     TABTYPE	    CLUSTERID
-------------------- ------------- ----------
BONUS		     TABLE
DEPT		     TABLE
EMP		     TABLE
SALGRADE	     TABLE
T1		     TABLE

SQL> select * from t1;

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    1000
	 2 B		    2000
	 3 C		    3000
	 4 D		    4000
	 5 E		    5000

SQL> drop table t1;  

Table dropped.

SQL> select * from t1;
select * from t1
              *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> desc t1;
ERROR:
ORA-04043: object t1 does not exist





SQL> show recyclebin;
ORIGINAL NAME	 RECYCLEBIN NAME		OBJECT TYPE  DROP TIME
---------------- ------------------------------ ------------ -------------------
T1		 BIN$Qludn6ajEv/gZQAAAAAAAQ==$0 TABLE	     2025-10-30:12:16:59




SQL> flashback table"BIN$Qludn6ajEv/gZQAAAAAAAQ==$0" to before drop;

Flashback complete.

SQL> select * from t1;

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    1000
	 2 B		    2000
	 3 C		    3000
	 4 D		    4000
	 5 E		    5000
<pre/>




# How to restore data through databse level flashback

* first off all check the current SCN 
* then create a restore point 

<pre>
SQL> show user
USER is "SCOTT"
SQL> conn / as sysdba
Connected.
SQL> select current_scn from v$database;

CURRENT_SCN
-----------
    8928449


SQL> select count(*) from dba_users;

  COUNT(*)
----------
	42

SQL> create restore point thu_8928449;

Restore point created.

SQL> create user intel identified by oracle;

User created.

SQL> select count(*) from dba_users;

  COUNT(*)
----------
	43

SQL> shutdown immediate;
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount;
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  973078528 bytes
Database Buffers	  553648128 bytes
Redo Buffers		    7876608 bytes
Database mounted.




SQL> desc v$restore_point;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 SCN															    NUMBER
 DATABASE_INCARNATION#													    NUMBER
 GUARANTEE_FLASHBACK_DATABASE												    VARCHAR2(3)
 STORAGE_SIZE														    NUMBER
 TIME															    TIMESTAMP(9)
 RESTORE_POINT_TIME													    TIMESTAMP(9)
 PRESERVED														    VARCHAR2(3)
 NAME															    VARCHAR2(128)
 PDB_RESTORE_POINT													    VARCHAR2(3)
 CLEAN_PDB_RESTORE_POINT												    VARCHAR2(3)
 PDB_INCARNATION#													    NUMBER
 REPLICATED														    VARCHAR2(3)
 CON_ID 														    NUMBER

SQL> select name,scn from v$restore_point;

NAME			    SCN
-------------------- ----------
THU_8928449		8928490





SQL> flashback database to restore point THU_8928449;

Flashback complete.

SQL> alter database open resetlogs;

Database altered.

SQL> select count(*) from dba_users;

  COUNT(*)
----------
	42
> we lost user intel that i have created after creating the restore point 
<pre/>



# How to restore data through transaction level flashback

<pre>
SQL> conn scott/oracle
Connected.
SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> select current_timestamp from dual;

CURRENT_TIMESTAMP
---------------------------------------------------------------------------
30-OCT-25 01.33.25.160033 PM +05:30

SQL> update emp set sal=2000;

14 rows updated.

SQL> commit;

Commit complete.

SQL> select current_timestamp from dual;

CURRENT_TIMESTAMP
---------------------------------------------------------------------------
30-OCT-25 01.35.55.280982 PM +05:30

SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	   2000 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   2000        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   2000        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2000 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   2000       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2000 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2000 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   2000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   2000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   2000 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   2000 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	   2000 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   2000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   2000 		   10

14 rows selected.

SQL> select * from emp as of timestamp to_timestamp('30-OCT-25 01.35.55','DD-MON-YY HH24:MI:SS');

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	   2000 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   2000        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   2000        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2000 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   2000       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2000 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2000 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   2000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   2000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   2000 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   2000 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	   2000 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   2000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   2000 		   10

14 rows selected.

SQL> create table emp_30_oct_25_1_35 as select * from emp as of timestamp to_timestamp('30-OCT-25 01.35.55','DD-MON-YY HH24:MI:SS');

Table created.

SQL>  select * from emp_30_oct_25_1_35;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.
<pre/>





