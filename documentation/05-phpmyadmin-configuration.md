# 5. phpMyAdmin Configuration

## 5.1 Objective

The objective of this step was to configure and verify phpMyAdmin, a web-based interface used to manage MySQL databases.

## 5.2 Accessing phpMyAdmin

phpMyAdmin was accessed from the Windows 10 client using the Ubuntu Server IP address:

```text
http://192.168.10.6/phpmyadmin/
```

The login was performed using the dedicated MySQL account:

- **Username:** `ht`
- **Database:** `atelier`

The login was successful.

## 5.3 Database Verification

After logging in, the `atelier` database was accessed through the phpMyAdmin interface.

The `filieres` table was created with the following SQL statement:

```sql
CREATE TABLE filieres (
    nom VARCHAR(80)
);
```

A test record was inserted:

```sql
INSERT INTO filieres (nom)
VALUES ('Informatique');
```

## 5.4 SQL Query Verification

The following query was executed:

```sql
SELECT * FROM filieres;
```

The result displayed the record:

```text
Informatique
```

This confirmed that phpMyAdmin could successfully communicate with MySQL and manage the database.

## 5.5 Result

phpMyAdmin was successfully accessed from the Windows client. The `atelier` database and its `filieres` table were verified, and the SQL query returned the expected result.