 #  Oracle Multitenant Architecture Overview

                    ORACLE MULTITENANT ARCHITECTURE
                  -----------------------------------

                         CONTAINER DATABASE (CDB)
        =========================================================

                         +-------------------+
                         |     CDB$ROOT      |
                         |-------------------|
                         | Common Metadata   |
                         | Oracle Internal   |
                         | Common Users      |
                         | Common Roles      |
                         +-------------------+

                         ROOT TABLESPACES
                         -----------------
                         SYSTEM
                         SYSAUX
                         UNDOTBS1
                         USERS
                         TEMP


        =========================================================
                        COMMON USERS (SHARED)
        =========================================================

        Example:
        --------
        C##ADMIN
        C##DBA
        C##APPUSER

        Create From Root:
        -----------------
        CREATE USER C##ADMIN IDENTIFIED BY oracle;

        Characteristics:
        ----------------
        ✓ Created in CDB$ROOT
        ✓ Visible in all PDBs
        ✓ Same username across all PDBs
        ✓ Used for centralized administration
        ✓ Can manage multiple PDBs

        Common User Access Example:
        ----------------------------
                  C##ADMIN
                      |
          --------------------------------
          |              |               |
        PDB1           PDB2           PDB3

        Common User Metadata:
        ----------------------
        Stored in ROOT tablespaces
        (SYSTEM / SYSAUX of CDB$ROOT)

        Data Created by Common User:
        -----------------------------
        If object created inside PDB1:
             -> stored in PDB1 tablespace

        If object created inside PDB2:
             -> stored in PDB2 tablespace



        =========================================================
                          SHARED COMPONENTS
        =========================================================

          ✓ Oracle Instance
          ✓ SGA Memory
          ✓ Background Processes
              DBWn
              LGWR
              CKPT
              SMON
              PMON

          ✓ Redo Logs
          ✓ Control Files
          ✓ Oracle Software
          ✓ Listener
          ✓ CPU / RAM Resources



        =========================================================
                           SEPARATE PDBs
        =========================================================


        +------------------------------------------------------+
        |                       PDB1                           |
        |------------------------------------------------------|
        | Local Users                                          |
        | HR                                                    |
        | SCOTT                                                 |
        | APPUSER                                               |
        |                                                      |
        | Local Tables                                         |
        | Local Indexes                                        |
        | Local Procedures                                     |
        | Local Metadata                                       |
        +------------------------------------------------------+

            PDB1 TABLESPACES
            ----------------
            SYSTEM
            SYSAUX
            USERS
            TEMP
            APP_DATA
            APP_INDEX

            PDB1 DATAFILES
            ----------------
            /oradata/pdb1/system01.dbf
            /oradata/pdb1/users01.dbf



        +------------------------------------------------------+
        |                       PDB2                           |
        |------------------------------------------------------|
        | Local Users                                          |
        | HR                                                    |
        | SALES                                                 |
        | APPUSER                                               |
        |                                                      |
        | Local Tables                                         |
        | Local Indexes                                        |
        | Local Procedures                                     |
        | Local Metadata                                       |
        +------------------------------------------------------+

            PDB2 TABLESPACES
            ----------------
            SYSTEM
            SYSAUX
            USERS
            TEMP
            HR_DATA
            HR_INDEX

            PDB2 DATAFILES
            ----------------
            /oradata/pdb2/system01.dbf
            /oradata/pdb2/users01.dbf



        =========================================================
                    LOCAL USERS (NOT SHARED)
        =========================================================

        Example:
        --------
        HR
        SCOTT
        SALES

        Create Inside PDB:
        ------------------
        ALTER SESSION SET CONTAINER=PDB1;

        CREATE USER HR IDENTIFIED BY oracle;

        Characteristics:
        ----------------
        ✓ Exists only in one PDB
        ✓ Cannot access other PDBs
        ✓ Own tables stored in same PDB
        ✓ Completely isolated



        =========================================================
                     WHAT IS SHARED vs SEPARATE
        =========================================================

        SHARED IN CDB
        -------------
        ✓ Instance
        ✓ Memory (SGA)
        ✓ Background Processes
        ✓ Redo Logs
        ✓ Control Files
        ✓ Oracle Software
        ✓ Listener
        ✓ Common Users
        ✓ Common Roles

        SEPARATE FOR EACH PDB
        ----------------------
        ✓ SYSTEM Tablespace
        ✓ SYSAUX Tablespace
        ✓ USERS Tablespace
        ✓ TEMP Tablespace
        ✓ Application Tablespaces
        ✓ Local Users
        ✓ Schemas
        ✓ Tables
        ✓ Indexes
        ✓ Datafiles
        ✓ Local Metadata
        ✓ Services

# How to Create a New PDB

<pre>
CREATE PLUGGABLE DATABASE PDBPROD1
ADMIN USER pdbadmin IDENTIFIED BY Oracle
ROLES = (DBA)
FILE_NAME_CONVERT =
('/u02/oradata/ORCLCDB/pdbseed/',
 '/u02/oradata/ORCLCDB/PDBPROD1/');
</pre>





