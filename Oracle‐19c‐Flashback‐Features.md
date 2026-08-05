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



