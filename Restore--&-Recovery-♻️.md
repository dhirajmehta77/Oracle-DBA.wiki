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
> > > > > > command 


[oracle@localhost 2025_09_11]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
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
[oracle@localhost dbs]$ rm spfileprod.ora



> > > > > Restore


[oracle@localhost ~]$ . oraenv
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
Finished restore at 11-SEP-25




# How to restore control file 


you must have backup of control file and if you already have control file then remove it first
> > > > > > command 


[oracle@localhost ~]$ cd /u01/app/oracle/oradata/PROD/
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
[oracle@localhost PROD]$ 



> > > > > > > Restore


[oracle@localhost ~]$ . oraenv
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
=======================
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

RMAN> 


# How to restore Data file file


you must have backup of data file and if you already have data file then remove it first
> > > > > > command 



[oracle@localhost oracle]$ cd /u01/app/oracle/oradata/PROD/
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
[oracle@localhost PROD]$ rm -fr *.dbf



> > > > > Restore



RMAN> shutdown immediate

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

Statement processed












