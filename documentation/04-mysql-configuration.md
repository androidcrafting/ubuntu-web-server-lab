# 04 – MySQL Installation and Configuration

## 1. Objective

The objective of this stage was to install and configure MySQL Server on Ubuntu Server.

MySQL was used to create and manage a relational database that would later be accessed through phpMyAdmin.

## 2. MySQL Installation

MySQL Server was installed using the APT package manager.

```bash
sudo apt install mysql-server -y
```

The MySQL service was enabled and started.

```bash
sudo systemctl enable --now mysql
```

The service status was verified using:

```bash
sudo systemctl is-active mysql
```

**Result:** The service returned `active`.

## 3. MySQL Security Configuration

The MySQL security configuration utility was executed.

```bash
sudo mysql_secure_installation
```

This utility was used to apply security-related configuration to the MySQL installation.

## 4. Database Creation

A database named `atelier` was created.

```sql
CREATE DATABASE atelier
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

The database uses `utf8mb4` to support a wide range of characters.

## 5. MySQL User Creation and Privileges

A dedicated MySQL user named `ht` was created for accessing the `atelier` database.

```sql
CREATE USER 'ht'@'localhost' IDENTIFIED BY 'YOUR_PASSWORD';
```

The user was granted privileges on the `atelier` database.

```sql
GRANT ALL PRIVILEGES ON atelier.* TO 'ht'@'localhost';

FLUSH PRIVILEGES;
```

**Security note:** The actual password is intentionally not included in this documentation.

## 6. Database Access Verification

The MySQL account was tested using:

```bash
mysql -u ht -p
```

After successful authentication, the database was selected:

```sql
USE atelier;
```

The successful execution confirmed that the account could access the database.

## 7. Result

MySQL Server was successfully installed and configured.

The `atelier` database and dedicated `ht` account were created, and database access was successfully verified.