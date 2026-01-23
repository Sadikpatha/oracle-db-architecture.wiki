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
