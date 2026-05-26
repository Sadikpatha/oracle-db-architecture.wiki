    ** Performed Oracle 19c RMAN full database backup with archivelog in ARCHIVELOG mode on PROD database.**

### Oracle RMAN Full Backup with Archivelog – PROD Database

### Step 1: Set ORACLE_SID

<img width="368" height="87" alt="step 1 " src="https://github.com/user-attachments/assets/a8b67e2c-ac7c-4df0-aa17-ae5651f692db" />

**Step 2: Start SQL*Plus**

**SQL*Plus login successful**

<img width="783" height="236" alt="step 2 and 3 " src="https://github.com/user-attachments/assets/2a2880bf-7d97-4aa3-89ef-fc1f94954923" />

**Step 3: Startup Database**

**SQL> startup**

<img width="472" height="211" alt="image" src="https://github.com/user-attachments/assets/eacd642d-2b93-48f1-9ee0-f6f65f45c58c" />

**Database status:**

**Instance Started**

**Database Mounted**

**Database Opened**

**Step 4: Check Archive Log Mode**

**SQL> archive log list;**

<img width="617" height="162" alt="4" src="https://github.com/user-attachments/assets/78288763-dd04-4a0d-a426-92949d6710ee" />

archive log list output

* Verified:

* Archive Mode Enabled

* Automatic Archival Enabled

**Step 5: Open RMAN**

**SQL> !rman target /**

<img width="876" height="201" alt="step - 5 " src="https://github.com/user-attachments/assets/abf6c5a6-e4fb-4a67-b304-7d6ed5ced8f0" />

**RMAN connected successfully**

**Step 6: Take Full Database Backup with Archivelog**

**RMAN> backup database plus archivelog;**

<img width="707" height="316" alt="step 6 tale full datadbes backup png" src="https://github.com/user-attachments/assets/cd7bcb31-47d0-47b2-b197-8d4a137032fb" />

* Backup start output

* Channel allocation

* Datafile backup running

* Archivelog backup running

<img width="1346" height="90" alt="5 finished backup " src="https://github.com/user-attachments/assets/1ee22c09-59bc-4c45-a72c-350594b12f4a" />

*** Finished backup message**

