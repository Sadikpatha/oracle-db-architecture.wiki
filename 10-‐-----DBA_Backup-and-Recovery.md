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