# Defination
* An Audit Trail is a record/log that stores the history of user activities in the Oracle Database.
It keeps track of who did what, when, on which object, and whether the action was successful or failed.

# Function of Audit Trail

* Tracking User Activities
> Which user performed which action.
* Security Monitoring
> To detect unauthorized or suspicious access.
* Accountability
> Helps identify which user changed or accessed critical data.
* Compliance / Policy Requirements
> Many organizations must maintain audit logs for legal and security standards.
* Troubleshooting and Investigation
> If something goes wrong, you can trace the source.


# Information Stored in Audit Trail


* User Name -- Which user performed the action
* Timestamp -- Date and time of the action
* Action Type -- SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, etc.
* Object Name -- Which table/view was accessed or modified
* Schema Name -- Owner of the object
* Execution Result -- Success or failure
* SQL Text -- The actual query executed
* Session ID -- Unique session number
* IP / Host / Terminal -- System from where the action was performed


# Why Audit Trail is Important


* Security 
>  Detect unauthorized access or misuse
* Accountability 
> Helps prove who performed a change
* Data Protection 
> Prevents data tampering without trace
* Compliance 
> Required by ISO, PCI-DSS, Banking & Government
* Forensics 
> Useful during investigations and data recovery

# Audit file destination


<pre>SQL> show parameter audit_file_dest;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
audit_file_dest 		     string	 /u01/app/oracle/admin/prod/adu
						 mp
SQL> show parameter audit_trail;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
audit_trail			     string	 DB
SQL></pre>

# How to configure audit on a table 

> TAB - 1 

<pre>SQL> alter system set audit_trail=DB ,EXTENDED scope=spfile;

System altered.

SQL> show parameter audit_trail;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
audit_trail			     string	 DB
SQL> shutdown immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  973078528 bytes
Database Buffers	  553648128 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter audit_trail;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
audit_trail			     string	 DB, EXTENDED
</pre>

<pre>SQL> conn scott/oracle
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
EMP_30_OCT_25_1_35														 TABLE

6 rows selected.

SQL> conn / as sysdba
Connected.
SQL> audit table;

Audit succeeded.

SQL> audit select,update,insert,delete on scott.emp by access;

Audit succeeded.

SQL> create user sha_10 identified by oracle;

User created.

SQL> grant create session to sha_10;

Grant succeeded.

SQL> grant select,update,insert,delete on scott.emp to sha_10;

Grant succeeded.

SQL> select OS_USERNAME,USERNAME,TIMESTAMP,SESSIONID,SQL_TEXT from dba_audit_trail;

OS_USERNAME	     USERNAME		  TIMESTAMP  SESSIONID SQL_TEXT
-------------------- -------------------- --------- ---------- --------------------------------------------------
oracle		     SHA_10		  30-OCT-25	380016 select * from scott.emp
oracle		     SHA_10		  30-OCT-25	380016 update scott.emp set ename='SMITH1' where empno=73
							       69

oracle		     SHA_10		  30-OCT-25	380016 insert into scott.emp(empno,ename,sal) values(8000
							       ,'MEHTA',4000)

oracle		     SHA_10		  30-OCT-25	380016 select * from scott.emp
oracle		     SHA_10		  30-OCT-25	380016 select * from scott.emp
oracle		     SHA_10		  30-OCT-25	380016 delete from scott.emp where empno=8000
oracle		     SHA_11		  30-OCT-25	380017 select * from scott.emp
oracle		     SHA_11		  30-OCT-25	380018 select * from scott.emp

8 rows selected.

SQL> select OS_USERNAME,USERNAME,TIMESTAMP,SESSIONID,SQL_TEXT from dba_audit_trail;

OS_USERNAME	     USERNAME		  TIMESTAMP  SESSIONID SQL_TEXT
-------------------- -------------------- --------- ---------- --------------------------------------------------
oracle		     SHA_10		  30-OCT-25	380016 select * from scott.emp
oracle		     SHA_10		  30-OCT-25	380016 update scott.emp set ename='SMITH1' where empno=73
							       69

oracle		     SHA_10		  30-OCT-25	380016 insert into scott.emp(empno,ename,sal) values(8000
							       ,'MEHTA',4000)

oracle		     SHA_10		  30-OCT-25	380016 select * from scott.emp
oracle		     SHA_10		  30-OCT-25	380016 select * from scott.emp
oracle		     SHA_10		  30-OCT-25	380016 delete from scott.emp where empno=8000
oracle		     SHA_11		  30-OCT-25	380017 select * from scott.emp
oracle		     SHA_11		  30-OCT-25	380018 select * from scott.emp
oracle		     SHA_10		  30-OCT-25	380016 update scott.emp set ename='SMITH2'where empno=736
							       9


9 rows selected.

SQL> select OS_USERNAME,USERNAME,TIMESTAMP,SESSIONID,SQL_TEXT from dba_audit_trail where username='SHA_11';

OS_USERNAME	     USERNAME		  TIMESTAMP  SESSIONID SQL_TEXT
-------------------- -------------------- --------- ---------- --------------------------------------------------
oracle		     SHA_11		  30-OCT-25	380017 select * from scott.emp
oracle		     SHA_11		  30-OCT-25	380018 select * from scott.emp</pre>

> TAB - 2 

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus sha_10/oracle 

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 30 20:06:24 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> set lin 200 pages 200
SQL> select * from scott.emp
  2  ;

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

SQL> update scott.emp set ename='SMITH1' where empno=7369;

1 row updated.

SQL> commit
  2  ;

Commit complete.

SQL> insert into scott.emp(empno,ename,sal) values(8000,'MEHTA',4000);

1 row created.

SQL> COMMIT;

Commit complete.

SQL> select * from scott.emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1     CLERK	      7902 17-DEC-80	   2000 		   20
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
      8000 MEHTA					   4000

15 rows selected.

SQL> delete from scott.emp where empno=8000;

1 row deleted.

SQL> commit;

Commit complete.

SQL> update scott.emp set ename='SMITH2'where empno=7369;

1 row updated.

SQL> commit;

Commit complete.

SQL></pre>

> TAB - 3 

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus sha_11/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 30 20:26:52 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Thu Oct 30 2025 20:21:19 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> set lin 200 pages 200
SQL> select * from scott.emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1     CLERK	      7902 17-DEC-80	   2000 		   20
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

SQL></pre>









