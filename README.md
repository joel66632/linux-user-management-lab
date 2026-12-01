# Linux User Management and Remote Access Lab

Linux administration lab on Rocky Linux 9 running in VMware Workstation. The project covers static networking, SSH access, user and sudo management, shared directory permissions, system logging, and remote desktop setup.

## Tasks Completed

- **Networking:** Configured a static IP address with nmcli on a bridged network adapter, and verified connectivity to the gateway and the internet.
- **SSH:** Installed and enabled OpenSSH, and connected remotely using PuTTY.
- **User management:** Created a user account with passwordless sudo access and set an account expiry date.
- **Permissions:** Created a shared `/astra` directory with the sticky bit (chmod 1777) and tested that users can create files but can't delete each other's files.
- **Logging:** Configured a custom rsyslog rule for monitoring logs and verified it with the logger command.
- **Graphical environment:** Installed the GNOME desktop and set the system to boot into graphical mode.
- **Remote desktop:** Installed XRDP and opened port 3389 in the firewall. The login succeeded, but the session failed to start with an X server error, which is documented in the report.

## Tools

Rocky Linux 9, VMware Workstation, nmcli, OpenSSH, PuTTY, sudo, chmod, rsyslog, GNOME, XRDP, firewalld

## Files

- `Linux-User-Management-Lab-Report.pdf`: full lab report with steps and screenshots
