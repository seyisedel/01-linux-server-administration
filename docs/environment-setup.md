# PayFlow Technologies — Environment Setup Guide

## 1. Purpose

This guide documents the procedures required to provision and configure the PayFlow Technologies Linux server environment.

It provides the initial setup instructions for recreating the lab using Oracle VirtualBox and Ubuntu Server 24.04 LTS.

## 2. Prerequisites

Before beginning, ensure that the following are available:

| Requirement | Description |
|---|---|
| Host operating system | Windows 10/11 or compatible |
| Virtualisation platform | Oracle VirtualBox |
| Linux distribution | Ubuntu Server 24.04 LTS |
| RAM | At least 8 GB recommended on the host |
| Available storage | At least 30 GB for the virtual disk, plus host overhead |
| Internet connectivity | Required for package installation |
| Terminal | Windows PowerShell |

## 3. Create the Virtual Machine

Open Oracle VirtualBox and create a new virtual machine.

### Recommended Configuration

| Setting | Value |
|---|---|
| Name | `payflow-app-01` |
| Operating system | Linux |
| Distribution | Ubuntu (64-bit) |
| RAM | 4096 MB |
| CPU | 2 |
| Virtual disk | 30 GB |
| Disk format | VDI |
| Storage allocation | Dynamically allocated |

Attach the Ubuntu Server 24.04 LTS ISO image and start the virtual machine.

## 4. Install Ubuntu Server

Follow the Ubuntu Server installation wizard.

Recommended configuration:

1. Select the installation language.
2. Configure the keyboard layout.
3. Select the standard Ubuntu Server installation.
4. Configure network connectivity.
5. Use the guided storage configuration.
6. Create an administrative installation account.
7. Configure the server hostname as `payflow-app-01`.
8. Complete the installation.
9. Reboot the virtual machine.
10. Remove the installation ISO if prompted.

The initial installation account is used for administrative setup. Additional departmental accounts will be created during the user management work package.

## 5. Initial Server Configuration

Log in to the Ubuntu server.

### 5.1 Verify the hostname

```bash
hostnamectl
```

If the hostname needs to be configured:

```bash
sudo hostnamectl set-hostname payflow-app-01
```

### 5.2 Verify the operating system

```bash
lsb_release -a
```

### 5.3 Update system packages

Refresh the package repository:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

### 5.4 Verify system resources

Check available storage:

```bash
df -h
```

Check memory:

```bash
free -h
```

Check network interfaces:

```bash
ip addr
```

Verify internet connectivity:

```bash
ping -c 4 8.8.8.8
```

A successful response indicates IP-level connectivity. DNS can be checked separately:

```bash
getent hosts ubuntu.com
```

## 6. Configure VirtualBox Networking

The lab uses NAT and Host-only networking.

### 6.1 Configure NAT

1. Shut down the virtual machine.
2. Open VirtualBox Settings.
3. Select Network.
4. Configure Adapter 1 as NAT.
5. Ensure the adapter is enabled.

### 6.2 Configure Host-only Networking

1. Open VirtualBox Settings.
2. Select Network.
3. Enable Adapter 2.
4. Set Attached to: Host-only Adapter.
5. Select the available VirtualBox Host-only Ethernet adapter.
6. Save the configuration.
7. Start the virtual machine.

Verify the assigned addresses:

```bash
hostname -I
```

Use the Host-only IP address when connecting from the Windows host.

## 7. Install Essential Administration Tools

Install the tools used during the project:

```bash
sudo apt install -y \
    nginx \
    openssh-server \
    ufw \
    curl \
    tree
```

Verify the installations:

```bash
nginx -v
ssh -V
ufw version
curl --version
```

## 8. Configure Nginx

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable automatic startup:

```bash
sudo systemctl enable nginx
```

Verify the service:

```bash
sudo systemctl status nginx
```

Create the PayFlow application directory:

```bash
sudo mkdir -p /var/www/payflow
```

Create the homepage:

```bash
sudo nano /var/www/payflow/index.html
```

Add the PayFlow Operations Portal HTML content.

Configure ownership and permissions:

```bash
sudo chown -R root:root /var/www/payflow
sudo chmod -R 755 /var/www/payflow
```

Create the Nginx site configuration:

```bash
sudo nano /etc/nginx/sites-available/payflow
```

Configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name payflow.local;

    root /var/www/payflow;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/payflow \
    /etc/nginx/sites-enabled/payflow
```

Remove the default site if it is enabled:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Test the application:

```bash
curl -I http://localhost
```

Expected HTTP status:

```text
HTTP/1.1 200 OK
```

## 9. Configure SSH

Install OpenSSH Server if it is not already installed:

```bash
sudo apt install openssh-server -y
```

Start and enable SSH:

```bash
sudo systemctl enable --now ssh
```

Verify:

```bash
sudo systemctl status ssh
```

Identify the Host-only IP address:

```bash
hostname -I
```

From Windows PowerShell, connect using:

```powershell
ssh sysadmin@SERVER_IP_ADDRESS
```


## 10. Configure SSH Key Authentication

On Windows PowerShell:

```powershell
ssh-keygen -t ed25519
```

Display the public key:

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

Connect to Ubuntu using your existing permitted authentication method.

Create the SSH directory:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Add the public key to:

```bash
nano ~/.ssh/authorized_keys
```

Set permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

Open a separate PowerShell session and test:

```powershell
ssh sysadmin@SERVER_IP_ADDRESS
```

Do not disable password authentication until key-based access has been verified and a recovery method is available.

## 11. Configure the Firewall

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

Verify:

```bash
sudo ufw status verbose
```

The expected rules should permit SSH and HTTP traffic.

Note: Configure only the network access needed for the lab. If SSH access is restricted to the Host-only subnet, consider applying a source-restricted rule instead of permitting SSH from all interfaces.

## 12. Final Environment Verification

Run the following commands:

```bash
hostnamectl
```

```bash
lsb_release -a
```

```bash
ip addr
```

```bash
df -h
```

```bash
free -h
```

```bash
sudo systemctl status nginx
```

```bash
sudo systemctl status ssh
```

```bash
sudo nginx -t
```

```bash
sudo sshd -t
```

```bash
sudo ufw status verbose
```

```bash
curl -I http://localhost
```

Record the actual output and date of verification in the relevant work-package documentation.

## 13. Important Notes

- Keep the Ubuntu system updated.
- Do not expose SSH unnecessarily to untrusted networks.
- Do not upload passwords or private SSH keys to GitHub.
- Take VirtualBox snapshots before major configuration changes.
- Test configuration files before reloading services.
- Maintain a record of changes and troubleshooting activities.

## 14. Completion Criteria

The environment is ready for the subsequent administration exercises when:

- Ubuntu Server is installed and accessible.
- Hostname and network connectivity are configured.
- System packages are updated.
- Nginx is installed and its application can be tested.
- OpenSSH Server is running.
- Remote connectivity from Windows has been tested.
- Firewall rules have been configured and verified.

Actual completion should be established using the recorded verification evidence.