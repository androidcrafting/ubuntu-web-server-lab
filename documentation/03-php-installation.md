# 03 – PHP Installation and Configuration

## 1. Objective

The objective of this stage was to install PHP on Ubuntu Server and configure its integration with Apache2.

PHP allows the web server to execute server-side scripts and generate dynamic web content.

## 2. PHP Installation

PHP and the required Apache and MySQL integration packages were installed using APT.

```bash
sudo apt install php libapache2-mod-php php-mysql -y
```

Apache2 was restarted to apply the configuration.

```bash
sudo systemctl restart apache2
```

## 3. PHP Version Verification

The installed PHP version was checked using:

```bash
php -v
```

This command displays the installed PHP version and confirms that PHP is available on the server.

## 4. PHP Script Testing

A temporary PHP file named `test.php` was created in the Apache document root.

Location:

`/var/www/html/test.php`

The file contained the following PHP code:

```php
<?php
echo 'PHP fonctionne sur la VM Ubuntu';
?>
```

The script was tested locally from Ubuntu using:

```bash
curl http://localhost/test.php
```

The same page was also accessed from the Windows client:

`http://192.168.10.6/test.php`

**Expected output:**

`PHP fonctionne sur la VM Ubuntu`

## 5. Cleanup

After successfully testing PHP, the temporary test file was removed from the web server.

```bash
sudo rm /var/www/html/test.php
```

This avoids leaving an unnecessary test file accessible through the web server.

## 6. Result

PHP was successfully installed and integrated with Apache2.

The PHP test script executed correctly from both Ubuntu Server and the Windows client, confirming that the server-side PHP environment was operational.

## Testing Note

The PHP test script was successfully executed through Apache2 from both Ubuntu Server and the Windows client.

After verification, the temporary `test.php` file was deleted to avoid leaving unnecessary test files accessible through the web server.

The PHP installation and Apache integration remain operational.