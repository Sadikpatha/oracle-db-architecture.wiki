This document explains step-by-step manual database creation in Oracle using init.ora file.

## Database Name: SADIK

###  Step 1: Navigate to dbs directory
Command:
cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs/

<img width="757" height="32" alt="image" src="https://github.com/user-attachments/assets/0836be5f-a60e-49e3-a2ff-3593a61f1e35" />

**Description**:
This command is used to move into the dbs directory where Oracle parameter files are stored.


 ### Step 2: List files
Command:
ll
<img width="821" height="347" alt="image" src="https://github.com/user-attachments/assets/641782dd-d0b0-48e2-8200-4416170b18ae" />

**Description:**
This command displays all files in the dbs directory such as init.ora, spfile, etc.

### Step 3: View init file
Command:
cat init.ora


<img width="837" height="422" alt="image" src="https://github.com/user-attachments/assets/e9438e32-7ed3-4e2e-af62-ed2951424836" />

**Description:**
This command is used to view the contents of the initialization parameter file which contains database configuration settings.


###  Step 4: Create custom init file
Command:
vi initorclm.ora

<img width="492" height="22" alt="image" src="https://github.com/user-attachments/assets/8b2e0cc3-f542-4bff-9cee-a102fe88e1d8" />

**Description:**
This file is created for orclm  database with customized parameters like db_name, control_files, memory, etc.




