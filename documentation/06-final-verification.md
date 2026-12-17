
# 6. Final Verification

## 6.1 Project Overview

This project involved installing, configuring, and testing an Ubuntu Server web environment using VirtualBox.

A Windows 10 virtual machine was used as a client to access and test the services hosted on Ubuntu Server.

## 6.2 Network Configuration

| Machine | IP Address | Role |
|---|---|---|
| Ubuntu Server | 192.168.10.6 | Web and database server |
| Windows 10 | 192.168.10.3 | Client machine |
| Gateway | 192.168.10.1 | NAT Network gateway |

Both virtual machines successfully communicated over the virtual network.

## 6.3 Services Verification

The following services were successfully installed and tested:

| Service | Verification | Result |
|---|---|---|
| Apache2 | HTTP access from Windows | Successful |
| PHP | PHP test script execution | Successful |
| MySQL | Database and user access | Successful |
| phpMyAdmin | Browser access and database management | Successful |
| UFW | HTTP access restricted to the Windows client IP | Successful |

## 6.4 Database Verification

The database `atelier` was created successfully.

The `filieres` table was created and populated with a test record.

SQL query:

```sql
SELECT * FROM filieres;
```

Expected result:

| nom |
|---|
| Informatique |

The query returned the expected record.

## 6.5 Security Configuration

The following security measures were applied:

- UFW firewall enabled.
- HTTP access restricted to the Windows client IP address.
- MySQL secure installation procedure completed.
- A dedicated MySQL user (`ht`) created for database access.
- Temporary PHP test file deleted after verification.

## 6.6 Final Result

The Ubuntu Server environment was successfully configured and tested.

The Windows 10 client could access the Apache web server and phpMyAdmin through the virtual network.

All planned installation and verification steps were completed successfully.

## 6.7 Skills Demonstrated

- Linux server administration.
- Virtual machine and network configuration.
- Apache web server installation and configuration.
- PHP environment setup.
- MySQL database administration.
- phpMyAdmin configuration and usage.
- UFW firewall management.
- Basic server security and troubleshooting.