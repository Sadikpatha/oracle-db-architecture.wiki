## Backup & Recovery – Day 1

###   1. What is a Backup?
A backup is a copy of important database files used to restore and recover data when loss or corruption happens.

For a DBA, **backup** is the** most important responsibility**.

Oracle supports two major backup types:

 **2. Types of Backups**
**A. Logical Backup**

Backup of database objects (tables, users, schemas)
Performed using EXPDP/IMPDP
Good for data movement and migration
Not suitable for disaster recovery

**B. Physical Backup**

* Backup of physical Oracle files:
* Datafiles
* Control files
* Redo logs
* Spfile
* Archivelogs

* Performed using:

* RMAN (recommended)
* Manual OS copy (old method)

**3. HOT Backup (Online Backup)**

also known as Inconsistent Backup.

Database is UP and RUNNING.

* Requirements:

 SQL>  **ARCHIVELOG mode must be enabled.**

Characteristics:
          * Backup taken while DB is active
          * Changes are recorded in archive logs 
* Can perform:
          * Restore
          * Recover
          * Gives full recovery capability

Example: 

* Backup taken at 7 AM → 20 rows
* Between 7–8 AM → 10 new rows
* During restore:
* Restore backup = 20 rows
* Apply archivelogs = adds 10 rows
* Final result = 30 rows

###  4. COLD Backup (Offline Backup)

also known as **Consistent backup.**

Database must be DOWN.

* Requirements:

**NOARCHIVELOG mode recommended.**

Characteristics:

* DB is cleanly shutdown
* Copy all physical files manually
* Called **consistent backup**
* Recovery is NOT possible, **only restore**

**Example:**

Backup at 7 AM = 20 rows
Insert 10 more rows afterwards
After restore → only 20 rows, remaining 10 rows permanently lost

**5 Why Manual Hot/Cold Backup is NOT Used Today**

Because Oracle provides professional backups using:

✔️ **RMAN (Recovery Manager)**

**✔️ EXPDP / IMPDP (Logical)**

Hot/cold backups are old, slow, and error-prone.

**6. Steps for Manual Cold Backup**

Check current datafile, controlfile, spfile locations

**SQL>select name FROM V$datafiles;**

<img width="473" height="223" alt="Screenshot 2026-05-17 150453" src="https://github.com/user-attachments/assets/d76428ce-7185-4e8e-ab6b-6b136e56a83a" />

**Explanation**: This query displays the physical file locations of all datafiles in the Oracle database. Datafiles store actual user data and are essential components of the database.

**SQL>select name FROM V$controlfiles;**

<img width="592" height="163" alt="Screenshot 2026-05-17 150640" src="https://github.com/user-attachments/assets/fddd8d13-8a2a-446f-a761-49ae198bd39a" />

Description: This query retrieves the file paths of control files in an Oracle database. Control files store essential metadata required for database startup and recovery.

This query shows the physical location of control files in the database.
👉 Why it is used:
To check where control files are stored, which are required to start and manage the database. 

**SQL>SHOW parameter spfile;**

<img width="872" height="142" alt="Screenshot 2026-05-17 150728" src="https://github.com/user-attachments/assets/75311dd8-ea9e-48b2-aa5a-9477061d968d" />

This command checks whether the database is using an SPFILE and shows its location.

👉 **Why it is used:**

To know from which file (SPFILE or PFILE) the database is started and where it is stored

**What is RMAN Target?**

👉 Target means the main database connection

👉 The database to which RMAN connects to perform backup and recovery operations is called the target database in Oracle Database

<img width="864" height="303" alt="Screenshot 2026-05-17 194233" src="https://github.com/user-attachments/assets/adfc576c-2b12-4eb8-87d4-7c5d20ca2fd8" />

This command connects RMAN to the current database.

**What is LIST BACKUP?**

👉 LIST BACKUP command is used to display information about existing backups in Oracle Database

<img width="1275" height="415" alt="delet backup  " src="https://github.com/user-attachments/assets/1623c7e1-b6e1-44fe-a101-63fb4d17f14e" />

**RMAN> delete backup;**

<img width="632" height="138" alt="n o backup png" src="https://github.com/user-attachments/assets/23c5dcd7-74c2-4c0a-9020-aa1e6ba9b90e" />

<img width="790" height="31" alt="yes  karna padega" src="https://github.com/user-attachments/assets/fe276494-ca16-468b-8860-4210f677e381" />

yes

**What is BACKUP DATABASE?**

👉 BACKUP DATABASE command is used to take a full backup of the entire database in Oracle Database

🔹 **Command** rman>cBACKUP DATABASE

<img width="887" height="299" alt="Screenshot 2026-05-17 200313" src="https://github.com/user-attachments/assets/2ab8b03d-ed04-4241-962e-ae80039f1f31" />

**Work**
* Backs up all datafiles

* Includes required files for recovery

* Used for restore and recovery

**RMAN> BACKUP TABLESPACE USERS**

🔹** What is this?**

👉 BACKUP TABLESPACE users; command is used to take a backup of a specific tablespace (USERS) in Oracle Database

🔹 Command 

<img width="1703" height="423" alt="tablespace " src="https://github.com/user-attachments/assets/3a618cfe-828c-4fe7-86a8-1a55252575cf" />

**Work**

* Backup only USERS tablespace

* Faster than full database backup

* Useful when only one tablespace needs backup


This command takes a backup of a specific datafile.

**RMAN> backup datafile '/u01/app/oracle/oradata/PROD/users01.dbf**

<img width="1697" height="423" alt="backup datafile u01 app oraclepng" src="https://github.com/user-attachments/assets/41506c40-9dec-4160-8b34-c4dac5a82fcc" />

**Work**

* Backup only one datafile

* Useful for partial backup

* Faster than tablespace or full backup

**Why it is used:**

To protect and recover that particular datafile in case of failure or data loss

 RMAN BACKUP DATAFILE (by 7 ID)

🔹 What is this?

👉 BACKUP DATAFILE 7; command is used to take a backup of a specific datafile using its file number (ID) in Oracle Database

🔹 Command

<img width="1707" height="426" alt="backup datafile " src="https://github.com/user-attachments/assets/2a7963df-6f6b-4c3f-9312-43ab31feba0f" />

**Work**

* Backup datafile using file number (7)

* Same as path-based backup, but easier

* Useful when file path is not known


**RMAN BACKUP SPFILE**

🔹 **What is this?**

👉 BACKUP SPFILE; command is used to take a backup of the server parameter file (SPFILE) in Oracle Database

**Work**

* Backup of SPFILE (database configuration file)

* Contains all database parameters

* Required during database recovery

**RMAN BACKUP CURRENT CONTROLFILE**

🔹** What is this?**

👉 BACKUP CURRENT CONTROLFILE; command is used to take a backup of the current control file in Oracle Database

🔹 Command

<img width="1696" height="430" alt="backup current controlfile; " src="https://github.com/user-attachments/assets/5151da98-102d-4238-812c-9d377b1b1785" />

Work

* Backup of control file (metadata of database)

* Contains info about:

* Datafiles

* Redo logs

* Database structure

* Required for restore and recovery


**RMAN BACKUP DATABASE PLUS ARCHIVELOG**

🔹 **What is this?**

👉 BACKUP DATABASE PLUS ARCHIVELOG; command is used to take a full database backup along with all archive logs in Oracle Database

🔹 Command

<img width="718" height="305" alt="backup database plus archivelog; " src="https://github.com/user-attachments/assets/e730cda8-aa83-4a51-8868-45ca613b630c" />

**Work**

* Backup of all datafiles (full database)

* Backup of all archivelogs

* Ensures complete recover

**RMAN BACKUP ARCHIVELOG SEQUENCE**

🔹 **What is this?**

👉 BACKUP ARCHIVELOG SEQUENCE 10; command is used to take a backup of a specific archive log by sequence number (10) in Oracle Database

🔹 Command

<img width="1693" height="382" alt="backup archivelog sequence 10; " src="https://github.com/user-attachments/assets/828b702b-4bbb-4989-afec-734c80c977ac" />

**Work**

* Backup only archive log sequence 10

* Useful for targeted recovery

* Saves time (no need to backup all logs)

**RMAN INCREMENTAL LEVEL 0 BACKUP**

🔹 What is this?

👉 BACKUP INCREMENTAL LEVEL 0 DATABASE; command is used to take a base full backup in Oracle Database

🔹 Command

<img width="987" height="470" alt="backup incremental level 0 database; " src="https://github.com/user-attachments/assets/009bcee8-aac3-4d7f-95a9-9d33d25318a8" />

**Work**

* Takes full database backup (base backup)

* Used as base for Level 1 incremental backups

* First step in incremental backup strategy

**RMAN CUMULATIVE INCREMENTAL LEVEL 1 BACKUP**

🔹** What is this?**

👉 BACKUP CUMULATIVE INCREMENTAL LEVEL 1 DATABASE; command is used to take a Level 1 cumulative backup in Oracle Database

🔹 Command

<img width="883" height="512" alt="backup cumulative incremental level 1 database; " src="https://github.com/user-attachments/assets/86c8239f-44f1-449c-9a3e-80766002ecaf" />

**Work**

* Backs up changes since last Level 0 backup

* Does NOT depend on previous Level 1

* Easier and faster recovery


** What is this?**

👉 BACKUP CUMULATIVE INCREMENTAL LEVEL 1 DATABASE; command is used to take a Level 1 cumulative backup in Oracle Database

Command

<img width="902" height="493" alt="incremenetel " src="https://github.com/user-attachments/assets/54708ff5-14b1-474d-8f3e-0ae89f84b446" />

**Work**

* Backs up changes since last Level 0 backup

* Does NOT depend on previous Level 1

* Easier and faster recovery


                                                  **Backup Location Check**
basc>
cd /u01/app/oracle/fast_recovery_area/PROD/autobackup/

<img width="846" height="150" alt="image" src="https://github.com/user-attachments/assets/fc2aea56-00c1-4aa6-8c4e-f49d75d32144" />

Navigated to Fast Recovery Area (FRA) to check RMAN backup location.

Har folder ek backup date represent karta hai

basc>
ll

Listed available backup folders and files.

👉 Then moved inside backup folder:

<img width="1062" height="410" alt="image" src="https://github.com/user-attachments/assets/8ccedf75-9155-4858-987a-016874b50e10" />

5. Correct path me wapas gaye

cd /u01/app/oracle/fast_recovery_area/PROD/autobackup/

👉 Phir se correct directory me aaye

6. Correct backup folder open kiya

cd 2026_05_18

👉 Ye latest backup folder hai

7. Backup file verify ki
ll

👉 Output:

o1_mf_s_1233613136_00pjqtq5_.bkp

👉 Ye file hai:

SPFILE + Control file backup
Automatically RMAN ne create ki

Navigated to Fast Recovery Area (FRA) to verify backup files.
Checked autobackup directories based on date.

Verified backup file:
- Control file and SPFILE autobackup generated successfully.

Handled directory navigation errors and corrected paths.

<img width="797" height="320" alt="oraenv" src="https://github.com/user-attachments/assets/b4151b37-57ec-4f80-b804-8975c64437bb" />

5. Set Oracle Environment

. oraenv

➡️ Sets ORACLE_SID (PROD) and environment variables.

6. Connect to Database

sqlplus / as sysdba

➡️ Connects to Oracle database as SYSDBA.


 SQL >desc dba_data_files;

<img width="853" height="440" alt="desc png" src="https://github.com/user-attachments/assets/c76ed714-47ea-4258-b444-075b1bdfdce2" />

Displays structure of datafiles (FILE_NAME, FILE_ID, TABLESPACE_NAME).

Check Datafiles in Database

SELECT FILE_ID, TABLESPACE_NAME, FILE_NAME FROM DBA_DATA_FILES;

<img width="749" height="587" alt="Screenshot 2026-05-18 224643" src="https://github.com/user-attachments/assets/0416c847-5209-4fda-a8da-4e20d7461dc7" />

This query shows:

**FILE_ID → Datafile number**

**TABLESPACE_NAME → Tablespace name**

**FILE_NAME → Physical file location**

👉 Example Output:

SYSTEM    → /u01/app/oracle/oradata/PROD/system01.dbf  

SYSAUX    → /u01/app/oracle/oradata/PROD/sysaux01.dbf  

UNDOTBS1  → /u01/app/oracle/oradata/PROD/undotbs01.dbf  

USERS     → /u01/app/oracle/oradata/PROD/users01.dbf  