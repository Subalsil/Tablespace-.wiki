[oracle@localhost bin]$ . oraenv
ORACLE_SID = [oracle] ? jeet
The Oracle base has been set to /u01/app/oracle
[oracle@localhost bin]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Sep 28 13:38:30 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> startup
ORA-01081: cannot start already-running ORACLE - shut it down first
SQL> set lin 200 pages 200
SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
/u01/app/oracle/oradata/JEET/system01.dbf
/u01/app/oracle/oradata/JEET/sysaux01.dbf
/u01/app/oracle/oradata/JEET/undotbs01.dbf
/u01/app/oracle/oradata/JEET/users01.dbf

SQL> col name for a50
SQL> /

NAME
--------------------------------------------------
/u01/app/oracle/oradata/JEET/system01.dbf
/u01/app/oracle/oradata/JEET/sysaux01.dbf
/u01/app/oracle/oradata/JEET/undotbs01.dbf
/u01/app/oracle/oradata/JEET/users01.dbf

SQL> select name from v$tempfile;

NAME
--------------------------------------------------
/u01/app/oracle/oradata/JEET/temp01.dbf

SQL> show parameter db_block_size;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
db_block_size			     integer	 8192
SQL> desc dba_data_files;
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 FILE_NAME												    VARCHAR2(513)
 FILE_ID												    NUMBER
 TABLESPACE_NAME											    VARCHAR2(30)
 BYTES													    NUMBER
 BLOCKS 												    NUMBER
 STATUS 												    VARCHAR2(9)
 RELATIVE_FNO												    NUMBER
 AUTOEXTENSIBLE 											    VARCHAR2(3)
 MAXBYTES												    NUMBER
 MAXBLOCKS												    NUMBER
 INCREMENT_BY												    NUMBER
 USER_BYTES												    NUMBER
 USER_BLOCKS												    NUMBER
 ONLINE_STATUS												    VARCHAR2(7)
 LOST_WRITE_PROTECT											    VARCHAR2(7)

SQL> col FILE_NAME for a60
SQL> select FILE_ID,TABLESPACE_NAME,FILE_NAME from dba_data_files;

   FILE_ID TABLESPACE_NAME		  FILE_NAME
---------- ------------------------------ ------------------------------------------------------------
	 7 USERS			  /u01/app/oracle/oradata/JEET/users01.dbf
	 4 UNDOTBS1			  /u01/app/oracle/oradata/JEET/undotbs01.dbf
	 1 SYSTEM			  /u01/app/oracle/oradata/JEET/system01.dbf
	 3 SYSAUX			  /u01/app/oracle/oradata/JEET/sysaux01.dbf

SQL> desc dba_extents;
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OWNER													    VARCHAR2(128)
 SEGMENT_NAME												    VARCHAR2(128)
 PARTITION_NAME 											    VARCHAR2(128)
 SEGMENT_TYPE												    VARCHAR2(18)
 TABLESPACE_NAME											    VARCHAR2(30)
 EXTENT_ID												    NUMBER
 FILE_ID												    NUMBER
 BLOCK_ID												    NUMBER
 BYTES													    NUMBER
 BLOCKS 												    NUMBER
 RELATIVE_FNO												    NUMBER

SQL> col OWNER for a10
SQL> col SEGMENT_NAME for a20
SQL> select OWNER,SEGMENT_NAME,TABLESPACE_NAME,EXTENT_ID,FILE_ID from dba_extents where SEGMENT_NAME='EMP';

OWNER	   SEGMENT_NAME 	TABLESPACE_NAME 		EXTENT_ID    FILE_ID
---------- -------------------- ------------------------------ ---------- ----------
SCOTT	   EMP			USERS					0	   7

SQL> desc dba_segments;
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OWNER													    VARCHAR2(128)
 SEGMENT_NAME												    VARCHAR2(128)
 PARTITION_NAME 											    VARCHAR2(128)
 SEGMENT_TYPE												    VARCHAR2(18)
 SEGMENT_SUBTYPE											    VARCHAR2(10)
 TABLESPACE_NAME											    VARCHAR2(30)
 HEADER_FILE												    NUMBER
 HEADER_BLOCK												    NUMBER
 BYTES													    NUMBER
 BLOCKS 												    NUMBER
 EXTENTS												    NUMBER
 INITIAL_EXTENT 											    NUMBER
 NEXT_EXTENT												    NUMBER
 MIN_EXTENTS												    NUMBER
 MAX_EXTENTS												    NUMBER
 MAX_SIZE												    NUMBER
 RETENTION												    VARCHAR2(7)
 MINRETENTION												    NUMBER
 PCT_INCREASE												    NUMBER
 FREELISTS												    NUMBER
 FREELIST_GROUPS											    NUMBER
 RELATIVE_FNO												    NUMBER
 BUFFER_POOL												    VARCHAR2(7)
 FLASH_CACHE												    VARCHAR2(7)
 CELL_FLASH_CACHE											    VARCHAR2(7)
 INMEMORY												    VARCHAR2(8)
 INMEMORY_PRIORITY											    VARCHAR2(8)
 INMEMORY_DISTRIBUTE											    VARCHAR2(15)
 INMEMORY_DUPLICATE											    VARCHAR2(13)
 INMEMORY_COMPRESSION											    VARCHAR2(17)
 CELLMEMORY												    VARCHAR2(24)

SQL> select OWNER,SEGMENT_NAME,SEGMENT_TYPE,INITIAL_EXTENT from dba_segments where SEGMENT_NAME='EMP';

OWNER	   SEGMENT_NAME 	SEGMENT_TYPE	   INITIAL_EXTENT
---------- -------------------- ------------------ --------------
SCOTT	   EMP			TABLE			    65536

SQL> desc dba_tablespaces;
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 TABLESPACE_NAME											   NOT NULL VARCHAR2(30)
 BLOCK_SIZE												   NOT NULL NUMBER
 INITIAL_EXTENT 											    NUMBER
 NEXT_EXTENT												    NUMBER
 MIN_EXTENTS												   NOT NULL NUMBER
 MAX_EXTENTS												    NUMBER
 MAX_SIZE												    NUMBER
 PCT_INCREASE												    NUMBER
 MIN_EXTLEN												    NUMBER
 STATUS 												    VARCHAR2(9)
 CONTENTS												    VARCHAR2(21)
 LOGGING												    VARCHAR2(9)
 FORCE_LOGGING												    VARCHAR2(3)
 EXTENT_MANAGEMENT											    VARCHAR2(10)
 ALLOCATION_TYPE											    VARCHAR2(9)
 PLUGGED_IN												    VARCHAR2(3)
 SEGMENT_SPACE_MANAGEMENT										    VARCHAR2(6)
 DEF_TAB_COMPRESSION											    VARCHAR2(8)
 RETENTION												    VARCHAR2(11)
 BIGFILE												    VARCHAR2(3)
 PREDICATE_EVALUATION											    VARCHAR2(7)
 ENCRYPTED												    VARCHAR2(3)
 COMPRESS_FOR												    VARCHAR2(30)
 DEF_INMEMORY												    VARCHAR2(8)
 DEF_INMEMORY_PRIORITY											    VARCHAR2(8)
 DEF_INMEMORY_DISTRIBUTE										    VARCHAR2(15)
 DEF_INMEMORY_COMPRESSION										    VARCHAR2(17)
 DEF_INMEMORY_DUPLICATE 										    VARCHAR2(13)
 SHARED 												    VARCHAR2(13)
 DEF_INDEX_COMPRESSION											    VARCHAR2(8)
 INDEX_COMPRESS_FOR											    VARCHAR2(13)
 DEF_CELLMEMORY 											    VARCHAR2(14)
 DEF_INMEMORY_SERVICE											    VARCHAR2(12)
 DEF_INMEMORY_SERVICE_NAME										    VARCHAR2(1000)
 LOST_WRITE_PROTECT											    VARCHAR2(7)
 CHUNK_TABLESPACE											    VARCHAR2(1)

SQL> select TABLESPACE_NAME,STATUS,BIGFILE from dba_tablespaces;


TABLESPACE_NAME 	       STATUS	 BIG
------------------------------ --------- ---
SYSTEM			       ONLINE	 NO
SYSAUX			       ONLINE	 NO
UNDOTBS1		       ONLINE	 NO
TEMP			       ONLINE	 NO
USERS			       ONLINE	 NO

SQL> SQL> create bigfile tablespace subal datafile '/u01/app/oracle/oradata/JEET/subal01.dbf' size 50m autoextend on;

Tablespace created.

SQL> select TABLESPACE_NAME,STATUS,BIGFILE from dba_tablespaces;

TABLESPACE_NAME 	       STATUS	 BIG
------------------------------ --------- ---
SYSTEM			       ONLINE	 NO
SYSAUX			       ONLINE	 NO
UNDOTBS1		       ONLINE	 NO
TEMP			       ONLINE	 NO
USERS			       ONLINE	 NO
SUBAL			       ONLINE	 YES

6 rows selected.

SQL> create tablespace subalA datafile '/u01/app/oracle/oradata/JEET/subal02.dbf' size 50m autoextend on;

Tablespace created.

SQL> select TABLESPACE_NAME,STATUS,BIGFILE from dba_tablespaces;

TABLESPACE_NAME 	       STATUS	 BIG
------------------------------ --------- ---
SYSTEM			       ONLINE	 NO
SYSAUX			       ONLINE	 NO
UNDOTBS1		       ONLINE	 NO
TEMP			       ONLINE	 NO
USERS			       ONLINE	 NO
SUBAL			       ONLINE	 YES
SUBALA			       ONLINE	 NO

7 rows selected.

SQL> select FILE_ID,TABLESPACE_NAME,FILE_NAME from dba_data_files;

   FILE_ID TABLESPACE_NAME		  FILE_NAME
---------- ------------------------------ ------------------------------------------------------------
	 7 USERS			  /u01/app/oracle/oradata/JEET/users01.dbf
	 4 UNDOTBS1			  /u01/app/oracle/oradata/JEET/undotbs01.dbf
	 1 SYSTEM			  /u01/app/oracle/oradata/JEET/system01.dbf
	 3 SYSAUX			  /u01/app/oracle/oradata/JEET/sysaux01.dbf
	 5 SUBAL			  /u01/app/oracle/oradata/JEET/subal01.dbf
	 2 SUBALA			  /u01/app/oracle/oradata/JEET/subal02.dbf

6 rows selected.

SQL> select FILE_ID,FILE_NAME,MAXBYTES/1024/1024/1024 from dba_data_files;

   FILE_ID FILE_NAME							MAXBYTES/1024/1024/1024
---------- ------------------------------------------------------------ -----------------------
	 7 /u01/app/oracle/oradata/JEET/users01.dbf				     31.9999847
	 4 /u01/app/oracle/oradata/JEET/undotbs01.dbf				     31.9999847
	 1 /u01/app/oracle/oradata/JEET/system01.dbf				     31.9999847
	 3 /u01/app/oracle/oradata/JEET/sysaux01.dbf				     31.9999847
	 5 /u01/app/oracle/oradata/JEET/subal01.dbf					  32768
	 2 /u01/app/oracle/oradata/JEET/subal02.dbf				     31.9999847

6 rows selected.

SQL> select FILE_ID,FILE_NAME,MAXBYTES/1024/1024 as size_MB from dba_data_files;

   FILE_ID FILE_NAME							   SIZE_MB
---------- ------------------------------------------------------------ ----------
	 7 /u01/app/oracle/oradata/JEET/users01.dbf			32767.9844
	 4 /u01/app/oracle/oradata/JEET/undotbs01.dbf			32767.9844
	 1 /u01/app/oracle/oradata/JEET/system01.dbf			32767.9844
	 3 /u01/app/oracle/oradata/JEET/sysaux01.dbf			32767.9844
	 5 /u01/app/oracle/oradata/JEET/subal01.dbf			  33554432
	 2 /u01/app/oracle/oradata/JEET/subal02.dbf			32767.9844

6 rows selected.

SQL> alter database datafile '/u01/app/oracle/oradata/JEET/subal02.dbf' resize 100m;

Database altered.

SQL> select FILE_ID,FILE_NAME,MAXBYTES/1024/1024 as size_MB from dba_data_files;

   FILE_ID FILE_NAME							   SIZE_MB
---------- ------------------------------------------------------------ ----------
	 7 /u01/app/oracle/oradata/JEET/users01.dbf			32767.9844
	 4 /u01/app/oracle/oradata/JEET/undotbs01.dbf			32767.9844
	 1 /u01/app/oracle/oradata/JEET/system01.dbf			32767.9844
	 3 /u01/app/oracle/oradata/JEET/sysaux01.dbf			32767.9844
	 5 /u01/app/oracle/oradata/JEET/subal01.dbf			  33554432
	 2 /u01/app/oracle/oradata/JEET/subal02.dbf			32767.9844

6 rows selected.

SQL> alter tablespace SUBAL offline;

Tablespace altered.

SQL> select TABLESPACE_NAME,STATUS,BIGFILE from dba_tablespaces;

TABLESPACE_NAME 	       STATUS	 BIG
------------------------------ --------- ---
SYSTEM			       ONLINE	 NO
SYSAUX			       ONLINE	 NO
UNDOTBS1		       ONLINE	 NO
TEMP			       ONLINE	 NO
USERS			       ONLINE	 NO
SUBAL			       OFFLINE	 YES
SUBALA			       ONLINE	 NO

7 rows selected.

SQL> alter tablespace SUBAL online;

Tablespace altered.

SQL> select TABLESPACE_NAME,STATUS,BIGFILE from dba_tablespaces;

TABLESPACE_NAME 	       STATUS	 BIG
------------------------------ --------- ---
SYSTEM			       ONLINE	 NO
SYSAUX			       ONLINE	 NO
UNDOTBS1		       ONLINE	 NO
TEMP			       ONLINE	 NO
USERS			       ONLINE	 NO
SUBAL			       ONLINE	 YES
SUBALA			       ONLINE	 NO

7 rows selected.

SQL> alter tablespace SUBAL read only;

Tablespace altered.

SQL> alter tablespace SUBAL read write;

Tablespace altered.

SQL> select FILE_ID,FILE_NAME,BYTES/1024/1024 as size_MB from dba_data_files;

   FILE_ID FILE_NAME							   SIZE_MB
---------- ------------------------------------------------------------ ----------
	 7 /u01/app/oracle/oradata/JEET/users01.dbf				 5
	 4 /u01/app/oracle/oradata/JEET/undotbs01.dbf			       345
	 1 /u01/app/oracle/oradata/JEET/system01.dbf			       900
	 3 /u01/app/oracle/oradata/JEET/sysaux01.dbf			       540
	 5 /u01/app/oracle/oradata/JEET/subal01.dbf				50
	 2 /u01/app/oracle/oradata/JEET/subal02.dbf			       100

6 rows selected.

SQL> 
