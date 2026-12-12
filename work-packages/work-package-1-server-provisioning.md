# Work Package 1: Linux Server Provisioning

## 1. Overview

**Project:** PayFlow Technologies — Linux Server Administration and Hardening  
**Work Package:** 01  
**Activity:** Linux Server Provisioning  
**Operating System:** Ubuntu Server 24.04 LTS  
**Virtualisation Platform:** Oracle VirtualBox  
**Server Hostname:** `payflow-app-01`

## 2. Objective

The objective of this work package was to provision a Linux server that would serve as the foundation for PayFlow Technologies' internal application infrastructure.

The server was deployed as an Ubuntu Server virtual machine using Oracle VirtualBox.

The work involved creating the virtual machine, installing the operating system, configuring the hostname and network connectivity, updating system packages and verifying the server's resources.

## 3. Business Scenario

PayFlow Technologies requires a dedicated Linux server to host its internal operations portal.

As the assigned Linux System Administrator, I was responsible for preparing the server environment and ensuring that it was operational before application deployment and further infrastructure configuration.

## 4. Infrastructure Specifications

| Component | Configuration |
|---|---|
| Virtualisation | VMware Workstation |
| Operating System | Ubuntu Server 26.04.1 LTS |
| Hostname | `payflow-app-01` |
| CPU | 2 virtual CPUs |
| RAM | 4 GB |
| Storage | 30 GB virtual disk |
| Network Adapter 1 | NAT |
| Network Adapter 2 | Host-only Adapter |
| Primary Use | Application hosting and administration |

*Record any differences between these planned specifications and your actual VM configuration.*

## 5. Implementation

### 5.1 Virtual Machine Creation

Created a new virtual machine in VMware Workstation with the name:

```text
payflow-app-01
```

Allocated the required CPU, memory and storage resources.

Configured the VM to boot from the Ubuntu Server 26.04.1 LTS installation ISO.

### 5.2 Ubuntu Server Installation

Installed Ubuntu Server 26.04.1 LTS using the installation wizard.

The installation included:

- Language and keyboard configuration.
- Network configuration.
- Storage configuration.
- Hostname assignment.
- Administrative account creation.
- Operating system installation and reboot.

### 5.3 Hostname Configuration

Verified the server hostname:

```bash
hostnamectl
```

If required, configured the hostname:

```bash
sudo hostnamectl set-hostname payflow-app-01
```

**Purpose:** The hostname provides a consistent identifier for the server across administrative tools, logs and network operations.

### 5.4 Operating System Verification

Verified the installed Ubuntu version:

```bash
lsb_release -a
```

### 5.5 System Package Updates

Refreshed the package repository information:

```bash
sudo apt update
```

Installed available package upgrades:

```bash
sudo apt upgrade -y
```

**Purpose:** Keeping the operating system updated helps maintain system stability, compatibility and security.

### 5.6 Network Verification

Identified the available network interfaces:

```bash
ip addr
```

Checked the assigned IP addresses:

```bash
hostname -I
```

Tested outbound IP connectivity:

```bash
ping -c 4 8.8.8.8
```

Tested DNS resolution:

```bash
getent hosts ubuntu.com
```

### 5.7 Resource Verification

Checked available disk space:

```bash
df -h
```

Checked memory utilisation:

```bash
free -h
```

## 6. Network Configuration

The virtual machine uses two network adapters.

**NAT Adapter**

Provides outbound internet connectivity for package updates and software installation.

**Host-only Adapter**

Provides private network connectivity between the Windows host and Ubuntu virtual machine. This is used for remote SSH administration and host-to-VM testing.

The actual interface names and assigned IP addresses should be recorded from the output of `ip addr`.

## 7. Verification and Testing

| Verification | Command | Actual Result |
|---|---|---|
| Hostname | `hostnamectl` | [Record result] |
| Ubuntu version | `lsb_release -a` | [Record result] |
| Network interfaces | `ip addr` | [Record result] |
| Internet connectivity | `ping -c 4 8.8.8.8` | [Record result] |
| DNS resolution | `getent hosts ubuntu.com` | [Record result] |
| Disk capacity | `df -h` | [Record result] |
| Memory availability | `free -h` | [Record result] |

## 8. Security Considerations

The following foundational considerations were applied:

- Use a dedicated administrative account.
- Keep operating system packages updated.
- Avoid unnecessary software installation.
- Use controlled network configurations.
- Take a VirtualBox snapshot after successful initial provisioning.

## 9. Evidence

Attach the following screenshots:

1. VirtualBox virtual machine configuration.
2. Ubuntu Server login or terminal.
3. Hostname verification.
4. Operating system version.
5. Network interface configuration.
6. Disk and memory verification.

## 10. Lessons Learned

This work package established practical experience in:

- Linux server provisioning.
- Virtual machine resource allocation.
- Ubuntu Server installation.
- Hostname configuration.
- Package management using APT.
- Network interface identification.
- Basic system resource verification.