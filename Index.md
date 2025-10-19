# defination

index is a database objects that improves the performance of querries by allowing faster retrieval of rows from a table.

# why index is so important 
if is not available then the performance of the querrie will be slow coz it will scan the full table but if index is available then the performance of the querrie will be fast and it will give the faster output.

# types of index 

## B-tree Index (default index)
it is the common index that store the data into balanced tree structured(B-tree) and it is best for range searching and exact match querrie

> command

<pre>create index emp_index on employees(employee_id);</pre>


##  Bitmap index 
it use for coloumns with low cardinality(low distinct values) and it store data in the form of bits(1/0).
ex- gender,status,department_falg etc


> command

<pre>create bitmap index emp_gender_idx on employees(gender);</pre>

# How to create index on a table

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 19 07:15:29 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> desc dba_indexes;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 OWNER					   NOT NULL VARCHAR2(128)
 INDEX_NAME				   NOT NULL VARCHAR2(128)
 INDEX_TYPE					    VARCHAR2(27)
 TABLE_OWNER				   NOT NULL VARCHAR2(128)
 TABLE_NAME				   NOT NULL VARCHAR2(128)
 TABLE_TYPE					    VARCHAR2(11)
 UNIQUENESS					    VARCHAR2(9)
 COMPRESSION					    VARCHAR2(13)
 PREFIX_LENGTH					    NUMBER
 TABLESPACE_NAME				    VARCHAR2(30)
 INI_TRANS					    NUMBER
 MAX_TRANS					    NUMBER
 INITIAL_EXTENT 				    NUMBER
 NEXT_EXTENT					    NUMBER
 MIN_EXTENTS					    NUMBER
 MAX_EXTENTS					    NUMBER
 PCT_INCREASE					    NUMBER
 PCT_THRESHOLD					    NUMBER
 INCLUDE_COLUMN 				    NUMBER
 FREELISTS					    NUMBER
 FREELIST_GROUPS				    NUMBER
 PCT_FREE					    NUMBER
 LOGGING					    VARCHAR2(3)
 BLEVEL 					    NUMBER
 LEAF_BLOCKS					    NUMBER
 DISTINCT_KEYS					    NUMBER
 AVG_LEAF_BLOCKS_PER_KEY			    NUMBER
 AVG_DATA_BLOCKS_PER_KEY			    NUMBER
 CLUSTERING_FACTOR				    NUMBER
 STATUS 					    VARCHAR2(8)
 NUM_ROWS					    NUMBER
 SAMPLE_SIZE					    NUMBER
 LAST_ANALYZED					    DATE
 DEGREE 					    VARCHAR2(40)
 INSTANCES					    VARCHAR2(40)
 PARTITIONED					    VARCHAR2(3)
 TEMPORARY					    VARCHAR2(1)
 GENERATED					    VARCHAR2(1)
 SECONDARY					    VARCHAR2(1)
 BUFFER_POOL					    VARCHAR2(7)
 FLASH_CACHE					    VARCHAR2(7)
 CELL_FLASH_CACHE				    VARCHAR2(7)
 USER_STATS					    VARCHAR2(3)
 DURATION					    VARCHAR2(15)
 PCT_DIRECT_ACCESS				    NUMBER
 ITYP_OWNER					    VARCHAR2(128)
 ITYP_NAME					    VARCHAR2(128)
 PARAMETERS					    VARCHAR2(1000)
 GLOBAL_STATS					    VARCHAR2(3)
 DOMIDX_STATUS					    VARCHAR2(12)
 DOMIDX_OPSTATUS				    VARCHAR2(6)
 FUNCIDX_STATUS 				    VARCHAR2(8)
 JOIN_INDEX					    VARCHAR2(3)
 IOT_REDUNDANT_PKEY_ELIM			    VARCHAR2(3)
 DROPPED					    VARCHAR2(3)
 VISIBILITY					    VARCHAR2(9)
 DOMIDX_MANAGEMENT				    VARCHAR2(14)
 SEGMENT_CREATED				    VARCHAR2(3)
 ORPHANED_ENTRIES				    VARCHAR2(3)
 INDEXING					    VARCHAR2(7)
 AUTO						    VARCHAR2(3)
 CONSTRAINT_INDEX				    VARCHAR2(3)



SQL> col owner a20
SQL> col owner for a20
SQL> col index_name for a20
SQL> col table_name for a20
SQL> select OWNER,INDEX_NAME,TABLE_NAME from dba_indexes where owner='SCOTT';

OWNER		     INDEX_NAME 	  TABLE_NAME
-------------------- -------------------- --------------------
SCOTT		     PK_EMP		  EMP
SCOTT		     PK_DEPT		  DEPT



SQL> set autotrace on;
SQL> select * from scott.emp where ename='SMITH';

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800
	20



Execution Plan
----------------------------------------------------------
Plan hash value: 3956160932

--------------------------------------------------------------------------
| Id  | Operation	  | Name | Rows  | Bytes | Cost (%CPU)| Time	 |
--------------------------------------------------------------------------
|   0 | SELECT STATEMENT  |	 |     1 |    38 |     3   (0)| 00:00:01 |
|*  1 |  TABLE ACCESS FULL| EMP  |     1 |    38 |     3   (0)| 00:00:01 |
--------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   1 - filter("ENAME"='SMITH')


Statistics
----------------------------------------------------------
	143  recursive calls
	 42  db block gets
	185  consistent gets
	  1  physical reads
       7888  redo size
       1101  bytes sent via SQL*Net to client
	405  bytes received via SQL*Net from client
	  2  SQL*Net roundtrips to/from client
	 11  sorts (memory)
	  0  sorts (disk)
	  1  rows processed

SQL> select * from scott.emp where empno=7369;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800
	20



Execution Plan
----------------------------------------------------------
Plan hash value: 2949544139

--------------------------------------------------------------------------------
------

| Id  | Operation		    | Name   | Rows  | Bytes | Cost (%CPU)| Time
     |

--------------------------------------------------------------------------------
------

|   0 | SELECT STATEMENT	    |	     |	   1 |	  38 |	   1   (0)| 00:0
0:01 |

|   1 |  TABLE ACCESS BY INDEX ROWID| EMP    |	   1 |	  38 |	   1   (0)| 00:0
0:01 |

|*  2 |   INDEX UNIQUE SCAN	    | PK_EMP |	   1 |	     |	   0   (0)| 00:0
0:01 |

--------------------------------------------------------------------------------
------


Predicate Information (identified by operation id):
---------------------------------------------------

   2 - access("EMPNO"=7369)


Statistics
----------------------------------------------------------
	  1  recursive calls
	  0  db block gets
	  2  consistent gets
	  0  physical reads
	  0  redo size
	961  bytes sent via SQL*Net to client
	391  bytes received via SQL*Net from client
	  1  SQL*Net roundtrips to/from client
	  0  sorts (memory)
	  0  sorts (disk)
	  1  rows processed



SQL> set autotrace off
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

SQL> select rowid,empno,ename from scott.emp;

ROWID			EMPNO ENAME
------------------ ---------- ----------
AAAR49AAHAAAAFrAAA	 7369 SMITH
AAAR49AAHAAAAFrAAB	 7499 ALLEN
AAAR49AAHAAAAFrAAC	 7521 WARD
AAAR49AAHAAAAFrAAD	 7566 JONES
AAAR49AAHAAAAFrAAE	 7654 MARTIN
AAAR49AAHAAAAFrAAF	 7698 BLAKE
AAAR49AAHAAAAFrAAG	 7782 CLARK
AAAR49AAHAAAAFrAAH	 7788 SCOTT
AAAR49AAHAAAAFrAAI	 7839 KING
AAAR49AAHAAAAFrAAJ	 7844 TURNER
AAAR49AAHAAAAFrAAK	 7876 ADAMS
AAAR49AAHAAAAFrAAL	 7900 JAMES
AAAR49AAHAAAAFrAAM	 7902 FORD
AAAR49AAHAAAAFrAAN	 7934 MILLER

14 rows selected.</pre>

> tab - 2 

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 19 07:21:55 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> conn scott/oracle
Connected.
SQL> set lin 200 pages 200
SQL> create table t1(id number(3),name varchar2(10),sal number(10));

Table created.

SQL> desc t1;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 ID															    NUMBER(3)
 NAME															    VARCHAR2(10)
 SAL															    NUMBER(10)


SQL> insert into t1 values(&id,'&name',&sal);
Enter value for id: 1
Enter value for name: A
Enter value for sal: 1000
old   1: insert into t1 values(&id,'&name',&sal)
new   1: insert into t1 values(1,'A',1000)

1 row created.

SQL> /
Enter value for id: 2
Enter value for name: B
Enter value for sal: 2000
old   1: insert into t1 values(&id,'&name',&sal)
new   1: insert into t1 values(2,'B',2000)

1 row created.

SQL> /
Enter value for id: 3
Enter value for name: C
Enter value for sal: 3000
old   1: insert into t1 values(&id,'&name',&sal)
new   1: insert into t1 values(3,'C',3000)

1 row created.

SQL> /
Enter value for id: 4
Enter value for name: D
Enter value for sal: 4000
old   1: insert into t1 values(&id,'&name',&sal)
new   1: insert into t1 values(4,'D',4000)

1 row created.

SQL> /
Enter value for id: 5
Enter value for name: E
Enter value for sal: 5000
old   1: insert into t1 values(&id,'&name',&sal)
new   1: insert into t1 values(5,'E',5000)

1 row created.

SQL> commit;

Commit complete.

SQL> select * from t1;

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    1000
	 2 B		    2000
	 3 C		    3000
	 4 D		    4000
	 5 E		    5000

SQL></pre>         



> tab - 1 


<pre>SQL> set autotrace on;
SQL> select * from scott.t1 where id=1;

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    1000


Execution Plan
----------------------------------------------------------
Plan hash value: 3617692013

--------------------------------------------------------------------------
| Id  | Operation	  | Name | Rows  | Bytes | Cost (%CPU)| Time	 |
--------------------------------------------------------------------------
|   0 | SELECT STATEMENT  |	 |     1 |    33 |     3   (0)| 00:00:01 |
|*  1 |  TABLE ACCESS FULL| T1	 |     1 |    33 |     3   (0)| 00:00:01 |
--------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   1 - filter("ID"=1)

Note
-----
   - dynamic statistics used: dynamic sampling (level=2)


Statistics
----------------------------------------------------------
	  5  recursive calls
	  0  db block gets
	 16  consistent gets
	  0  physical reads
	  0  redo size
	696  bytes sent via SQL*Net to client
	395  bytes received via SQL*Net from client
	  2  SQL*Net roundtrips to/from client
	  0  sorts (memory)
	  0  sorts (disk)
	  1  rows processed



SQL> select * from scott.t1 where name='A';

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    1000


Execution Plan
----------------------------------------------------------
Plan hash value: 3617692013

--------------------------------------------------------------------------
| Id  | Operation	  | Name | Rows  | Bytes | Cost (%CPU)| Time	 |
--------------------------------------------------------------------------
|   0 | SELECT STATEMENT  |	 |     1 |    33 |     3   (0)| 00:00:01 |
|*  1 |  TABLE ACCESS FULL| T1	 |     1 |    33 |     3   (0)| 00:00:01 |
--------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   1 - filter("NAME"='A')

Note
-----
   - dynamic statistics used: dynamic sampling (level=2)


Statistics
----------------------------------------------------------
	 27  recursive calls
	  0  db block gets
	 18  consistent gets
	  0  physical reads
	  0  redo size
	696  bytes sent via SQL*Net to client
	399  bytes received via SQL*Net from client
	  2  SQL*Net roundtrips to/from client
	  0  sorts (memory)
	  0  sorts (disk)
	  1  rows processed

SQL> create index ind_t1_name on t1(NAME);
create index ind_t1_name on t1(NAME)
                            *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> create index ind_t1_id on scott.t1(id);

Index created.

SQL> select * from scott.t1 where id=1;

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    1000


Execution Plan
----------------------------------------------------------
Plan hash value: 1161232175

-------------------------------------------------------------------------------------------------
| Id  | Operation			    | Name	| Rows	| Bytes | Cost (%CPU)| Time	|
-------------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT		    |		|     1 |    33 |     2   (0)| 00:00:01 |
|   1 |  TABLE ACCESS BY INDEX ROWID BATCHED| T1	|     1 |    33 |     2   (0)| 00:00:01 |
|*  2 |   INDEX RANGE SCAN		    | IND_T1_ID |     1 |	|     1   (0)| 00:00:01 |
-------------------------------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   2 - access("ID"=1)

Note
-----
   - dynamic statistics used: dynamic sampling (level=2)


Statistics
----------------------------------------------------------
	  9  recursive calls
	  0  db block gets
	  6  consistent gets
	  0  physical reads
	  0  redo size
	700  bytes sent via SQL*Net to client
	395  bytes received via SQL*Net from client
	  2  SQL*Net roundtrips to/from client
	  0  sorts (memory)
	  0  sorts (disk)
	  1  rows processed

SQL></pre>










