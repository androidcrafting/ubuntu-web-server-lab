# 02 – Apache2 Installation and UFW Firewall Configuration

## 1. Objective

The objective of this stage was to install and configure Apache2 on Ubuntu Server and allow the Windows client to access the web server through HTTP.

## 2. Apache2 Installation

The package list was updated before installing Apache2 and the required utilities.

```bash
sudo apt update
sudo apt install apache2 curl ufw nano -y
```

Apache2 was enabled and started automatically.

```bash
sudo systemctl enable --now apache2
```

The service status was checked using:

```bash
systemctl is-active apache2
```

**Result:** Apache2 returned `active`.

## 3. Local Web Server Verification

The HTTP response was tested locally from Ubuntu Server.

```bash
curl -I http://localhost/
```

**Result:** The server returned HTTP `200 OK`, confirming that Apache2 was responding correctly.

## 4. UFW Firewall Configuration

UFW was configured to allow HTTP traffic only from the Windows client IP address.

```bash
sudo ufw allow from 192.168.10.3 to any port 80 proto tcp
sudo ufw enable
sudo ufw status
```

This rule permits the Windows client to access the Apache web server over TCP port 80.

## 5. Remote Connectivity Verification

From Windows PowerShell, the HTTP port was tested using:

```powershell
Test-NetConnection 192.168.10.6 -Port 80
```

**Result:** `TcpTestSucceeded: True`.

The Apache default page was also accessed from the Windows browser:

`http://192.168.10.6/`

## 6. Result

Apache2 was successfully installed and configured.

The Windows 10 client could access the Ubuntu web server through HTTP, and UFW controlled access to port 80 using a source-specific firewall rule.