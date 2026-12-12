# PayFlow Technologies — Linux Server Troubleshooting Guide

## 1. Purpose

This document provides troubleshooting procedures for common Linux server administration issues encountered in the PayFlow Technologies environment.

It focuses on diagnosing problems involving:

- Ubuntu Server.
- Network connectivity.
- Linux users and permissions.
- Nginx web services.
- SSH remote administration.
- UFW firewall rules.

The objective is to establish a consistent troubleshooting approach that can be applied in production Linux and Cloud Operations environments.

## 2. Troubleshooting Methodology

Use a structured troubleshooting approach rather than changing configurations randomly.

### Step 1: Identify the Problem

Determine:
- What is not working?
- When did the issue begin?
- Which service or component is affected?
- Is the issue affecting one user or everyone?

### Step 2: Gather Evidence

Use system commands, service logs, configuration files and network diagnostics.

### Step 3: Identify the Root Cause

Compare the actual system state against the expected configuration.

### Step 4: Implement a Resolution

Make the smallest necessary configuration change.

### Step 5: Verify the Resolution

Repeat the original test and confirm that the service or function works.

### Step 6: Document the Incident

Record the symptoms, root cause, corrective action and verification results.

## 3. Ubuntu Server Issues

### 3.1 Server hostname is incorrect

**Symptoms:**
- Server displays an unexpected hostname.
- Host identification does not match the expected environment.

**Diagnosis:**

```bash
hostnamectl
```

**Resolution:**

```bash
sudo hostnamectl set-hostname payflow-app-01
```

**Verification:**

```bash
hostname
```

### 3.2 Package installation fails

**Symptoms:**
- APT cannot download packages.
- Package repository errors occur.
- Software installation fails.

**Diagnosis:**

```bash
sudo apt update
```

Check connectivity:

```bash
ping -c 4 8.8.8.8
```

Check DNS:

```bash
getent hosts ubuntu.com
```

**Possible causes:**
- No internet connectivity.
- Incorrect DNS configuration.
- Repository availability problems.
- Incorrect system date or certificate issues.

**Resolution:**

Restore network connectivity and DNS resolution before retrying package installation.

Run:

```bash
sudo apt update
```

Then retry the required installation.

## 4. Network Troubleshooting

### 4.1 Ubuntu server cannot reach the internet

**Symptoms:**
- Package installation fails.
- External websites cannot be reached.
- Network requests time out.

**Diagnosis:**

```bash
ip addr
```

Check routing:

```bash
ip route
```

Test connectivity:

```bash
ping -c 4 8.8.8.8
```

Test DNS:

```bash
getent hosts ubuntu.com
```

**Possible causes:**
- VirtualBox NAT adapter is disabled.
- Network interface is not configured.
- No default route exists.
- DNS resolution is failing.

**Resolution:**

1. Shut down the VM if network adapter changes are required.
2. Check VirtualBox Adapter 1.
3. Ensure NAT is enabled.
4. Restart the VM.
5. Recheck the network interface and default route.

### 4.2 Windows cannot reach the Ubuntu server

**Symptoms:**
- SSH connection fails.
- The Ubuntu Host-only IP address is unreachable.

**Diagnosis:**

On Ubuntu:

```bash
ip addr
```

On Windows PowerShell:

```powershell
ipconfig
```

Test connectivity:

```powershell
ping SERVER_IP_ADDRESS
```

**Possible causes:**
- Incorrect server IP address.
- Host-only adapter is disabled.
- Windows and Ubuntu are not on the same Host-only network.
- Firewall rules are blocking traffic.

**Resolution:**

Verify that the Host-only adapter is enabled on both the VM and Windows host.

Confirm that both interfaces belong to the same subnet.

## 5. User and Permission Troubleshooting

### 5.1 Permission denied when accessing a directory

**Symptoms:**

```text
Permission denied
```

**Diagnosis:**

Check ownership and permissions:

```bash
ls -ld /opt/payflow/*
```

Check user group membership:

```bash
groups USERNAME
```

Check detailed account information:

```bash
id USERNAME
```

**Possible causes:**
- User is not a member of the required group.
- Directory permissions do not grant the required access.
- Incorrect ownership.
- Parent directory permissions prevent traversal.

**Resolution:**

Assign the user to the appropriate supplementary group:

```bash
sudo usermod -aG GROUPNAME USERNAME
```

Check ownership:

```bash
sudo chown root:GROUPNAME /path/to/directory
```

Apply appropriate permissions:

```bash
sudo chmod 2750 /path/to/directory
```

The actual permissions must reflect the intended access policy. Do not grant broad permissions simply to eliminate an access error.

**Important:** Group membership changes normally require a fresh login session before they become effective.

### 5.2 User cannot create files in a shared directory

**Diagnosis:**

```bash
ls -ld /path/to/directory
```

Check the user's groups:

```bash
id USERNAME
```

**Possible causes:**
- The user lacks write permission.
- The directory belongs to another group.
- The directory's permissions do not allow group writing.

**Resolution:**

Review directory ownership, group membership and permission bits.

Where multiple users need collaborative write access, consider default ACLs or a suitable shared-group umask.

Do not assume that the setgid directory bit automatically grants group write permission to newly created files.

### 5.3 User has unexpected access

**Diagnosis:**

```bash
id USERNAME
```

```bash
namei -l /path/to/directory
```

**Resolution:**

Review supplementary groups and directory permissions.

Remove an unnecessary supplementary group when appropriate:

```bash
sudo gpasswd -d USERNAME GROUPNAME
```

Verify the change using a fresh login session.

## 6. Nginx Troubleshooting

### 6.1 Nginx service is not running

**Symptoms:**
- Website is unavailable.
- Browser cannot connect.
- HTTP requests fail.

**Diagnosis:**

```bash
sudo systemctl status nginx
```

Inspect logs:

```bash
sudo journalctl -u nginx -n 50
```

Check Nginx error logs:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

**Possible causes:**
- Invalid Nginx configuration.
- Port conflict.
- Incorrect file permissions.
- Missing application files.

**Resolution:**

Validate the configuration:

```bash
sudo nginx -t
```

Correct any reported configuration errors.

Restart Nginx if necessary:

```bash
sudo systemctl restart nginx
```

Verify:

```bash
sudo systemctl status nginx
```

### 6.2 Nginx configuration test fails

**Symptoms:**

```text
nginx: configuration file test failed
```

**Diagnosis:**

```bash
sudo nginx -t
```

Inspect the reported configuration file and line number.

**Possible causes:**
- Missing semicolon.
- Incorrect directive.
- Invalid file path.
- Incorrect server block syntax.

**Resolution:**

Open the relevant configuration file:

```bash
sudo nano /etc/nginx/sites-available/payflow
```

Correct the error and test again:

```bash
sudo nginx -t
```

Only reload Nginx after the test succeeds.

### 6.3 Website returns HTTP 403 Forbidden

**Symptoms:**

```text
HTTP/1.1 403 Forbidden
```

**Diagnosis:**

Check application directory permissions:

```bash
ls -ld /var/www/payflow
```

Check application files:

```bash
ls -l /var/www/payflow
```

Inspect the Nginx error log:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

**Possible causes:**
- Nginx cannot access the application directory.
- The index file is missing.
- File or directory permissions are incorrect.

**Resolution:**

Ensure Nginx has read access to the application files and execute (traverse) access to parent directories.

Check the configured document root and index directive.

### 6.4 Website returns HTTP 404 Not Found

**Symptoms:**

```text
HTTP/1.1 404 Not Found
```

**Diagnosis:**

```bash
ls -l /var/www/payflow
```

Inspect the site configuration:

```bash
sudo cat /etc/nginx/sites-available/payflow
```

**Possible causes:**
- Requested file does not exist.
- Incorrect document root.
- Incorrect URL path.
- Incorrect Nginx site configuration.

**Resolution:**

Confirm that `index.html` exists in the configured document root.

Validate and reload Nginx after making corrections.

### 6.5 Port 80 is already in use

**Diagnosis:**

```bash
sudo ss -tulpn | grep :80
```

**Possible causes:**
- Another web server is listening on port 80.
- Another process is occupying the port.

**Resolution:**

Identify the process before making changes.

Do not terminate an unfamiliar process without understanding its purpose.

## 7. SSH Troubleshooting

### 7.1 SSH connection refused

**Symptoms:**

```text
ssh: connect to host SERVER_IP_ADDRESS port 22: Connection refused
```

**Diagnosis:**

```bash
sudo systemctl status ssh
```

Check the listening port:

```bash
sudo ss -tulpn | grep :22
```

**Possible causes:**
- OpenSSH Server is not installed.
- SSH service is stopped.
- SSH is not listening on the expected port.

**Resolution:**

```bash
sudo systemctl enable --now ssh
```

Verify that SSH is listening on the expected port.

### 7.2 SSH connection timed out

**Symptoms:**

```text
Connection timed out
```

**Possible causes:**
- Incorrect IP address.
- Host-only network configuration problem.
- Firewall restrictions.
- Network routing issues.

**Diagnosis:**

```bash
ip addr
```

```bash
ip route
```

```bash
sudo ufw status verbose
```

**Resolution:**

Check network connectivity, confirm the correct Host-only IP address and review the firewall rules.

### 7.3 SSH authentication fails

**Symptoms:**

```text
Permission denied (publickey,password)
```

**Diagnosis:**

Check the username and account:

```bash
id sysadmin
```

Check SSH directory permissions:

```bash
ls -ld ~/.ssh
```

Check authorised keys:

```bash
ls -l ~/.ssh/authorized_keys
```

Check server logs:

```bash
sudo journalctl -u ssh -n 50
```

**Possible causes:**
- Incorrect username.
- Public key missing from `authorized_keys`.
- Incorrect file ownership.
- Incorrect SSH file permissions.
- The client is using a different private key.

**Resolution:**

Ensure that:

```bash
chmod 700 ~/.ssh
```

```bash
chmod 600 ~/.ssh/authorized_keys
```

The files should belong to the intended account.

On Windows, explicitly specify the private key if required:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" sysadmin@SERVER_IP_ADDRESS
```

### 7.4 SSH configuration validation fails

**Diagnosis:**

```bash
sudo sshd -t
```

Inspect the configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

**Resolution:**

Correct invalid directives or syntax errors.

Validate again:

```bash
sudo sshd -t
```

Reload SSH only after successful validation:

```bash
sudo systemctl reload ssh
```

Keep an existing working session open while testing a new connection after SSH security changes.

## 8. UFW Firewall Troubleshooting

### 8.1 SSH access blocked by firewall

**Symptoms:**
- Remote SSH connection cannot be established.
- The SSH service is running but unreachable.

**Diagnosis:**

```bash
sudo ufw status verbose
```

**Resolution:**

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Verify:

```bash
sudo ufw status numbered
```

Before changing firewall rules remotely, ensure that you have a recovery method and that you will not lock yourself out.

### 8.2 Web application inaccessible

**Diagnosis:**

```bash
sudo ufw status verbose
```

**Resolution:**

Allow HTTP traffic if required:

```bash
sudo ufw allow 80/tcp
```

Test:

```bash
curl -I http://localhost
```

A successful local HTTP response does not by itself prove that remote network access is working. Test from the client as well.

## 9. Useful Diagnostic Command Reference

| Purpose | Command |
|---|---|
| Server information | `hostnamectl` |
| Network interfaces | `ip addr` |
| Routing information | `ip route` |
| Storage | `df -h` |
| Memory | `free -h` |
| Running processes | `ps aux` |
| Listening ports | `sudo ss -tulpn` |
| Service status | `sudo systemctl status SERVICE` |
| Service logs | `sudo journalctl -u SERVICE -n 50` |
| Nginx configuration test | `sudo nginx -t` |
| SSH configuration test | `sudo sshd -t` |
| Firewall status | `sudo ufw status verbose` |
| HTTP response | `curl -I http://localhost` |
| User permissions | `id USERNAME` |
| Directory permissions | `ls -ld DIRECTORY` |

## 10. Incident Documentation Template

Use this template whenever you encounter and resolve a server issue.

### Incident Record

| Field | Description |
|---|---|
| Incident ID | Unique reference |
| Date and time | When the issue occurred |
| Affected component | Server, network, Nginx, SSH, etc. |
| Severity | Low, Medium, High or Critical |
| Symptoms | What was observed |
| Business impact | What functionality was affected |
| Root cause | Why the issue occurred |
| Resolution | What was done to fix it |
| Verification | How the resolution was confirmed |
| Preventive action | How recurrence can be reduced |

### Incident Example

**Scenario:** Nginx web service is unavailable.

**Symptoms:** The application does not respond to HTTP requests.

**Diagnostic command:**

```bash
sudo systemctl status nginx
```

**Investigation:** Inspect service logs and validate the Nginx configuration.

**Resolution:** Correct the identified configuration issue and restart the service where necessary.

**Verification:**

```bash
sudo nginx -t
curl -I http://localhost
```

**Note:** This is an illustrative incident record. Replace it with an actual incident and its verified root cause when documenting a real lab experience.

## 11. Operational Best Practices

- Investigate before making configuration changes.
- Preserve relevant logs when investigating incidents.
- Avoid making multiple unrelated changes at once.
- Validate configuration files before reloading services.
- Use least-privilege access.
- Take snapshots before major infrastructure changes.
- Verify the outcome of every corrective action.
- Document root causes, not just symptoms.
- Avoid exposing passwords, tokens and private keys in documentation.

## 12. Conclusion

Effective Linux administration requires more than knowing commands. It requires the ability to identify problems, gather evidence, investigate root causes, implement corrective actions and verify the results.

This troubleshooting guide provides a foundation for developing those operational skills as the PayFlow infrastructure evolves.