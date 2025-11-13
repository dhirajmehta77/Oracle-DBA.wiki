# How to create materialized view 

> TAB - 1 
<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus sys/oracle1 as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Nov 13 15:01:24 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> grant create materialized view to scott;

Grant succeeded.

SQL></pre>

> TAB - 2 

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus sys/oracle1 as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Nov 13 14:50:56 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> conn scott/oracle
Connected.
SQL> set lin 200 pages 200
SQL> select * from emp;
     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH2     CLERK	      7902 17-DEC-80	   2000 		   20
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

SQL> create materialized view emp_d as select * from emp;

Materialized view created.

SQL> select * from emp_d;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH2     CLERK	      7902 17-DEC-80	   2000 		   20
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

SQL> update emp set ename='SMITH1' where empno=7369;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from emp;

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

SQL> select * from emp_d;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH2     CLERK	      7902 17-DEC-80	   2000 		   20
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

SQL> create materialized view emp_d1 build immediate refresh force on commit enable query rewrite as select * from emp;

Materialized view created.
SQL> select * from emp_d1;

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
SQL> update emp set sal=800  where empno=7369;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1     CLERK	      7902 17-DEC-80	    800 		   20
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

SQL> select * from emp_d1;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1     CLERK	      7902 17-DEC-80	    800 		   20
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

14 rows selected.</pre>














