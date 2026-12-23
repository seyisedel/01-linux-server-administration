# 01-linux-server-administration
(Portfolio project) (Ubuntu Server 24.04 LTS) (PayFlow Technologies)

# Linux Server Administration and Hardening

A hands-on Linux system administration project simulating the deployment, configuration, management and security of a production-style application server.

## Project Overview

This project simulates the responsibilities of a Linux System Administrator working for **PayFlow Technologies**, a fictional fintech company.

The objective is to provision and administer an Ubuntu Linux server, implement user and access management, deploy an internal web application, configure secure remote administration and progressively apply server security controls.

The project follows practical system administration workflows commonly used in Linux, Cloud Operations, DevOps and Site Reliability Engineering (SRE) environments.

## Business Scenario

PayFlow Technologies requires an internal application server to host its operations portal.

As the assigned Linux System Administrator, my responsibility is to:

- Provision and configure an Ubuntu Linux server.
- Manage user accounts, groups and file permissions.
- Deploy and manage a web application using Nginx.
- Configure secure remote administration using SSH.
- Implement firewall rules and access controls.
- Monitor server health and investigate operational issues.
- Apply security hardening and document administrative procedures.

## Project Objectives

1. Develop practical Linux server administration skills.
2. Understand Linux user, group and permission management.
3. Deploy and manage Linux-based web services.
4. Configure secure remote server access.
5. Implement basic Linux security controls.
6. Develop troubleshooting and incident investigation skills.
7. Build a documented, reproducible infrastructure project.

## Infrastructure Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Virtualisation | VMware Workstation |
| Server Hostname | `payflow-app-01` |
| CPU | 2 virtual CPUs |
| Memory | Approximately 3.3 GiB available to Ubuntu |
| Storage | 30 GB virtual disk |
| Web Server | Nginx |
| Remote Administration | OpenSSH |
| Firewall | UFW |
| Client Machine | Windows |
| Server IP | `192.168.56.129` |
| Management Host IP | `192.168.56.1` |

*Note: Hardware specifications and network configuration should reflect the actual VM configuration and observed operating system values.*

## Architecture

flowchart TD
    A["Windows Host Machine"] --> B["VMware Workstation"]
    B --> C["Ubuntu 26.04.1 LTS"]
    C --> D["Linux User and Group Management"]
    C --> E["Nginx Web Server"]
    C --> F["OpenSSH Remote Administration"]
    C --> G["UFW Firewall"]
    E --> H["PayFlow Operations Portal"]
    A -->|"SSH from trusted host"| F
    G --> E
    G --> F


## Project Work Packages

### Work Package 1: Linux Server Provisioning

**Objective:** Provision an Ubuntu Server virtual machine and prepare it for application hosting.

Key activities:
- Create and configure the Ubuntu Server VM.
- Configure hostname and network connectivity.
- Update and upgrade system packages.
- Verify CPU, memory, storage and network resources.

### Work Package 2: Linux User and Access Management

**Objective:** Implement role-based user and group management.

Key activities:
- Create administrative, developer and auditor accounts.
- Create departmental Linux groups.
- Assign users to appropriate groups.
- Create application, logs, backups and reports directories.
- Configure ownership and permissions.
- Test authorised and unauthorised access.

### Work Package 3: Application Deployment

**Objective:** Deploy an internal operations portal using Nginx.

Key activities:
- Install and configure Nginx.
- Create the PayFlow application directory.
- Develop a basic HTML landing page.
- Configure an Nginx server block.
- Validate the Nginx configuration.
- Test application availability using HTTP requests.
- Investigate service logs.

### Work Package 4: SSH and Remote Server Administration

**Objective:** Enable secure remote administration of the Ubuntu server.

Key activities:
- Install and configure OpenSSH Server.
- Configure VirtualBox Host-only networking.
- Configure UFW firewall rules.
- Connect remotely from Windows PowerShell.
- Generate an Ed25519 SSH key pair.
- Configure public-key authentication.
- Apply basic SSH security settings.
- Validate SSH configuration and troubleshoot connectivity.

### Work Package 5: Linux Server Hardening and Security

**Status:** Completed

Implemented foundational security controls on the Ubuntu application server.

Key activities:
- Hardened SSH authentication and disabled root login.
- Enforced SSH public-key authentication.
- Disabled unnecessary services including CUPS and Avahi.
- Removed the WSDD network discovery package.
- Configured UFW to restrict SSH access to a trusted management host.
- Verified automatic security updates.
- Reviewed listening ports and system service health.
- Confirmed continued Nginx application availability.

**Validation:** SSH security configuration verified, firewall restrictions tested, no failed systemd services reported, and Nginx returned HTTP 200 OK.

[View Work Package 5 documentation](work-packages/work-package-5-linux-server-hardening.md)

## Upcoming Work Packages

| Work package | Project activity |
|---|---|
| 6 | Server Monitoring and Maintenance |
| 7 | Incident Management and Troubleshooting |
| 8 | Backup and Technical Documentation |

## Technologies and Tools

- **Ubuntu Linux:** Server operating system.
- **Oracle VirtualBox:** Virtualisation platform.
- **Bash:** Linux command-line administration.
- **Nginx:** Web server.
- **OpenSSH:** Secure remote administration.
- **UFW:** Host-based firewall.
- **Git and GitHub:** Version control and project documentation.
- **Windows PowerShell:** Remote administration client.

## Repository Structure

```text
linux-server-administration-and-hardening/
│
├── README.md
│
├── docs/
│   ├── architecture.md
│   ├── environment-setup.md
│   └── troubleshooting.md
│
├── work-packages/
│   ├── work-package-1-server-provisioning.md
│   ├── work-package-2-user-access-management.md
│   ├── work-package-3-application-deployment.md
│   ├── work-package-4-ssh-remote-administration.md
│   └── work-package-5-linux-server-hardening.md
│
├── screenshots/
│   ├── work-package-1/
│   ├── work-package-2/
│   ├── work-package-3/
│   ├── work-package-4/
│   └── work-package-5/
│
└── scripts/
```

## Verification and Evidence

Each work package will include:

- Implementation steps and commands.
- Configuration files and relevant settings.
- Verification commands and actual outputs.
- Screenshots demonstrating successful implementation.
- Issues encountered and their resolutions.
- Security considerations.
- Lessons learned.

## Security Considerations

Security is an important part of this project.

The implementation progressively addresses:

- Least-privilege access.
- Linux file ownership and permissions.
- Secure remote authentication.
- Root SSH login restrictions.
- Firewall configuration.
- Service management.
- Security-conscious system administration.

Secrets, passwords and private SSH keys will never be committed to this repository.

## Learning Outcomes

By completing this project, I aim to demonstrate the ability to:

- Provision and administer Linux servers.
- Manage users, groups and access permissions.
- Deploy and manage web services.
- Configure secure remote administration.
- Troubleshoot Linux services and connectivity.
- Apply foundational server security practices.
- Document infrastructure configurations and operational procedures.

## Disclaimer

PayFlow Technologies is a fictional company created for educational and portfolio purposes. All infrastructure and application configurations are implemented in a controlled virtual lab environment.
