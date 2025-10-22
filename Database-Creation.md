* Database can be created into two types


# 1) Manual Database Creation

* DBA creates the database step by step manually.
* You prepare the parameter file (PFILE/SPFILE), start the instance in NOMOUNT mode, run the CREATE DATABASE command, specify control files, datafiles, redo log files, undo, temp tablespaces, etc.
* Then you run Oracle scripts (catalog.sql, catproc.sql) to build data dictionary and PL/SQL packages.
* This method gives full control but is more complex.

## mannual database creation prerequisites

1. Hardware prerequisites
* CPU - 2 core
* RAM - 4 GB
* DISK SPACE - 50 - 100 GB

2. Software prerequisites
* Operating system - oracle linux 7/8
* Oracle software installed - Oracle 19c binaries installed
* package installed - binutils, gcc, glibc, libaio, ksh, etc.
* kernal parameter - /etc/sysctl.conf some parmeter will be tunned 

3. Enviroment variable prerequisites
<pre>$ export ORACLE_BASE=/u01/app/oracle
$ export ORACLE_HOME=$ORACLE_BASE/product/19.0.0/dbhome_1
$ export ORACLE_SID=paras
$ export PATH=$PATH:$ORACLE_HOME/bin</pre>

4. Network configuration prequisites
<html>
<body>
<!--StartFragment-->
$ORACLE_HOME/network/admin/listener.ora
--


<!--EndFragment-->
</body>
</html>

5. Parameter file ( init.ora or pfile ) prequisites 
> information in pfile
<pre>##############################################
# initparas.ora  --  Sample PFILE for Oracle 19c
# Database Name : PARAS
# Created Manually by: DBA
##############################################

# --------- BASIC PARAMETERS -----------
db_name='paras'                                 # Database name
instance_name='paras'                           # Instance name
compatible='19.0.0'                             # Compatibility version

# --------- MEMORY MANAGEMENT -----------
memory_target=1024M                             # Total memory for SGA+PGA
processes=150                                   # Max user processes
open_cursors=300                                # Max cursors per session

# --------- CONTROL FILES -----------
control_files=(
  '/u01/app/oracle/oradata/paras/control01.ctl',
  '/u01/app/oracle/oradata/paras/control02.ctl'
)

# --------- BLOCK SIZE -----------
db_block_size=8192                              # Default block size

# --------- UNDO MANAGEMENT -----------
undo_management='AUTO'
undo_tablespace='UNDOTBS1'

# --------- FILE LOCATIONS -----------
db_create_file_dest='/u01/app/oracle/oradata/paras'
db_recovery_file_dest='/u01/app/oracle/fast_recovery_area/paras'
db_recovery_file_dest_size=5G

# --------- CHARACTER SET -----------
nls_language='AMERICAN'
nls_territory='AMERICA'

# --------- LOGGING AND ARCHIVING -----------
log_archive_dest_1='LOCATION=/u01/app/oracle/archivelog/paras'
log_archive_format='paras_%t_%s_%r.arc'

# --------- AUDIT AND DIAGNOSTIC DEST -----------
audit_file_dest='/u01/app/oracle/admin/paras/adump'
diagnostic_dest='/u01/app/oracle'

# --------- MISC PARAMETERS -----------
remote_login_passwordfile='EXCLUSIVE'
sga_target=800M
pga_aggregate_target=200M

##############################################
# END OF PFILE
##############################################</pre>


6. file system & Directories 
> create all directory before startup no mount 
<pre>mkdir -p /u01/app/oracle/admin/paras/adump
mkdir -p /u01/app/oracle/oradata/paras
mkdir -p /u01/app/oracle/fast_recovery_area/paras</pre>

> Give ownership and permission 

<pre>chown -R oracle:oinstall /u01/app/oracle
chmod -R 775 /u01/app/oracle</pre>

7. Database creation script 
> information in databasse creation script
<pre>-------------------------------------------------------------
-- DATABASE CREATION SCRIPT FOR PARAS (Oracle 19c)
-- Fully Explained Line-by-Line
-------------------------------------------------------------

-- 👇 CREATE DATABASE command se naya database create hota hai
CREATE DATABASE paras
   USER SYS IDENTIFIED BY Oracle_123                -- SYS user ke liye password set karta hai
   USER SYSTEM IDENTIFIED BY Oracle_123             -- SYSTEM user ke liye password set karta hai

   -- 👇 Redo log files define kiye ja rahe hain (transaction recovery ke liye)
   LOGFILE GROUP 1 ('/u01/app/oracle/oradata/paras/redo01.log') SIZE 100M,   -- Redo Log Group 1
           GROUP 2 ('/u01/app/oracle/oradata/paras/redo02.log') SIZE 100M,   -- Redo Log Group 2
           GROUP 3 ('/u01/app/oracle/oradata/paras/redo03.log') SIZE 100M    -- Redo Log Group 3

   -- 👇 Database ki configuration limits
   MAXLOGFILES 5                  -- Redo log groups ki maximum limit
   MAXLOGMEMBERS 5                -- Har group me redo members ki maximum limit
   MAXDATAFILES 100               -- Database me maximum datafiles ka limit
   MAXINSTANCES 1                 -- Clustered environment me instance limit (1 means single instance)
   CHARACTER SET AL32UTF8         -- Default character set (UTF-8 support karta hai)
   NATIONAL CHARACTER SET AL16UTF16  -- NCHAR, NVARCHAR2 ke liye Unicode support

   -- 👇 SYSTEM tablespace: sabse important, isme data dictionary store hota hai
   DATAFILE '/u01/app/oracle/oradata/paras/system01.dbf' SIZE 700M REUSE
     AUTOEXTEND ON NEXT 50M MAXSIZE UNLIMITED

   -- 👇 SYSAUX tablespace: supporting data jaise AWR, OEM, etc. store hota hai
   SYSAUX DATAFILE '/u01/app/oracle/oradata/paras/sysaux01.dbf' SIZE 600M REUSE
     AUTOEXTEND ON NEXT 50M MAXSIZE UNLIMITED

   -- 👇 Default USERS tablespace: normal user data ke liye
   DEFAULT TABLESPACE users
     DATAFILE '/u01/app/oracle/oradata/paras/users01.dbf' SIZE 100M REUSE
     AUTOEXTEND ON NEXT 10M MAXSIZE UNLIMITED

   -- 👇 Temporary tablespace: sorting aur temporary data operations ke liye
   DEFAULT TEMPORARY TABLESPACE temp
     TEMPFILE '/u01/app/oracle/oradata/paras/temp01.dbf' SIZE 100M REUSE
     AUTOEXTEND ON NEXT 10M MAXSIZE UNLIMITED

   -- 👇 Undo tablespace: rollback aur undo operations ke liye
   UNDO TABLESPACE undotbs1
     DATAFILE '/u01/app/oracle/oradata/paras/undotbs01.dbf' SIZE 200M REUSE
     AUTOEXTEND ON NEXT 10M MAXSIZE UNLIMITED;

-------------------------------------------------------------
-- 🧰 POST-CREATION STEPS (Catalogs, Packages, Verification)
-------------------------------------------------------------

-- 1️⃣ Data dictionary views aur system objects create karta hai
@?/rdbms/admin/catalog.sql

-- 2️⃣ PL/SQL system packages aur procedures banata hai
@?/rdbms/admin/catproc.sql

-- 3️⃣ SQL*Plus default settings aur help tables create karta hai
@?/sqlplus/admin/pupbld.sql

-------------------------------------------------------------
-- 🧾 OPTIONAL CONFIGURATIONS
-------------------------------------------------------------

-- Default temporary tablespace confirm karna
ALTER DATABASE DEFAULT TEMPORARY TABLESPACE temp;

-- Database aur tablespace verify karna
SELECT NAME, OPEN_MODE FROM V$DATABASE;
SELECT TABLESPACE_NAME, STATUS FROM DBA_TABLESPACES;

-------------------------------------------------------------
-- ✅ END OF SCRIPT
-------------------------------------------------------------</pre>





## mannual database creation method

* Oracle must be installed
* login through oracle user 
> first of all we have to go to the $ORACLE_HOME then dbs location
<pre>[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1
[oracle@localhost dbhome_1]$ cd dbs</pre>


> step - 1

* create a parameter sample file 
<pre>vi initparas.ora</pre>


> step - 2 
You must ensure directories exist otherwise we have to create it first 
<pre>mkdir -p /u01/app/oracle/admin/paras/adump
mkdir -p /u01/app/oracle/oradata/paras
mkdir -p /u01/app/oracle/fast_recovery_area/paras</pre>


> step - 3 
* give the ownership and permission to these directories

<pre>chown -R oracle:oinstall /u01/app/oracle
chmod -R 775 /u01/app/oracle</pre>

> step - 4 
* Edit the file /etc/oratab and insert the new database name and $ORACLE_HOME location
<pre>
# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
moon:/u01/app/oracle/product/19.0.0/dbhome_1:N
life:/u01/app/oracle/product/19.0.0/dbhome_1:N
paras:/u01/app/oracle/product/19.0.0/dbhome_1:N
~                                                                                                                                                     
~ </pre>                                                                                                                                                    

> step - 5 
* set the enviroment variable 
<pre>export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19c/dbhome_1
export ORACLE_SID=ORCL
export PATH=$ORACLE_HOME/bin:$PATH</pre>


> step - 6 
* create a database creation script file 
<pre>vi 19paras.sql</pre>

> step - 7 
* startup nomount 

> step - 8 
* run the database creation script file 


> step - 9 
* run catalog and catproc command 
<pre>@?/rdbms/admin/catalog.sql
@?/rdbms/admin/catproc.sql</pre>






# 2) DBCA (Database Configuration Assistant)

* DBCA is a GUI-based Oracle tool that makes database creation easy.
* You just select options through a wizard (database name, character set, memory, storage location, etc.) and DBCA creates everything automatically.
* You can also run it in silent mode (command line) for scripting/automation.
* This method is fast and easy, recommended for beginners.



## DBCA Database creation method 

* Oracle must be installed
* login through oracle user 

> first of all we have to go to the $ORACLE_HOME then bin and run the dbca command 

<pre>[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1
[oracle@localhost dbhome_1]$ cd bin
[oracle@localhost bin]$ ./dbca</pre>

> step - 1 

<img width="1366" height="691" alt="1" src="https://github.com/user-attachments/assets/2b3889fc-d913-474b-ad02-6eebca76f983" />


> step - 2 

<img width="1366" height="689" alt="2" src="https://github.com/user-attachments/assets/12c35780-c694-447f-8c71-af22545c5ea3" />


> step - 3 

<img width="1366" height="685" alt="3" src="https://github.com/user-attachments/assets/f7b271fb-09ef-44a8-af33-b70848c9a3cf" />


> step - 4 

<img width="1366" height="691" alt="4" src="https://github.com/user-attachments/assets/8a0ecaeb-40e0-4473-b496-e131ccb9a16a" />


> step - 5 

<img width="1366" height="684" alt="5" src="https://github.com/user-attachments/assets/4e2a2d2b-2ce8-4f86-9891-629038196ab6" />


> step - 6 

<img width="1366" height="685" alt="6" src="https://github.com/user-attachments/assets/689faa7e-5da8-404e-81c2-e89af827907b" />


> step - 7 

<img width="1364" height="683" alt="7" src="https://github.com/user-attachments/assets/300c650e-5169-4ea0-b625-d1cbcf4d28f6" />


> step - 8 


<img width="1366" height="686" alt="8" src="https://github.com/user-attachments/assets/46925c6b-d5dc-4511-8679-50b9c8be257d" />


> step - 9 

<img width="1366" height="689" alt="9" src="https://github.com/user-attachments/assets/04bf0b06-db23-495a-a426-f5f24c3fae8e" />


> step - 10 

<img width="1365" height="692" alt="10" src="https://github.com/user-attachments/assets/7d5c33fd-09d9-4371-a859-81b818a6a5fd" />


> step - 11

<img width="1363" height="687" alt="11" src="https://github.com/user-attachments/assets/99f3ab88-a6d8-4353-b50c-449f71a11153" />


> step - 12

<img width="1364" height="688" alt="12" src="https://github.com/user-attachments/assets/d500f0bb-228c-47e7-9fe8-7abde4931152" />


> step - 13

<img width="1366" height="687" alt="13" src="https://github.com/user-attachments/assets/15e2bbe8-9554-4c73-bd58-30f36a782255" />


> step - 14

<img width="1360" height="683" alt="14" src="https://github.com/user-attachments/assets/24c3c553-abc9-4f56-9a4b-04c0a17d60d6" />


> step - 15


<img width="1366" height="688" alt="15" src="https://github.com/user-attachments/assets/46a5924d-3287-45be-86b7-92fea936549c" />


> step - 16

<img width="1365" height="686" alt="16" src="https://github.com/user-attachments/assets/637fb029-a25e-4301-be3a-6e60ca66c4af" />
























