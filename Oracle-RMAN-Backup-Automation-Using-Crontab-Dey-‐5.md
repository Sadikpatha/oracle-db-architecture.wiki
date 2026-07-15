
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
















































































