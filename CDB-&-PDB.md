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


