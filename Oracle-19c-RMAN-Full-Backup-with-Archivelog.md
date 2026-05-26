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

**Step 7: Verify Backup (Optional)**

**RMAN> list backup summary;**


                      ###   Oracle SPFILE Recovery using RMAN – PROD Database

**Step 1: Check SPFILE Locatio**

**SQL> show parameter spfile;**

<img width="877" height="172" alt="step - 7 chek spfile locations " src="https://github.com/user-attachments/assets/ddf612f1-4aa8-4cc0-9815-8a797665d7b8" />

/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprod.ora

**Output verified:**

**Step 2: Shutdown Database**

**SQL> shutdown immediate;**

<img width="296" height="103" alt="8 shutdown database " src="https://github.com/user-attachments/assets/6b8f3490-2ca7-4cc1-9318-17624f97e296" />

**Database shutdown successful**

**Step 3: Startup Failure Due to Missing SPFILE/PFILE**

**SQL> startup**

<img width="460" height="255" alt="9 startup failure " src="https://github.com/user-attachments/assets/bb3911d0-c472-4cad-9ed3-1a30a2e71fb9" />

**Step 4: Connect RMAN**

**SQL> !rman target /**

<img width="863" height="190" alt="step connect raman 10" src="https://github.com/user-attachments/assets/fe58262d-7b16-4b25-a4c7-cd5dab90ce53" />

**RMAN connected**

**Step 5: Start Instance in NOMOUNT**

**RMAN> startup nomount;**

<img width="307" height="137" alt="step 11 restore spfile " src="https://github.com/user-attachments/assets/e7b2c961-7255-4d99-8dda-98a1d0dbbf33" />

**Step 6: Restore SPFILE from Autobackup**

RMAN> restore spfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_05_25/o1_mf_s_1234179209_o17skkm1_.bkp';

**Step 7: Shutdown Instance**

**RMAN> shutdown immediate;**

<img width="685" height="155" alt="step shutown immediate 12png" src="https://github.com/user-attachments/assets/7db737d2-00a8-4407-ba00-633ac8a46ec0" />

Instance shutdown

**Step 8: Start Database Normally**

**RMAN> startup**

<img width="508" height="316" alt="step start database normally 13" src="https://github.com/user-attachments/assets/2a3e6e91-ef14-4911-9ad0-fe55d6491446" />

* Instance Started

* Database Mounted

* Database Opened

###                                   Step 9: Exit RMAN



                    ###  Oracle Control File Recovery using RMAN – PROD Database

**Step 1: Check Control File Locations**

<img width="521" height="187" alt="step 13 ke niche   conn sysdba " src="https://github.com/user-attachments/assets/a3f45232-edf1-4de4-b3c6-253d9b6e565d" />

**SQL> select name from v$controlfile;**

<img width="880" height="166" alt="step 14 chek control file " src="https://github.com/user-attachments/assets/257cab68-b05e-4aad-8b65-fe46d423a6c3" />

**Step 3: Abort Database**

**SQL> shutdown abort**

<img width="288" height="42" alt="step 16 abort datbase png" src="https://github.com/user-attachments/assets/970094bb-d41b-4924-b770-75a30a11739c" />


**Step 4: Open RMAN**

[oracle@localhost ~]$ rman target /


<img width="880" height="208" alt="step 17 open rman " src="https://github.com/user-attachments/assets/ab1c568d-49bf-4d8b-9851-ea0585b7bdac" />


