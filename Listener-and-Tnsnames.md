# Listener

## Definition

it listen for incoming client connection requests from SQL*Plus and allow them to connect to the database.
> it's like a gatekeeper of a Database.


## Functions 

> Accepts connection requests from clients.
> Listens on a specific protocol and port number.
> Redirects the request to the correct database instance.
> Manages remote connections.

## Listener Components

> Ip Address
> Database name 
> Port number

## Listener Commands

> lsnrctl start       -- start the listener
> lsnrctl stop        -- stop the listener
> lsnrctl status      -- check listener status
> lsnrctl reload      -- reload configuration


## How to create listener

> first check the ip add and network must be running

<pre>***SQL> !netmgr

SQL> !lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 19-AUG-2025 19:46:50

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.25.41.110)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.25.41.110)(PORT=1521)))
STATUS of the LISTENER

Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                19-AUG-2025 19:46:50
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
The command completed successfully

SQL> !lsnrctl stop

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 19-AUG-2025 19:47:08

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.25.41.110)(PORT=1521)))
The command completed successfully***</pre>

## Location

<pre>***[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/network/admin
[oracle@localhost admin]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/network/admin
[oracle@localhost admin]$ ls -rtl
total 12
-rwxr-xr-x. 1 oracle oinstall 1536 Feb 14  2018 shrept.lst
drwxr-xr-x. 2 oracle oinstall   64 Apr 17  2019 samples
-rw-r--r--. 1 oracle oinstall  337 Aug  3 18:22 tnsnames.ora
-rw-r--r--. 1 oracle oinstall  467 Aug 18 17:44 listener.ora
[oracle@localhost admin]$ vi listener.ora***</pre>


# Tnsnames

## Defination

Tnsnames is a client-side configuration file in Oracle Networking that defines network service names for databases. It maps an alias to the database’s host, port, and service/SID, allowing users and applications to connect easily without typing full connection details.

## Functions

> Stores Database Connection Details
> Provides Aliases (TNS Names)
> Simplifies Client Connections
> Supports Multiple Databases
> Enables Application Transparency

## Tnsnames Components

> Ip Address
> Database name 
> Port number
> sevice name / S.I.D

## How to create Tnsnames

<pre>***SQL> !netmgr
SQL> lsnrctl start
SP2-0734: unknown command beginning "lsnrctl st..." - rest of line ignored.
SQL> !lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 19-AUG-2025 20:15:54

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.25.41.110)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=10.25.41.110)(PORT=1521)))
STATUS of the LISTENER

Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                19-AUG-2025 20:15:54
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
The command completed successfully
SQL> !tnsping prodtns

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 19-AUG-2025 20:16:52

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.100)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = PROD)))***</pre>


## Location

<pre>***[oracle@localhost admin]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/network/admin
[oracle@localhost admin]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/network/admin
[oracle@localhost admin]$ ls -rtl
total 12
-rwxr-xr-x. 1 oracle oinstall 1536 Feb 14  2018 shrept.lst
drwxr-xr-x. 2 oracle oinstall   64 Apr 17  2019 samples
-rw-r--r--. 1 oracle oinstall  337 Aug  3 18:22 tnsnames.ora
-rw-r--r--. 1 oracle oinstall  467 Aug 19 19:52 listener.ora
[oracle@localhost admin]$ vi tnsnames.ora***</pre>








