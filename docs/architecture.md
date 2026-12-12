# PayFlow Technologies — Infrastructure Architecture

## 1. Overview

This document describes the infrastructure architecture of the PayFlow Technologies Linux Server Administration and Hardening project.

The environment simulates a small production-style fintech application server hosted on Ubuntu Server 24.04 LTS using Oracle VirtualBox.

The architecture provides a foundation for Linux system administration, application hosting, remote server management, access control and security hardening.

## 2. Architecture Objectives

The infrastructure is designed to:

- Provide a dedicated Linux server for hosting an internal operations portal.
- Support secure remote administration from a Windows workstation.
- Implement controlled access to application and operational directories.
- Host a web application using Nginx.
- Apply basic network security using UFW.
- Provide a foundation for monitoring, maintenance, backup and incident management.

## 3. High-Level Architecture

```mermaid
flowchart TD
    A["Windows Host Machine"]
    B["Oracle VirtualBox"]
    C["Ubuntu Server 24.04 LTS"]
    D["Linux User and Group Management"]
    E["Nginx Web Server"]
    F["OpenSSH Server"]
    G["UFW Firewall"]
    H["PayFlow Operations Portal"]
    I["Application and Operational Directories"]

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    E --> H
    D --> I
    A -->|"HTTP - Port 80"| G
    A -->|"SSH - Port 22"| G
    G --> E
    G --> F
```

## 4. Infrastructure Components

| Component | Technology | Responsibility |
|---|---|---|
| Host machine | Windows | Runs the virtualisation platform and SSH client |
| Virtualisation | Oracle VirtualBox | Provides the virtual server environment |
| Operating system | Ubuntu Server 24.04 LTS | Hosts and manages server workloads |
| Web server | Nginx | Serves the PayFlow operations portal |
| Remote administration | OpenSSH | Provides encrypted remote shell access |
| Firewall | UFW | Controls permitted inbound network traffic |
| Access management | Linux users and groups | Controls access to system resources |
| Application storage | Linux filesystem | Stores application files and operational data |

## 5. Server Specifications

| Resource | Planned configuration |
|---|---|
| Hostname | `payflow-app-01` |
| Operating system | Ubuntu Server 24.04 LTS |
| CPU | 2 virtual CPUs |
| Memory | 4 GB RAM |
| Storage | 30 GB virtual disk |
| Virtualisation | Oracle VirtualBox |
| Network | NAT and Host-only Adapter |

Actual allocated resources and network addresses should be verified against the running virtual machine.

## 6. Network Architecture

The virtual machine uses two network interfaces.

### 6.1 NAT Adapter

The NAT adapter provides outbound network connectivity through the host machine.

It is used for:
- Downloading Ubuntu package updates.
- Installing software using APT.
- Accessing external repositories.
- General outbound internet connectivity.

### 6.2 Host-only Adapter

The Host-only adapter creates a private network between the Windows host and the Ubuntu virtual machine.

It is used for:
- SSH access from Windows PowerShell.
- Testing remote administration.
- Accessing the internal application from the host browser, where connectivity permits.

The server's Host-only IP address is obtained using:

```bash
hostname -I
```

The actual address is environment-dependent and should not be hardcoded into this document.

## 7. Application Architecture

The PayFlow Operations Portal is a basic static web application served by Nginx.

Application location:

```text
/var/www/payflow/
```

Primary application file:

```text
/var/www/payflow/index.html
```

Nginx site configuration:

```text
/etc/nginx/sites-available/payflow
```

Enabled site configuration:

```text
/etc/nginx/sites-enabled/payflow
```

### Request Flow

1. A client sends an HTTP request to the Ubuntu server.
2. The request reaches the server through the configured network interface.
3. UFW evaluates the inbound traffic against its firewall rules.
4. Nginx receives the request on TCP port 80.
5. Nginx reads the requested content from `/var/www/payflow`.
6. The application content is returned to the client.

## 8. Remote Administration Architecture

Remote server administration is provided through OpenSSH.

The administrator connects from Windows PowerShell using:

```powershell
ssh sysadmin@SERVER_IP_ADDRESS
```

SSH uses TCP port 22 by default.

The environment supports Ed25519 public-key authentication.

The server stores authorised public keys in:

```text
/home/sysadmin/.ssh/authorized_keys
```

The corresponding private key remains on the Windows client machine.

Root SSH login is disabled through the SSH server configuration.

## 9. Security Architecture

The following foundational security controls are implemented or planned:

| Security control | Implementation |
|---|---|
| User separation | Dedicated administrative, developer and auditor accounts |
| Group-based access | Departmental Linux groups |
| File permissions | Controlled ownership and Linux permissions |
| Remote access | OpenSSH |
| Authentication | Ed25519 public-key authentication |
| Root login restriction | `PermitRootLogin no` |
| Firewall | UFW |
| Network exposure | Explicit SSH and HTTP access rules |
| Application permissions | Restricted web application file permissions |

The SSH password authentication setting is retained during the initial key-authentication testing stage. Disabling it should be a separately verified hardening activity.

## 10. Operational Directories

The project uses the following directory structure for operational activities:

```text
/opt/payflow/
├── application/
├── logs/
├── backups/
└── reports/
```

Directory ownership and access are assigned according to the departmental groups.

| Directory | Owner | Group | Intended access |
|---|---|---|---|
| application | root | developers | Developer group access |
| logs | root | auditors | Auditor group read access |
| backups | root | operations | Operations group access |
| reports | root | auditors | Auditor group read access |

Administrative access to these directories is managed through controlled privileged operations rather than unrestricted access for every department.

## 11. Future Architecture Improvements

The following improvements can extend the environment towards a more production-oriented architecture:

- HTTPS using TLS certificates.
- Centralised log collection.
- Automated server health monitoring.
- Scheduled backup and recovery procedures.
- SSH access restrictions and authentication hardening.
- Configuration management using Ansible.
- Infrastructure provisioning using Terraform.
- Deployment automation using CI/CD pipelines.
- Cloud migration to AWS.

## 12. Conclusion

The PayFlow infrastructure establishes a foundational Linux server environment that supports web application hosting, user access management, remote administration and basic security controls.

The architecture will evolve as additional monitoring, hardening, troubleshooting and backup capabilities are implemented.