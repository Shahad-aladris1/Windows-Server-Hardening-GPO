# Windows Server Baseline Hardening Guide & GPOs

This repository contains Group Policy Object (GPO) configurations and documentation focused on hardening a corporate Windows infrastructure against common security vulnerabilities.

### Implemented Policies:
* **Account Protection:** Strict password complexity and account lockout thresholds.
* **Network Security:** Disabling legacy protocols (SMBv1, LLMNR) to prevent credential spoofing.
* **Device Control:** Restricting unauthorized USB/removable storage devices via GPO.
* **Audit Logging:** Enhanced event logging for failed login attempts and privilege escalations.
