# Ubuntu Server Commands Reference

This document contains useful Linux commands used during the Ubuntu Server configuration and administration lab.

## 1. System Information

```bash
# Display Ubuntu version
lsb_release -a

# Display IP configuration
ip addr

# Display routing table
ip route

# Display hostname
hostname
```

## 2. Package Management

```bash
# Update package lists
sudo apt update

# Upgrade installed packages
sudo apt upgrade

# Install Apache, PHP and MySQL
sudo apt install apache2 php libapache2-mod-php php-mysql mysql-server
```

## 3. Apache Administration

```bash
# Check Apache status
sudo systemctl status apache2

# Start Apache
sudo systemctl start apache2

# Restart Apache
sudo systemctl restart apache2

# Enable Apache at startup
sudo systemctl enable apache2

# Test local HTTP response
curl -I http://localhost/
```

## 4. PHP Verification

```bash
# Display PHP version
php -v

# List installed PHP modules
php -m
```

## 5. MySQL Administration

```bash
# Check MySQL status
sudo systemctl status mysql

# Access MySQL as root through sudo
sudo mysql

# Log in using the dedicated MySQL user
mysql -u ht -p
```

Useful SQL commands:

```sql
-- Display databases
SHOW DATABASES;

-- Select the project database
USE atelier;

-- Display tables
SHOW TABLES;

-- Display table contents
SELECT * FROM filieres;
```

## 6. Firewall Management (UFW)

```bash
# Check firewall status
sudo ufw status

# Enable UFW
sudo ufw enable

# Allow HTTP from the Windows client only
sudo ufw allow from 192.168.10.3 to any port 80 proto tcp

# Display numbered firewall rules
sudo ufw status numbered
```

## 7. Network Troubleshooting

```bash
# Test connectivity to Windows
ping 192.168.10.3

# Test connectivity to the gateway
ping 192.168.10.1

# Display listening TCP ports
sudo ss -tlnp
```

## 8. File and Directory Management

```bash
# Display current directory
pwd

# List files
ls -la

# Change directory
cd /var/www/html

# Display file permissions
ls -l
```

**Security note:** Never store database passwords or other secrets in this documentation or in the GitHub repository.