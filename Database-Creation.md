Database can be created into two types


# 1) Manual Database Creation

* DBA creates the database step by step manually.
* You prepare the parameter file (PFILE/SPFILE), start the instance in NOMOUNT mode, run the CREATE DATABASE command, specify control files, datafiles, redo log files, undo, temp tablespaces, etc.
* Then you run Oracle scripts (catalog.sql, catproc.sql) to build data dictionary and PL/SQL packages.
* This method gives full control but is more complex.


# 2) DBCA (Database Configuration Assistant)

* DBCA is a GUI-based Oracle tool that makes database creation easy.
* You just select options through a wizard (database name, character set, memory, storage location, etc.) and DBCA creates everything automatically.
* You can also run it in silent mode (command line) for scripting/automation.
* This method is fast and easy, recommended for beginners.


#  Manual Database Creation Method 






# DBCA Database creation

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
























