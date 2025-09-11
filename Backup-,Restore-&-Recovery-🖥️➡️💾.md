# Backup 
> A backup is simply a copy of the database files (spfile, datafiles, control files, redo logs, etc.) taken at a certain point in time.
> Reason:-
To protect against data loss ( hardware failure, virus attack, human error )
Disaster recovery ( servr crash )
Business continuty


## types of backup 

1. Physical Backup

> Involves copying actual database files ( spfile, control file, datafile )
> it is taken block by block

2. logical backup

> Involves extracting logical objects ( sql statement, tablespace, schemas, tables ) instead of copying files.


1. Cold Backup

> Backup taken when the database is shut down (not open for users).
> It is a consistent backup because no transactions are happening.
> we have to put the database in no archive log mode 

2. Hot backup

> Backup taken while the database is running and available for users.
> it is a inconsistant backup , but can be made consistent using redo/archived logs.

> > > Incremental backup

> An incremental backup only backs up the data that has changed since the last backup ( blocks/tables )
> Level 0 Backup → Complete backup (baseline).
> Level 1 Backup → Only changed blocks after last backup.

> > > Differential Backup

> Differential Backup→ Changes since the last Level 0 or Level 1.
> Cumulative Backup → All changes since the last Level 0.

> > > > > > > RMAN  (Recovery Manager)

> RMAN is an Oracle tool used for backup, restore, and recovery of the Oracle Database.
> we take physical backup from RMAN
> it is a hot backup
> it takes backup block by block
> database must be in the archive 
> we take backup of 
spfile
control file 
datafile
tablespace
full database 
archive log 
full plus archive log
level 0 +tag
level 1 
 

# Restore

> Restore means bringing back the database files from a backup.
> If a file is lost, corrupted, or accidentally deleted, you restore it from the backup copy.

# Recovery

> Recovery means applying redo logs or archived logs to the restored files so that the database becomes consistent and up to date.
> This process rolls forward all the committed changes that happened after the backup.
> Recovery moves the database from the backup state to the latest consistent state.
> Making the database consistent & current


# how to take backup and restore it ( Using RMAN tool )


> first of all we check the database is it in archive mode 
> > > > > command



SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     66
Next log sequence to archive   69
Current log sequence	       69


> If the database is in no archive mode then follow the step given below 

* shut down the daatabase
* startup in mount mode 
> > > > > command 



SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  939524096 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> alter database archivelog;

Database altered.

SQL> alter database open;

Database altered.

SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     66
Next log sequence to archive   69
Current log sequence	       69



> > > > > > > No archive to Archive mode 

SQL> shu immediate
ORA-01507: database not mounted


ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  939524096 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> alter database noarchivelog;

Database altered.

SQL> alter database open;

Database altered.

SQL> archive log list;
Database log mode	       No Archive Mode
Automatic archival	       Disabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     66
Current log sequence	       69



> > > > > > > > > BACKUP


[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ rman target/

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Sep 11 14:48:30 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup

Oracle instance started
database mounted
database opened

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                939524096 bytes
Database Buffers             587202560 bytes
Redo Buffers                   7876608 bytes

RMAN> backup database;

Starting backup at 11-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=70 device type=DISK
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
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T144922_nd550tw1_.bkp tag=TAG20250911T144922 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 11-SEP-25

Starting Control File and SPFILE Autobackup at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211554188_nd551nh6_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 11-SEP-25

RMAN> 




> > > > > > > Physical backup location


[oracle@localhost ~]$ cd /u01/app/oracle/fast_recovery_area/PROD
[oracle@localhost PROD]$ ll
total 10456
drwxr-x---. 31 oracle oinstall     4096 Sep 11 14:16 archivelog
drwxr-x---. 10 oracle oinstall     4096 Sep 11 14:49 autobackup
drwxr-x---.  4 oracle oinstall       42 Sep 11 14:49 backupset
-rw-r-----.  1 oracle oinstall 10698752 Sep 11 14:53 control02.ctl
drwxr-x---.  2 oracle oinstall        6 Jun 11 06:25 onlinelog
[oracle@localhost PROD]$ cd autobackup
[oracle@localhost autobackup]$ ll
total 4
drwxr-x---. 2 oracle oinstall   86 Jul  3 21:14 2025_07_03
drwxr-x---. 2 oracle oinstall   46 Jul  5 15:42 2025_07_05
drwxr-x---. 2 oracle oinstall   46 Jul 13 20:15 2025_07_13
drwxr-x---. 2 oracle oinstall   86 Jul 15 13:56 2025_07_15
drwxr-x---. 2 oracle oinstall   86 Aug 24 14:44 2025_08_24
drwxr-x---. 2 oracle oinstall 4096 Aug 29 13:31 2025_08_29
drwxr-x---. 2 oracle oinstall   46 Sep 10 06:29 2025_09_10
drwxr-x---. 2 oracle oinstall   46 Sep 11 14:49 2025_09_11
[oracle@localhost autobackup]$ cd 2025_09_11
[oracle@localhost 2025_09_11]$ ll
total 10560
-rw-r-----. 1 oracle oinstall 10813440 Sep 11 14:49 o1_mf_s_1211554188_nd551nh6_.bkp
[oracle@localhost 2025_09_11]$ cd ..
[oracle@localhost autobackup]$ cd ..
[oracle@localhost PROD]$ cd backupset
[oracle@localhost backupset]$ ll
total 0
drwxr-x---. 2 oracle oinstall 58 Sep 10 06:28 2025_09_10
drwxr-x---. 2 oracle oinstall 58 Sep 11 14:49 2025_09_11
[oracle@localhost backupset]$ cd 2025_09_11
[oracle@localhost 2025_09_11]$ ll
total 1293424
-rw-r-----. 1 oracle oinstall 1324466176 Sep 11 14:49 o1_mf_nnndf_TAG20250911T144922_nd550tw1_.bkp

























