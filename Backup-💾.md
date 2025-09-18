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

> Involves extracting logical objects ( full, sql statement, tablespace, schemas, tables, SCN, row, network_link, timestamp, department ) instead of copying files.


1. Cold Backup

> Backup taken when the database is shut down (not open for users).
> It is a consistent backup because no transactions are happening.
> we have to put the database in no archive log mode 

2. Hot backup

> Backup taken while the database is running and available for users.
> it is a inconsistant backup , but can be made consistent using redo/archived logs.

> >  Incremental backup

> An incremental backup only backs up the data that has changed since the last backup ( blocks/tables )
> Level 0 Backup → Complete backup (baseline).
> Level 1 Backup → Only changed blocks after last backup.

> >  Differential Backup

> Differential Backup→ Changes since the last Level 0 or Level 1.
> Cumulative Backup → All changes since the last Level 0.

> >  RMAN  (Recovery Manager)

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
 

# how to take backup  ( Using RMAN tool )


>>  first of all we check the database is it in archive mode 
>  command



<pre>***SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     66
Next log sequence to archive   69
Current log sequence	       69***</pre>


> > If the database is in no archive mode then follow the step given below 

> shut down the daatabase
> startup in mount mode 
> command 



<pre>***SQL> shu immediate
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
Current log sequence	       69***</pre>



> No archive to Archive mode 

<pre>***SQL> shu immediate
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
Current log sequence	       69***</pre>



> BACKUP DATABASE 


<pre>***[oracle@localhost ~]$ . oraenv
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
Finished Control File and SPFILE Autobackup at 11-SEP-25***</pre>




> Physical backup location


<pre>***[oracle@localhost ~]$ cd /u01/app/oracle/fast_recovery_area/PROD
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
-rw-r-----. 1 oracle oinstall 1324466176 Sep 11 14:49 o1_mf_nnndf_TAG20250911T144922_nd550tw1_.bkp***</pre>



> Backup spfile 


<pre>***RMAN> backup spfile;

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
Finished Control File and SPFILE Autobackup at 11-SEP-25***</pre>




> Backup control file



<pre>***RMAN> backup current controlfile;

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
Finished Control File and SPFILE Autobackup at 11-SEP-25***</pre>



> specific datafile 



<pre>***RMAN> backup datafile'/u01/app/oracle/oradata/PROD/moon01.dbf';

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
Finished Control File and SPFILE Autobackup at 11-SEP-25***</pre>


> datafile by file id 


<pre>***RMAN> backup datafile 8;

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
Finished Control File and SPFILE Autobackup at 11-SEP-25***</pre>



> Backup database plus archive log



<pre>***RMAN> backup database plus archivelog;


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
channel ORA_DISK_1: starting piece 1 at 11-SEP-25***</pre>




> specific sequence number 



<pre>***RMAN> backup archivelog sequence 69;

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
Finished Control File and SPFILE Autobackup at 11-SEP-25***</pre>



> Backup incremental level 0 database


<pre>***RMAN> backup incremental level 0 database;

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
Finished Control File and SPFILE Autobackup at 11-SEP-25***</pre>



# How to take logical backup through expdp & impdp


1. expdp (Export Data Pump)

> Used to export (take out) data from an Oracle database.
> The exported data is stored in a dump file (.dmp) and details in a log file (.log).
> Commonly used for logical backups or moving data to another database.

2. impdp (Import Data Pump)

> Used to import (bring in) data into the Oracle database.
> Reads from the dump file created by expdp and loads it into the database.




> full backup
<pre>***</pre>

> TAB - 1

<pre>***[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Sep 18 17:55:34 2025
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
SQL> create directory sha as '/u02/expdp_bkp';   

Directory created.

SQL> grant read,write on directory sha to system;

Grant succeeded.



> TAB - 2


<pre>***[oracle@localhost ~]$ su - root
Password: 
Last login: Wed Sep 17 15:31:03 IST 2025 on pts/2
[root@localhost ~]# mkdir -p /u02/expdp_bkp
[root@localhost ~]# chown -R oracle:oinstall /u02
[root@localhost ~]# chmod -R 775 /u02
[root@localhost ~]# cd /u02
[root@localhost u02]# ll
total 0
drwxrwxr-x. 2 oracle oinstall 6 Sep 18 17:57 expdp_bkp
[root@localhost u02]# cd expdp_bkp
[root@localhost expdp_bkp]# . oraenv
ORACLE_SID = [root] ? prod
The Oracle base has been set to /u01/app/oracle
[root@localhost expdp_bkp]# expdp system/oracle directory=sha dumpfile=full_prod.dmp logfile=full_prod.log full=y

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 18:06:41 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_FULL_01":  system/******** directory=sha dumpfile=full_prod.dmp logfile=full_prod.log full=y 
Processing object type DATABASE_EXPORT/EARLY_OPTIONS/VIEWS_AS_TABLES/TABLE_DATA
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/TABLE_DATA
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/VIEWS_AS_TABLES/TABLE_DATA
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/TABLE_DATA
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type DATABASE_EXPORT/STATISTICS/MARKER
Processing object type DATABASE_EXPORT/PRE_SYSTEM_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/PRE_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/TABLESPACE
Processing object type DATABASE_EXPORT/PROFILE
Processing object type DATABASE_EXPORT/SCHEMA/USER
Processing object type DATABASE_EXPORT/RADM_FPTM
Processing object type DATABASE_EXPORT/GRANT/SYSTEM_GRANT/PROC_SYSTEM_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/GRANT/SYSTEM_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/ROLE_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/DEFAULT_ROLE
Processing object type DATABASE_EXPORT/SCHEMA/ON_USER_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/TABLESPACE_QUOTA
Processing object type DATABASE_EXPORT/RESOURCE_COST
Processing object type DATABASE_EXPORT/TRUSTED_DB_LINK
Processing object type DATABASE_EXPORT/SCHEMA/SEQUENCE/SEQUENCE
Processing object type DATABASE_EXPORT/DIRECTORY/DIRECTORY
Processing object type DATABASE_EXPORT/DIRECTORY/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type DATABASE_EXPORT/SYSTEM_PROCOBJACT/PRE_SYSTEM_ACTIONS/PROCACT_SYSTEM
Processing object type DATABASE_EXPORT/SYSTEM_PROCOBJACT/PROCOBJ
Processing object type DATABASE_EXPORT/SYSTEM_PROCOBJACT/POST_SYSTEM_ACTIONS/PROCACT_SYSTEM
Processing object type DATABASE_EXPORT/SCHEMA/PROCACT_SCHEMA
Processing object type DATABASE_EXPORT/EARLY_OPTIONS/VIEWS_AS_TABLES/TABLE
Processing object type DATABASE_EXPORT/EARLY_POST_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/TABLE
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/VIEWS_AS_TABLES/TABLE
Processing object type DATABASE_EXPORT/NORMAL_POST_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/TABLE
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/COMMENT
Processing object type DATABASE_EXPORT/SCHEMA/PROCEDURE/PROCEDURE
Processing object type DATABASE_EXPORT/SCHEMA/PROCEDURE/ALTER_PROCEDURE
Processing object type DATABASE_EXPORT/SCHEMA/VIEW/VIEW
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/INDEX/INDEX
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/CONSTRAINT/CONSTRAINT
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/CONSTRAINT/REF_CONSTRAINT
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/TRIGGER
Processing object type DATABASE_EXPORT/FINAL_POST_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/AUDIT_UNIFIED/AUDIT_POLICY_ENABLE
Processing object type DATABASE_EXPORT/POST_SYSTEM_IMPCALLOUT/MARKER
. . exported "SYS"."KU$_USER_MAPPING_VIEW"               6.140 KB      42 rows
. . exported "AUDSYS"."AUD$UNIFIED":"SYS_P181"           136.4 KB     164 rows
. . exported "AUDSYS"."AUD$UNIFIED":"SYS_P621"           57.02 KB      16 rows
. . exported "AUDSYS"."AUD$UNIFIED":"SYS_P381"           52.98 KB       7 rows
. . exported "SYSTEM"."REDO_DB"                          25.59 KB       1 rows
. . exported "WMSYS"."WM$WORKSPACES_TABLE$"              12.10 KB       1 rows
. . exported "WMSYS"."WM$HINT_TABLE$"                    9.984 KB      97 rows
. . exported "LBACSYS"."OLS$INSTALLATIONS"               6.960 KB       2 rows
. . exported "WMSYS"."WM$WORKSPACE_PRIV_TABLE$"          7.078 KB      11 rows
. . exported "SYS"."DAM_CONFIG_PARAM$"                   6.531 KB      14 rows
. . exported "SYS"."TSDP_SUBPOL$"                        6.328 KB       1 rows
. . exported "WMSYS"."WM$NEXTVER_TABLE$"                 6.375 KB       1 rows
. . exported "LBACSYS"."OLS$PROPS"                       6.234 KB       5 rows
. . exported "WMSYS"."WM$ENV_VARS$"                      6.015 KB       3 rows
. . exported "SYS"."TSDP_PARAMETER$"                     5.953 KB       1 rows
. . exported "SYS"."TSDP_POLICY$"                        5.921 KB       1 rows
. . exported "WMSYS"."WM$VERSION_HIERARCHY_TABLE$"       5.984 KB       1 rows
. . exported "WMSYS"."WM$EVENTS_INFO$"                   5.812 KB      12 rows
. . exported "LBACSYS"."OLS$AUDIT_ACTIONS"               5.757 KB       8 rows
. . exported "LBACSYS"."OLS$DIP_EVENTS"                  5.539 KB       2 rows
. . exported "AUDSYS"."AUD$UNIFIED":"AUD_UNIFIED_P0"         0 KB       0 rows
. . exported "AUDSYS"."AUD$UNIFIED":"SYS_P961"           55.05 KB      13 rows
. . exported "LBACSYS"."OLS$AUDIT"                           0 KB       0 rows
. . exported "LBACSYS"."OLS$COMPARTMENTS"                    0 KB       0 rows
. . exported "LBACSYS"."OLS$DIP_DEBUG"                       0 KB       0 rows
. . exported "LBACSYS"."OLS$GROUPS"                          0 KB       0 rows
. . exported "LBACSYS"."OLS$LAB"                             0 KB       0 rows
. . exported "LBACSYS"."OLS$LEVELS"                          0 KB       0 rows
. . exported "LBACSYS"."OLS$POL"                             0 KB       0 rows
. . exported "LBACSYS"."OLS$POLICY_ADMIN"                    0 KB       0 rows
. . exported "LBACSYS"."OLS$POLS"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$POLT"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$PROFILE"                         0 KB       0 rows
. . exported "LBACSYS"."OLS$PROFILES"                        0 KB       0 rows
. . exported "LBACSYS"."OLS$PROG"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$SESSINFO"                        0 KB       0 rows
. . exported "LBACSYS"."OLS$USER"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$USER_COMPARTMENTS"               0 KB       0 rows
. . exported "LBACSYS"."OLS$USER_GROUPS"                     0 KB       0 rows
. . exported "LBACSYS"."OLS$USER_LEVELS"                     0 KB       0 rows
. . exported "SYS"."AUD$"                                    0 KB       0 rows
. . exported "SYS"."DAM_CLEANUP_EVENTS$"                     0 KB       0 rows
. . exported "SYS"."DAM_CLEANUP_JOBS$"                       0 KB       0 rows
. . exported "SYS"."TSDP_ASSOCIATION$"                       0 KB       0 rows
. . exported "SYS"."TSDP_CONDITION$"                         0 KB       0 rows
. . exported "SYS"."TSDP_FEATURE_POLICY$"                    0 KB       0 rows
. . exported "SYS"."TSDP_PROTECTION$"                        0 KB       0 rows
. . exported "SYS"."TSDP_SENSITIVE_DATA$"                    0 KB       0 rows
. . exported "SYS"."TSDP_SENSITIVE_TYPE$"                    0 KB       0 rows
. . exported "SYS"."TSDP_SOURCE$"                            0 KB       0 rows
. . exported "SYSTEM"."REDO_LOG"                             0 KB       0 rows
. . exported "WMSYS"."WM$BATCH_COMPRESSIBLE_TABLES$"         0 KB       0 rows
. . exported "WMSYS"."WM$CONSTRAINTS_TABLE$"                 0 KB       0 rows
. . exported "WMSYS"."WM$CONS_COLUMNS$"                      0 KB       0 rows
. . exported "WMSYS"."WM$LOCKROWS_INFO$"                     0 KB       0 rows
. . exported "WMSYS"."WM$MODIFIED_TABLES$"                   0 KB       0 rows
. . exported "WMSYS"."WM$MP_GRAPH_WORKSPACES_TABLE$"         0 KB       0 rows
. . exported "WMSYS"."WM$MP_PARENT_WORKSPACES_TABLE$"        0 KB       0 rows
. . exported "WMSYS"."WM$NESTED_COLUMNS_TABLE$"              0 KB       0 rows
. . exported "WMSYS"."WM$RESOLVE_WORKSPACES_TABLE$"          0 KB       0 rows
. . exported "WMSYS"."WM$RIC_LOCKING_TABLE$"                 0 KB       0 rows
. . exported "WMSYS"."WM$RIC_TABLE$"                         0 KB       0 rows
. . exported "WMSYS"."WM$RIC_TRIGGERS_TABLE$"                0 KB       0 rows
. . exported "WMSYS"."WM$UDTRIG_DISPATCH_PROCS$"             0 KB       0 rows
. . exported "WMSYS"."WM$UDTRIG_INFO$"                       0 KB       0 rows
. . exported "WMSYS"."WM$VERSION_TABLE$"                     0 KB       0 rows
. . exported "WMSYS"."WM$VT_ERRORS_TABLE$"                   0 KB       0 rows
. . exported "WMSYS"."WM$WORKSPACE_SAVEPOINTS_TABLE$"        0 KB       0 rows
. . exported "MDSYS"."RDF_PARAM$"                        6.515 KB       3 rows
. . exported "SYS"."AUDTAB$TBS$FOR_EXPORT"               5.953 KB       2 rows
. . exported "SYS"."DBA_SENSITIVE_DATA"                      0 KB       0 rows
. . exported "SYS"."DBA_TSDP_POLICY_PROTECTION"              0 KB       0 rows
. . exported "SYS"."FGA_LOG$FOR_EXPORT"                      0 KB       0 rows
. . exported "SYS"."NACL$_ACE_EXP"                           0 KB       0 rows
. . exported "SYS"."NACL$_HOST_EXP"                      6.976 KB       2 rows
. . exported "SYS"."NACL$_WALLET_EXP"                        0 KB       0 rows
. . exported "SYS"."SQL$TEXT_DATAPUMP"                   29.89 KB       9 rows
. . exported "SYS"."SQL$_DATAPUMP"                       6.945 KB       9 rows
. . exported "SYS"."SQLOBJ$AUXDATA_DATAPUMP"             29.29 KB      16 rows
. . exported "SYS"."SQLOBJ$DATA_DATAPUMP"                16.54 KB       1 rows
. . exported "SYS"."SQLOBJ$PLAN_DATAPUMP"                261.3 KB     365 rows
. . exported "SYS"."SQLOBJ$_DATAPUMP"                    9.531 KB      16 rows
. . exported "SYSTEM"."SCHEDULER_JOB_ARGS"                   0 KB       0 rows
. . exported "SYSTEM"."SCHEDULER_PROGRAM_ARGS"               0 KB       0 rows
. . exported "WMSYS"."WM$EXP_MAP"                        7.718 KB       3 rows
. . exported "WMSYS"."WM$METADATA_MAP"                       0 KB       0 rows
. . exported "HR"."EMPLOYEES"                            17.08 KB     107 rows
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "HR"."LOCATIONS"                            8.437 KB      23 rows
. . exported "HR"."JOB_HISTORY"                          7.195 KB      10 rows
. . exported "HR"."JOBS"                                 7.109 KB      19 rows
. . exported "HR"."DEPARTMENTS"                          7.148 KB      28 rows
. . exported "HR"."COUNTRIES"                            6.367 KB      25 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "HR"."REGIONS"                              5.546 KB       4 rows
. . exported "DHIRAJ"."T1"                               5.093 KB       1 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_FULL_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_FULL_01 is:
  /u02/expdp_bkp/full_prod.dmp
Job "SYSTEM"."SYS_EXPORT_FULL_01" successfully completed at Thu Sep 18 18:11:26 2025 elapsed 0 00:04:40

[root@localhost expdp_bkp]#***</pre>






