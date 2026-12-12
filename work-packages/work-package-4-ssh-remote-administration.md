# Work Package 4: SSH Configuration and Remote Server Administration

## 1. Overview

**Project:** PayFlow Technologies — Linux Server Administration and Hardening  
**Work Package:** 04  
**Activity:** SSH Configuration and Remote Administration  
**Server:** `payflow-app-01`  
**Operating System:** Ubuntu Server 24.04 LTS  
**SSH Service:** OpenSSH Server  
**Client:** Windows PowerShell

## 2. Objective

The objective of this work package was to configure secure remote administration of the PayFlow Ubuntu server.

The implementation involved installing OpenSSH Server, configuring network connectivity, enabling firewall access, establishing SSH connections from Windows and implementing public-key authentication.

Basic SSH security controls were also introduced to reduce unnecessary exposure of the server.

## 3. Business Scenario

PayFlow Technologies requires its IT Operations team to manage the application server remotely without accessing the VirtualBox console for every administrative task.

As the Linux System Administrator, I was responsible for enabling secure remote access and establishing an authentication method suitable for ongoing server administration.

## 4. Architecture and Connectivity

The remote administration environment consists of:

| Component | Responsibility |
|---|---|
| Windows workstation | SSH client |
| VirtualBox | Hosts the Ubuntu virtual machine |
| Host-only Adapter | Private host-to-VM network |
| Ubuntu Server | Remote administration target |
| OpenSSH Server | Provides SSH connectivity |
| UFW | Controls permitted network traffic |

Default SSH port:

```text
TCP 22
```

## 5. Implementation

### 5.1 Install OpenSSH Server

Updated the package repository:

```bash
sudo apt update
```

Installed OpenSSH Server:

```bash
sudo apt install openssh-server -y
```

Verified the SSH service:

```bash
sudo systemctl status ssh
```

Enabled automatic startup:

```bash
sudo systemctl enable ssh
```

### 5.2 Configure VirtualBox Networking

Configured the virtual machine with two network adapters.

**Adapter 1: NAT**

Used for outbound internet connectivity.

**Adapter 2: Host-only Adapter**

Used for private network communication between Windows and Ubuntu.

After starting the virtual machine, identified the assigned IP addresses:

```bash
ip addr
```

Or:

```bash
hostname -I
```

The Host-only IP address was used as the SSH connection target.

### 5.3 Configure UFW Firewall

Checked firewall status:

```bash
sudo ufw status
```

Installed UFW if required:

```bash
sudo apt install ufw -y
```

Allowed SSH:

```bash
sudo ufw allow OpenSSH
```

Allowed HTTP:

```bash
sudo ufw allow 80/tcp
```

Enabled the firewall:

```bash
sudo ufw enable
```

Verified firewall rules:

```bash
sudo ufw status verbose
```

The intended configuration permits SSH and HTTP traffic.

For a more restrictive production configuration, SSH access should be limited to approved source networks or management hosts where practical.

### 5.4 Establish Remote SSH Connection

Opened Windows PowerShell.

Executed:

```powershell
ssh sysadmin@SERVER_IP_ADDRESS
```

Replaced `SERVER_IP_ADDRESS` with the actual Host-only IP address of the Ubuntu server.

On the first connection, SSH prompted for confirmation of the server's host key.

After verifying the connection target, accepted the prompt and authenticated using the `sysadmin` account.

### 5.5 Validate Remote Administration

After connecting, executed:

```bash
hostname
```

```bash
whoami
```

```bash
uptime
```

```bash
df -h
```

```bash
free -h
```

Disconnected using:

```bash
exit
```

### 5.6 Generate an Ed25519 SSH Key Pair

On the Windows workstation, generated an SSH key pair:

```powershell
ssh-keygen -t ed25519
```

Accepted the default file location or selected an appropriate secure location.

Displayed the public key:

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

The public key was copied for installation on the Ubuntu server.

The private key remained on the Windows workstation.

### 5.7 Configure Public-Key Authentication

Connected to Ubuntu using the existing authentication method.

Created the SSH directory:

```bash
mkdir -p ~/.ssh
```

Set directory permissions:

```bash
chmod 700 ~/.ssh
```

Opened the authorised keys file:

```bash
nano ~/.ssh/authorized_keys
```

Added the Windows public key and saved the file.

Set file permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

### 5.8 Test Key-Based Authentication

Opened a new Windows PowerShell session and attempted a fresh connection:

```powershell
ssh sysadmin@SERVER_IP_ADDRESS
```

If required, explicitly selected the private key:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" sysadmin@192.168.56.129
```

A successful test should authenticate using the private key. If a key passphrase was configured, the passphrase may still be requested.

### 5.9 Apply Basic SSH Hardening

Opened the SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Configured the following settings:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes
MaxAuthTries 3
```

**Configuration explanation:**

| Setting | Purpose |
|---|---|
| `PermitRootLogin no` | Prevents direct SSH login as root |
| `PubkeyAuthentication yes` | Enables public-key authentication |
| `PasswordAuthentication yes` | Retains password authentication during the initial testing stage |
| `MaxAuthTries 3` | Limits authentication attempts per connection |

Password authentication is intentionally retained at this stage as a fallback while key-based access is tested.

### 5.10 Validate and Reload SSH Configuration

Validated the SSH configuration:

```bash
sudo sshd -t
```

No output indicates that the configuration passed the syntax check.

Reloaded SSH:

```bash
sudo systemctl reload ssh
```

Verified the service:

```bash
sudo systemctl status ssh
```

An existing working SSH session should remain open while a separate connection is tested after security configuration changes.

## 6. Verification and Testing

| Verification | Command | Actual Result |
|---|---|---|
| SSH service status | `sudo systemctl status ssh` | [Record result] |
| Server IP address | `hostname -I` | [Record result] |
| Firewall rules | `sudo ufw status verbose` | [Record result] |
| SSH listening port | `sudo ss -tulpn \| grep :22` | [Record result] |
| SSH configuration | `sudo sshd -t` | [Record result] |
| Remote connection | `ssh sysadmin@SERVER_IP_ADDRESS` | [Record result] |
| Key authentication | Fresh SSH connection from Windows | [Record result] |

## 7. SSH Troubleshooting Commands

| Task | Command |
|---|---|
| Check SSH service | `sudo systemctl status ssh` |
| Start SSH | `sudo systemctl start ssh` |
| Restart SSH | `sudo systemctl restart ssh` |
| Reload SSH | `sudo systemctl reload ssh` |
| Validate SSH configuration | `sudo sshd -t` |
| Check listening port | `sudo ss -tulpn \| grep :22` |
| Inspect SSH logs | `sudo journalctl -u ssh -n 50` |
| Check firewall | `sudo ufw status verbose` |
| Inspect SSH directory | `ls -ld ~/.ssh` |
| Inspect authorised keys | `ls -l ~/.ssh/authorized_keys` |

## 8. Security Considerations

The following security controls were introduced:

- Root SSH login was disabled.
- Public-key authentication was enabled.
- An Ed25519 key pair was generated.
- The private key remained on the client workstation.
- SSH directory and authorised-key permissions were restricted.
- UFW was configured to allow required traffic.
- SSH configuration was validated before reloading the service.

### Outstanding Hardening Considerations

The following controls should be reviewed as part of future security hardening:

- Disable password authentication only after confirming key-based access and recovery arrangements.
- Restrict SSH access to trusted source networks.
- Consider rate-limiting or additional authentication controls.
- Review SSH logs for unusual authentication activity.
- Protect private keys with appropriate local security and passphrases.

## 9. Evidence

Attach:

1. OpenSSH installation and service status.
2. VirtualBox Host-only network configuration.
3. Ubuntu server IP address.
4. UFW firewall status.
5. Successful Windows PowerShell SSH session.
6. SSH public-key authentication test.
7. SSH configuration settings.
8. Successful `sshd -t` validation.

Never include private key contents, passwords or sensitive authentication information in screenshots or repository files.

## 10. Lessons Learned

This work package provided practical experience in:

- Installing and managing OpenSSH.
- Configuring VirtualBox network adapters.
- Understanding NAT and Host-only networking.
- Configuring host-based firewall rules.
- Establishing remote Linux administration.
- Generating and deploying SSH key pairs.
- Understanding public-key authentication.
- Applying basic SSH hardening.
- Troubleshooting remote connectivity and authentication.