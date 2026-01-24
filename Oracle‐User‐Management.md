# Oracle User _ Management
                                                                                               User information dictionary

<img width="882" height="572" alt="User information dictionary 1" src="https://github.com/user-attachments/assets/06a4292d-b9a0-43cd-bf57-2fcd60467452" />


## Create user
<img width="573" height="67" alt="image" src="https://github.com/user-attachments/assets/0baa3d0f-6824-4cc3-8a48-4eaaaeab7060" />

## 2 Assing Tablespace & Quota
                               
Default tablespace - quota assing

<img width="788" height="75" alt="image" src="https://github.com/user-attachments/assets/2c5bf200-1808-49b2-a584-1080a3b97f94" />

## 3 Grant PRIVILEGES TO USER

SQL > GRENT CREATE SESSION, CREATE TABLE TO UMESUSER;

<img width="593" height="242" alt="image" src="https://github.com/user-attachments/assets/ed0e7ba9-4cc5-472c-a1ee-541e87db520f" />

** check privileges

<img width="700" height="213" alt="image" src="https://github.com/user-attachments/assets/427b4ccb-a5a9-4a40-b1ce-b516a8c0e23a" />

## 4 Create profile

sql > CREATE PROFILE limited_profile LIMIT
SESSIONS_PER_USER 2
CPU_PER_SESSION 10000
CONNECT_TIME 30
IDLE_TIME 10
FAILED_LOGIN_ATTEMPTS 3
PASSWORD_LIFE_TIME 30;

sql > ALTER USER UMESHUSER profile limited_profile;

Verify Profile  
sql >SELECT username, profile FROM dba_users WHERE username='umeshuser';

<img width="798" height="656" alt="CREATE PROFILE " src="https://github.com/user-attachments/assets/a0b3a440-07a1-4e9d-ac2b-9bdfe8ad8f78" />
output

## 5 ENABLE & DISABLE RESOURCE LIMITS
** Enable Resource Limit 
check current status
sql > SHOW PARAMETER resource_limit

<img width="603" height="117" alt="Check resource limit parameter 2" src="https://github.com/user-attachments/assets/cc878d48-654f-48f6-a102-1164439ac036" />

DISABLE resource limit 
SQL > ALTER SYSTEM SET resource_limit=false;

<img width="490" height="65" alt="Disable resource limit 3" src="https://github.com/user-attachments/assets/686ab52e-425f-4c39-9a9e-6f2fab159268" />   

<img width="623" height="113" alt="Enable resource limit 4" src="https://github.com/user-attachments/assets/6623271f-ab45-4e1b-b4be-ab13d72de55e" />


## 5 USER LOCK $ UNLOCK 

SQL >ALTER USER UMESHUSER ACCOUNT LOCK;

<img width="996" height="485" alt="USER LOCK   UNLOCK" src="https://github.com/user-attachments/assets/78e2098f-e97d-4276-8f0d-5e079a93f114" />
SQL >ALTER USER UMESHUSER ACCOUNT

## 6 LOGIN TEST (PROOF)

<img width="858" height="382" alt="image" src="https://github.com/user-attachments/assets/1f65b9bf-b273-4b62-82d6-bce6d8e70b8b" />

## RESULT 
User managment implented successfully.