# Restore

> Restore means bringing back the database files from a backup.
> If a file is lost, corrupted, or accidentally deleted, you restore it from the backup copy.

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
















