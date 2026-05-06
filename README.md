# Self-Hosted Infrastructure Project

Production-style self-hosted Linux infrastructure project built on an Ubuntu 24.04 VM.

This project was created to learn real-world systems administration, networking, automation, web hosting, and security by operating live services instead of isolated lab environments.

The environment powers a personal website, working mail server, private operations dashboard, and custom automation tools.

---

## Overview

This project combines several areas of IT and infrastructure engineering into one working environment:

* Linux server administration
* Web hosting
* Mail server operations
* Reverse proxy configuration
* DNS and SSL management
* Automation and scripting
* Service monitoring
* Infrastructure security
* Documentation and operational workflows

Everything runs on a self-managed Ubuntu VM and is maintained as an active live environment.

---

## Features

### Self-Hosted Website

* Astro static site
* Nginx web server
* HTTPS via Let's Encrypt
* Cloudflare DNS and proxying

### Mail Server Stack

* Postfix SMTP server
* Dovecot IMAP server
* Roundcube webmail
* Brevo SMTP relay
* SPF, DKIM, and DMARC email authentication
* Rspamd spam filtering

### Private Operations Dashboard

Custom dashboard with:

* Live Linux metrics
* Service status monitoring
* System uptime
* Memory and disk usage
* Operational tooling

### SAPD Dispatch Watcher

Python automation service that monitors public San Antonio police dispatch data and sends email alerts for matching activity near configured street ranges.

Runs as a persistent systemd service.

### Security Hardening

* UFW firewall rules
* Fail2ban intrusion prevention
* Nginx Basic Auth protection
* HTTPS/TLS certificates
* Reverse proxy isolation
* Mail authentication policies

---

## Architecture

```text
Internet
   |
Cloudflare
   |
Nginx Reverse Proxy
   |
   |-- Astro Website
   |-- Roundcube Webmail
   |-- Private Dashboard
            |
            v
      Express API
            |
            v
      Python SAPD Watcher
```

---

## Technologies Used

| Area                 | Technology    |
| -------------------- | ------------- |
| OS                   | Ubuntu 24.04  |
| Web Server           | Nginx         |
| Site Framework       | Astro         |
| Runtime              | Node.js       |
| Mail Server          | Postfix       |
| IMAP                 | Dovecot       |
| Webmail              | Roundcube     |
| Spam Filtering       | Rspamd        |
| Firewall             | UFW           |
| Intrusion Prevention | Fail2ban      |
| Automation           | Python        |
| API                  | Express       |
| DNS                  | Cloudflare    |
| SSL                  | Let's Encrypt |
| Version Control      | Git + GitHub  |

---

## Skills Demonstrated

* Linux administration
* Nginx configuration
* Reverse proxying
* DNS management
* HTTPS/TLS deployment
* Mail server administration
* SPF/DKIM/DMARC configuration
* Firewall management
* Fail2ban configuration
* Python scripting
* systemd services
* Node.js / Express APIs
* Infrastructure troubleshooting
* Git workflows
* Technical documentation

---

## Lessons Learned

This project involved troubleshooting and operating real services, including:

* Reverse proxy routing
* Mail delivery and authentication
* SSL certificate management
* Linux service management
* Firewall configuration
* DNS propagation issues
* Authentication workflows
* Production vs development environments
* Infrastructure documentation and change tracking

---

## Future Improvements

* Automated deployments with GitHub Actions
* Expanded monitoring and alerting
* Infrastructure diagrams
* Additional dashboard tooling
* Backup and disaster recovery automation
* Public project writeups

---

## Screenshots

Planned:

* Public homepage
* Operations dashboard
* Mail/webmail interface
* Service monitoring panels

---

## Purpose

The goal of this project is simple:

Build and operate real systems in order to develop practical IT and infrastructure engineering skills.

This is not a simulated lab environment. The services are live, maintained, and actively used.
