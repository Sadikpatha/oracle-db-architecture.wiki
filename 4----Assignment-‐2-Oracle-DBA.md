# ASSIGNMENT-2

## Name: Sadik Salim Pathan
## Subject: Oracle DBA
## Topic: Controlfile & Redolog Multiplexing

## objective
To implement control file multiplexing for PROD database.

<img width="778" height="438" alt="Screenshot 2026-01-21 230738" src="https://github.com/user-attachments/assets/b59a9496-b0e7-4ee4-8baa-491820102189" />


## 1. CONTROL FILE MULTIPLEXING

### Step 1: Check existing control files

       
<img width="565" height="127" alt="current control file check" src="https://github.com/user-attachments/assets/273bac17-e094-4d58-aa70-5ffefbbeeac9" />

 Output (image me):


## Step 2: Shutdown database
shutdown immediate;

<img width="373" height="47" alt="Screenshot 2026-01-21 232716 png-7" src="https://github.com/user-attachments/assets/5af3ed0c-848e-4d13-9a3a-27203736b15c" />

## Step 3: Create new directory

<img width="677" height="71" alt="step 3 new directory create " src="https://github.com/user-attachments/assets/881802b9-5eb3-47c4-965e-69c72d3dbdd9" />

## Step 4: Copy control file

cp /u01/app/oracle/prod/control01.ctl \
/u01/app/oracle/prod/newcfile/controlnew.ctl

<img width="1257" height="27" alt="step 4 control file copy " src="https://github.com/user-attachments/assets/c0867fd9-a53f-467c-975c-1cc39a9f5c9a" />

## Step 5: Update control_files parameter

<img width="622" height="125" alt="step 5 " src="https://github.com/user-attachments/assets/4e8f747d-ca7c-4e26-ab13-bbff2a93ab8c" />

## Step 6: Startup database
startup;

## Step 7: Verification
select name from v$controlfile;

<img width="673" height="162" alt="step 7" src="https://github.com/user-attachments/assets/f34c4428-010f-4775-89b5-a6f61faa4470" />
                       ## Result
Control file multiplexing successfully implemented.

                        
                        ## Redo Log File Multiplexing 

## Objective
To implement redo log multiplexing for PROD database.


## Step 1: Check existing redo log files
select group#, member from v$logfile;

<img width="482" height="298" alt="step 1 current redo logs check" src="https://github.com/user-attachments/assets/060cb68b-1e5e-42a9-bb55-e5533aea4a7a" />

## Step 2: Create new directory
mkdir -p /u01/app/oracle/oradata/PROD/redomultiplex

<img width="997" height="97" alt="Step 2 Create new directory" src="https://github.com/user-attachments/assets/92164f3e-fe51-4245-aedb-5679cf5a52b3" />

## Step 3: Add redo log members

<img width="730" height="237" alt="Step 3 Add redo log members" src="https://github.com/user-attachments/assets/befd60e7-ab4b-4483-ab8b-ac549d0bc0f2" />

## Step 4: Verification

select group#, member from v$logfile;

<img width="593" height="635" alt="Step 4 Verification" src="https://github.com/user-attachments/assets/1c424543-fbf2-4b08-9927-2f12f49c75d9" />

## Result
Redo log file multiplexing completed successfully.