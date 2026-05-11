### Oracle Database Locks

                            **### **What is a Lock?

A lock is a mechanism used in a database to protect data when multiple users try to access or modify the same data at the same time.

It ensures data consistency and prevents conflicts between concurrent transactions. 


This project explains different types of locks in Oracle Database:

1.**Shared Lock** – Used for read operations

2.**Table Level Lock** – Locks entire table

3.**Row Level Lock** – Locks specific rows (default behavior)

4.**Deadlock**– Occurs when two sessions wait for each other