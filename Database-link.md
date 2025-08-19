# Definition

> Database link is like a pointer/connection between two databases  

# Types

1) Public Database Link -  All users can use it
2) Private Database Link - Only the creator can use it

# How to connect 



        |||| SOURCE SIDE |||||

> listener
> it contain table


SQL> !netmgr

SQL> !lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 19-AUG-2025 15:26:30

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.25.41.110)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.25.41.110)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                19-AUG-2025 15:26:30
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.25.41.110)(PORT=1521)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
SQL> conn scott/tiger
Connected.
SQL> show user
USER is "SCOTT"
SQL> select * from tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
EMP
TABLE

DEPT
TABLE

BONUS
TABLE


TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
SALGRADE
TABLE


SQL> 



             |||| TARGET SIDE |||||

> tnsnames/connection sting


SQL> !netmgr

SQL> !netmgr

SQL> !tnsping prod1

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 19-AUG-2025 15:29:13

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 10.25.41.110)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = prod)))
OK (0 msec)

SQL> create public database link dblink connect to scott identified tiger using 'PROD1';

SQL> select sysdate from dual;

SYSDATE
---------
19-AUG-25

SQL> select sysdate from dual@dblink;

## if there is a checking in a security then stop the firewall otherwitse ping will not shown and also disable the firewall permanantly for this run the command given below 

> # systemctl stop firewalld
> # systemctl disable firewalld

