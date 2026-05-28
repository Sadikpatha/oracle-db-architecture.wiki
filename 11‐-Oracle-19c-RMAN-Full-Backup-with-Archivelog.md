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

[oracle@localhost ~]$ **rman target /**


<img width="880" height="208" alt="step 17 open rman " src="https://github.com/user-attachments/assets/ab1c568d-49bf-4d8b-9851-ea0585b7bdac" />

RMAN connected successfully

**Step 5: Start Database in NOMOUNT Mode**

RMAN> startup nomount;

<img width="497" height="297" alt="step 18 png startup nomanut" src="https://github.com/user-attachments/assets/7a45fc53-aeac-4618-9fc7-5b66c40e31fc" />

**Step 6: Restore Control File from Autobackup**

RMAN> restore controlfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_05_25/o1_mf_s_1234179209_o17skkm1_.bkp';

<img width="1392" height="307" alt="step 19 restore controlfile file from aupng" src="https://github.com/user-attachments/assets/19b758a9-4d79-48cc-ac47-5c9df8cfe83d" />

**Step 7: Mount Database**

**RMAN> alter database mount;**

<img width="348" height="121" alt="step 20 mount datbase png" src="https://github.com/user-attachments/assets/2d948dd1-4117-4d0c-8b02-83a89b269fe1" />

**Step 8: Restore Database**

**RMAN> restore database;**

<img width="1101" height="655" alt="step 21 restro datbase " src="https://github.com/user-attachments/assets/62c6d13c-76c1-4371-a336-4fd74d455ede" />

<img width="1780" height="338" alt="step 21 finished restre" src="https://github.com/user-attachments/assets/d940c0ec-12b0-4c06-8fd5-697145bfc986" />

**This step restores all database datafiles from RMAN backup.**

**Step 9: Recover Database**

**RMAN> recover database;**

<img width="1205" height="307" alt="step 22 recover database " src="https://github.com/user-attachments/assets/f67797cc-2439-44ba-8b7d-f4087b2470dc" />

Recovery completed

**Archivelogs applied successfully for recovery.**

**Step 10: Open Database**

**RMAN> alter database open;**

<img width="777" height="177" alt="step 23 open database " src="https://github.com/user-attachments/assets/c8aad371-422f-4d41-b747-876fcd968d78" />

                           ##           Exit RMAN

**Step 1: Check Archive Log Mode**

**SQL> archive log list;**

<img width="630" height="195" alt="step 24 chek archive log mode " src="https://github.com/user-attachments/assets/11fcf099-0ceb-4d92-9b6a-cd3e705938ad" />

* Database in ARCHIVELOG mode

* Automatic archival enabled

**Step 2: Check Datafile Locations**

**SQL> select name from v$datafile;**

<img width="462" height="203" alt="step 25 check datafile location" src="https://github.com/user-attachments/assets/7556e263-979b-4a68-8d2b-038492078d57" />

**output:**

**Step 3: Simulate Datafile Loss**

**rm -rf /u01/app/oracle/oradata/PROD/users01.dbf**


**Step 4: Database Error After Datafile Loss**

**SQL> shutdown immediate;**

<img width="307" height="132" alt="step 26 shutdown database" src="https://github.com/user-attachments/assets/ca6e233a-181c-4dbd-9116-1203322213ff" />

**Step 6: Open RMAN**

**rman target /**

<img width="861" height="238" alt="step 27 open rman" src="https://github.com/user-attachments/assets/b844183c-9980-40ba-9bae-17a3c13c1989" />

**Step 7: Startup and Mount Database**

**RMAN> startup mount;**

<img width="513" height="271" alt="step 28 startup dadabase in mount mode " src="https://github.com/user-attachments/assets/b75af25c-2068-46d9-9a24-78a695ad2e27" />

**Step 4: Restore Database**

**RMAN> restore database;**

<img width="1792" height="448" alt="step 29 restore database " src="https://github.com/user-attachments/assets/a5ca399e-d3fd-40a7-a1c7-33ef959682e3" />

**This command restores all database datafiles from RMAN backup.**

**Step 5: Recover Database**

<img width="1202" height="322" alt="step 30 recover database png" src="https://github.com/user-attachments/assets/390e6721-8129-4d13-9fac-68761d369d42" />

Archivelogs applied successfully.

**Step 6: Open Database**

**RMAN> alter database open;**

**Step 7: Exit RMAN**

Step 7: Exit RMAN

**Step 1: Connect as SYSDBA**

**SQL> conn /as sysdba**

<img width="238" height="80" alt="step 31 connect as sysdba " src="https://github.com/user-attachments/assets/8baed5a3-a94c-4c15-8186-b1c0825c4267" />

SYSDBA connected

**Step 2: Describe DBA_DATA_FILES View**

**SQL> desc dba_data_files;**

<img width="748" height="430" alt="step 31 describe dba dat file view png" src="https://github.com/user-attachments/assets/c4d590c1-709c-45c1-9566-254f5c1e3728" />

**Full column structure outp**

**SQL> select FILE_ID, FILE_NAME from dba_data_files;**

<img width="598" height="213" alt="image" src="https://github.com/user-attachments/assets/a003dcb5-0d15-4cac-b716-a8c343aad5ab" />

* * Datafile ID

* * Datafile path/location

**Step 3: Offline Datafile Correctly**

SQL> alter datafile '/u01/app/oracle/oradata/PROD/users01.dbf' offline;

<img width="876" height="93" alt="image" src="https://github.com/user-attachments/assets/37373c5f-de71-4c65-a360-d6b00c73b978" />

**Step 4: Open RMAN**

**SQL> !rman target /**

<img width="852" height="240" alt="image" src="https://github.com/user-attachments/assets/94e1770d-70c4-45a8-beb2-96218542bf05" />

**RMAN connected successfully**


**Step 5: Restore Missing Datafile**

RMAN> restore datafile 7;

<img width="1781" height="352" alt="image" src="https://github.com/user-attachments/assets/40d218d1-c86c-479a-8ef4-0c0acc9863c8" />

**Restore completed message**

**Step 6: Recover Datafile**

RMAN> recover datafile 7;

<img width="1268" height="338" alt="image" src="https://github.com/user-attachments/assets/32bbb460-657a-45c5-a4ea-4a0bd78c1c13" />

Recovery completed using archive logs:

Sequence 22

Sequence 23

**Step 7: Exit RMAN**

RMAN> exit

**Step 8: Bring Datafile Online**

**SQL> alter database datafile 7 online;**

<img width="422" height="123" alt="image" src="https://github.com/user-attachments/assets/d8bb702a-67f0-4707-aa91-e2712e90db49" />

Datafile online successfully

**: Verify Table Access**

Step 2: Verify SCOTT.EMP Table

**SQL> select * from scott.emp;**

<img width="943" height="398" alt="Screenshot 2026-05-27 223827" src="https://github.com/user-attachments/assets/6686c3e9-957d-4bc3-898d-5a5ba32de12c" />

**Verify database access after datafile recovery**

**Check EMP table records**

cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs

ll

**Ab spfileprod.ora dikh jayega.**

Fir delete karo:

**rm spfileprod.ora initprod.ora**

ll

cd command

ll before delete

rm spfileprod.ora initprod.ora

Final ll output after delete

cd /u01/app/oracle/oradata/PROD

<img width="803" height="576" alt="rm control01" src="https://github.com/user-attachments/assets/8675a4cd-ad49-49f9-a310-d22099fbcb16" />

ll

Ab control01.ctl dikh jayega.

Fir delete karo:

**rm control01.ctl**

**Fir verify:**

ll

<img width="820" height="500" alt="final ll output aftr deletion" src="https://github.com/user-attachments/assets/f37de612-1202-4d62-8ade-31d9c76808cb" />

**Final ll output after deletion**

cd /u02

ll

<img width="766" height="115" alt="rm control file 02   5" src="https://github.com/user-attachments/assets/bfcd5fa8-80c6-41e7-a237-f64ef51e78f2" />

rm control03.ctl

<img width="773" height="97" alt="rm control 03" src="https://github.com/user-attachments/assets/5802f074-4045-4c55-aeed-4bc59a61485e" />

/u02 directory

ll output showing control03.ctl

rm control03.ctl

Final ll output after delete

Oracle Datafile Deletion Simulation – PROD Database

**Step 1: Remove All Datafiles**

[oracle@localhost PROD]$ rm *.dbf

<img width="805" height="67" alt="rm dbf 7" src="https://github.com/user-attachments/assets/3a5140af-9f63-4168-ac1f-0537a5bd1c57" />


**Step 2: Verify Datafiles Deleted**

[oracle@localhost PROD]$ ls -ltr

<img width="807" height="343" alt="ls ltr " src="https://github.com/user-attachments/assets/ccbb112e-0960-40ae-9c19-14506700761b" />


Simulated complete Oracle 19c database datafile loss by deleting all .dbf files from the PROD database directory.


