# Defination

* Database User Management means controlling who can access the database, what they can do inside it, and how they use it.
It’s all about:
* Creating users who can log in to the database.
* Giving them the right permissions what tasks they can do.
* Keeping the database secure by limiting access, passwords, auditing, etc.
> Database User Management is the process of creating, managing, securing, and monitoring user accounts and their privileges within a database system.

# Main Components of Database User Management

* user
* schema
* privileges
* role
* profile



<pre>SQL>  create tablespace sun datafile '/u01/app/oracle/oradata/PROD/moon001.dbf' size 10M;

Tablespace created.
SQL> create user dhiraj identified by oracle;
create user dhiraj identified by oracle
            *
ERROR at line 1:
ORA-01920: user name 'DHIRAJ' conflicts with another user or role name
SQL> drop user dhiraj;

User dropped.

SQL> create user dhiraj identified by oracle;

User created.

     ||  TAB 2 ||

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus dhiraj/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Jul 15 08:54:50 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

ERROR:
ORA-01045: user DHIRAJ lacks CREATE SESSION privilege; logon denied

        ||  TAB 1 ||

SQL> col username for a20
SQL> select username,default_tablespace from dba_users;

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
SYS		     SYSTEM
SYSTEM		     SYSTEM
XS$NULL 	     SYSTEM
OJVMSYS 	     SYSTEM
LBACSYS 	     SYSTEM
OUTLN		     SYSTEM
SYS$UMF 	     SYSTEM
DBSNMP		     SYSAUX
APPQOSSYS	     SYSAUX
DBSFWUSER	     SYSAUX
GGSYS		     SYSAUX

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
ANONYMOUS	     SYSAUX
HR		     SYSAUX
CTXSYS		     SYSAUX
DVSYS		     SYSAUX
DVF		     SYSAUX
GSMADMIN_INTERNAL    SYSAUX
MDSYS		     SYSAUX
OLAPSYS 	     SYSAUX
XDB		     SYSAUX
WMSYS		     SYSAUX
GSMCATUSER	     USERS

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
MDDATA		     USERS
SYSBACKUP	     USERS
REMOTE_SCHEDULER_AGE USERS
NT

GSMUSER 	     USERS
SYSRAC		     USERS
GSMROOTUSER	     USERS
SI_INFORMTN_SCHEMA   USERS
AUDSYS		     USERS
DIP		     USERS

USERNAME	     DEFAULT_TABLESPACE
-------------------- ------------------------------
ORDPLUGINS	     USERS
DHIRAJ		     USERS
SYSKM		     USERS
ORDDATA 	     USERS
ORACLE_OCM	     USERS
SYSDG		     USERS
ORDSYS		     USERS

38 rows selected.
SQL> desc dba_users
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 USERNAME				   NOT NULL VARCHAR2(128)
 USER_ID				   NOT NULL NUMBER
 PASSWORD					    VARCHAR2(4000)
 ACCOUNT_STATUS 			   NOT NULL VARCHAR2(32)
 LOCK_DATE					    DATE
 EXPIRY_DATE					    DATE
 DEFAULT_TABLESPACE			   NOT NULL VARCHAR2(30)
 TEMPORARY_TABLESPACE			   NOT NULL VARCHAR2(30)
 LOCAL_TEMP_TABLESPACE				    VARCHAR2(30)
 CREATED				   NOT NULL DATE
 PROFILE				   NOT NULL VARCHAR2(128)
 INITIAL_RSRC_CONSUMER_GROUP			    VARCHAR2(128)
 EXTERNAL_NAME					    VARCHAR2(4000)
 PASSWORD_VERSIONS				    VARCHAR2(17)
 EDITIONS_ENABLED				    VARCHAR2(1)
 AUTHENTICATION_TYPE				    VARCHAR2(8)
 PROXY_ONLY_CONNECT				    VARCHAR2(1)
 COMMON 					    VARCHAR2(3)
 LAST_LOGIN					    TIMESTAMP(9) WITH TIME ZONE
 ORACLE_MAINTAINED				    VARCHAR2(1)
 INHERITED					    VARCHAR2(3)
 DEFAULT_COLLATION				    VARCHAR2(100)
 IMPLICIT					    VARCHAR2(3)
 ALL_SHARD					    VARCHAR2(3)
 PASSWORD_CHANGE_DATE				    DATE

SQL> grant create session,create table,create view to dhiraj;

Grant succeeded.

      ||  TAB 2 ||


Enter user-name: dhiraj/oracle

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

        ||  TAB 1 ||

SQL> col grantee for a20
SQL> col privilege for a20
SQL> select grantee,privilege from dba_sys_privs where grantee like 'DHIRAJ';

GRANTEE 	     PRIVILEGE
-------------------- --------------------
DHIRAJ		     CREATE TABLE
DHIRAJ		     CREATE VIEW
DHIRAJ		     CREATE SESSION

SQL> revoke create view from dhiraj;

Revoke succeeded.

SQL> select grantee,privilege from dba_sys_privs where grantee like 'DHIRAJ';

GRANTEE 	     PRIVILEGE
-------------------- --------------------
DHIRAJ		     CREATE TABLE
DHIRAJ		     CREATE SESSION

    ||  TAB 2 ||

SQL> show user
USER is "DHIRAJ"
SQL> create table t1
  2  (
  3  id number(3) 
  4  );

Table created.

SQL> col tname for a20
SQL> select * from tab;

TNAME		     TABTYPE	    CLUSTERID
-------------------- ------------- ----------
T1		     TABLE

     ||  TAB 1 ||

SQL> alter user dhiraj quota 5M on users;

User altered.

    ||  TAB 2 ||

SQL> insert into t1 values(1);

1 row created.

SQL> select * from t1
  2  ;

	ID
----------
	 1

   ||  TAB 1 ||

SQL> grant all privileges to dhiraj;

Grant succeeded.

SQL> select grantee,privilege from dba_sys_privs where grantee like 'DHIRAJ';


   ||  TAB 2 ||
 
SQL> select * from tab where tname like 't1';

no rows selected

SQL>  select * from tab where tname like 'T1';

TNAME		     TABTYPE	    CLUSTERID
-------------------- ------------- ----------
T1		     TABLE
SQL> set line 100
SQL> select * from hr.departments;

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700
	  110 Accounting			    205        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700
	  220 NOC					       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700

27 rows selected.
 
    ||  TAB 1 ||

SQL> revoke all privileges from dhiraj;

Revoke succeeded.

   ||  TAB 2 ||

SQL> r
  1* select * from hr.departments
select * from hr.departments
                 *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> conn dhiraj/oracle
ERROR:
ORA-01045: user DHIRAJ lacks CREATE SESSION privilege; logon denied


Warning: You are no longer connected to ORACLE.

   ||  TAB 1 ||

SQL> grant create session to dhiraj;

Grant succeeded.

   ||  TAB 2 ||

SQL> conn dhiraj/oracle
Connected.
SQL> select * from hr.departments;
select * from hr.departments
                 *
ERROR at line 1:
ORA-00942: table or view does not exist
 
   ||  TAB 1 ||

SQL> grant select on hr.departments to dhiraj;

Grant succeeded.

   ||  TAB 2 ||

SQL> select * from hr.departments
  2  ;

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700
	  110 Accounting			    205        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700
	  220 NOC					       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700

27 rows selected.

 SQL> insert into hr.departments values(271,'IT Consultation',1,1700);
insert into hr.departments values(271,'IT Consultation',1,1700)
               *
ERROR at line 1:
ORA-01031: insufficient privileges

    ||  TAB 1 ||

SQL> grant insert on hr.departments to dhiraj;

Grant succeeded.

   ||  TAB 2 ||

SQL> insert into hr.departments(department_id,department_name) values (271,'IT Consultation');

1 row created.

SQL> select * from hr.departments
  2  ;

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700
	  110 Accounting			    205        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700
	  220 NOC					       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700
	  271 IT Consultation

28 rows selected.

   ||  TAB 3 ||

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus hr/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Jul 15 11:07:57 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Sat Jun 28 2025 13:27:06 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select * from departments;

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700
	  110 Accounting			    205        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700
	  220 NOC					       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700

27 rows selected.

  ||  TAB 2 ||

SQL> commit
  2  ;

Commit complete.

  ||  TAB 3 ||

SQL> select * from departments;

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700
	  110 Accounting			    205        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700
	  220 NOC					       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700
	  271 IT Consultation

28 rows selected.

    ||  TAB 1 ||

SQL> col grantee for a20
SQL> col grantor for a20
SQL> col table_name for a20
SQL> col privilege for a20
SQL> col owner for a20
SQL> select grantee,owner,table_name,privilege from dba_tab_privs where grantee like 'DHIRAJ';

GRANTEE 	     OWNER		  TABLE_NAME
-------------------- -------------------- --------------------
PRIVILEGE
--------------------
DHIRAJ		     HR 		  DEPARTMENTS
INSERT

DHIRAJ		     HR 		  DEPARTMENTS
SELECT
SQL> col grantee for a12
SQL> r
  1* select grantee,owner,table_name,privilege from dba_tab_privs where grantee like 'DHIRAJ'

GRANTEE      OWNER		  TABLE_NAME	       PRIVILEGE
------------ -------------------- -------------------- --------------------
DHIRAJ	     HR 		  DEPARTMENTS	       INSERT
DHIRAJ	     HR 		  DEPARTMENTS	       SELECT
SQL> select name from v$tablespace
  2  ;

NAME
------------------------------
SYSAUX
SYSTEM
UNDOTBS1
USERS
TEMP
MOON
SUN
DANAV

8 rows selected.
SQL> drop user mehta
  2  ;

User dropped.

SQL> create user mehta identified by oracle default tablespace moon quota unlimited on moon;

User created.
SQL> col object_name for a20
SQL> col object_type for a20
SQL> col owner for a20

SQL> select owner,object_name,object_type from dba_objects where owner like 'HR' and object_type like 'TABLE';

OWNER		     OBJECT_NAME	  OBJECT_TYPE
-------------------- -------------------- --------------------
HR		     REGIONS		  TABLE
HR		     COUNTRIES		  TABLE
HR		     LOCATIONS		  TABLE
HR		     DEPARTMENTS	  TABLE
HR		     JOBS		  TABLE
HR		     EMPLOYEES		  TABLE
HR		     JOB_HISTORY	  TABLE

SQL> select 'grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE';

'GRANTSELECT,UPDATEON'||OWNER||'.'||OBJECT_NAME||'TOMEHTA;'
--------------------------------------------------------------------------------
grant select,update on HR.REGIONS to mehta;
grant select,update on HR.COUNTRIES to mehta;
grant select,update on HR.LOCATIONS to mehta;
grant select,update on HR.DEPARTMENTS to mehta;
grant select,update on HR.JOBS to mehta;
grant select,update on HR.EMPLOYEES to mehta;
grant select,update on HR.JOB_HISTORY to mehta;

7 rows selected.

SQL> grant select,update on HR.REGIONS to mehta;

Grant succeeded.

SQL> grant create session to mehta;

Grant succeeded.
SQL> conn mehta/oracle
Connected.
SQL> select * from hr.regions;

 REGION_ID REGION_NAME
---------- -------------------------
	 1 Europe
	 2 Americas
	 3 Asia
	 4 Middle East and Africa

SQL> select * from hr.job;
select * from hr.job
                 *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> grant select,update on HR.JOBS to mehta;
grant select,update on HR.JOBS to mehta
                          *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> conn / as sysdba
Connected.
SQL> grant select,update on HR.JOBS to mehta;

Grant succeeded.
SQL> conn mehta/oracle
Connected.
SQL> select 'grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE';
select 'grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE'
                                                                             *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> conn / as sysdba
Connected.
SQL> select 'grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE';
select 'grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE'
'GRANTSELECT,UPDATEON'||OWNER||'.'||OBJECT_NAME||'TOMEHTA;'
--------------------------------------------------------------------------------
grant select,update on HR.REGIONS to mehta;
grant select,update on HR.COUNTRIES to mehta;
grant select,update on HR.LOCATIONS to mehta;
grant select,update on HR.DEPARTMENTS to mehta;
grant select,update on HR.JOBS to mehta;
grant select,update on HR.EMPLOYEES to mehta;
grant select,update on HR.JOB_HISTORY to mehta;

7 rows selected.
SQL> set heading off
SQL> select 'grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE';

grant select,update on HR.REGIONS to mehta;
grant select,update on HR.COUNTRIES to mehta;
grant select,update on HR.LOCATIONS to mehta;
grant select,update on HR.DEPARTMENTS to mehta;
grant select,update on HR.JOBS to mehta;
grant select,update on HR.EMPLOYEES to mehta;
grant select,update on HR.JOB_HISTORY to mehta;

7 rows selected.

SQL> set feedback off
SQL> select 'grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE';

grant select,update on HR.REGIONS to mehta;
grant select,update on HR.COUNTRIES to mehta;
grant select,update on HR.LOCATIONS to mehta;
grant select,update on HR.DEPARTMENTS to mehta;
grant select,update on HR.JOBS to mehta;
grant select,update on HR.EMPLOYEES to mehta;
grant select,update on HR.JOB_HISTORY to mehta;
SQL> spool /home/oracle/audodata.sql
SQL> spool off
SQL> spool /home/oracle/automate.sql
    
     || TAB 2 ||

SQL> r
set ecco off
set feedback off
set heading off
set termout off
spool /home/oracle/mehta.sql
'  1* select grant select,update on '||owner||'.'||object_name||' to mehta;' from dba_objects where owner like 'HR' and object_type like 'TABLE'
spool off
set ecco on
set feedback on
set heading on
set termout on
@/home/oracle/mehta.sql
col grantee for a20
col privilege for a20
col table_name for a20
col owner for a20
col grantor for a20
select grantee,table_name,privilege,owner,grantor from dba_tab_privs where grantee like 'MEHTA';                             
SQL> spool off
~                                                                                                                                                     
~                                                                                                                                                     
~                                                                                                                                                     
~                                                                                                                                                     
~                                                                                                                                                     
~                                                                                                                                                     
~                                                                                                                                                     
~                                                                                                                                                     
-- INSERT --                                                                                                                        5,16          All</pre>




