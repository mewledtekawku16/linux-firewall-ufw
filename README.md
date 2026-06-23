# Ubuntu Server Security: Basic UFW Firewall Configuration

This documentation outlines the standard procedure for configuring the Uncomplicated Firewall (UFW) on an Ubuntu server environment. Implementing these policies ensures that cloud and on-progress servers are protected against unauthorized access while maintaining essential operational traffic.

## Objective
* Secure the server by establishing a "Default Deny" incoming traffic policy.
* Allow essential management traffic (SSH).
* Permit web protocols (HTTP/HTTPS) for public/cloud application hosting.

---

## Step-by-Step Configuration Procedure

### 1. Check Current Firewall Status
Before making any changes, verify if UFW is currently active on the system:
```bash
sudo ufw status verbose
