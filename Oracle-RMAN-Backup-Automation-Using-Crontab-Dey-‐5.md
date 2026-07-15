
### Project Objective

This project demonstrates how to automate Oracle Database physical backups using RMAN and Linux Crontab. Instead of taking backups manually every day, the backup runs automatically at a scheduled time.

**Step 1: Check Database**

Login as Oracle user.

sqlplus / as sysdba

<img width="791" height="260" alt="image" src="https://github.com/user-attachments/assets/91fa0468-069a-4bc2-9a43-764927c62e8a" />

next -*  startup

**Check database name.**

**SELECT name FROM v$database;**

<img width="897" height="316" alt="image" src="https://github.com/user-attachments/assets/b56a8dcf-42ca-40c8-8735-21402fbda93f" />

**archive log list;**

**Check archive log mode.**


                             #       Step 2: Create RMAN Backup Script

Go to /u02.

cd /u02

vi rmanbackup.sh

Give execute permission.

chmod 775 /u02/rmanbackup.sh

Check permission.

ls -l /u02/rmanbackup.sh


<img width="767" height="126" alt="Screenshot 2026-07-14 190439" src="https://github.com/user-attachments/assets/4d836371-cc9e-4c44-8a17-f99b8777fd42" />


Paste:

export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$ORACLE_HOME/bin:/usr/bin:/bin

rman target / <<EOF
run
{
backup database plus archivelog;
}
exit;
EOF


Give execute permission.


**Step 3: Test RMAN Backup**

**Run the script manually.**

**/u02/rmanbackup.sh**

<img width="867" height="512" alt="4 manul" src="https://github.com/user-attachments/assets/30d39b4e-3b53-4da7-a382-347492fcf5ea" />

<img width="1061" height="235" alt="4 ka hi hai manul" src="https://github.com/user-attachments/assets/8ef361b6-12cb-4de5-a41a-172a4ed3cd00" />

RMAN starts taking a full database backup along with archive logs.

**Step 4: Verify Backup**

Connect RMAN.

rman target /

Display available backups.

list backup summary;

<img width="1022" height="808" alt="veryp backup 5" src="https://github.com/user-attachments/assets/b845cf3f-5212-41e0-8ed0-a2079f854a05" />

**Step 5: Configure Crontab**

Edit cron jobs.


**crontab -e**

Add the following entry.

10 18 * * * /u02/rmanbackup.sh > /u02/rman_output.log

This runs the backup every day at 6:10 PM.

Verify cron entry.

crontab -l

<img width="606" height="50" alt="6" src="https://github.com/user-attachments/assets/d1738b2b-17da-4fdf-8a9f-2b091aacd379" />

**Step 6: Check Backup Log **

Display log file.


cat /u02/rman_output.log

<img width="868" height="512" alt="7" src="https://github.com/user-attachments/assets/d22c6c4b-2143-4b97-809a-dc708be0b592" />


## SQL Commands Used

sqlplus / as sysdba

SELECT name FROM v$database;

archive log list;

exit;

## Linux Commands Used

su - oracle
cd /u02
vi rmanbackup.sh
chmod 775 rmanbackup.sh
ls -l
crontab -e
crontab -l
cat rman_output.log
tail -f rman_output.log

























































