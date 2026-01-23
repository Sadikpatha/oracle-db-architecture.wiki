# Oracle User Management

 1) User information dictionary

<img width="882" height="572" alt="User information dictionary 1" src="https://github.com/user-attachments/assets/06a4292d-b9a0-43cd-bf57-2fcd60467452" />

 2 check resourece limit

sql> SHOW PARAMETER resource_limit;
<img width="603" height="117" alt="Check resource limit parameter 2" src="https://github.com/user-attachments/assets/fa0ad453-810d-458b-9e29-71582b3d69d7" />

3)Disable resource limit

sql> Alter system set resource_limit=false;
<img width="490" height="65" alt="Disable resource limit 3" src="https://github.com/user-attachments/assets/733f406a-7d25-4956-b629-a6cdf93ce8cf" />

4) Enable resource limit

sqlSHOW PARAMETER resource_limit;
<img width="623" height="113" alt="Enable resource limit 4" src="https://github.com/user-attachments/assets/9e878ee7-4289-447d-b356-deab44094c43" />

<img width="617" height="118" alt="Enable resource limit 5" src="https://github.com/user-attachments/assets/44f4e52e-2cda-477a-b480-0877a30a379b" />

5) profile data dictionary 

sql> desc dba_profiles;
<img width="720" height="211" alt="Profile data dictionary 6" src="https://github.com/user-attachments/assets/ff64c214-e2a4-4d58-a7da-2dd4dd1a83ea" />

6)Display all profiles and their resource limits 

sql>SELECT profile, resource_name, resource_type, limit FROM dba_profiles;
<img width="1183" height="805" alt="Display all profiles and their resource limits 8" src="https://github.com/user-attachments/assets/c430c71e-ab44-4b79-8845-baad5fcad028" />
<img width="812" height="765" alt="8" src="https://github.com/user-attachments/assets/f5f92e38-7a59-4884-b18f-84805c9aa769" />

7) Created user HAMZA 
SQL>Cerate user HAMZA identified by HAMZA;
<img width="501" height="131" alt="Created user HAMZA 3 NEW" src="https://github.com/user-attachments/assets/0395d1ed-c43a-4e2e-af5b-77eb1eb9bd8f" />

8) Verified profile 
sql>CREATE PROFILE myprofile LIMIT
SESSIONS_PER_USER 2
IDLE_TIME 7
CONNECT_TIME 10;
<img width="391" height="150" alt="Verified profile using DBA_PROFILES 2 NEW" src="https://github.com/user-attachments/assets/91f4e939-31ff-4a8f-9f3c-b7f1dae62e33" />

9) SUCCESSFUL PROFILE CREATION AND ENFORCEMENT
SQL> SELECT resource_name, resource_type, limit FROM dba_profiles;
<img width="453" height="576" alt="successful profile creation and enforcement 3 NEW" src="https://github.com/user-attachments/assets/29e8eeba-e543-49c3-bb70-f8cbbdea83ae" />

10) password policy 
sql>
<img width="433" height="116" alt="Password Policy Demo 4 Account locked after 3 wrong attempts" src="https://github.com/user-attachments/assets/476d4dd9-b55d-4616-bf40-fa881e5b2f84" />

11) profile MYPROFILE CREATED AND VERIFIED USING dba_profile 
<img width="1148" height="805" alt="“Profile MYPROFILE created and verified using DBA_PROFILES  5" src="https://github.com/user-attachments/assets/bfe5cb48-ff2e-401a-a955-3f8912e49e47" />
