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



> > > > > > > > > BACKUP DATABASE 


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



> > > > > > > > Backup spfile 


RMAN> backup spfile;

Starting backup at 11-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current SPFILE in backup set
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnsnf_TAG20250911T150847_nd565812_.bkp tag=TAG20250911T150847 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:02
Finished backup at 11-SEP-25

Starting Control File and SPFILE Autobackup at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555329_nd5659f7_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 11-SEP-25




> > > > > > Backup control file



RMAN> backup current controlfile;

Starting backup at 11-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current control file in backup set
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_ncnnf_TAG20250911T151047_nd56914s_.bkp tag=TAG20250911T151047 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 11-SEP-25

Starting Control File and SPFILE Autobackup at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555450_nd5692lb_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 11-SEP-25



> > > > > > > specific datafile 



RMAN> backup datafile'/u01/app/oracle/oradata/PROD/moon01.dbf';

Starting backup at 11-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/moon01.dbf
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T151648_nd56n8q1_.bkp tag=TAG20250911T151648 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 11-SEP-25

Starting Control File and SPFILE Autobackup at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555809_nd56nb3r_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 11-SEP-25


> > > > > > datafile by file id 


RMAN> backup datafile 8;

Starting backup at 11-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/danav01.dbf
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnndf_TAG20250911T151836_nd56qny0_.bkp tag=TAG20250911T151836 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 11-SEP-25

Starting Control File and SPFILE Autobackup at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211555918_nd56qpbv_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 11-SEP-25



> > > > > > > Backup database plus archive log



RMAN> backup database plus archivelog;


Starting backup at 11-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1203789445
input archived log thread=1 sequence=6 RECID=2 STAMP=1203791824
input archived log thread=1 sequence=7 RECID=3 STAMP=1203969559
input archived log thread=1 sequence=8 RECID=4 STAMP=1204981954
input archived log thread=1 sequence=9 RECID=5 STAMP=1204982681
input archived log thread=1 sequence=10 RECID=6 STAMP=1204998702
input archived log thread=1 sequence=11 RECID=7 STAMP=1204999722
input archived log thread=1 sequence=12 RECID=8 STAMP=1205478981
input archived log thread=1 sequence=13 RECID=9 STAMP=1205479284
input archived log thread=1 sequence=14 RECID=10 STAMP=1205512144
input archived log thread=1 sequence=15 RECID=11 STAMP=1205518573
input archived log thread=1 sequence=16 RECID=12 STAMP=1205519901
input archived log thread=1 sequence=17 RECID=13 STAMP=1205520077
input archived log thread=1 sequence=18 RECID=14 STAMP=1205521417
input archived log thread=1 sequence=19 RECID=15 STAMP=1205523640
input archived log thread=1 sequence=20 RECID=16 STAMP=1205528358
input archived log thread=1 sequence=21 RECID=17 STAMP=1205680977
input archived log thread=1 sequence=22 RECID=18 STAMP=1205688630
input archived log thread=1 sequence=23 RECID=19 STAMP=1206000281
input archived log thread=1 sequence=24 RECID=20 STAMP=1206345494
input archived log thread=1 sequence=25 RECID=21 STAMP=1206347687
input archived log thread=1 sequence=26 RECID=22 STAMP=1206389145
input archived log thread=1 sequence=27 RECID=23 STAMP=1206520283
input archived log thread=1 sequence=28 RECID=24 STAMP=1206539177
input archived log thread=1 sequence=29 RECID=25 STAMP=1206540774
input archived log thread=1 sequence=30 RECID=26 STAMP=1206549745
input archived log thread=1 sequence=31 RECID=27 STAMP=1206779847
input archived log thread=1 sequence=32 RECID=28 STAMP=1206867632
input archived log thread=1 sequence=33 RECID=29 STAMP=1206871007
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_annnn_TAG20250911T152045_nd56vp0q_.bkp tag=TAG20250911T152045 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:08
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=34 RECID=30 STAMP=1207244440
input archived log thread=1 sequence=35 RECID=31 STAMP=1208195622
input archived log thread=1 sequence=36 RECID=32 STAMP=1208245044
input archived log thread=1 sequence=37 RECID=33 STAMP=1208515906
input archived log thread=1 sequence=38 RECID=34 STAMP=1208515943
input archived log thread=1 sequence=39 RECID=35 STAMP=1208546495
input archived log thread=1 sequence=40 RECID=36 STAMP=1208674368
input archived log thread=1 sequence=41 RECID=37 STAMP=1208969025
input archived log thread=1 sequence=42 RECID=38 STAMP=1208970379
input archived log thread=1 sequence=43 RECID=39 STAMP=1209027105
input archived log thread=1 sequence=44 RECID=40 STAMP=1209305248
input archived log thread=1 sequence=45 RECID=41 STAMP=1209306244
input archived log thread=1 sequence=46 RECID=42 STAMP=1209306757
input archived log thread=1 sequence=47 RECID=43 STAMP=1209309014
input archived log thread=1 sequence=48 RECID=44 STAMP=1209382257
input archived log thread=1 sequence=49 RECID=45 STAMP=1209453674
input archived log thread=1 sequence=50 RECID=46 STAMP=1209453744
input archived log thread=1 sequence=51 RECID=47 STAMP=1209490570
input archived log thread=1 sequence=52 RECID=48 STAMP=1209492718
input archived log thread=1 sequence=53 RECID=49 STAMP=1209565456
input archived log thread=1 sequence=54 RECID=50 STAMP=1209584774
input archived log thread=1 sequence=55 RECID=51 STAMP=1209716207
input archived log thread=1 sequence=56 RECID=52 STAMP=1209750055
input archived log thread=1 sequence=57 RECID=53 STAMP=1209995290
input archived log thread=1 sequence=58 RECID=54 STAMP=1209995330
input archived log thread=1 sequence=59 RECID=55 STAMP=1210001908
input archived log thread=1 sequence=60 RECID=56 STAMP=1210253553
input archived log thread=1 sequence=61 RECID=57 STAMP=1210422959
input archived log thread=1 sequence=62 RECID=58 STAMP=1210422995
input archived log thread=1 sequence=63 RECID=59 STAMP=1211214302
input archived log thread=1 sequence=64 RECID=60 STAMP=1211218467
input archived log thread=1 sequence=65 RECID=61 STAMP=1211218902
input archived log thread=1 sequence=66 RECID=62 STAMP=1211220847
input archived log thread=1 sequence=67 RECID=63 STAMP=1211267015
input archived log thread=1 sequence=68 RECID=64 STAMP=1211437584
input archived log thread=1 sequence=69 RECID=65 STAMP=1211554132
input archived log thread=1 sequence=70 RECID=66 STAMP=1211556045
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_annnn_TAG20250911T152045_nd56vxb4_.bkp tag=TAG20250911T152045 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
Finished backup at 11-SEP-25

Starting backup at 11-SEP-25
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
channel ORA_DISK_1: starting piece 1 at 11-SEP-25




> > > > > > > specific sequence number 



RMAN> backup archivelog sequence 69;

Starting backup at 11-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=69 RECID=65 STAMP=1211554132
channel ORA_DISK_1: starting piece 1 at 11-SEP-25
channel ORA_DISK_1: finished piece 1 at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_annnn_TAG20250911T152323_nd570m7f_.bkp tag=TAG20250911T152323 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 11-SEP-25

Starting Control File and SPFILE Autobackup at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211556204_nd570nnj_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 11-SEP-25



> > > > > > Backup incremental level 0 database


RMAN> backup incremental level 0 database;

Starting backup at 11-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 0 datafile backup set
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
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_11/o1_mf_nnnd0_TAG20250911T152537_nd574sn9_.bkp tag=TAG20250911T152537 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 11-SEP-25

Starting Control File and SPFILE Autobackup at 11-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_11/o1_mf_s_1211556362_nd575m2t_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 11-SEP-25








