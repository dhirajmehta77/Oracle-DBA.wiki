# Definitation 

we use crontab in database to scheduled task like (backups, cleanups, monitoring, etc.) without doing them manually.

# formate

A crontab entry looks like this:

<pre>**** * * * * command***</pre>
Each * represents a time field:

# Useful Commands

crontab -e -----  Edit the crontab jobs
crontab -l -----  List current scheduled jobs
crontab -r -----  Remove all crontab jobs

# Physical backup through crontab 


<pre>***[oracle@localhost ~]$ cd /u03
[oracle@localhost u03]$ vi rmanbackup.sh
[oracle@localhost u03]$ chmod 775 rmanbackup.sh
[oracle@localhost u03]$ ./rmanbackup.sh

Recovery Manager: Release 19.0.0.0.0 - Production on Sat Oct 18 16:05:10 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=624269432)

RMAN> 2> 3> 4> 

Starting backup at 18-OCT-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=70 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1212476411
input archived log thread=1 sequence=6 RECID=2 STAMP=1212504174
input archived log thread=1 sequence=7 RECID=3 STAMP=1212505059
input archived log thread=1 sequence=8 RECID=4 STAMP=1212509946
input archived log thread=1 sequence=9 RECID=5 STAMP=1212510931
input archived log thread=1 sequence=10 RECID=6 STAMP=1212510951
input archived log thread=1 sequence=11 RECID=7 STAMP=1212559623
input archived log thread=1 sequence=12 RECID=8 STAMP=1212561896
input archived log thread=1 sequence=13 RECID=9 STAMP=1212588313
input archived log thread=1 sequence=14 RECID=10 STAMP=1212589162
input archived log thread=1 sequence=15 RECID=11 STAMP=1212592083
input archived log thread=1 sequence=16 RECID=12 STAMP=1212595451
input archived log thread=1 sequence=17 RECID=13 STAMP=1212736874
input archived log thread=1 sequence=18 RECID=14 STAMP=1212824174
input archived log thread=1 sequence=19 RECID=15 STAMP=1212825164
input archived log thread=1 sequence=20 RECID=16 STAMP=1212825185
input archived log thread=1 sequence=21 RECID=17 STAMP=1214117877
input archived log thread=1 sequence=22 RECID=18 STAMP=1214839345
input archived log thread=1 sequence=23 RECID=19 STAMP=1214839982
input archived log thread=1 sequence=24 RECID=20 STAMP=1214840016
input archived log thread=1 sequence=25 RECID=21 STAMP=1214841912
channel ORA_DISK_1: starting piece 1 at 18-OCT-25
channel ORA_DISK_1: finished piece 1 at 18-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_18/o1_mf_annnn_TAG20251018T160513_nh6vc1jy_.bkp tag=TAG20251018T160513 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:03
Finished backup at 18-OCT-25

Starting backup at 18-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 18-OCT-25
channel ORA_DISK_1: finished piece 1 at 18-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_18/o1_mf_nnndf_TAG20251018T160516_nh6vc4yz_.bkp tag=TAG20251018T160516 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 18-OCT-25

Starting backup at 18-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=26 RECID=22 STAMP=1214841932
channel ORA_DISK_1: starting piece 1 at 18-OCT-25
channel ORA_DISK_1: finished piece 1 at 18-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_18/o1_mf_annnn_TAG20251018T160532_nh6vcnfx_.bkp tag=TAG20251018T160532 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 18-OCT-25

Starting Control File and SPFILE Autobackup at 18-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_18/o1_mf_s_1214841933_nh6vcoxz_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 18-OCT-25

RMAN> 

Recovery Manager complete.


[oracle@localhost u03]$ cd /u03
[oracle@localhost u03]$ ll
total 4
-rwxrwxr-x. 1 oracle oracle 183 Oct 18 16:04 rmanbackup.sh


[oracle@localhost /]$ crontab -l
[oracle@localhost /]$ crontab -e
crontab: installing new crontab
[oracle@localhost /]$ 

[oracle@localhost u03]$ ll
total 8
-rw-r--r--. 1 oracle oracle 361 Oct 18 16:22 output.log
-rwxrwxr-x. 1 oracle oracle 183 Oct 18 16:04 rmanbackup.sh
[oracle@localhost u03]$ 

[oracle@localhost u03]$ tail -f output.log
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 18-OCT-25

Starting Control File and SPFILE Autobackup at 18-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_18/o1_mf_s_1214842958_nh6wcpwh_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 18-OCT-25

RMAN> 

Recovery Manager complete.

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      273.84M    DISK        00:00:01     18-OCT-25      
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251018T162204
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_18/o1_mf_annnn_TAG20251018T162204_nh6wbngm_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2011012    21-SEP-25 2135013    22-SEP-25
  1    6       2135013    22-SEP-25 2239923    22-SEP-25
  1    7       2239923    22-SEP-25 2341069    22-SEP-25
  1    8       2341069    22-SEP-25 2444158    22-SEP-25
  1    9       2444158    22-SEP-25 2446218    22-SEP-25
  1    10      2446218    22-SEP-25 2446246    22-SEP-25
  1    11      2446246    22-SEP-25 2550199    23-SEP-25
  1    12      2550199    23-SEP-25 2553102    23-SEP-25
  1    13      2553102    23-SEP-25 2569062    23-SEP-25
  1    14      2569062    23-SEP-25 2669515    23-SEP-25
  1    15      2669515    23-SEP-25 2772539    23-SEP-25
  1    16      2772539    23-SEP-25 2877055    23-SEP-25
  1    17      2877055    23-SEP-25 8334461    25-SEP-25
  1    18      8334461    25-SEP-25 8440587    26-SEP-25
  1    19      8440587    26-SEP-25 8442389    26-SEP-25
  1    20      8442389    26-SEP-25 8442420    26-SEP-25
  1    21      8442420    26-SEP-25 8549194    10-OCT-25
  1    22      8549194    10-OCT-25 8655451    18-OCT-25
  1    23      8655451    18-OCT-25 8656948    18-OCT-25
  1    24      8656948    18-OCT-25 8656986    18-OCT-25
  1    25      8656986    18-OCT-25 8658956    18-OCT-25
  1    26      8658956    18-OCT-25 8658986    18-OCT-25
  1    27      8658986    18-OCT-25 8660203    18-OCT-25

RMAN>***</pre>

> we use / to run script file daily 
<pre>***/30 07 * * * /u03/rmanbackup.sh > /u03/output.log***</pre>

# Logical backup through crontab

<pre>***[oracle@localhost ~]$ mkdir -p /u03/expdp_bkp
[oracle@localhost ~]$ cd /u03
[oracle@localhost u03]$ ll
total 12
drwxrwxr-x. 2 oracle oracle    6 Oct 18 17:03 expdp_bkp
-rw-r--r--. 1 oracle oracle 4111 Oct 18 16:22 output.log
-rwxrwxr-x. 1 oracle oracle  183 Oct 18 16:04 rmanbackup.sh


[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Oct 18 17:02:31 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> create or replace directory sha as '/u03/expdp_bkp';

Directory created.

SQL> grant read,write on directory sha to system;

Grant succeeded.

SQL> 

[oracle@localhost expdp_bkp]$ vi schema_scott.sh
[oracle@localhost expdp_bkp]$ ll
total 4
-rwxrwxr-x. 1 oracle oracle 191 Oct 18 17:08 schema_scott.sh
[oracle@localhost expdp_bkp]$ ./schema_scott.sh

Export: Release 19.0.0.0.0 - Production on Sat Oct 18 17:13:04 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_SCHEMA_01":  system/******** directory=sha dumpfile=schema_scott.dmp schemas=scott 
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Processing object type SCHEMA_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/ROLE_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
Master table "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_SCHEMA_01 is:
  /u03/expdp_bkp/schema_scott.dmp
Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed at Sat Oct 18 17:13:50 2025 elapsed 0 00:00:42

[oracle@localhost expdp_bkp]$ 


[oracle@localhost expdp_bkp]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost expdp_bkp]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Oct 18 17:15:02 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> !
[oracle@localhost expdp_bkp]$ crontab -l
22 16 * * * /u03/rmanbackup.sh > /u03/output.log
[oracle@localhost expdp_bkp]$ crontab -e
crontab: installing new crontab
[oracle@localhost expdp_bkp]$ 

[oracle@localhost expdp_bkp]$ ll
total 444
-rw-rw-r--. 1 oracle oracle    437 Oct 18 17:23 export.log
-rw-r--r--. 1 oracle oracle    465 Oct 18 17:23 output.log
-rw-rw----. 1 oracle oracle 442368 Oct 18 17:13 schema_scott.dmp
-rwxrwxr-x. 1 oracle oracle    192 Oct 18 17:12 schema_scott.sh***</pre>

















