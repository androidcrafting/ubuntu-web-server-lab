# 01 – VirtualBox Network Configuration

## Objective

The objective of this stage was to configure network communication between two virtual machines using Oracle VirtualBox.

The environment consists of an Ubuntu Server virtual machine and a Windows 10 client virtual machine.

## Virtual Machines

| Machine | Operating System | Role |
|---|---|---|
| ubuntu_serv | Ubuntu Server | Web server |
| Windows 10 | Windows 10 | Client |

## Network Configuration

A shared NAT Network named `LabNetwork` was created in VirtualBox.

Both virtual machines were connected to this network using their first network adapter.

The network used DHCP to assign IP addresses automatically.

### IP Addressing

| Network Parameter | Ubuntu Server | Windows Client |
|---|---|---|
| IPv4 Address | 192.168.10.6 | 192.168.10.3 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Default Gateway | 192.168.10.1 | 192.168.10.1 |

## Connectivity Verification

Connectivity between the two virtual machines was tested using the `ping` command.

### From Ubuntu Server

```bash
ping 192.168.10.3
```

### From Windows 10

```powershell
ping 192.168.10.6
```

Both tests were successful after configuring the Windows Firewall to allow incoming ICMPv4 Echo Requests.

## Result

Both virtual machines successfully communicated over the shared VirtualBox NAT Network.

This configuration provided the network foundation required to access the Apache web server from the Windows client.