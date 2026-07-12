**1. Logical Backup**

Logical backup is taken using Oracle Data Pump utilities:

EXPDP → Export Data Pump (backup)
IMPDP → Import Data Pump (restore)
Logical backup exports database objects as SQL metadata and data, not physical blocks.

Examples of logical backups:

* Full database
* Schema
* Tablespace
* Table
* Rows (using filters)
* SCN / Timestamp based
Logical backup does not require recovery like RMAN.

**2. Pre-Requisites for EXPDP**
2.1 Create Physical Directory (OS level)

mkdir -p /u02/expdp
chown -R oracle:oinstall /u02
chmod -R 775 /u02

2.2 Create Logical Directory (Database level)

CREATE DIRECTORY sha AS '/u02/expdp';

* If directory already exists:

CREATE OR REPLACE DIRECTORY sha AS '/u02/expdp';

2.3 Grant Permission on Directory

GRANT READ, WRITE ON DIRECTORY sha TO system;
-- or
GRANT READ, WRITE ON DIRECTORY sha TO scott;

**. Full Database Export (EXPDP)**

3.1 Command

expdp system/oracle
directory=sha
dumpfile=full_orcl.dmp
logfile=full_orcl.log
full=y

This starts a full logical backup.

**. Check Running EXPDP Job**
4.1 From OS

ps -ef | grep expdp

**4.2 From Database**

SELECT owner_name,
       job_name,
       operation,
       job_mode,
       state
FROM dba_datapump_jobs;

Example output:

* OPERATION → EXPORT
* JOB_MODE → FULL
* STATE → EXECUTING
* JOB_NAME → SYS_EXPORT_FULL_01
5. Stop a Running EXPDP Job
5.1 Stop from Same Terminal

**5. Stop a Running EXPDP Job**

### 5.1 Stop from Same Terminal

* Press:

Ctrl + C

* we will get the EXPORT> prompt.

EXPORT> STOP

* Confirm with:

YES

Now the job state becomes NOT RUNNING.

**6. Resume a Stopped EXPDP Job (ATTACH)**

