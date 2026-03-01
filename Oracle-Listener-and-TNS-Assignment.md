
# Oracle Listener and TNS Configuration Assignment

## 1. Default location of listener.ora and tnsnames.ora

The default location of listener.ora and tnsnames.ora files is:

$ORACLE_HOME/network/admin

Example:
 /u01/app/oracle/product/19c/dbhome_1/network/admin

These locations can be changed using TNS_ADMIN environment variable.

---

## 2. What is TNS?

TNS stands for Transparent Network Substrate.

It is used to establish communication between Oracle Client and Oracle Database Server.

Example connection:
sqlplus system/oracle@ORCL

---

## 3. How to find how many listeners are running?

Command:
lsnrctl status

Alternative command:
ps -ef | grep tns

---

## 4. Is it possible to have more than one listener for one database?

Yes, it is possible.

Reasons:
- Different ports
- Load balancing
- Application separation

---

## 5. How will you find whether a port is available?

Command:
netstat -tulnp | grep 1521

If no output appears, the port is available.

---

## 6. Is it possible to have one listener for more than one database?

Yes.

A single listener can handle multiple databases.

---

## 7. How will you configure single listener for multiple databases?

Edit listener.ora file and add multiple SID entries.

Reload listener using:
lsnrctl reload

---

## 8. What is listener in Oracle database?

Listener is a background process that listens for client connection requests and connects them to the database.

Process Name:
tnslsnr

---

## 9. What is the name of the default listener?

Default Listener Name:
LISTENER

Default Port:
1521

---

## 10. What is the utility to start the database listener?

Utility Name:
LSNRCTL

Commands:
lsnrctl start
lsnrctl stop
lsnrctl status