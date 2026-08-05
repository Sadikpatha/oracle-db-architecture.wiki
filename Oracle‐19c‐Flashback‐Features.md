Oracle 19c - Flashback Table
Chapter 1
What is Flashback Table?

Flashback Table Oracle Database का एक feature है जिसकी मदद से किसी एक Table को उसके पुराने समय (Past Time) में वापस लाया जा सकता है।

अगर किसी user ने गलती से DELETE, UPDATE या TRUNCATE (कुछ मामलों को छोड़कर) जैसी operation कर दी हो, तो Flashback Table की मदद से table को पुराने data के साथ restore किया जा सकता है।

**Why Do We Use Flashback Table?**

Flashback Table का उपयोग तब किया जाता है जब किसी specific table पर गलती से data change हो गया हो।

Example

मान लीजिए Employee Table में 1000 Records हैं।

गलती से किसी User ने:

**DELETE FROM EMPLOYEE;**
**COMMIT;**

चला दिया।

Backup Restore करने में समय लगेगा।

ऐसी स्थिति में Flashback Table का उपयोग करके Table को पुराने समय पर वापस लाया जा सकता है।


**Flashback Database**
Chapter 2
What is Flashback Database?

Flashback Database Oracle का एक recovery feature है जो पूरे Database को किसी पुराने समय (Point in Time), SCN या Restore Point पर वापस ले जाता है।

यदि किसी DBA या Developer से बड़ी गलती हो जाए (जैसे गलत script चलाना), तो backup restore करने की बजाय Flashback Database का उपयोग करके database को जल्दी recover किया जा सकता है।


**Why Do We Use Flashback Database?**

Flashback Database का उपयोग तब करते हैं जब:

गलती से बहुत सारे records update हो गए।
गलती से tables delete हो गईं।
Testing के बाद database को पुरानी स्थिति में लाना हो।
Logical corruption हो गई हो।
Backup restore में बहुत समय लगता हो।


**How Flashback Database Works**

Flashback Database UNDO का उपयोग नहीं करता।

यह Flashback Logs का उपयोग करता है।

जब database में changes होते हैं:

User DML करता है।
Redo Generate होता है।
LGWR Redo Logs लिखता है।
RVWR (Recovery Writer) Flashback Logs FRA में लिखता है।
Flashback Database इन्हीं Logs से पुराने समय पर वापस

Flashback Database Requirements

**Flashback Database उपयोग करने के लिए:**

Database ARCHIVELOG Mode में होना चाहिए।
Fast Recovery Area (FRA) Configure होना चाहिए।
Flashback Database ON होना चाहिए।
Restore Point होना चाहिए।
पर्याप्त Flashback Logs उपलब्ध होने चाहिए।

**Flashback Transaction Query**
**Chapter 3**


Flashback Transactio ab isk adedo

बिल्कुल। नीचे Chapter 3 – Flashback Transaction Query GitHub के लिए Professional Notes दिए गए हैं।

Oracle 19c – Flashback Transaction Query
Chapter 3

**What is Flashback Transaction Query?**

Flashback Transaction Query Oracle Database का एक Feature है जिसकी सहायता से किसी भी Committed Transaction की पूरी जानकारी देखी जा सकती है।

यह बताता है:

किस User ने Transaction किया
कौन-सा Operation हुआ (INSERT, UPDATE, DELETE)
कब Commit हुआ
Transaction ID (XID)
Commit SCN
Undo SQL

Note: Flashback Transaction Query Data Restore नहीं करता, बल्कि Transaction History दिखाता है।

Why Do We Use Flashback Transaction Query?

Flashback Transaction Query का उपयोग तब किया जाता है जब DBA को पता लगाना हो कि:

Data किसने बदला?
कब बदला?
कौन-सा Transaction था?
उसे Undo कैसे करें?


<img width="717" height="742" alt="step1" src="https://github.com/user-attachments/assets/d73b8015-2edf-48c0-a44a-3d8c290daa54" />

DESC V$DATABASE
Command

**DESC V$DATABASE;**


Purpose

DESC V$DATABASE command का उपयोग V$DATABASE View की Structure (Columns) देखने के लिए किया जाता है।

यह command बताती है कि V$DATABASE view में कौन-कौन से columns उपलब्ध हैं और उनका data type क्या है।

Why We Use It?
Database Information देखने के लिए
Database Name जानने के लिए
Database ID (DBID) देखने के लिए
Open Mode जानने के लिए
Log Mode (ARCHIVELOG/NOARCHIVELOG) देखने के लिए
Flashback Status देखने के लिए
Database Role (PRIMARY/STANDBY) देखने के लिए


<img width="511" height="133" alt="step 2" src="https://github.com/user-attachments/assets/ac91d59a-f48e-4017-abab-fff87ec11988" />

Check Database Name and Flashback Status
Command

SELECT NAME, FLASHBACK_ON
FROM V$DATABASE;

Purpose

इस command का उपयोग Database का Name और Flashback Database Enable है या नहीं यह check करने के लिए किया जाता है।

SELECT NAME, FLASHBACK_ON FROM V$DATABASE; is used to display the current database name and verify whether the Flashback Database feature is enabled. This is one of the first verification commands before performing Flashback Database operations.


<img width="635" height="238" alt="step 3" src="https://github.com/user-attachments/assets/3244861c-316d-4e31-882b-8f5c9b16d071" />

Check Recovery Area Parameters
Command
SHOW PARAMETER RECO;

Purpose

SHOW PARAMETER RECO; command का उपयोग Recovery Area (Fast Recovery Area - FRA) से संबंधित parameters देखने के लिए किया जाता है।

यह command Recovery Area की Location और Size की जानकारी देता है।

Why Do We Use It?
Fast Recovery Area (FRA) की Location check करने के लिए।
FRA का Size check करने के लिए।
Flashback Database Configure करने से पहले Verification के लिए।
Backup, Archive Log और Flashback Logs कहाँ Store हो रहे हैं, यह जानने के लिए।

SHOW PARAMETER RECO; is used to display the Fast Recovery Area (FRA) configuration, including its location and maximum size. This command is commonly used before enabling Flashback Database and configuring RMAN backups.


<img width="325" height="85" alt="step 4png" src="https://github.com/user-attachments/assets/a93e6d3c-1a7a-43b6-bedb-82152b2a5f10" />

Open the Database
Command

Open the Database
Command

Purpose

ALTER DATABASE OPEN; command का उपयोग MOUNT Mode में मौजूद Database को OPEN Mode में लाने के लिए किया जाता है।

जब Database MOUNT Mode में होता है, तब Users Database को Access नहीं कर सकते। इस command के बाद Database सामान्य (READ WRITE) Mode में उपलब्ध हो जाता है।

Why Do We Use It?
Database को Normal Operation में लाने के लिए।
Users को Database Access देने के लिए।
Startup MOUNT के बाद Database Open करने के लिए।
Maintenance या Recovery के बाद Database को चालू करने के लिए।


ALTER DATABASE OPEN; is used to open a mounted Oracle database and make it available for normal user access. After executing this command, the database enters READ WRITE mode and users can perform SQL operations.


<img width="1726" height="506" alt="step 6" src="https://github.com/user-attachments/assets/ee148bca-8789-49ac-a492-fee843a9d7b0" />

Connect to SCOTT User
Command

Connect to SCOTT User
Command

Purpose

CONN SCOTT/TIGER command का उपयोग SCOTT User में Login (Connect) करने के लिए किया जाता है।

SCOTT = Oracle का Sample User (Schema)
TIGER = SCOTT User का Password

Why Do We Use It?
SCOTT Schema में Login करने के लिए।
Oracle SQL का Practice करने के लिए।
Tables (EMP, DEPT, BONUS, SALGRADE) पर SQL Commands चलाने के लिए।
Oracle DBA और SQL Training में सबसे अधिक उपयोग किया जाता है।

CONN SCOTT/TIGER (or CONNECT SCOTT/TIGER) is used to connect to the SCOTT sample schema in Oracle Database. After connecting, users can practice SQL queries and work with sample tables such as EMP and DEPT.

<img width="376" height="313" alt="step 7" src="https://github.com/user-attachments/assets/5b348a44-0e53-4240-b4ce-78417cddc1f4" />

Display All Records from SALGRADE Table
Command

SELECT * FROM SALGRADE;

Purpose

SELECT * FROM SALGRADE; command का उपयोग SALGRADE Table के सभी Records और सभी Columns को देखने के लिए किया जाता है।

What is SALGRADE Table?

SALGRADE Oracle के SCOTT Sample Schema की एक Table है।

इस Table में Salary (वेतन) के अनुसार Grade (Salary Grade) की जानकारी होती है।

SELECT * FROM SALGRADE; is used to display all records from the SALGRADE table. This table stores salary grade information, including the minimum and maximum salary range for each grade. It is commonly used with the EMP table to determine an employee's salary grade.

<img width="457" height="101" alt="step 8" src="https://github.com/user-attachments/assets/4883ae88-24e2-4fa4-af18-e3a88a7a9488" />


Describe SALGRADE Table
Command

DESC SALGRADE;

Purpose

DESC SALGRADE; command का उपयोग SALGRADE Table की Structure (Columns) देखने के लिए किया जाता है।

यह command बताती है कि Table में कौन-कौन से Columns हैं और उनका Data Type क्या है।

DESC SALGRADE; is used to display the structure of the SALGRADE table. It shows the column names, data types, and basic schema information. DBAs and developers commonly use this command to understand the table structure before writing SQL queries.


<img width="940" height="95" alt="step 9" src="https://github.com/user-attachments/assets/18adefdd-7145-43b4-9b46-02ebfc11e5a5" />


<img width="758" height="80" alt="step 10" src="https://github.com/user-attachments/assets/94c65794-8fd8-4694-870d-9238a7f08e4b" />

SHOW RECYCLEBIN
Command
SHOW RECYCLEBIN;

Purpose

SHOW RECYCLEBIN; command का उपयोग Recycle Bin में मौजूद Dropped Tables और Objects को देखने के लिए किया जाता है।

जब आप किसी Table को DROP करते हैं (बिना PURGE के), तो Oracle उसे Permanently Delete नहीं करता, बल्कि Recycle Bin में भेज देता है।

Why Do We Use It?
Recycle Bin में मौजूद Dropped Tables देखने के लिए।
गलती से Delete हुई Table को Recover करने के लिए।
Flashback Drop करने से पहले Object का नाम जानने के लिए।

SHOW RECYCLEBIN; is used to display all dropped objects currently stored in the Oracle Recycle Bin. It helps DBAs identify tables that can be recovered using the Flashback Drop feature.

