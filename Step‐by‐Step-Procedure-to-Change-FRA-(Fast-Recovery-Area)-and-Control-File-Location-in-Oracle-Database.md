# Step 1: Check current FRA location

`SHOW PARAMETER db_recovery_file_dest;`

<img width="1306" height="159" alt="image" src="https://github.com/user-attachments/assets/dcde0f37-9e7d-4241-8811-242945218285" />

# Step 2: Create new FRA directory (OS level)

`mkdir -p /u02/FRA`

`chown -R oracle:oinstall /u02/FRA`

`chmod -R 775 /u02/FRA`

<img width="1308" height="76" alt="image" src="https://github.com/user-attachments/assets/5a75741e-0d59-40f2-8bac-ecd899f0e4be" />

# Step 3: Change FRA location

`SHOW PARAMETER db_recovery_file_dest;`

`ALTER SYSTEM SET db_recovery_file_dest='/u02/FRA' SCOPE=BOTH;`

<img width="1311" height="379" alt="image" src="https://github.com/user-attachments/assets/3cc5b288-7149-425b-81ab-cc4e777071b5" />

# Step 4: Now we will check whether the backup is stored in '/u02/FRA' or Not 

`!rman target /`

`backup database plus archivelog;`

`catalog start with '/u02/FRA';`

<img width="1316" height="610" alt="image" src="https://github.com/user-attachments/assets/688e9172-3e9d-4a68-ad6a-a602752c7606" />

<img width="1260" height="672" alt="image" src="https://github.com/user-attachments/assets/4d92d94a-1870-470a-9d15-9ac99ccf1e96" />

# Step 5: physical overview of new created FRA 

<img width="1306" height="243" alt="image" src="https://github.com/user-attachments/assets/fb34480f-28cb-4d53-bb81-c5a7b1d0eeb3" />


# _**Change Control File Location**_

# Step 1: Check current control file location

`SHOW PARAMETER control_files;`

<img width="1310" height="197" alt="image" src="https://github.com/user-attachments/assets/f88696b8-b359-4e2c-889f-384a55741835" />


# Step 2: Shutdown database

`SHUTDOWN IMMEDIATE;`

<img width="1309" height="95" alt="image" src="https://github.com/user-attachments/assets/faa278a3-7732-4122-afcf-8caaa83c914f" />

# Step 3: Move existing control files to new location

`mv /u01/app/oracle/fast_recovery_area/DEW/control02.ctl  /u02/FRA/control02.ctl`

<img width="1310" height="291" alt="image" src="https://github.com/user-attachments/assets/8e62e5d5-8764-41b2-9f59-f2dbd53d2d1b" />

# Step 4: Update control file parameter 

## Start database in Nomount mode

`startup nomount`

<img width="1308" height="328" alt="image" src="https://github.com/user-attachments/assets/cd2182f5-e52d-48ba-bc68-5ffd7ca4ae3e" />


## Update parameter

`ALTER SYSTEM SET control_files='/u01/app/oracle/oradata/DEW/control01.ctl','/u02/FRA/control02.ctl' SCOPE=SPFILE;`

<img width="1311" height="85" alt="image" src="https://github.com/user-attachments/assets/f93be1a0-48b0-40c0-80bb-44c2b7f575a3" />


## Shutdown again & start the Database

`SHUTDOWN IMMEDIATE;`

<img width="1307" height="365" alt="image" src="https://github.com/user-attachments/assets/3381c2d5-a2fb-4459-85ce-1e9437512d17" />

# _successfully changed our default FRA location to a new created fra location and moved our second control file into the new FRA area_






