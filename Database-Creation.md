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

<img width="1366" height="691" alt="1" src="https://github.com/user-attachments/assets/2b3889fc-d913-474b-ad02-6eebca76f983" />















