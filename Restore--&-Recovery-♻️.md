# Restore

> Restore means bringing back the database files from a backup.
> If a file is lost, corrupted, or accidentally deleted, you restore it from the backup copy.

# Recovery

> Recovery means applying redo logs or archived logs to the restored files so that the database becomes consistent and up to date.
> This process rolls forward all the committed changes that happened after the backup.
> Recovery moves the database from the backup state to the latest consistent state.
> Making the database consistent & current

# How to restore spfile 


you must have backup of spfile and if you already have spfile/pfile then remove it first
> command 



<pre>***[oracle@localhost 2025_09_11]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 10500
-rw-r--r--. 1 oracle oinstall     1197 Aug  8 07:07 \
-rw-r--r--. 1 oracle oinstall      842 Aug 10 08:06 19cdba.sql
-rw-r--r--. 1 oracle oinstall     1198 Aug  8 07:12 19cdbs.sql
-rw-rw----. 1 oracle oinstall     1544 Aug 10 09:10 hc_EARTH.dat
-rw-rw----. 1 oracle oinstall     1544 Aug 10 06:41 hc_ORCL.dat
-rw-rw----. 1 oracle oinstall     1544 Sep 11 14:48 hc_prod.dat
-rw-r--r--. 1 oracle oinstall      327 Aug 10 08:02 initEARTH.ora
-rwxr-xr-x. 1 oracle oinstall     3079 Aug  6 15:23 init.ora
-rw-r--r--. 1 oracle oinstall     1231 Aug  8 07:13 initORCL.ora
-rw-r-----. 1 oracle oinstall       24 Aug 10 08:09 lkEARTH
-rw-r-----. 1 oracle oinstall       24 Jun 11 06:24 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Jun 11 06:26 orapwprod
-rw-r-----. 1 oracle oinstall 10698752 Sep 11 15:26 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Sep 11 14:48 spfileprod.ora
[oracle@localhost dbs]$ rm spfileprod.ora ***</pre>


> Restore


 <pre>***[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ rman target/

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Sep 11 16:10:40 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup nomount

startup failed: ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora'

starting Oracle instance without parameter file for retrieval of spfile
Oracle instance started

Total System Global Area    1073737800 bytes

Fixed Size                     8904776 bytes
Variable Size                276824064 bytes
Database Buffers             784334848 bytes
Redo Buffers                   3674112 bytes

RMAN> restore spfile from'/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211554188_nd551nh6_.bkp';

Starting restore at 11-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring spfile from AUTOBACKUP /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211554188_nd551nh6_.bkp
channel ORA_DISK_1: SPFILE restore from AUTOBACKUP complete
Finished restore at 11-SEP-25***</pre>


# How to restore control file 


you must have backup of control file and if you already have control file then remove it first
> command 


 <pre>***[oracle@localhost ~]$ cd /u01/app/oracle/oradata/PROD/
[oracle@localhost PROD]$ ll
total 4920980
-rw-r-----. 1 oracle oinstall   10698752 Sep 11 16:08 control01.ctl
-rw-r-----. 1 oracle oinstall   10493952 Sep 11 15:25 danav01.dbf
-rw-r-----. 1 oracle oinstall   10493952 Sep 11 15:25 moon001.dbf
-rw-r-----. 1 oracle oinstall   10493952 Sep 11 15:25 moon01.dbf
-rw-r-----. 1 oracle oinstall  209715712 Sep 11 15:21 redo01.log
-rw-r-----. 1 oracle oinstall  209715712 Sep 11 16:08 redo02.log
-rw-r-----. 1 oracle oinstall  209715712 Sep 11 14:48 redo03.log
-rw-r-----. 1 oracle oinstall   20972032 Sep 11 15:20 reuse02.log
-rw-r-----. 1 oracle oinstall  650125312 Sep 11 16:06 sysaux01.dbf
-rw-r-----. 1 oracle oinstall  954212352 Sep 11 16:07 system01.dbf
-rw-r-----. 1 oracle oinstall   33562624 Sep  7 18:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 1073750016 Sep 11 16:07 undotbs001.dbf
-rw-r-----. 1 oracle oinstall 1073750016 Sep 11 16:06 undotbs001.df
-rw-r-----. 1 oracle oinstall  356524032 Sep 11 16:07 undotbs01.dbf
-rw-r-----. 1 oracle oinstall    5251072 Sep 11 15:25 users01.dbf
-rw-r-----. 1 oracle oinstall  209723392 Sep 11 15:25 zudio01.dbf
-rw-r-----. 1 oracle oinstall   20979712 Sep 11 15:25 zudio02.dbf
[oracle@localhost PROD]$ rm control01.ctl
[oracle@localhost PROD]$ cd ..
[oracle@localhost oradata]$ cd ..
[oracle@localhost oracle]$ cd /u01/app/oracle/fast_recovery_area/PROD/
[oracle@localhost PROD]$ ll
total 10452
drwxr-x---. 9 oracle oinstall     4096 Sep 11 15:26 archivelog
drwxr-x---. 6 oracle oinstall       78 Sep 11 15:26 autobackup
drwxr-x---. 4 oracle oinstall       42 Sep 11 14:49 backupset
-rw-r-----. 1 oracle oinstall 10698752 Sep 11 16:08 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Jun 11 06:25 onlinelog
[oracle@localhost PROD]$ rm control02.ctl
[oracle@localhost PROD]$***</pre>



> Restore


<pre>***[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ rman target/

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Sep 11 17:37:21 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup nomount

Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                939524096 bytes
Database Buffers             587202560 bytes
Redo Buffers                   7876608 bytes

RMAN> restore controlfile from'/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211554188_nd551nh6_.bkp';

Starting restore at 11-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK

channel ORA_DISK_1: restoring control file
channel ORA_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/PROD/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/PROD/control02.ctl
output file name=/u01/doom/control03.ctl
Finished restore at 11-SEP-25

RMAN> alter database mount;

released channel: ORA_DISK_1
Statement processed

RMAN> restore database;

Starting restore at 11-SEP-25
Starting implicit crosscheck backup at 11-SEP-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=38 device type=DISK
Crosschecked 14 objects
Finished implicit crosscheck backup at 11-SEP-25

Starting implicit crosscheck copy at 11-SEP-25
using channel ORA_DISK_1
Finished implicit crosscheck copy at 11-SEP-25

searching for all files in the recovery area
cataloging files...
cataloging done

List of Cataloged Files

File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_70_nd56vof7_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_71_nd56wy9k_.arc
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211554188_nd551nh6_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555329_nd5659f7_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555450_nd5692lb_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555809_nd56nb3r_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555918_nd56qpbv_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211556087_nd56x054_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211556204_nd570nnj_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211556362_nd575m2t_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnsnf_TAG20250911T150847_nd565812_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_ncnnf_TAG20250911T151047_nd56914s_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T151648_nd56n8q1_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T151836_nd56qny0_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_annnn_TAG20250911T152045_nd56vp0q_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_annnn_TAG20250911T152045_nd56vxb4_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T152100_nd56w539_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_annnn_TAG20250911T152126_nd56wylr_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_annnn_TAG20250911T152323_nd570m7f_.bkp
File Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnnd0_TAG20250911T152537_nd574sn9_.bkp

using channel ORA_DISK_1

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PROD/system01.dbf
channel ORA_DISK_1: restoring datafile 00002 to /u01/app/oracle/oradata/PROD/moon001.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PROD/sysaux01.dbf
channel ORA_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PROD/undotbs01.dbf
channel ORA_DISK_1: restoring datafile 00005 to /u01/app/oracle/oradata/PROD/moon01.dbf
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: restoring datafile 00008 to /u01/app/oracle/oradata/PROD/danav01.dbf
channel ORA_DISK_1: restoring datafile 00009 to /u01/app/oracle/oradata/PROD/zudio01.dbf
channel ORA_DISK_1: restoring datafile 00010 to /u01/app/oracle/oradata/PROD/zudio02.dbf
channel ORA_DISK_1: restoring datafile 00011 to /u01/app/oracle/oradata/PROD/undotbs001.df
channel ORA_DISK_1: restoring datafile 00012 to /u01/app/oracle/oradata/PROD/undotbs001.dbf
channel ORA_DISK_1: reading from backup piece /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnnd0_TAG20250911T152537_nd574sn9_.bkp
channel ORA_DISK_1: piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnnd0_TAG20250911T152537_nd574sn9_.bkp tag=TAG20250911T152537
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:25
Finished restore at 11-SEP-25

RMAN> recover database;

Starting recover at 11-SEP-25
using channel ORA_DISK_1

starting media recovery

archived log for thread 1 with sequence 70 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_70_nd56vof7_.arc
archived log for thread 1 with sequence 71 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_71_nd56wy9k_.arc
archived log for thread 1 with sequence 72 is already on disk as file /u01/app/oracle/oradata/PROD/redo02.log
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_70_nd56vof7_.arc thread=1 sequence=70
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_71_nd56wy9k_.arc thread=1 sequence=71
archived log file name=/u01/app/oracle/oradata/PROD/redo02.log thread=1 sequence=72
media recovery complete, elapsed time: 00:00:01
Finished recover at 11-SEP-25

RMAN> alter database open resetlogs;

Statement processed

RMAN>***</pre>


# How to restore Data file file


you must have backup of data file and if you already have data file then remove it first
> command 



<pre>***[oracle@localhost oracle]$ cd /u01/app/oracle/oradata/PROD/
[oracle@localhost PROD]$ ll
total 4920980
-rw-r-----. 1 oracle oinstall   10698752 Sep 11 17:50 control01.ctl
-rw-r-----. 1 oracle oinstall   10493952 Sep 11 17:49 danav01.dbf
-rw-r-----. 1 oracle oinstall   10493952 Sep 11 17:49 moon001.dbf
-rw-r-----. 1 oracle oinstall   10493952 Sep 11 17:49 moon01.dbf
-rw-r-----. 1 oracle oinstall  209715712 Sep 11 17:49 redo01.log
-rw-r-----. 1 oracle oinstall  209715712 Sep 11 17:47 redo02.log
-rw-r-----. 1 oracle oinstall  209715712 Sep 11 17:47 redo03.log
-rw-r-----. 1 oracle oinstall   20972032 Sep 11 17:47 reuse02.log
-rw-r-----. 1 oracle oinstall  650125312 Sep 11 17:49 sysaux01.dbf
-rw-r-----. 1 oracle oinstall  954212352 Sep 11 17:49 system01.dbf
-rw-r-----. 1 oracle oinstall   33562624 Sep  7 18:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 1073750016 Sep 11 17:49 undotbs001.dbf
-rw-r-----. 1 oracle oinstall 1073750016 Sep 11 17:49 undotbs001.df
-rw-r-----. 1 oracle oinstall  356524032 Sep 11 17:49 undotbs01.dbf
-rw-r-----. 1 oracle oinstall    5251072 Sep 11 17:49 users01.dbf
-rw-r-----. 1 oracle oinstall  209723392 Sep 11 17:49 zudio01.dbf
-rw-r-----. 1 oracle oinstall   20979712 Sep 11 17:49 zudio02.dbf
[oracle@localhost PROD]$ rm -fr *.dbf***</pre>



> Restore

<pre>***RMAN> shutdown immediate

database closed
database dismounted
Oracle instance shut down

RMAN> startup mount

connected to target database (not started)
Oracle instance started
database mounted

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                939524096 bytes
Database Buffers             587202560 bytes
Redo Buffers                   7876608 bytes

RMAN> restore database;

Starting restore at 11-SEP-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=34 device type=DISK

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PROD/system01.dbf
channel ORA_DISK_1: restoring datafile 00002 to /u01/app/oracle/oradata/PROD/moon001.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PROD/sysaux01.dbf
channel ORA_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PROD/undotbs01.dbf
channel ORA_DISK_1: restoring datafile 00005 to /u01/app/oracle/oradata/PROD/moon01.dbf
channel ORA_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: restoring datafile 00008 to /u01/app/oracle/oradata/PROD/danav01.dbf
channel ORA_DISK_1: restoring datafile 00009 to /u01/app/oracle/oradata/PROD/zudio01.dbf
channel ORA_DISK_1: restoring datafile 00010 to /u01/app/oracle/oradata/PROD/zudio02.dbf
channel ORA_DISK_1: restoring datafile 00011 to /u01/app/oracle/oradata/PROD/undotbs001.df
channel ORA_DISK_1: restoring datafile 00012 to /u01/app/oracle/oradata/PROD/undotbs001.dbf
channel ORA_DISK_1: reading from backup piece /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnnd0_TAG20250911T152537_nd574sn9_.bkp
channel ORA_DISK_1: piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnnd0_TAG20250911T152537_nd574sn9_.bkp tag=TAG20250911T152537
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: restore complete, elapsed time: 00:00:25
Finished restore at 11-SEP-25

RMAN> recover database;

Starting recover at 11-SEP-25
using channel ORA_DISK_1

starting media recovery

archived log for thread 1 with sequence 72 is already on disk as file /u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_72_nd5hfwmf_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/PROD/archivelog/2025_09_11/o1_mf_1_72_nd5hfwmf_.arc thread=1 sequence=72
media recovery complete, elapsed time: 00:00:01
Finished recover at 11-SEP-25

RMAN> alter database open;

Statement processed***</pre>


# How to restore database from one server to another server


> > server - 1
> first of all we take backup database plus archivelog
> copy autobackup and backupset in shared folder
> scp password file


<pre>***RMAN> backup database plus archivelog;


Starting backup at 13-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=65 RECID=61 STAMP=1211218902
input archived log thread=1 sequence=66 RECID=62 STAMP=1211220847
input archived log thread=1 sequence=67 RECID=63 STAMP=1211267015
input archived log thread=1 sequence=68 RECID=64 STAMP=1211437584
input archived log thread=1 sequence=69 RECID=76 STAMP=1211564820
input archived log thread=1 sequence=70 RECID=77 STAMP=1211564821
input archived log thread=1 sequence=71 RECID=74 STAMP=1211564820
input archived log thread=1 sequence=72 RECID=75 STAMP=1211564820
channel ORA_DISK_1: starting piece 1 at 13-SEP-25
channel ORA_DISK_1: finished piece 1 at 13-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_13/o1_mf_annnn_TAG20250913T055851_nd9gp451_.bkp tag=TAG20250913T055851 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=1 RECID=78 STAMP=1211694824
input archived log thread=1 sequence=2 RECID=79 STAMP=1211695131
channel ORA_DISK_1: starting piece 1 at 13-SEP-25
channel ORA_DISK_1: finished piece 1 at 13-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_13/o1_mf_annnn_TAG20250913T055851_nd9gp5bq_.bkp tag=TAG20250913T055851 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 13-SEP-25

Starting backup at 13-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/undotbs001.df
input datafile file number=00012 name=/u01/app/oracle/oradata/PROD/undotbs001.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/zudio01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/zudio02.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/moon001.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/moon01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/danav01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 13-SEP-25
channel ORA_DISK_1: finished piece 1 at 13-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_13/o1_mf_nnndf_TAG20250913T055854_nd9gp77y_.bkp tag=TAG20250913T055854 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:16
Finished backup at 13-SEP-25

Starting backup at 13-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=3 RECID=80 STAMP=1211695150
channel ORA_DISK_1: starting piece 1 at 13-SEP-25
channel ORA_DISK_1: finished piece 1 at 13-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_13/o1_mf_annnn_TAG20250913T055910_nd9gppof_.bkp tag=TAG20250913T055910 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 13-SEP-25

Starting Control File and SPFILE Autobackup at 13-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_13/o1_mf_s_1211695151_nd9gprb8_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 13-SEP-25***</pre>

|||||  TAB -2 |||||



<pre>***[oracle@localhost ~]$ su - root
Password: 
Last login: Mon Aug 18 17:52:27 IST 2025 on pts/1
ABRT has detected 1 problem(s). For more info run: abrt-cli list --since 1755519747
[root@localhost ~]# df -h
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G  880M  944M  49% /dev/shm
tmpfs                1.8G  9.5M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   38G   25G   13G  67% /
/dev/sda1           1014M  235M  780M  24% /boot
/dev/mapper/ol-home   19G   41M   19G   1% /home
software             141G   46G   96G  33% /media/sf_software
tmpfs                365M   24K  365M   1% /run/user/54321
/dev/sr0              59M   59M     0 100% /run/media/oracle/VBox_GAs_7.1.12
tmpfs                365M     0  365M   0% /run/user/0
[root@localhost ~]# cd /u01/app/oracle/fast_recovery_area/PROD/
[root@localhost PROD]# ll
total 10448
drwxr-x---. 7 oracle oinstall       96 Sep 13 05:53 archivelog
drwxr-x---. 5 oracle oinstall       60 Sep 13 05:59 autobackup
drwxr-x---. 5 oracle oinstall       60 Sep 13 05:58 backupset
-rw-r-----. 1 oracle oinstall 10698752 Sep 13 06:03 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Jun 11 06:25 onlinelog
[root@localhost PROD]# cd autobackup
[root@localhost autobackup]# ll
total 0
drwxr-x---. 2 oracle oinstall  6 Sep 13 05:58 2025_09_10
drwxr-x---. 2 oracle oinstall  6 Sep 13 05:58 2025_09_11
drwxr-x---. 2 oracle oinstall 46 Sep 13 05:59 2025_09_13
[root@localhost autobackup]# cd 2025_09_13
[root@localhost 2025_09_13]# ll
total 10560
-rw-r-----. 1 oracle oinstall 10813440 Sep 13 05:59 o1_mf_s_1211695151_nd9gprb8_.bkp
[root@localhost 2025_09_13]# cd ..
[root@localhost autobackup]# cd ..
[root@localhost PROD]# ll
total 10448
drwxr-x---. 7 oracle oinstall       96 Sep 13 05:53 archivelog
drwxr-x---. 5 oracle oinstall       60 Sep 13 05:59 autobackup
drwxr-x---. 5 oracle oinstall       60 Sep 13 05:58 backupset
-rw-r-----. 1 oracle oinstall 10698752 Sep 13 06:06 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Jun 11 06:25 onlinelog
[root@localhost PROD]# cp -r autobackup /media/sf_software
[root@localhost PROD]# cp -rbackupset /media/sf_software
[root@localhost PROD]# cd /media/sf_software
[root@localhost sf_software]# ll
total 2987996
drwxrwx---. 1 root vboxsf          0 Sep 13 06:07 autobackup
drwxrwx---. 1 root vboxsf          0 Sep 13 06:08 backupset
-rwxrwx---. 1 root vboxsf 3059705302 Jun  8 22:39 LINUX.X64_193000_db_home.zip***</pre>


# How to create clone database 

> A clone database = a safe copy of production, mainly used for testing, learning, reporting, patching, or migration — without risking the original database

> server - 1
1. configure listener
2. backup database plus archivelog
3. scp password file to sever -2 


<pre>***[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 14 07:05:08 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  939524096 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> !netmgr

SQL> !lsnrctl start clone

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 07:10:53

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/clone/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1522)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.165.26.110)(PORT=1522)))
STATUS of the LISTENER
------------------------
Alias                     clone
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                14-SEP-2025 07:10:53
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/clone/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.165.26.110)(PORT=1522)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully

SQL> rman target /
SP2-0734: unknown command beginning "rman targe..." - rest of line ignored.
SQL> rman target/
SP2-0734: unknown command beginning "rman targe..." - rest of line ignored.
SQL> !rman target/

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Sep 14 07:12:07 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=615327088)


RMAN> backup database plus archivelog;


Starting backup at 14-SEP-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=75 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=65 RECID=61 STAMP=1211218902
input archived log thread=1 sequence=66 RECID=62 STAMP=1211220847
input archived log thread=1 sequence=67 RECID=63 STAMP=1211267015
input archived log thread=1 sequence=68 RECID=64 STAMP=1211437584
input archived log thread=1 sequence=69 RECID=76 STAMP=1211564820
input archived log thread=1 sequence=70 RECID=77 STAMP=1211564821
input archived log thread=1 sequence=71 RECID=74 STAMP=1211564820
input archived log thread=1 sequence=72 RECID=75 STAMP=1211564820
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T071238_ndd7dh3s_.bkp tag=TAG20250914T071238 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=1 RECID=78 STAMP=1211694824
input archived log thread=1 sequence=2 RECID=79 STAMP=1211695131
input archived log thread=1 sequence=3 RECID=80 STAMP=1211695150
input archived log thread=1 sequence=4 RECID=81 STAMP=1211785533
input archived log thread=1 sequence=5 RECID=82 STAMP=1211785957
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T071238_ndd7djfk_.bkp tag=TAG20250914T071238 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/undotbs001.df
input datafile file number=00012 name=/u01/app/oracle/oradata/PROD/undotbs001.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/zudio01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/zudio02.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/moon001.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/moon01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/danav01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T071241_ndd7dldm_.bkp tag=TAG20250914T071241 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 14-SEP-25

Starting backup at 14-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=6 RECID=83 STAMP=1211785977
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T071257_ndd7f218_.bkp tag=TAG20250914T071257 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211785979_ndd7f3m3_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

[oracle@localhost ~]$  cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 10504
-rw-r--r--. 1 oracle oinstall     1197 Aug  8 07:07 \
-rw-r--r--. 1 oracle oinstall      842 Aug 10 08:06 19cdba.sql
-rw-r--r--. 1 oracle oinstall     1198 Aug  8 07:12 19cdbs.sql
-rw-rw----. 1 oracle oinstall     1544 Aug 10 09:10 hc_EARTH.dat
-rw-rw----. 1 oracle oinstall     1544 Aug 10 06:41 hc_ORCL.dat
-rw-rw----. 1 oracle oinstall     1544 Sep 14 07:05 hc_prod.dat
-rw-r--r--. 1 oracle oinstall      327 Aug 10 08:02 initEARTH.ora
-rwxr-xr-x. 1 oracle oinstall     3079 Aug  6 15:23 init.ora
-rw-r--r--. 1 oracle oinstall     1231 Aug  8 07:13 initORCL.ora
-rw-r-----. 1 oracle oinstall       24 Sep 11 16:15 lkDUMMY
-rw-r-----. 1 oracle oinstall       24 Aug 10 08:09 lkEARTH
-rw-r-----. 1 oracle oinstall       24 Jun 11 06:24 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Jun 11 06:26 orapwprod
-rw-r-----. 1 oracle oinstall 10698752 Sep 14 07:12 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Sep 14 07:05 spfileprod.ora
[oracle@localhost dbs]$ vi orapwprod
[oracle@localhost dbs]$ scp orapwprod oracle@10.165.26.57:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
The authenticity of host '10.165.26.57 (10.165.26.57)' can't be established.
ECDSA key fingerprint is SHA256:4K7kEjzQLSNOK9DHaotWK6wD1xF+TNiGJPje6g53yTs.
ECDSA key fingerprint is MD5:46:d0:35:92:79:1e:98:48:57:74:1a:cc:fe:3f:97:b7.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '10.165.26.57' (ECDSA) to the list of known hosts.
oracle@10.165.26.57's password: 
orapwprod                                                                                                           100% 2048     2.0MB/s   00:00    
[oracle@localhost dbs]$***</pre>



> > server - 2
1. install linux 7.9
2. install 19c oracle ( set prerequisite )
3. vi /etc/oratab (add clone db name )
4. set the env and configure tnsnames
5. cp orapwprod orapwprodx
6. vi initprodx.ora 
7. create directory
8. startup nomount
9. rman target sys/oracle@prod
10. connect auxiliary sys/oracle
11.run the script 

<pre>***[oracle@localhost dbs]$ vi /etc/oratab
[oracle@localhost dbs]$ . oraenv
ORACLE_SID = [oracle] ? prodx
The Oracle base has been set to /u01/app/oracle
[oracle@localhost dbs]$ netmgr
[oracle@localhost dbs]$ tnsping prod

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 14-SEP-2025 07:39:02

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 10.165.26.110)(PORT = 1522))) (CONNECT_DATA = (SERVICE_NAME = prod)))
OK (10 msec)
[oracle@localhost dbs]$ ll
total 10384
-rw-rw----. 1 oracle oracle       1544 Sep 14 07:40 hc_moon.dat
-rw-rw----. 1 oracle oracle       1544 Sep 14 07:52 hc_prodx.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-rw-r--. 1 oracle oracle         17 Sep 14 07:31 initprodx.ora
-rw-r-----. 1 oracle oracle         24 Jul 17 20:46 lkMOON
-rw-r-----. 1 oracle oracle       2048 Jul 17 20:48 orapwmoon
-rw-r-----. 1 oracle oracle       2048 Sep 14 07:27 orapwprod
-rw-rw----. 1 oracle oracle   10600448 Sep 13 08:08 snapcf_moon.f
-rw-rw----. 1 oracle oracle       3584 Sep 14 06:27 spfilemoon.ora
[oracle@localhost dbs]$ cp orapwprod orapwprodx

[oracle@localhost fast_recovery_area]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 10372
-rw-rw----. 1 oracle oracle       1544 Sep 14 06:27 hc_moon.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oracle         24 Jul 17 20:46 lkMOON
-rw-r-----. 1 oracle oracle       2048 Jul 17 20:48 orapwmoon
-rw-rw----. 1 oracle oracle   10600448 Sep 13 08:08 snapcf_moon.f
-rw-rw----. 1 oracle oracle       3584 Sep 14 06:27 spfilemoon.ora
[oracle@localhost dbs]$ ls -ltr
total 10376
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oracle         24 Jul 17 20:46 lkMOON
-rw-r-----. 1 oracle oracle       2048 Jul 17 20:48 orapwmoon
-rw-rw----. 1 oracle oracle   10600448 Sep 13 08:08 snapcf_moon.f
-rw-rw----. 1 oracle oracle       1544 Sep 14 06:27 hc_moon.dat
-rw-rw----. 1 oracle oracle       3584 Sep 14 06:27 spfilemoon.ora
-rw-r-----. 1 oracle oracle       2048 Sep 14 07:27 orapwprod
[oracle@localhost dbs]$ vi initprodx.ora
[oracle@localhost dbs]$ ls -ltr
total 10380
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oracle         24 Jul 17 20:46 lkMOON
-rw-r-----. 1 oracle oracle       2048 Jul 17 20:48 orapwmoon
-rw-rw----. 1 oracle oracle   10600448 Sep 13 08:08 snapcf_moon.f
-rw-rw----. 1 oracle oracle       1544 Sep 14 06:27 hc_moon.dat
-rw-rw----. 1 oracle oracle       3584 Sep 14 06:27 spfilemoon.ora
-rw-r-----. 1 oracle oracle       2048 Sep 14 07:27 orapwprod
-rw-rw-r--. 1 oracle oracle         17 Sep 14 07:31 initprodx.ora


[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/admin/PRODX/adump /u01/app/oracle/oradata/PRODX/control01.ctl /u01/app/oracle/fast_recovery_area/PRODX/control02.ctl
[oracle@localhost dbs]$ ll
total 10380
-rw-rw----. 1 oracle oracle       1544 Sep 14 07:40 hc_moon.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-rw-r--. 1 oracle oracle         17 Sep 14 07:31 initprodx.ora
-rw-r-----. 1 oracle oracle         24 Jul 17 20:46 lkMOON
-rw-r-----. 1 oracle oracle       2048 Jul 17 20:48 orapwmoon
-rw-r-----. 1 oracle oracle       2048 Sep 14 07:27 orapwprod
-rw-rw----. 1 oracle oracle   10600448 Sep 13 08:08 snapcf_moon.f
-rw-rw----. 1 oracle oracle       3584 Sep 14 06:27 spfilemoon.ora
[oracle@localhost dbs]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 14 07:39:21 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup nomount
ORACLE instance started.

Total System Global Area  243268216 bytes
Fixed Size		    8895096 bytes
Variable Size		  180355072 bytes
Database Buffers	   50331648 bytes
Redo Buffers		    3686400 bytes
SQL> !
[oracle@localhost dbs]$ rman target sys/oracle@prod

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Sep 14 07:52:47 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=615327088)

RMAN> connect auxiliary sys/oracle

connected to auxiliary database: PROD (not mounted)
RMAN> RUN {
  DUPLICATE DATABASE TO prodx FROM ACTIVE DATABASE
  SPFILE
    PARAMETER_VALUE_CONVERT('prod','prodx')
    SET DB_FILE_NAME_CONVERT='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODX/'
    SET LOG_FILE_NAME_CONVERT='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODX/'
    SET CONTROL_FILES='/u01/app/oracle/oradata/PRODX/control01.ctl','/u01/app/oracle/fast_recovery_area/PRODX/control02.ctl'
    SET DB_NAME ='prodx'
  NOFILENAMECHECK;
}


