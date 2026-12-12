# Work Package 2: Linux User and Access Management

## 1. Overview

**Project:** PayFlow Technologies — Linux Server Administration and Hardening  
**Work Package:** 02  
**Activity:** User, Group and Permission Management  
**Server:** `payflow-app-01`  
**Operating System:** Ubuntu Server 24.04 LTS

## 2. Objective

The objective of this work package was to implement role-based access management on the PayFlow Linux server.

This involved creating user accounts, establishing departmental groups, assigning users to appropriate groups and configuring directory ownership and permissions.

The implementation demonstrates the Linux principle of least privilege by granting users access according to their assigned responsibilities.

## 3. Business Scenario

PayFlow Technologies has three operational departments requiring controlled access to server resources:

- IT Operations
- Development
- Audit

The Linux administrator must ensure that each department can access only the resources required to perform its responsibilities.

## 4. User and Group Design

### 4.1 User Accounts

| Employee Role | Username | Department |
|---|---|---|
| System Administrator | `sysadmin` | IT Operations |
| Developer | `developer1` | Development |
| Auditor | `auditor1` | Audit |

### 4.2 Linux Groups

| Group | Responsibility |
|---|---|
| `operations` | IT operations and backup administration |
| `developers` | Application development |
| `auditors` | Audit and report access |

## 5. Implementation

### 5.1 Create Departmental Groups

Created the required Linux groups:

```bash
sudo groupadd operations
sudo groupadd developers
sudo groupadd auditors
```

Verified group creation:

```bash
getent group operations
getent group developers
getent group auditors
```

**Purpose:** Groups provide a manageable way to assign permissions to multiple users without configuring access individually for every resource.

### 5.2 Create User Accounts

Created the three departmental accounts:

```bash
sudo adduser sysadmin
sudo adduser developer1
sudo adduser auditor1
```

Each account was assigned a password during creation.

Verified account creation:

```bash
id sysadmin
id developer1
id auditor1
```

### 5.3 Assign Users to Groups

Assigned the system administrator to Operations:

```bash
sudo usermod -aG operations sysadmin
```

Assigned the developer to Development:

```bash
sudo usermod -aG developers developer1
```

Assigned the auditor to Audit:

```bash
sudo usermod -aG auditors auditor1
```

Verified group membership:

```bash
groups sysadmin
groups developer1
groups auditor1
```

**Important:** The `-aG` options append supplementary groups instead of replacing the user's existing supplementary group membership.

### 5.4 Create the PayFlow Directory Structure

Created the operational directories:

```bash
sudo mkdir -p /opt/payflow/application
sudo mkdir -p /opt/payflow/logs
sudo mkdir -p /opt/payflow/backups
sudo mkdir -p /opt/payflow/reports
```

Verified the directory structure:

```bash
tree /opt/payflow
```

Expected structure:

```text
/opt/payflow
├── application
├── backups
├── logs
└── reports
```

### 5.5 Configure Directory Ownership

Assigned ownership according to departmental responsibilities:

```bash
sudo chown root:developers /opt/payflow/application

sudo chown root:auditors /opt/payflow/logs

sudo chown root:operations /opt/payflow/backups

sudo chown root:auditors /opt/payflow/reports
```

### 5.6 Configure Directory Permissions

Applied the required permissions:

```bash
sudo chmod 2770 /opt/payflow/application

sudo chmod 2750 /opt/payflow/logs

sudo chmod 2770 /opt/payflow/backups

sudo chmod 2750 /opt/payflow/reports
```

**Permission explanation:**

- `7`: Read, write and execute.
- `5`: Read and execute.
- `0`: No permissions.
- Leading `2`: Setgid bit on the directory.

The setgid bit ensures that newly created items inherit the directory's group ownership. It does not automatically grant group write permission to every new file.

### 5.7 Create Sample Operational Files

Created sample files:

```bash
sudo touch /opt/payflow/application/app.conf

sudo touch /opt/payflow/logs/application.log

sudo touch /opt/payflow/backups/backup.txt

sudo touch /opt/payflow/reports/audit-report.txt
```

Configured file ownership and permissions:

```bash
sudo chmod 660 /opt/payflow/application/app.conf
sudo chown root:developers /opt/payflow/application/app.conf

sudo chmod 640 /opt/payflow/logs/application.log
sudo chown root:auditors /opt/payflow/logs/application.log

sudo chmod 640 /opt/payflow/backups/backup.txt
sudo chown root:operations /opt/payflow/backups/backup.txt

sudo chmod 640 /opt/payflow/reports/audit-report.txt
sudo chown root:auditors /opt/payflow/reports/audit-report.txt
```

## 6. Access Control Testing

Tested whether the assigned users could access resources according to their departmental roles.

### Test 1: Developer Application Access

```bash
sudo -u developer1 touch /opt/payflow/application/new-file.txt
```

Expected result: Successful file creation.

### Test 2: Developer Access to Audit Logs

```bash
sudo -u developer1 cat /opt/payflow/logs/application.log
```

Expected result: Permission denied.

### Test 3: Auditor Read Access

```bash
sudo -u auditor1 cat /opt/payflow/logs/application.log
```

Expected result: Successful read access.

### Test 4: Auditor Write Restriction

```bash
sudo -u auditor1 touch /opt/payflow/logs/new-log.txt
```

Expected result: Permission denied.

### Test 5: Operations Backup Access

```bash
sudo -u sysadmin touch /opt/payflow/backups/admin-test.txt
```

Expected result: Successful file creation.

These expected outcomes must be compared with the actual terminal results.

## 7. Permission and Ownership Verification

Executed:

```bash
ls -ld /opt/payflow/*
```

Checked individual user group membership:

```bash
id sysadmin
id developer1
id auditor1
```

## 8. Access Control Design

| Directory | Owner | Group | Intended Access |
|---|---|---|---|
| application | root | developers | Developer group read/write/execute |
| logs | root | auditors | Auditor group read/execute |
| backups | root | operations | Operations group read/execute |
| reports | root | auditors | Auditor group read/execute |

The permissions are intentionally restrictive.

Administrative tasks requiring access outside a user's departmental permissions should be performed using authorised privileged operations rather than by granting every administrative account unrestricted shared-directory access.

## 9. Security Considerations

- Separate accounts were created for different responsibilities.
- Group-based access management was implemented.
- Directory ownership was assigned by department.
- Permissions were configured using the Linux `chmod` mechanism.
- Setgid was used to support group ownership inheritance.
- Access tests were designed to validate both permitted and denied operations.

## 10. Evidence

Attach:

1. User account verification.
2. Group creation and membership outputs.
3. PayFlow directory structure.
4. Directory ownership and permissions.
5. Successful developer access test.
6. Successful auditor read test.
7. Denied access test results.

## 11. Lessons Learned

This work package developed practical understanding of:

- Linux account management.
- Supplementary group membership.
- Directory ownership.
- Linux permission notation.
- Setgid directory permissions.
- Access-control testing.
- Least-privilege administration.

