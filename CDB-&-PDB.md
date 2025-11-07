# Container Database (CDB)

* A Container Database (CDB) is an Oracle multitenant architecture where a single CDB contains multiple Pluggable Databases (PDBs). The CDB stores common system metadata while each PDB stores its own user data. This improves manageability, resource efficiency, data isolation, and makes it suitable for cloud-based multi-tenant environments.


# Functions of CDB 

* Provides platform to manage multiple databases together
* Shares system metadata centrally
* Shares memory & background processes to improve performance
* Centralized backup & recovery
* Makes cloning and migration very easy


# Why It Is Importance 

* Easy Administration 
> One command can manage multiple PDBs
* Saves Resources 
> Memory & processes are shared, reducing overhead
* Fast Deployment 
> New PDBs can be created in seconds from PDB$SEED
* Security Isolation 
> Each PDB is fully isolated from others
* Cloud Ready 
> Ideal for SaaS and multi-tenant environments


# Practical

* first off all we have to create a container database.
* we can create a container database through dbca 
* we can also create a pluggable databse through dbca 

> command to check pluggable database 
<pre>SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  MOUNTED</pre>


> check all parameter of a Container database (CDB)

<pre>SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  READ WRITE NO
SQL> alter session set container=cdb$root;

Session altered.

SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfilefox.ora
SQL> show parameter control_file;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
control_files			     string	 /u01/app/oracle/oradata/FOX/co
						 ntrol01.ctl, /u01/app/oracle/f
						 ast_recovery_area/FOX/control0
						 2.ctl
SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/FOX/system01.dbf
/u01/app/oracle/oradata/FOX/sysaux01.dbf
/u01/app/oracle/oradata/FOX/undotbs01.dbf
/u01/app/oracle/oradata/FOX/pdbseed/system01.dbf
/u01/app/oracle/oradata/FOX/pdbseed/sysaux01.dbf
/u01/app/oracle/oradata/FOX/users01.dbf
/u01/app/oracle/oradata/FOX/pdbseed/undotbs01.dbf
/u01/app/oracle/oradata/FOX/pdb/system01.dbf
/u01/app/oracle/oradata/FOX/pdb/sysaux01.dbf
/u01/app/oracle/oradata/FOX/pdb/undotbs01.dbf
/u01/app/oracle/oradata/FOX/pdb/users01.dbf

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/FOX/pdb/sha01.dbf

12 rows selected.

SQL> select * from v$logfile;

    GROUP# STATUS  TYPE    MEMBER		IS_	CON_ID
---------- ------- ------- -------------------- --- ----------
	 3	   ONLINE  /u01/app/oracle/orad NO	     0
			   ata/FOX/redo03.log

	 2	   ONLINE  /u01/app/oracle/orad NO	     0
			   ata/FOX/redo02.log

	 1	   ONLINE  /u01/app/oracle/orad NO	     0
			   ata/FOX/redo01.log


SQL></pre>

> check all parameter of a pluggable database (PDB)

<pre>SQL> alter session set container=pdb;

Session altered.

SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 3 PDB				  READ WRITE NO
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfilefox.ora
SQL> show parameter control_file;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
control_files			     string	 /u01/app/oracle/oradata/FOX/co
						 ntrol01.ctl, /u01/app/oracle/f
						 ast_recovery_area/FOX/control0
						 2.ctl
SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
/u01/app/oracle/oradata/FOX/pdb/system01.dbf
/u01/app/oracle/oradata/FOX/pdb/sysaux01.dbf
/u01/app/oracle/oradata/FOX/pdb/undotbs01.dbf
/u01/app/oracle/oradata/FOX/pdb/users01.dbf
/u01/app/oracle/oradata/FOX/pdb/sha01.dbf

SQL> col MEMBER for a20
SQL> select * from v$logfile;

    GROUP# STATUS  TYPE    MEMBER		IS_	CON_ID
---------- ------- ------- -------------------- --- ----------
	 3	   ONLINE  /u01/app/oracle/orad NO	     0
			   ata/FOX/redo03.log

	 2	   ONLINE  /u01/app/oracle/orad NO	     0
			   ata/FOX/redo02.log

	 1	   ONLINE  /u01/app/oracle/orad NO	     0
			   ata/FOX/redo01.log


SQL></pre>

# How to configure listener and tnsname on container database 
<pre>SQL> !netmgr</pre>
<img width="771" height="634" alt="t1" src="https://github.com/user-attachments/assets/0e3c7efc-0690-4991-9c4b-06b81e953eae" />
<img width="768" height="637" alt="t2" src="https://github.com/user-attachments/assets/7402afa6-f998-4ea1-b396-85ad54f64adb" />
<img width="776" height="633" alt="t3" src="https://github.com/user-attachments/assets/943671ec-d81f-4a09-a268-f17fd8f9aaab" />


> now check the status of listener and tnsname 

<pre>SQL> !lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 07-NOV-2025 11:53:48

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.141.199.103)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.141.199.103)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     listener
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                07-NOV-2025 11:53:48
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.141.199.103)(PORT=1521)))
Services Summary...
Service "fox" has 1 instance(s).
  Instance "fox", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully

SQL> !tnsping fox

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 07-NOV-2025 11:54:12

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:
/u01/app/oracle/product/19.0.0/dbhome_1/network/admin/sqlnet.ora


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 10.141.199.103)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = fox)))
OK (10 msec)</pre>


## there are two ways to switch pluggable databse to container database 

<pre>SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 3 PDB				  READ WRITE NO
SQL> alter session set container=cdb$root;

Session altered.
SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  READ WRITE NO
SQL> conn sys/oracle@fox as sysdba
Connected.
SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  READ WRITE NO</pre>

##  How to configure listener and tnsname on pluggable database 

> we can add multiple databse with one listener

<pre>SQL> !netmgr</pre>
<img width="769" height="631" alt="d1" src="https://github.com/user-attachments/assets/56fb0d87-d8e2-4b44-8b87-fb28f8f8d82c" />
<img width="773" height="631" alt="d2" src="https://github.com/user-attachments/assets/1283fa51-5c91-4548-963e-b63eea656f48" />

> now check the status of listener and tnsping
<pre>SQL> !lsnrctl reload listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 07-NOV-2025 12:00:47

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.141.199.103)(PORT=1521)))
The command completed successfully

SQL> !tnsping pdb;

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 07-NOV-2025 13:11:54

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:
/u01/app/oracle/product/19.0.0/dbhome_1/network/admin/sqlnet.ora


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 10.141.199.103)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = pdb)))
OK (10 msec)
SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  READ WRITE NO
SQL> conn sys/oracle@pdb as sysdba
Connected.
SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 3 PDB				  READ WRITE NO

SQL></pre> 

# How to take backup through container database 
<pre>SQL> !
[oracle@localhost ~]$ rman target sys/oracle@fox

Recovery Manager: Release 19.0.0.0.0 - Production on Fri Nov 7 12:04:36 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: FOX (DBID=1405037995)

RMAN> backup database plus archivelog;


Starting backup at 07-NOV-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=35 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=6 RECID=1 STAMP=1216371743
input archived log thread=1 sequence=7 RECID=2 STAMP=1216536884
input archived log thread=1 sequence=8 RECID=3 STAMP=1216555549
channel ORA_DISK_1: starting piece 1 at 07-NOV-25
channel ORA_DISK_1: finished piece 1 at 07-NOV-25
piece handle=/u01/app/oracle/fast_recovery_area/FOX/backupset/2025_11_07/o1_mf_annnn_TAG20251107T120550_njv4t75z_.bkp tag=TAG20251107T120550 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
Finished backup at 07-NOV-25

Starting backup at 07-NOV-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/FOX/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/FOX/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/FOX/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/FOX/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-NOV-25
channel ORA_DISK_1: finished piece 1 at 07-NOV-25
piece handle=/u01/app/oracle/fast_recovery_area/FOX/backupset/2025_11_07/o1_mf_nnndf_TAG20251107T120558_njv4tgto_.bkp tag=TAG20251107T120558 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00010 name=/u01/app/oracle/oradata/FOX/pdb/sysaux01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/FOX/pdb/system01.dbf
input datafile file number=00011 name=/u01/app/oracle/oradata/FOX/pdb/undotbs01.dbf
input datafile file number=00013 name=/u01/app/oracle/oradata/FOX/pdb/sha01.dbf
input datafile file number=00012 name=/u01/app/oracle/oradata/FOX/pdb/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-NOV-25
channel ORA_DISK_1: finished piece 1 at 07-NOV-25
piece handle=/u01/app/oracle/fast_recovery_area/FOX/42D1A40929A83A04E065000000000001/backupset/2025_11_07/o1_mf_nnndf_TAG20251107T120558_njv4v89o_.bkp tag=TAG20251107T120558 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00006 name=/u01/app/oracle/oradata/FOX/pdbseed/sysaux01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/FOX/pdbseed/system01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/FOX/pdbseed/undotbs01.dbf
channel ORA_DISK_1: starting piece 1 at 07-NOV-25
channel ORA_DISK_1: finished piece 1 at 07-NOV-25
piece handle=/u01/app/oracle/fast_recovery_area/FOX/42D1692AADEA2EA8E065000000000001/backupset/2025_11_07/o1_mf_nnndf_TAG20251107T120558_njv4vhgy_.bkp tag=TAG20251107T120558 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 07-NOV-25

Starting backup at 07-NOV-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=9 RECID=4 STAMP=1216555606
channel ORA_DISK_1: starting piece 1 at 07-NOV-25
channel ORA_DISK_1: finished piece 1 at 07-NOV-25
piece handle=/u01/app/oracle/fast_recovery_area/FOX/backupset/2025_11_07/o1_mf_annnn_TAG20251107T120646_njv4vz4o_.bkp tag=TAG20251107T120646 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 07-NOV-25

Starting Control File and SPFILE Autobackup at 07-NOV-25
piece handle=/u01/app/oracle/fast_recovery_area/FOX/autobackup/2025_11_07/o1_mf_s_1216555608_njv4w0sy_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 07-NOV-25

RMAN></pre>


# How to take physical backup through pluggable databse 

<pre>[oracle@localhost ~]$ rman target sys/oracle@pdb;

Recovery Manager: Release 19.0.0.0.0 - Production on Fri Nov 7 12:07:21 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: FOX:PDB (DBID=1502723127)
RMAN> backup database plus archivelog;


Starting backup at 07-NOV-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=118 device type=DISK
skipping archived logs when connected to a PDB
backup cancelled because there are no files to backup
Finished backup at 07-NOV-25

Starting backup at 07-NOV-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00010 name=/u01/app/oracle/oradata/FOX/pdb/sysaux01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/FOX/pdb/system01.dbf
input datafile file number=00011 name=/u01/app/oracle/oradata/FOX/pdb/undotbs01.dbf
input datafile file number=00013 name=/u01/app/oracle/oradata/FOX/pdb/sha01.dbf
input datafile file number=00012 name=/u01/app/oracle/oradata/FOX/pdb/users01.dbf
channel ORA_DISK_1: starting piece 1 at 07-NOV-25
channel ORA_DISK_1: finished piece 1 at 07-NOV-25
piece handle=/u01/app/oracle/fast_recovery_area/FOX/42D1A40929A83A04E065000000000001/backupset/2025_11_07/o1_mf_nnndf_TAG20251107T120857_njv5021s_.bkp tag=TAG20251107T120857 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:08
Finished backup at 07-NOV-25

Starting backup at 07-NOV-25
using channel ORA_DISK_1
skipping archived logs when connected to a PDB
backup cancelled because there are no files to backup
Finished backup at 07-NOV-25

RMAN></pre>


# How to take logical backup through pluggable databse

* first of all create physical and logical directory 

<pre>[oracle@localhost ~]$ cd /u02
drwxrwxr-x. 2 oracle oracle      6 Nov  7 13:21 -
drwxrwxr-x. 2 oracle oracle      6 Nov  7 13:21 expdp_bkp
-rw-r-----. 1 oracle oracle   2048 Nov  5 14:11 orapwprod_5nov.bak
drwxrwxr-x. 2 oracle oracle      6 Nov  7 13:21 p
drwxrwxr-x. 2 oracle oinstall   65 Nov  3 20:45 sqlloadr
[oracle@localhost u02]$ pwd
/u02
[oracle@localhost u02]$ cd expdp_bkp
[oracle@localhost expdp_bkp]$ pwd
/u02/expdp_bkp


SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  READ WRITE NO
SQL> conn sys/oracle@pdb as sysdba
Connected.
SQL> create directory sha as '/u02/expdp_bkp';

Directory created.

SQL> grant read,write on directory sha to system;

Grant succeeded.


SQL> !expdp system/oracle@pdb directory=sha dumpfile=pdb.dmp tablespaces=system;

Export: Release 19.0.0.0.0 - Production on Fri Nov 7 13:29:59 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_TABLESPACE_01":  system/********@pdb directory=sha dumpfile=pdb.dmp tablespaces=system 
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/COMMENT
Processing object type TABLE_EXPORT/TABLE/INDEX/INDEX
ORA-31655: no data or metadata objects selected for job
Job "SYSTEM"."SYS_EXPORT_TABLESPACE_01" completed with 1 error(s) at Fri Nov 7 13:30:47 2025 elapsed 0 00:00:43


SQL></pre>

# How to open & shutdown any specific pluggable database 


<pre>SQL> alter pluggable database pdb open;

Pluggable database altered.

SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 3 PDB				  READ WRITE NO
SQL> alter pluggable database pdb close immediate;

Pluggable database altered.

SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 3 PDB				  MOUNTED
SQL></pre>

# how to create a pluggable databse 

> command
<pre>CREATE PLUGGABLE DATABASE pdb1 ADMIN USER pdb_admin IDENTIFIED BY oracle FILE_NAME_CONVERT=('/u01/app/oracle/oradata/FOX/pdbseed/','/u01/app/oracle/oradata/FOX/pdb1/');</pre>


>  first off all we have to create a physical directory with the name of that pdb 
<pre>[oracle@localhost ~]$ cd /u01/app/oracle/oradata/FOX
[oracle@localhost FOX]$ ll
total 2379700
-rw-r-----. 1 oracle oracle  18726912 Nov  7 14:05 control01.ctl
drwxr-x---. 2 oracle oracle      4096 Nov  7 11:45 pdb
drwxr-x---. 2 oracle oracle      4096 Nov  5 08:49 pdbseed
-rw-r-----. 1 oracle oracle 209715712 Nov  7 14:05 redo01.log
-rw-r-----. 1 oracle oracle 209715712 Nov  7 12:05 redo02.log
-rw-r-----. 1 oracle oracle 209715712 Nov  7 12:06 redo03.log
-rw-r-----. 1 oracle oracle 555753472 Nov  7 14:05 sysaux01.dbf
-rw-r-----. 1 oracle oracle 933240832 Nov  7 13:59 system01.dbf
-rw-r-----. 1 oracle oracle  33562624 Nov  5 08:52 temp01.dbf
-rw-r-----. 1 oracle oracle 293609472 Nov  7 14:05 undotbs01.dbf
-rw-r-----. 1 oracle oracle   5251072 Nov  7 12:06 users01.dbf
[oracle@localhost FOX]$ mkdir pdb1
[oracle@localhost FOX]$ ll
total 2379700
-rw-r-----. 1 oracle oracle  18726912 Nov  7 14:05 control01.ctl
drwxr-x---. 2 oracle oracle      4096 Nov  7 11:45 pdb
drwxrwxr-x. 2 oracle oracle         6 Nov  7 14:05 pdb1
drwxr-x---. 2 oracle oracle      4096 Nov  5 08:49 pdbseed
-rw-r-----. 1 oracle oracle 209715712 Nov  7 14:05 redo01.log
-rw-r-----. 1 oracle oracle 209715712 Nov  7 12:05 redo02.log
-rw-r-----. 1 oracle oracle 209715712 Nov  7 12:06 redo03.log
-rw-r-----. 1 oracle oracle 555753472 Nov  7 14:05 sysaux01.dbf
-rw-r-----. 1 oracle oracle 933240832 Nov  7 13:59 system01.dbf
-rw-r-----. 1 oracle oracle  33562624 Nov  5 08:52 temp01.dbf
-rw-r-----. 1 oracle oracle 293609472 Nov  7 14:05 undotbs01.dbf
-rw-r-----. 1 oracle oracle   5251072 Nov  7 12:06 users01.dbf
[oracle@localhost FOX]$</pre>

>  then we will we create pdb 

<pre>SQL> CREATE PLUGGABLE DATABASE pdb1 ADMIN USER pdb_admin IDENTIFIED BY oracle FILE_NAME_CONVERT=('/u01/app/oracle/oradata/FOX/pdbseed/','/u01/app/oracle/oradata/FOX/pdb1/');

Pluggable database created.

SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  MOUNTED
	 4 PDB1 			  MOUNTED
SQL> alter session set container=pdb1;

Session altered.

SQL> alter database open;

Database altered.

SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 4 PDB1 			  READ WRITE NO
SQL></pre>


> we have to create users tablespace and datafile coz in pluggable database there is no any default users 

<pre>SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/FOX/pdb1/system01.dbf
/u01/app/oracle/oradata/FOX/pdb1/sysaux01.dbf
/u01/app/oracle/oradata/FOX/pdb1/undotbs01.dbf
SQL> create tablespace users datafile'/u01/app/oracle/oradata/FOX/pdb1/users01.dbf' size 50m autoextend on;

Tablespace created.

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/FOX/pdb1/system01.dbf
/u01/app/oracle/oradata/FOX/pdb1/sysaux01.dbf
/u01/app/oracle/oradata/FOX/pdb1/undotbs01.dbf
/u01/app/oracle/oradata/FOX/pdb1/users01.dbf</pre>


> now we have to create a normal user

<pre>SQL> create user sha identified by oracle;

User created.

SQL> alter user sha default tablespace users;

User altered.

SQL> alter user sha quota 2g on users;

User altered.

SQL> grant create session, create table to sha;

Grant succeeded.</pre>

> to established connection we have to configure listener and tns

<pre>SQL> !netmgr</pre>

<img width="770" height="632" alt="b1" src="https://github.com/user-attachments/assets/75a9014a-0509-4ee2-b03b-1ba8aa996021" />

<img width="774" height="639" alt="b2" src="https://github.com/user-attachments/assets/4016df9d-768f-4022-8cb4-d57d9c9dfbb9" />

> now check the status of listener and tns

<pre>SQL> !lsnrctl reload

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 07-NOV-2025 14:51:39

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.141.199.103)(PORT=1521)))
The command completed successfully

SQL> !tnsping pdb1

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 07-NOV-2025 14:51:49

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:
/u01/app/oracle/product/19.0.0/dbhome_1/network/admin/sqlnet.ora


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 10.141.199.103)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = pdb1)))
OK (0 msec)
SQL> conn sha/oracle@pdb1
Connected.
SQL> show user
USER is "SHA"
SQL> create table t1(ID number(2),name varchar2(2));

Table created.

SQL> desc t1;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 ID						    NUMBER(2)
 NAME						    VARCHAR2(2)</pre>


> now we will create a common user in container databasse

<pre>SQL> conn sys/oracle@fox as sysdba
Connected.
SQL> CREATE USER C##ADMIN IDENTIFIED BY password
CONTAINER=ALL;
  2  
User created.

SQL> GRANT CREATE SESSION, CREATE USER, CREATE TABLE TO C##ADMIN CONTAINER=ALL;

Grant succeeded.

SQL> GRANT DBA TO C##ADMIN CONTAINER=ALL;

Grant succeeded.

SQL> col USERNAME for a20
SQL> SELECT USERNAME, COMMON, CON_ID FROM CDB_USERS WHERE USERNAME='C##ADMIN';USERNAME	     COM     CON_ID
-------------------- --- ----------
C##ADMIN	     YES	  1
C##ADMIN	     YES	  4

SQL> desc dba_users;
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

SQL> col PROFILE for a20
SQL> select USERNAME,USER_ID,CREATED,PROFILE,COMMON from dba_users;

USERNAME		USER_ID CREATED   PROFILE	       COM
-------------------- ---------- --------- -------------------- ---
SYS			      0 17-APR-19 DEFAULT	       YES
SYSTEM			      9 17-APR-19 DEFAULT	       YES
OUTLN			     13 17-APR-19 DEFAULT	       YES
SYS$UMF 		     50 17-APR-19 DEFAULT	       YES
OJVMSYS 		     85 17-APR-19 DEFAULT	       YES
LBACSYS 		    101 17-APR-19 DEFAULT	       YES
XS$NULL 	     2147483638 17-APR-19 DEFAULT	       YES
GSMADMIN_INTERNAL	     22 17-APR-19 DEFAULT	       YES
DBSFWUSER		     37 17-APR-19 DEFAULT	       YES
DBSNMP			     58 17-APR-19 DEFAULT	       YES
APPQOSSYS		     59 17-APR-19 DEFAULT	       YES

USERNAME		USER_ID CREATED   PROFILE	       COM
-------------------- ---------- --------- -------------------- ---
GGSYS			     64 17-APR-19 DEFAULT	       YES
XDB			     66 17-APR-19 DEFAULT	       YES
WMSYS			     76 17-APR-19 DEFAULT	       YES
MDSYS			     93 17-APR-19 DEFAULT	       YES
OLAPSYS 		     96 17-APR-19 DEFAULT	       YES
DVSYS			1279990 17-APR-19 DEFAULT	       YES
DVF			    103 17-APR-19 DEFAULT	       YES
ANONYMOUS		     67 17-APR-19 DEFAULT	       YES
CTXSYS			     87 17-APR-19 DEFAULT	       YES
C##ADMIN		    106 07-NOV-25 DEFAULT	       YES
AUDSYS			      8 17-APR-19 DEFAULT	       YES

USERNAME		USER_ID CREATED   PROFILE	       COM
-------------------- ---------- --------- -------------------- ---
SYSBACKUP	     2147483617 17-APR-19 DEFAULT	       YES
SYSDG		     2147483618 17-APR-19 DEFAULT	       YES
SYSKM		     2147483619 17-APR-19 DEFAULT	       YES
SYSRAC		     2147483620 17-APR-19 DEFAULT	       YES
GSMUSER 		     23 17-APR-19 DEFAULT	       YES
GSMROOTUSER		     24 17-APR-19 DEFAULT	       YES
DIP			     25 17-APR-19 DEFAULT	       YES
REMOTE_SCHEDULER_AGE	     36 17-APR-19 DEFAULT	       YES
NT

ORACLE_OCM		     41 17-APR-19 DEFAULT	       YES

USERNAME		USER_ID CREATED   PROFILE	       COM
-------------------- ---------- --------- -------------------- ---
GSMCATUSER		     63 17-APR-19 DEFAULT	       YES
MDDATA			     99 17-APR-19 DEFAULT	       YES
ORDSYS			     89 17-APR-19 DEFAULT	       YES
ORDDATA 		     90 17-APR-19 DEFAULT	       YES
ORDPLUGINS		     91 17-APR-19 DEFAULT	       YES
SI_INFORMTN_SCHEMA	     92 17-APR-19 DEFAULT	       YES

37 rows selected.
 SQL> show pdbs;

    CON_ID CON_NAME			  OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
	 2 PDB$SEED			  READ ONLY  NO
	 3 PDB				  MOUNTED
	 4 PDB1 			  READ WRITE NO
SQL> conn sys/oracle@pdb1 as sysdba;
Connected.
SQL> create user scott identified by oracle default tablespace users quota 5g on users;

User created.

SQL> grant create session,create table to scott;

Grant succeeded.

SQL> conn scott/oracle@pdb1
Connected.
SQL> show user;
USER is "SCOTT"
SQL> select * from tab;

no rows selected

SQL> create table dept(
  deptno   number(2,0) not null,
  dname    varchar2(14),
  loc      varchar2(13));
create table emp(
  empno    number(4,0) not null,
  ename    varchar2(10),
  job      varchar2(9),
  mgr      number(4,0),
  hiredate date,
  sal      number(7,2),
  comm     number(7,2),  
  deptno   number(2,0) not null);
create table bonus(
  ename    varchar2(10),
  job      varchar2(9),
  sal      number,
  comm     number);
create table salgrade(
  grade    number,
  losal    number,
  hisal    number);
create table dummy (
  dummy    number);
insert into dummy values (0);
insert into DEPT (DEPTNO, DNAME, LOC)
  select 10, 'ACCOUNTING', 'NEW YORK' from dummy union all
  select 20, 'RESEARCH',   'DALLAS'   from dummy union all
  select 30, 'SALES',      'CHICAGO'  from dummy union all
  select 40, 'OPERATIONS', 'BOSTON'   from dummy;
insert into emp (EMPNO, ENAME, JOB, MGR, HIREDATE, SAL, COMM, DEPTNO)
  select 7839, 'KING',   'PRESIDENT', null, to_date('17-11-1981','dd-mm-yyyy'),    5000, null, 10 from dummy union all
  select 7698, 'BLAKE',  'MANAGER',   7839, to_date('1-5-1981','dd-mm-yyyy'),      2850, null, 30 from dummy union all
  select 7782, 'CLARK',  'MANAGER',   7839, to_date('9-6-1981','dd-mm-yyyy'),      2450, null, 10 from dummy union all
  select 7566, 'JONES',  'MANAGER',   7839, to_date('2-4-1981','dd-mm-yyyy'),      2975, null, 20 from dummy union all
  select 7788, 'SCOTT',  'ANALYST',   7566, to_date('13-JUL-87','dd-mm-rr') - 85,  3000, null, 20 from dummy union all
  select 7902, 'FORD',   'ANALYST',   7566, to_date('3-12-1981','dd-mm-yyyy'),     3000, null, 20 from dummy union all
  select 7369, 'SMITH',  'CLERK',     7902, to_date('17-12-1980','dd-mm-yyyy'),     800, null, 20 from dummy union all
  select 7499, 'ALLEN',  'SALESMAN',  7698, to_date('20-2-1981','dd-mm-yyyy'),     1600,  300, 30 from dummy union all
  select 7521, 'WARD',   'SALESMAN',  7698, to_date('22-2-1981','dd-mm-yyyy'),     1250,  500, 30 from dummy union all
  select 7654, 'MARTIN', 'SALESMAN',  7698, to_date('28-9-1981','dd-mm-yyyy'),     1250, 1400, 30 from dummy union all
  select 7844, 'TURNER', 'SALESMAN',  7698, to_date('8-9-1981','dd-mm-yyyy'),      1500,    0, 30 from dummy union all
  select 7876, 'ADAMS',  'CLERK',     7788, to_date('13-JUL-87', 'dd-mm-rr') - 51, 1100, null, 20 from dummy union all
  select 7900, 'JAMES',  'CLERK',     7698, to_date('3-12-1981','dd-mm-yyyy'),      950, null, 30 from dummy union all
  select 7934, 'MILLER', 'CLERK',     7782, to_date('23-1-1982','dd-mm-yyyy'),     1300, null, 10 from dummy;
insert into salgrade
  select 1,  700, 1200 from dummy union all
  select 2, 1201, 1400 from dummy union all
  select 3, 1401, 2000 from dummy union all
  select 4, 2001, 3000 from dummy union all
  select 5, 3001, 9999 from dummy;
commit;  2    3    4  
Table created.

SQL>   2    3    4    5    6    7    8    9  
Table created.

SQL>   2    3    4    5  
Table created.

SQL>   2    3    4  
Table created.

SQL>   2  
Table created.

SQL> 
1 row created.

SQL>   2    3    4    5  
4 rows created.

SQL>   2    3    4    5    6    7    8    9   10   11   12   13   14   15  
14 rows created.

SQL>   2    3    4    5    6  
5 rows created.

      
SQL> commit;

Commit complete.

SQL> set lin 200 pages 200
SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL></pre>
















