# Ubuntu Web Server Deployment

A practical Linux system administration project focused on deploying and configuring a web server using Ubuntu Server in an Oracle VirtualBox environment.

## Project Overview

The goal of this project was to build a functional web server environment and make its services accessible from a Windows 10 client.

The lab covers network configuration, web server installation, PHP integration, database management, firewall configuration, and web-based database administration.

## Lab Architecture

The environment consists of two virtual machines connected through a shared VirtualBox NAT Network.

| Component | Configuration |
|---|---|
| Server OS | Ubuntu Server |
| Client OS | Windows 10 |
| Virtualization | Oracle VirtualBox |
| Network | LabNetwork (NAT Network) |
| Ubuntu Server IP | `192.168.10.6` |
| Windows Client IP | `192.168.10.3` |
| Default Gateway | `192.168.10.1` |

### Network Communication

```text
       VirtualBox NAT Network
             LabNetwork
             192.168.10.0/24
                    |
          ---------------------
          |                   |
    Ubuntu Server          Windows 10
     192.168.10.6         192.168.10.3
          |                   |
       Apache2             Web Browser
       PHP                 HTTP Client
       MySQL
       phpMyAdmin
```

## Technologies Used

- **Ubuntu Server:** Linux server operating system.
- **Apache2:** HTTP web server.
- **PHP:** Server-side scripting language.
- **MySQL:** Relational database management system.
- **phpMyAdmin:** Web-based MySQL administration tool.
- **UFW:** Linux firewall management.
- **Oracle VirtualBox:** Virtualization platform.

## Project Implementation

The project was completed through the following stages:

1. Virtual machine network configuration.
2. IP addressing and connectivity testing.
3. Apache2 installation and configuration.
4. UFW firewall configuration.
5. PHP installation and testing.
6. MySQL installation and database configuration.
7. phpMyAdmin configuration and access.
8. SQL table creation and data verification.

## Database Implementation

A MySQL database named `atelier` was created.

A table named `filieres` was created to test database operations.

```sql
CREATE TABLE filieres (
    nom VARCHAR(80)
);

INSERT INTO filieres (nom)
VALUES ('Informatique');

SELECT * FROM filieres;
```

**Verification:** The query successfully returned the record `Informatique`.

## Security and Network Configuration

- Configured UFW to allow HTTP traffic from the Windows client.
- Restricted the HTTP firewall rule to the client IP address.
- Created a dedicated MySQL user for database access.
- Completed MySQL security configuration.
- Removed the temporary PHP test file after verification.

## Screenshots

### Network Configuration

![Ubuntu Network](screenshots/ubuntu_serv_network.png)

![Windows Network](screenshots/windows10-network.png)

### Apache and Firewall

![Apache Web Page](screenshots/apache-web-page.png)

![UFW Firewall](screenshots/ufw-firewall.png)

### Database Management

![phpMyAdmin Database](screenshots/phpmyadmin-database.png)

![SQL Query Result](screenshots/sql-query-result.png)

More screenshots are available in the [screenshots](screenshots/) directory.

## Documentation

Detailed implementation guides:

1. [VirtualBox Network Configuration](documentation/01-virtualbox-network.md)
2. [Apache and UFW Configuration](documentation/02-apache-ufw-configuration.md)
3. [PHP Installation](documentation/03-php-installation.md)
4. [MySQL Configuration](documentation/04-mysql-configuration.md)
5. [phpMyAdmin Configuration](documentation/05-phpmyadmin-configuration.md)
6. [Final Verification](documentation/06-final-verification.md)

Additional reference: [Ubuntu Commands](commands/ubuntu-commands.md).

## Skills Demonstrated

- Linux system administration.
- Virtual machine and network configuration.
- TCP/IP connectivity troubleshooting.
- Apache web server deployment.
- PHP environment configuration.
- MySQL database administration.
- phpMyAdmin configuration.
- Firewall management with UFW.
- Technical documentation.

## Conclusion

This project provided hands-on experience in deploying and managing a Linux-based web server environment. It strengthened practical knowledge of Linux administration, networking, web technologies, database management, and troubleshooting.

---

**Project type:** Personal technical lab

**Environment:** Virtualized environment using Oracle VirtualBox