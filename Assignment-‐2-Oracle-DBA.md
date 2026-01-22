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

