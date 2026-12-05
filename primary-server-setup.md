# Primary RHEL Server Configuration

## 1. Objective

AWS EC2 instance to host a company portal and sample business data. Configure the operating system, firewall, Apache web server, and SELinux, and verify external website accessibility.

## 2. EC2 Instance Details

| Configuration | Value |
|---|---|
| Instance Name | DR-Primary-RHEL |
| Region | Mumbai (ap-south-1) |
| Instance Type | t3.micro |
| Operating System | RHEL 10.2 |
| Root Volume | 15 GiB gp3 |
| VPC | DR-Primary-VPC |
| Subnet | DR-Public-sb |
| Security Group | DR-Primary-sg |
| Private IP | 10.10.1.184 |

## 3. Operating System Preparation

Updated the operating system packages.

```bash
sudo dnf update -y
```

Verified the operating system:

```bash
cat /etc/redhat-release
```

Checked disk and memory usage:

```bash
df -h
free -h
```

## 4. Network Connectivity Verification

Verified network configuration:

```bash
ip addr
ip route
```

Tested DNS resolution:

```bash
getent hosts google.com
```

Tested outbound HTTPS connectivity:

```bash
curl -4 -I https://google.com
```

## 5. Firewall Configuration

Installed firewalld:

```bash
sudo dnf install firewalld -y
```

Enabled and started the firewall:

```bash
sudo systemctl enable --now firewalld
```

Allowed HTTP traffic:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Verified the firewall configuration:

```bash
sudo firewall-cmd --list-all
```

SSH and HTTP services were permitted through the active public zone.

## 6. Apache Web Server Deployment

Installed Apache:

```bash
sudo dnf install httpd -y
```

Enabled and started Apache:

```bash
sudo systemctl enable --now httpd
```

Verified Apache:

```bash
sudo systemctl status httpd
```

## 7. Company Portal Deployment

Created the company portal:

```bash
sudo vi /var/www/html/index.html
```

Deployed a sample Disaster recovery and business continuity lab company portal containing:
- Company information
- Environment information
- Primary AWS region
- Operating system
- Web server details
- Website operational status

Tested the website locally:

```bash
curl http://localhost
```

The portal was successfully accessed through a web browser using the EC2 public IPv4 address.

## 8. SELinux Verification

Checked SELinux status:

```bash
getenforce
```

Result:

```text
Enforcing
```

Verified the website file context:

```bash
ls -lZ /var/www/html/
```

The website file had the `httpd_sys_content_t` SELinux type.

SELinux remained enabled in enforcing mode.

## 9. Apache Log Verification

Monitored access logs:

```bash
sudo tail -f /var/log/httpd/access_log
```

Monitored error logs:

```bash
sudo tail -f /var/log/httpd/error_log
```

Browser requests were successfully recorded in the Apache access log.

## 10. Business Data Preparation

Created a separate directory for sample business records:

```bash
cd /opt
sudo mkdir business-data
```

Created two sample files:

- customers.txt
- business-config.txt

Verified the files:

```bash
sudo ls -lh /opt/business-data/
sudo cat /opt/business-data/customers.txt
sudo cat /opt/business-data/business-config.txt
```

The records contain fictional customer information and company configuration details for disaster recovery exercises.

## 11. Final Verification

The following checks were successful:

- RHEL operating system updated.
- Network connectivity verified.
- firewalld installed and running.
- SSH and HTTP firewall services allowed.
- Apache installed and running.
- Company portal deployed.
- External browser access verified.
- SELinux enforcing mode verified.
- Apache access logs verified.
- Sample business data created.

## 12. Outcome

The primary RHEL EC2 instance is operational and ready for the upcoming backup and disaster recovery implementation.
