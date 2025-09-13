# Types of locks and how they occurs 🔒

<pre>***SQL> create user dto_1 identified by sha;

User created.

SQL> grant create session to dto_1;

Grant succeeded.

SQL> grant select,update on scott.emp to dto_1;

Grant succeeded.

SQL> create user dto_2 identified by sha;                           

User created.

SQL> grant create session to dto_2;

Grant succeeded.

SQL> grant select,update on scott.emp to dto_2;

Grant succeeded.
SQL> select SID,SERIAL#,USERNAME from v$session where username='DTO_1';
	71	33545
SQL> col username for a20 
SQL> /

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	71	33545 DTO_1
SQL>  select SID,SERIAL#,USERNAME from v$session where username='DTO_2';

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	65	63611 DTO_2

Enter user-name: scott
Enter password: 
Last Successful login time: Sat Aug 16 2025 14:47:19 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0
SQL> desc scott.emp
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO					   NOT NULL NUMBER(4)
 ENAME						    VARCHAR2(10)
 JOB						    VARCHAR2(9)
 MGR						    NUMBER(4)
 HIREDATE					    DATE
 SAL						    NUMBER(7,2)
 COMM						    NUMBER(7,2)
 DEPTNO 					    NUMBER(2)

SQL> alter table emp modify ename varchar2(30);
alter table emp modify ename varchar2(30)
            *
ERROR at line 1:
ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired***</pre>



       
          ||||||| TAB 2 |||||


     <pre>***SQL> show user 
USER is "DTO_1"
SQL> set lin 200 pages 200
SQL> select * from scott.emp
  2  ;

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

SQL> update scott.emp set ename='SMITH1' where empno=7369;

1 row updated.

SQL> commit
  2  ;

Commit complete.

SQL> select * from scott.t1;

	ID NAME  LOC
---------- ----- ----------
	10 A	 kol
	11 A	 kol

SQL> update scott.t1 set loc='kolkata' where id=11;

1 row updated.

SQL> update scott.t1 set name='HOH' where id=10;

1 row updated.

SQL> commit
  2  ;

Commit complete. 
SQL>***</pre>



          ||||||| TAB 3 |||||


 <pre>***[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlplus dto_2/sha

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Aug 16 15:25:00 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "DTO_2"
SQL> set lin 200 pages 200
SQL> select * from scott.emp;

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

SQL> update scott.emp set sal=1000 where empno=7369;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from scott.t1;

	ID NAME  LOC
---------- ----- ----------
	10 A	 kol
	11 A	 kol

SQL> update scott.t1 set name='AA' where id=10;

1 row updated.

SQL> update scott.t1 set loc='kol9000' where id=11;
update scott.t1 set loc='kol9000' where id=11
                    *
ERROR at line 1:
ORA-00060: deadlock detected while waiting for resource


SQL> commit
  2  ;

Commit complete.

SQL>***</pre>


# LATCH 🛡️

it as a very short-term lock that exists only for the duration of a small operation—measured in microseconds or milliseconds—just enough to ensure safe, consistent access to a memory area.
