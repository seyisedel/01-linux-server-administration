# Work Package 5: Linux Server Hardening and Security

## 1. Project Overview

**Project:** Linux Server Administration and Hardening  
**Organisation:** PayFlow Technologies (Fictional Case Study)  
**Server:** `payflow-app-01`  
**Operating System:** Ubuntu 26.04.1 LTS  
**Hypervisor:** VMware Workstation  
**Network Interface:** `ens33`  
**Server IP:** `192.168.56.129`  
**Work Package Status:** Completed

### Objective

Implement essential Linux server security controls to reduce the server's attack surface, strengthen remote administration security, restrict network access and maintain application availability.

The server hosts a web application for the fictional PayFlow Technologies organisation. The objective was to administer it using practices expected of a Linux or Cloud Operations Engineer responsible for a production-like environment.

---

## 2. Business Scenario

PayFlow Technologies operates a Linux server hosting an internal business application.

As the server administrator, I was responsible for reviewing its security configuration and implementing appropriate hardening measures.

The initial assessment identified opportunities to improve:

- SSH authentication and remote access security.
- Firewall access restrictions.
- Unnecessary background services.
- Network listening ports.
- Automatic security patch management.
- General service health and application availability.

The objective was to reduce unnecessary exposure without disrupting the application's operation.

---

## 3. Security Baseline Assessment

The first step was to inspect the existing server configuration and identify running services, listening ports and firewall rules.

### Commands used

```bash
sudo ufw status verbose
sudo ss -tulpn
systemctl --type=service --state=running
systemctl --failed
```

### Findings

The baseline assessment identified the following:

| Component | Initial observation |
|---|---|
| SSH | Listening on TCP port 22 |
| Nginx | Listening on TCP port 80 |
| Avahi | Advertising local network discovery services |
| CUPS | Printing services installed and running |
| WSDD | Windows network discovery daemon active |
| UFW | Active, but SSH permitted from anywhere |
| Automatic updates | Unattended upgrades configured |

The assessment established that some services were unnecessary for the intended server role and that SSH access restrictions needed improvement.

---

## 4. SSH Security Hardening

### Objective

Strengthen remote administration by disabling password-based SSH authentication, preventing direct root login and enforcing public-key authentication.

### 4.1 Configuration

Created the following SSH configuration file:

```bash
sudo nano /etc/ssh/sshd_config.d/00-payflow-hardening.conf
```

Configuration applied:

```text
# PayFlow Technologies - SSH Security Hardening

PermitRootLogin no
MaxAuthTries 3
PubkeyAuthentication yes
PasswordAuthentication no
X11Forwarding no
```

### 4.2 Configuration validation

Before reloading the SSH service, the configuration was tested:

```bash
sudo sshd -t
```

The command completed without errors.

The SSH service was then reloaded:

```bash
sudo systemctl reload ssh
```

### 4.3 Effective configuration verification

Executed:

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|x11forwarding'
```

Verified output:

```text
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
x11forwarding no
```

### 4.4 Remote authentication testing

An Ed25519 SSH key pair was generated on the Windows management machine.

The public key was added to the Ubuntu user's authorized keys file:

```text
/home/seyisedel/.ssh/authorized_keys
```

Remote access was tested from Windows PowerShell:

```powershell
ssh seyisedel@192.168.56.129
```

Successful authentication was confirmed.

A further connection test was performed after password authentication was disabled.

The server logs confirmed successful public-key authentication from `192.168.56.1`.

**Result:** SSH public-key authentication works, password-based SSH authentication is disabled, and direct root SSH login is prohibited.

---

## 5. Unnecessary Service Management

### Objective

Reduce the server's attack surface by disabling services that were not required for its intended application-server role.

### 5.1 CUPS

CUPS printing services were not required for this server.

The following commands were executed:

```bash
sudo systemctl disable --now cups.service
sudo systemctl disable --now cups.socket
sudo systemctl disable --now cups.path
sudo systemctl disable --now cups-browsed.service
```

### 5.2 Avahi

Avahi was responsible for local network service discovery and was unnecessary for the intended server role.

Executed:

```bash
sudo systemctl disable --now avahi-daemon.service
sudo systemctl disable --now avahi-daemon.socket
```

### 5.3 WSDD

The WSDD package was identified as responsible for Windows network discovery functionality.

Its network discovery listeners were unnecessary for the server's intended role.

A simulated package removal was performed first:

```bash
sudo apt-get -s remove wsdd
```

The simulation showed that only the WSDD package would be removed.

The package was subsequently removed and purged:

```bash
sudo apt remove wsdd
sudo apt purge wsdd
```

The remaining WSDD process was checked and subsequently confirmed terminated.

### 5.4 Verification

Service states were checked using:

```bash
systemctl is-active cups
systemctl is-enabled cups
systemctl is-active cups-browsed
systemctl is-enabled cups-browsed
systemctl is-active avahi-daemon
systemctl is-enabled avahi-daemon
```

The relevant services were confirmed inactive and disabled.

A subsequent listening-port inspection confirmed that the CUPS, Avahi and WSDD listeners were no longer present.

**Result:** Unnecessary printing, local discovery and Windows network discovery services were removed or disabled.

---

## 6. Firewall Hardening with UFW

### Objective

Restrict inbound network traffic to the services and trusted management sources required by the server.

### 6.1 Initial firewall configuration

The initial firewall configuration allowed SSH and HTTP connections from anywhere.

The default firewall policies were:

- Incoming traffic: Deny
- Outgoing traffic: Allow

### 6.2 Restricting SSH access

The Windows management machine's IP address was identified from successful SSH authentication logs:

```text
192.168.56.1
```

A restricted SSH firewall rule was added:

```bash
sudo ufw allow from 192.168.56.1 to any port 22 proto tcp
```

A fresh SSH login was successfully tested before removing the unrestricted SSH rules.

### 6.3 Removing unrestricted SSH rules

The existing unrestricted IPv6 and IPv4 SSH rules were removed using their numbered rule positions.

```bash
sudo ufw delete 4
sudo ufw delete 1
```

The higher-numbered rule was removed first to avoid changing the numbering before the second deletion.

### 6.4 Final firewall configuration

Verified using:

```bash
sudo ufw status verbose
```

Final observed configuration:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
80/tcp                     ALLOW IN    Anywhere
22/tcp                     ALLOW IN    192.168.56.1
80/tcp (v6)                ALLOW IN    Anywhere (v6)
```

### Firewall security outcome

| Service | Port | Access policy |
|---|---:|---|
| SSH | TCP 22 | Restricted to `192.168.56.1` |
| HTTP | TCP 80 | Allowed from anywhere |
| Other unsolicited inbound traffic | Any | Denied by default |

**Result:** SSH access is restricted to the trusted management host, while HTTP remains available for the PayFlow application.

---

## 7. Automatic Security Updates

### Objective

Ensure the server has an operational mechanism for receiving security updates.

### 7.1 Configuration review

Reviewed the automatic update configuration:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Verified settings:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

The unattended-upgrades configuration included the Ubuntu release and security origins, including applicable Ubuntu Pro security origins.

### 7.2 Service verification

Executed:

```bash
sudo systemctl status unattended-upgrades --no-pager
```

The service was confirmed active and enabled.

### 7.3 Timer verification

Executed:

```bash
systemctl list-timers apt-daily.timer apt-daily-upgrade.timer
```

Both automatic update timers were present and scheduled.

### 7.4 Dry-run verification

Executed:

```bash
sudo unattended-upgrade --dry-run --debug
```

The output reported no packages available for unattended upgrade and no pending automatic removals.

The unattended-upgrades logs also showed a scheduled execution on 20 December 2026.

The package-management logs contained evidence of previous successful curl and libcurl package upgrades.

**Result:** Automatic package-list updates and unattended upgrades are configured, scheduled and operational based on the observed service, timer and log evidence.

---

## 8. Final Security and Operational Validation

After implementing the security changes, a final validation was performed to confirm that the server remained operational.

### 8.1 SSH configuration

Command:

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|x11forwarding'
```

Result:

```text
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
x11forwarding no
```

**Status:** Passed.

### 8.2 SSH service health

Command:

```bash
sudo systemctl status ssh --no-pager
```

Observed:

- SSH service active (running).
- SSH service enabled.
- SSH configuration test successful.
- Successful public-key authentication events recorded.

**Status:** Passed.

### 8.3 Listening ports

Command:

```bash
sudo ss -tulpn
```

Final observed listeners:

| Service | Protocol | Port | Binding |
|---|---|---:|---|
| systemd-resolved | UDP/TCP | 53 | Local loopback |
| chronyd | UDP | 323 | Local loopback |
| Nginx | TCP | 80 | IPv4 and IPv6 |
| SSH | TCP | 22 | IPv4 and IPv6 |

No CUPS, Avahi or WSDD listeners were observed.

**Status:** Passed.

### 8.4 Failed systemd services

Command:

```bash
systemctl --failed
```

Observed:

```text
0 loaded units listed.
```

**Status:** Passed.

### 8.5 Web application availability

Command:

```bash
curl -I http://localhost
```

Observed:

```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: text/html
```

The application continued responding successfully after the security changes.

**Status:** Passed.

---

## 9. Security Improvements Achieved

The following improvements were implemented:

1. Disabled password-based SSH authentication.
2. Prohibited direct root SSH login.
3. Reduced the maximum permitted SSH authentication attempts to three.
4. Disabled SSH X11 forwarding.
5. Enforced SSH public-key authentication.
6. Restricted SSH access to the trusted Windows management host.
7. Disabled unnecessary CUPS and Avahi services.
8. Removed the unnecessary WSDD package.
9. Maintained a default-deny inbound firewall policy.
10. Verified automatic security update configuration and execution.
11. Confirmed that the web application remained available.
12. Verified that no systemd services were reporting failures.

---

## 10. Lessons Learned

During this work package, I gained practical experience in:

- Reviewing Linux network listeners and identifying unnecessary exposure.
- Hardening SSH configurations through configuration drop-in files.
- Implementing public-key authentication for remote administration.
- Managing Linux services using systemd.
- Identifying package dependencies before removing software.
- Applying least-privilege firewall rules using UFW.
- Reviewing unattended security updates and package-management logs.
- Validating service health and application availability after security changes.

An important lesson was that removing an installed package does not necessarily terminate a process that is already running. Process verification and subsequent port inspection are therefore necessary after package removal.

---

## 11. Outstanding Security Considerations

This project demonstrates foundational server hardening in a controlled lab environment. Additional measures would be appropriate before deploying a comparable server into production.

Future improvements include:

- Configuring and testing regular backups and recovery procedures.
- Implementing centralised log collection and alerting.
- Introducing intrusion detection and file-integrity monitoring.
- Establishing an SSH key rotation and revocation process.
- Reviewing privileged user access and sudo permissions.
- Documenting firewall change-management procedures.
- Monitoring disk usage, memory, CPU and application availability.
- Reviewing whether the management IP address is static or reliably reserved.
- Evaluating TLS/HTTPS configuration for the web application.

The current firewall rule permits SSH from a specific IPv4 address. If the management host's address changes, the firewall configuration must be updated accordingly.

---

## 12. Conclusion

Work Package 5 successfully implemented and validated essential Linux server hardening measures on the PayFlow application server.

SSH authentication was strengthened, unnecessary services were removed or disabled, firewall access was restricted, automatic security updates were verified, and application availability was maintained.

The final validation confirmed that the SSH service was operational, the firewall enforced the intended access policy, no failed systemd services were reported, and the Nginx application returned HTTP 200 OK.
