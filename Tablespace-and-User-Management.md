##  tablespace management, user management, profiles, 

# 1 Check Existing Tablespaces 

<img width="700" height="236" alt="CHEK THE TEBALSEPES " src="https://github.com/user-attachments/assets/77249a8b-e94c-43c2-8e49-e596d2cd51a5" />

SQL> SELECT tablespace_name, extent_management, allocation_type 
FROM dba_tablespaces;
Output


# 2  SQL> CREATE TABLESPACE data_ts
DATAFILE '/u01/db1/data01.dbf' SIZE 10M;

<img width="433" height="153" alt="2 " src="https://github.com/user-attachments/assets/b7f06985-e4d2-4aac-8590-84ba09d61505" />

# 3 SQL> CREATE TABLESPACE TB1 (Successful)
DATAFILE '/u01/app/oracle/tb01.dbf'
SIZE 10M;












Output


