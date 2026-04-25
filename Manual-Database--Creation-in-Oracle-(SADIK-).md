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

### Step 4:“I use ls -ltr to check latest created files at bottom

Command: ls -lt

<img width="760" height="353" alt="image" src="https://github.com/user-attachments/assets/3d937139-efd6-47d5-92f0-3e683c82496d" />

**Description:**
This command is used to list files in long format sorted by time in reverse order.
It shows oldest files first and newest files last along with file details.


