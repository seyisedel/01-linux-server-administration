# Work Package 3: Linux Application Deployment

## 1. Overview

**Project:** PayFlow Technologies — Linux Server Administration and Hardening  
**Work Package:** 03  
**Activity:** Web Server Installation and Application Deployment  
**Server:** `payflow-app-01`  
**Operating System:** Ubuntu Server 24.04 LTS  
**Web Server:** Nginx

## 2. Objective

The objective of this work package was to deploy an internal web application on the Ubuntu server using Nginx.

The implementation involved installing and managing the Nginx service, creating the application directory, developing a basic HTML landing page, configuring an Nginx server block and validating application availability.

## 3. Business Scenario

PayFlow Technologies requires an internal operations portal that provides employees with a central point for accessing basic operational information.

As the Linux System Administrator, I was responsible for preparing the web server, deploying the application files and ensuring that the application could be served over HTTP.

## 4. Application Architecture

| Component | Configuration |
|---|---|
| Web server | Nginx |
| Application type | Static HTML |
| Application name | PayFlow Operations Portal |
| Document root | `/var/www/payflow` |
| Homepage | `index.html` |
| Nginx configuration | `/etc/nginx/sites-available/payflow` |
| Enabled configuration | `/etc/nginx/sites-enabled/payflow` |
| HTTP port | TCP 80 |
| Server hostname | `payflow-app-01` |

## 5. Implementation

### 5.1 Update Package Repository

Updated the package repository:

```bash
sudo apt update
```

### 5.2 Install Nginx

Installed Nginx:

```bash
sudo apt install nginx -y
```

Verified the installed version:

```bash
nginx -v
```

### 5.3 Start and Enable Nginx

Started the Nginx service:

```bash
sudo systemctl start nginx
```

Enabled automatic startup:

```bash
sudo systemctl enable nginx
```

Verified service status:

```bash
sudo systemctl status nginx
```

**Purpose:** Starting the service makes the web server operational. Enabling it ensures that it starts automatically when the server boots.

### 5.4 Create the Application Directory

Created the PayFlow application directory:

```bash
sudo mkdir -p /var/www/payflow
```

The directory was selected as the document root for the static web application.

### 5.5 Create the Application Homepage

Created the HTML file:

```bash
sudo nano /var/www/payflow/index.html
```

The homepage contained the following sample content:

```html
<!DOCTYPE html>
<html>
<head>
    <title>PayFlow Operations Portal</title>
</head>
<body>
    <h1>Welcome to PayFlow Technologies</h1>

    <h2>Internal Operations Portal</h2>

    <p>Application Server: payflow-app-01</p>
    <p>Environment: Development</p>
    <p>Application Status: Operational</p>

    <hr>

    <p>Managed by the IT Operations Team.</p>
</body>
</html>
```

### 5.6 Configure Application Ownership and Permissions

Assigned ownership:

```bash
sudo chown -R root:root /var/www/payflow
```

Configured permissions:

```bash
sudo chmod -R 755 /var/www/payflow
```

**Purpose:** Nginx requires read access to the application files and directory traversal permissions. It does not require write access to the static application content.

### 5.7 Configure Nginx Server Block

Created the PayFlow site configuration:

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

**Configuration explanation:**

| Directive | Purpose |
|---|---|
| `listen 80` | Listens for IPv4 HTTP traffic on port 80 |
| `listen [::]:80` | Listens for IPv6 HTTP traffic on port 80 |
| `server_name` | Defines the hostname handled by the server block |
| `root` | Specifies the application document root |
| `index` | Defines the default homepage |
| `try_files` | Checks for the requested file or directory and returns 404 if unavailable |

### 5.8 Enable the Nginx Site

Created a symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/payflow \
/etc/nginx/sites-enabled/
```

Removed the default Nginx site:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

This ensures that the PayFlow server block is used instead of the default site configuration.

### 5.9 Validate Nginx Configuration

Tested the configuration:

```bash
sudo nginx -t
```

Expected output:

```text
syntax is ok
test is successful
```

Reloaded Nginx:

```bash
sudo systemctl reload nginx
```

**Purpose:** Configuration validation helps identify syntax and configuration errors before reloading the service.

## 6. Application Verification

### 6.1 Test Local HTTP Access

Executed:

```bash
curl http://localhost
```

Expected result: The HTML content of the PayFlow Operations Portal is returned.

### 6.2 Verify HTTP Response

Executed:

```bash
curl -I http://localhost
```

Expected HTTP response:

```text
HTTP/1.1 200 OK
```

A successful HTTP 200 response indicates that the web server successfully processed the request.

### 6.3 Verify Nginx Service

```bash
sudo systemctl status nginx
```

### 6.4 Verify Application Files

```bash
ls -l /var/www/payflow
```

### 6.5 Verify Listening Port

```bash
sudo ss -tulpn | grep :80
```

## 7. Troubleshooting and Operational Commands

| Task | Command |
|---|---|
| Check Nginx status | `sudo systemctl status nginx` |
| Start Nginx | `sudo systemctl start nginx` |
| Stop Nginx | `sudo systemctl stop nginx` |
| Restart Nginx | `sudo systemctl restart nginx` |
| Reload Nginx | `sudo systemctl reload nginx` |
| Test configuration | `sudo nginx -t` |
| View service logs | `sudo journalctl -u nginx -n 50` |
| View access logs | `sudo tail -f /var/log/nginx/access.log` |
| View error logs | `sudo tail -f /var/log/nginx/error.log` |
| Check listening ports | `sudo ss -tulpn` |

## 8. Security Considerations

- Application files were assigned controlled ownership.
- Nginx was configured to serve content from a dedicated document root.
- The application files were not granted unnecessary write permissions.
- Only the required HTTP service port was intended to be exposed.
- Nginx configuration was validated before reloading the service.
- HTTPS and TLS configuration remain future improvements.

## 9. Evidence

Attach:

1. Nginx installation and version output.
2. Nginx service status.
3. Application directory and HTML file.
4. Nginx server block configuration.
5. Successful `nginx -t` output.
6. Successful HTTP response from `curl -I`.
7. Browser screenshot of the PayFlow Operations Portal, if browser access was tested.

## 10. Lessons Learned

This work package provided practical experience in:

- Linux package installation.
- Systemd service management.
- Web server deployment.
- Nginx server block configuration.
- Linux file ownership and permissions.
- HTTP request testing.
- Web server log inspection.
- Basic application troubleshooting.

