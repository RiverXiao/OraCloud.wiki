[CREATE PLUGGABLE DATABASE](https://docs.oracle.com/database/121/SQLRF/statements_6010.htm#SQLRF55686)


    [Fri Nov 30 02:29:34][oracle@scas11adm05:/scratch/oracle][0]
    $ sqlplus sys/welcome1@scas11-scan5:1521/CDBM01 as sysdba

    SQL*Plus: Release 12.2.0.1.0 Production on Fri Nov 30 02:31:24 2018

    Copyright (c) 1982, 2016, Oracle.  All rights reserved.


    Connected to:
    Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production

    SQL> show pdbs;

    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
    ---------- ------------------------------ ---------- -----
         2 PDB$SEED                       READ ONLY  NO
    SQL> create pluggable database pdbm01 open instances=all;
    create pluggable database pdbm01 open instances=all
                                 *
    ERROR at line 1:
    ORA-00922: missing or invalid option

    SQL> create pluggable database pdbm01 ADMIN USER pdbadmin identified by welcome1 ;

    Pluggable database created.

    SQL> show pdbs;

    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
    ---------- ------------------------------ ---------- ----
         2 PDB$SEED                       READ ONLY  NO
         3 PDBM01                         MOUNTED
    SQL> alter pluggable database pdbm01 open instances=all;

    Pluggable database altered.

    SQL> show pdbs;

    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
    ---------- ------------------------------ ---------- ----
         2 PDB$SEED                       READ ONLY  NO
         3 PDBM01                         READ WRITE NO
    SQL> exit
    Disconnected from Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production