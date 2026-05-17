##  tablespace management, user management, profiles, 


# Step** 1: Oracle Database Login**
BASH
. oraenv
sqlplus / as sysdba

<img width="762" height="258" alt="Step 1 Oracle Database Login" src="https://github.com/user-attachments/assets/78f9a134-12e5-404d-80fd-5cc3859cffbb" />



**Step 2: Database Start**

 SQL startup;

<img width="467" height="235" alt="image" src="https://github.com/user-attachments/assets/582a4411-decc-4c5c-ac46-49876739c801" />
output

# **3 Check Existing Tablespaces **

SQL SELECT tablespace_name FROM dba_tablespaces;

<img width="700" height="236" alt="CHEK THE TEBALSEPES " src="https://github.com/user-attachments/assets/77249a8b-e94c-43c2-8e49-e596d2cd51a5" />
output



# **Step 4: Create New Tablespace**

 SQL> CREATE TABLESPACE data_ts
DATAFILE '/u01/db1/data01.dbf' SIZE 10M;

<img width="433" height="153" alt="2 " src="https://github.com/user-attachments/assets/b7f06985-e4d2-4aac-8590-84ba09d61505" />
Output:

# **Step 5: Verify Tablespace Created**

sql SELECT tablespace_name FROM dba_tablespaces;

<img width="547" height="300" alt="3 " src="https://github.com/user-attachments/assets/5376a8d5-7ceb-4614-ba0e-adb82b297274" />
Output:

# Step** 6: Check Tablespace Details**

 sql SELECT tablespace_name, extent_management, allocation_type 
FROM dba_tablespaces;

<img width="698" height="307" alt="image" src="https://github.com/user-attachments/assets/e2fe2f8c-9c39-4ab4-a170-92c64eaa03f5" />
Output:


# **Step 7: Check Segment Space Management**

SELECT tablespace_name, segment_space_management, block_size, status 
FROM dba_tablespaces 
WHERE tablespace_name='DATA_TS';

<img width="592" height="156" alt="4 " src="https://github.com/user-attachments/assets/ed8d5f10-0d92-40d9-b2ee-3c3320637633" />

Output:

Check Datafile in Linux

