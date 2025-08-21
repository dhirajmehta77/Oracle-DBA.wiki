# Valid Object

> An object is Valid when it is compiled successfully and can be used without errors.
> Compiled and ready to use.

#  Invalid Object

> An object becomes Invalid when it is in an error state or when its dependent objects are changed, dropped, or modified.
> Exists in DB but cannot be executed until recompiled.


# How to check if an object is valid or invalid

SQL> select count(*) from dba_tablespaces;

  COUNT(*)

	 8

SQL> select count(*)from dba_objects;    

  COUNT(*)

     72511

SQL> grant create view to scott;

Grant succeeded.

SQL> desc dba_views;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 OWNER					   NOT NULL VARCHAR2(128)
 VIEW_NAME				   NOT NULL VARCHAR2(128)
 TEXT_LENGTH					    NUMBER
 TEXT						    LONG
 TEXT_VC					    VARCHAR2(4000)
 TYPE_TEXT_LENGTH				    NUMBER
 TYPE_TEXT					    VARCHAR2(4000)
 OID_TEXT_LENGTH				    NUMBER
 OID_TEXT					    VARCHAR2(4000)
 VIEW_TYPE_OWNER				    VARCHAR2(128)
 VIEW_TYPE					    VARCHAR2(128)
 SUPERVIEW_NAME 				    VARCHAR2(128)
 EDITIONING_VIEW				    VARCHAR2(1)
 READ_ONLY					    VARCHAR2(1)
 CONTAINER_DATA 				    VARCHAR2(1)
 BEQUEATH					    VARCHAR2(12)
 ORIGIN_CON_ID					    NUMBER
 DEFAULT_COLLATION				    VARCHAR2(100)
 CONTAINERS_DEFAULT				    VARCHAR2(3)
 CONTAINER_MAP					    VARCHAR2(3)
 EXTENDED_DATA_LINK				    VARCHAR2(3)
 EXTENDED_DATA_LINK_MAP 			    VARCHAR2(3)
 HAS_SENSITIVE_COLUMN				    VARCHAR2(3)
 ADMIT_NULL					    VARCHAR2(3)
 PDB_LOCAL_ONLY 				    VARCHAR2(3)

SQL>  col owner for a20
SQL>  col view_name for a20
SQL>  select owner,view_name,text from dba_views where view_name='EMP_D';

OWNER		     VIEW_NAME
-------------------- --------------------
TEXT
--------------------------------------------------------------------------------
SCOTT		     EMP_D
select empno,ename,sal from emp

SQL> set lin 200 pages 200
SQL> /

OWNER		     VIEW_NAME		  TEXT
-------------------- -------------------- --------------------------------------------------------------------------------
SCOTT		     EMP_D		  select empno,ename,sal from emp


SQL> desc dba_objects;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OWNER															    VARCHAR2(128)
 OBJECT_NAME														    VARCHAR2(128)
 SUBOBJECT_NAME 													    VARCHAR2(128)
 OBJECT_ID														    NUMBER
 DATA_OBJECT_ID 													    NUMBER
 OBJECT_TYPE														    VARCHAR2(23)
 CREATED														    DATE
 LAST_DDL_TIME														    DATE
 TIMESTAMP														    VARCHAR2(19)
 STATUS 														    VARCHAR2(7)
 TEMPORARY														    VARCHAR2(1)
 GENERATED														    VARCHAR2(1)
 SECONDARY														    VARCHAR2(1)
 NAMESPACE														    NUMBER
 EDITION_NAME														    VARCHAR2(128)
 SHARING														    VARCHAR2(18)
 EDITIONABLE														    VARCHAR2(1)
 ORACLE_MAINTAINED													    VARCHAR2(1)
 APPLICATION														    VARCHAR2(1)
 DEFAULT_COLLATION													    VARCHAR2(100)
 DUPLICATED														    VARCHAR2(1)
 SHARDED														    VARCHAR2(1)
 CREATED_APPID														    NUMBER
 CREATED_VSNID														    NUMBER
 MODIFIED_APPID 													    NUMBER
 MODIFIED_VSNID 													    NUMBER


SQL> col object_name for a20
SQL>  select owner,object_name,status from dba_objects where object_name='EMP_D';

OWNER		     OBJECT_NAME	  STATUS
-------------------- -------------------- -------
SCOTT		     EMP_D		  VALID

SQL> /

OWNER		     OBJECT_NAME	  STATUS
-------------------- -------------------- -------
SCOTT		     EMP_D		  INVALID


SQL> @?/rdbms/admin/utlrp.sql

Session altered.


TIMESTAMP
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
COMP_TIMESTAMP UTLRP_BGN	      2025-08-21 18:31:44

DOC>   The following PL/SQL block invokes UTL_RECOMP to recompile invalid
DOC>   objects in the database. Recompilation time is proportional to the
DOC>   number of invalid objects in the database, so this command may take
DOC>   a long time to execute on a database with a large number of invalid
DOC>   objects.
DOC>
DOC>   Use the following queries to track recompilation progress:
DOC>
DOC>   1. Query returning the number of invalid objects remaining. This
DOC>	  number should decrease with time.
DOC>	     SELECT COUNT(*) FROM obj$ WHERE status IN (4, 5, 6);
DOC>
DOC>   2. Query returning the number of objects compiled so far. This number
DOC>	  should increase with time.
DOC>	     SELECT COUNT(*) FROM UTL_RECOMP_COMPILED;
DOC>
DOC>   This script automatically chooses serial or parallel recompilation
DOC>   based on the number of CPUs available (parameter cpu_count) multiplied
DOC>   by the number of threads per CPU (parameter parallel_threads_per_cpu).
DOC>   On RAC, this number is added across all RAC nodes.
DOC>
DOC>   UTL_RECOMP uses DBMS_SCHEDULER to create jobs for parallel
DOC>   recompilation. Jobs are created without instance affinity so that they
DOC>   can migrate across RAC nodes. Use the following queries to verify
DOC>   whether UTL_RECOMP jobs are being created and run correctly:
DOC>
DOC>   1. Query showing jobs created by UTL_RECOMP
DOC>	     SELECT job_name FROM dba_scheduler_jobs
DOC>		WHERE job_name like 'UTL_RECOMP_SLAVE_%';
DOC>
DOC>   2. Query showing UTL_RECOMP jobs that are running
DOC>	     SELECT job_name FROM dba_scheduler_running_jobs
DOC>		WHERE job_name like 'UTL_RECOMP_SLAVE_%';
DOC>#

PL/SQL procedure successfully completed.


TIMESTAMP
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
COMP_TIMESTAMP UTLRP_END	      2025-08-21 18:31:46

DOC> The following query reports the number of invalid objects.
DOC>
DOC> If the number is higher than expected, please examine the error
DOC> messages reported with each object (using SHOW ERRORS) to see if they
DOC> point to system misconfiguration or resource constraints that must be
DOC> fixed before attempting to recompile these objects.
DOC>#

OBJECTS WITH ERRORS
-------------------
		  0

DOC> The following query reports the number of exceptions caught during
DOC> recompilation. If this number is non-zero, please query the error
DOC> messages in the table UTL_RECOMP_ERRORS to see if any of these errors
DOC> are due to misconfiguration or resource constraints that must be
DOC> fixed before objects can compile successfully.
DOC> Note: Typical compilation errors (due to coding errors) are not
DOC>	   logged into this table: they go into DBA_ERRORS instead.
DOC>#

ERRORS DURING RECOMPILATION
---------------------------
			  0


Function created.


PL/SQL procedure successfully completed.


Function dropped.


PL/SQL procedure successfully completed.


SQL> select owner,object_name,status from dba_objects where object_name='EMP_D';

OWNER		     OBJECT_NAME	  STATUS
-------------------- -------------------- -------
SCOTT		     EMP_D		  VALID

SQL> 








       ||||| TAB 2 |||||

SQL> show user
USER is "SCOTT"
SQL> set line 200 pages 200
SQL> /

     EMPNO ENAME			  JOB		   MGR HIREDATE 	SAL	  COMM	   DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH			  CLERK 	  7902 17-DEC-80       1200		       20
      7499 ALLEN			  SALESMAN	  7698 20-FEB-81       1600	   300	       30
      7521 WARD 			  SALESMAN	  7698 22-FEB-81       1250	   500	       30
      7566 JONES			  MANAGER	  7839 02-APR-81       2975		       20
      7654 MARTIN			  SALESMAN	  7698 28-SEP-81       1250	  1400	       30
      7698 BLAKE			  MANAGER	  7839 01-MAY-81       2850		       30
      7782 CLARK			  MANAGER	  7839 09-JUN-81       2450		       10
      7788 SCOTT			  ANALYST	  7566 19-APR-87       3000		       20
      7839 KING 			  PRESIDENT	       17-NOV-81       5000		       10
      7844 TURNER			  SALESMAN	  7698 08-SEP-81       1500	     0	       30
      7876 ADAMS			  CLERK 	  7788 23-MAY-87       1100		       20
      7900 JAMES			  CLERK 	  7698 03-DEC-81	950		       30
      7902 FORD 			  ANALYST	  7566 03-DEC-81       3000		       20
      7934 MILLER			  CLERK 	  7782 23-JAN-82       1300		       10

14 rows selected.


SQL> create view emp_d as select empno,ename,sal from emp;

View created.

SQL> select * from emp_d;

     EMPNO ENAME				 SAL
---------- ------------------------------ ----------
      7369 SMITH				1200
      7499 ALLEN				1600
      7521 WARD 				1250
      7566 JONES				2975
      7654 MARTIN				1250
      7698 BLAKE				2850
      7782 CLARK				2450
      7788 SCOTT				3000
      7839 KING 				5000
      7844 TURNER				1500
      7876 ADAMS				1100
      7900 JAMES				 950
      7902 FORD 				3000
      7934 MILLER				1300

14 rows selected.

SQL> update emp_d set sal=1800 where empno=7369;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from emp;

     EMPNO ENAME			  JOB		   MGR HIREDATE 	SAL	  COMM	   DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH			  CLERK 	  7902 17-DEC-80       1800		       20
      7499 ALLEN			  SALESMAN	  7698 20-FEB-81       1600	   300	       30
      7521 WARD 			  SALESMAN	  7698 22-FEB-81       1250	   500	       30
      7566 JONES			  MANAGER	  7839 02-APR-81       2975		       20
      7654 MARTIN			  SALESMAN	  7698 28-SEP-81       1250	  1400	       30
      7698 BLAKE			  MANAGER	  7839 01-MAY-81       2850		       30
      7782 CLARK			  MANAGER	  7839 09-JUN-81       2450		       10
      7788 SCOTT			  ANALYST	  7566 19-APR-87       3000		       20
      7839 KING 			  PRESIDENT	       17-NOV-81       5000		       10
      7844 TURNER			  SALESMAN	  7698 08-SEP-81       1500	     0	       30
      7876 ADAMS			  CLERK 	  7788 23-MAY-87       1100		       20
      7900 JAMES			  CLERK 	  7698 03-DEC-81	950		       30
      7902 FORD 			  ANALYST	  7566 03-DEC-81       3000		       20
      7934 MILLER			  CLERK 	  7782 23-JAN-82       1300		       10

14 rows selected.

SQL> desc emp;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO														   NOT NULL NUMBER(4)
 ENAME															    VARCHAR2(30)
 JOB															    VARCHAR2(9)
 MGR															    NUMBER(4)
 HIREDATE														    DATE
 SAL															    NUMBER(7,2)
 COMM															    NUMBER(7,2)
 DEPTNO 														    NUMBER(2)

SQL> alter table emp modify ename varchar2(40);

Table altered.

SQL> 


# How to fix (make valid) invalid objects

run this command 
SQL> @?/rdbms/admin/utlrp.sql

