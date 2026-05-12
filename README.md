# FOG Project - Ansible Automation Playbook #

### What is this repository for? ###

This repository contains an Ansible playbook for **automated, non-interactive installation** of FOG (Free, Open-source Ghost) on RHEL/CentOS 8+ systems. FOG is an open-source computer cloning and imaging solution.

* **Version:** FOG 1.5.10.41
* **Target OS:** RHEL/CentOS 8+
* **Automation:** Fully non-interactive installation with Ansible
* **Features:** Database setup, web server configuration, automated imaging server deployment

### How do I get set up? ###

1. **Prerequisites**
   - Control node with Ansible installed
   - Target machine with RHEL/CentOS 8+
   - SSH access configured
   - `ansible-vault` for managing encrypted secrets

2. **Configuration**
   - Update `roles/fog/defaults/main.yml` with your FOG version and settings
   - Configure `roles/fog/vault/secrets.yml` with database and admin passwords
   - Encrypt vault file: `ansible-vault encrypt roles/fog/vault/secrets.yml`
   - Update inventory in `inventory/hosts.yml` with target machine(s)

3. **Dependencies (Installed Automatically)**
   - wget, tar, httpd, php
   - mariadb-server, mariadb

4. **Database Configuration**
   - Automatically configured via ansible-vault secrets
   - Database name, user, and passwords stored in encrypted vault
   
5. **Deployment Instructions**
   - Run playbook: `ansible-playbook playbook.yml -i inventory/hosts.yml --ask-vault-pass`
   - Monitor installation: Playbook captures and displays installer output
   - Verify completion: Check FOG web interface at `http://<target-ip>/fog`

### Installation Details ###

This playbook automates the complete FOG installation with the following phases:

1. **Package Installation** - Install required packages (httpd, php, mariadb, wget, tar)
2. **Service Setup** - Start and enable MariaDB and httpd services
3. **FOG Download** - Download FOG v1.5.10.41 from GitHub
4. **Source Extraction** - Extract to `/opt/fog/fogproject-1.5.10.41/`
5. **Configuration** - Deploy `.fogsettings` with database and admin credentials
6. **System Hardening** - Disable SELinux to prevent permission issues
7. **System Reboot** - Reboot to apply SELinux changes
8. **Non-Interactive Installation** - Run `./bin/installfog.sh -y` with auto-accept flag
9. **Error Handling** - Capture and display installation output with timeout protection (600 seconds)

### Key Improvements (Version 2.0) ###

**Fixed 3 Critical Issues:**

1. **Non-Interactive Mode** ✅
   - Added `-y` (--autoaccept) flag to prevent installation hanging
   - Installer completes without user prompts

2. **Configuration File Location** ✅
   - Corrected `.fogsettings` deployment to extracted source directory
   - Path: `/opt/fog/fogproject-1.5.10.41/.fogsettings`
   - Ensures installer finds configuration and applies settings

3. **Error Handling & Visibility** ✅
   - Added output capture with `register` directive
   - Implemented failure detection with `failed_when`
   - Added 600-second timeout to prevent infinite hangs
   - Debug task displays full installation output

### Contribution guidelines ###

* Review documentation files: `FOG_INSTALLATION_RUBRIC.md`, `ISSUES_AND_FIXES.md`, `VERIFICATION_100_PERCENT.md`
* Maintain vault encryption for secrets
* Test playbook in non-production environment first
* Update version variables when upgrading FOG

### Who do I talk to? ###

* Repo owner or admin
* For FOG project support: https://fogproject.org/

### Variable File(s) ###

#### roles/fog/defaults/main.yml ####
```yaml
fog_version: 1.5.10.41                 # FOG version to install
fog_base_dir: /opt/fog                 # Installation base directory
fog_language: en                        # Installation language
fog_db_host: localhost                 # Database server host
fog_db_name: fog                        # Database name
fog_db_user: fog_user                  # Database user
fog_admin_user: admin                  # FOG admin username
```

#### roles/fog/vault/secrets.yml (Encrypted) ####
```yaml
vault_db_root_password: 'secure_root_password'       # MariaDB root password
vault_db_password: 'secure_db_password'              # FOG database user password
vault_fog_admin_password: 'secure_admin_password'    # FOG admin password
```

**Encrypt vault file:**
```bash
ansible-vault encrypt roles/fog/vault/secrets.yml
```

**Run playbook with vault:**
```bash
ansible-playbook playbook.yml -i inventory/hosts.yml --ask-vault-pass
```

### Configuration Template ###

#### roles/fog/templates/.fogsettings.j2 ####
The `.fogsettings` file is templated with Jinja2 and deployed to the extracted FOG source directory:
- **Location:** `/opt/fog/fogproject-{{ fog_version }}/.fogsettings`
- **Purpose:** Provides automatic configuration for the FOG installer
- **Parameters:** Database host, name, user, credentials, web root, storage paths, admin account

### Documentation Files ###

- **[FOG_INSTALLATION_RUBRIC.md](FOG_INSTALLATION_RUBRIC.md)** - Complete installation requirements, phases, and validation checklist
- **[ISSUES_AND_FIXES.md](ISSUES_AND_FIXES.md)** - Detailed analysis of 3 critical issues and their solutions
- **[VERIFICATION_100_PERCENT.md](VERIFICATION_100_PERCENT.md)** - Full accuracy verification, syntax validation, and execution flow analysis