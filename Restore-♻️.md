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









