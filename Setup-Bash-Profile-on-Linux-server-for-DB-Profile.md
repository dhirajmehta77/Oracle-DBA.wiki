# Bash Profile – Complete Introduction

* In Linux systems, an Oracle Database environment does not work automatically after login.

You must tell the system:
* Where Oracle is installed
* Which database (SID) to use
* Which binaries to execute

_This setup is done using the `.bash_profile file`_

* Makes tools like `sqlplus`, `rman`, `lsnrctl` work directly

# Oracle Environment Variables

These are the most important variables you define in `.bash_profile`:

## 1. ORACLE_BASE
* Root directory of Oracle installation

`export ORACLE_BASE=/u01/app/oracle`

<img width="797" height="27" alt="image" src="https://github.com/user-attachments/assets/dc5e1523-0e14-485c-9555-3d90c720961f" />

## 2. ORACLE_HOME
* Location of Oracle software

`export ORACLE_HOME=$ORACLE_BASE/product/19c/dbhome_1`

<img width="1072" height="27" alt="image" src="https://github.com/user-attachments/assets/06848792-4d4b-4dda-b46b-0efd2111f75a" />

## 3. ORACLE_SID
* Database instance name

`export ORACLE_SID=COREX`

<img width="794" height="31" alt="image" src="https://github.com/user-attachments/assets/2e33b68b-513f-49c5-9d10-b3180c596898" />

## 4. PATH
* Adds Oracle binaries to system path

`export PATH=$ORACLE_HOME/bin:$PATH`

<img width="805" height="31" alt="image" src="https://github.com/user-attachments/assets/6dca4127-f21a-4336-86ac-afa36a6dc006" />

## _So you can run:-------_

`sqlplus`

`rman`

`expdp`

`impdp`

without giving full path


## 5. LD_LIBRARY_PATH (Important for Oracle)
* Required for Oracle shared libraries

`export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib`

<img width="1006" height="26" alt="image" src="https://github.com/user-attachments/assets/ff686acb-1725-410d-9736-560de200117e" />


# How to find Location of Bash Profile

`find /home -name .bash_profile`

<img width="1050" height="127" alt="image" src="https://github.com/user-attachments/assets/6c01984e-77ee-4da2-9771-41e8b24519bb" />

## 1. To Edit `.bash_profile`
* Open the file 

`vi ~/.bash_profile`

<img width="802" height="61" alt="image" src="https://github.com/user-attachments/assets/5f63ec0b-7ae8-4783-9e0d-26634ebdae20" />

steps to edit (vi editor):

* `i` → insert mode (typing start)
* Change (`ORACLE_HOME`, `SID`, etc.)
* `Esc` → exit insert mode
* `:wq` → save & exit

## 2. Reload / Apply changes
* To apply the changes reload

`source ~/.bash_profile`

<img width="793" height="29" alt="image" src="https://github.com/user-attachments/assets/c5870f95-f0e5-4e9b-b4d3-75aeb199d80b" />

# How to change parameter in `.bash_profile`

##  before changing parameter in `.bash_profile` we must take a backup 

`cp .bash_profile bkp_bash_profile`

<img width="922" height="32" alt="image" src="https://github.com/user-attachments/assets/a3515ba3-7564-47d5-a103-5ffe9cbd8827" />

## Now we will edit `.bash_profile`

`vi .bash_profile`

<img width="801" height="30" alt="image" src="https://github.com/user-attachments/assets/283f0dbc-65c0-43db-950e-57e45871f3f1" />

<img width="846" height="651" alt="image" src="https://github.com/user-attachments/assets/8990ec1b-2fa1-41c8-95a6-1a5cb29a1958" />


<img width="987" height="538" alt="image" src="https://github.com/user-attachments/assets/7b8d9b10-8b2f-4868-9062-501ab15f404f" />


`source ~/.bash_profile`

<img width="992" height="372" alt="image" src="https://github.com/user-attachments/assets/b204d447-29ea-4117-9500-eb9c534d9634" />


## Now edit the `.corex_profile`

<img width="762" height="628" alt="image" src="https://github.com/user-attachments/assets/32f0f84c-e394-4845-914a-bf2f48abc4ed" />

* To apply 

`source .corex_profile`

<img width="723" height="33" alt="image" src="https://github.com/user-attachments/assets/3da49a53-0e65-4c24-83ba-39d476b43fa5" />
















