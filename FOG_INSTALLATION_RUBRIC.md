# FOG Installation Rubric for Linux Systems

## Overview
This rubric provides the required steps and validation criteria for installing FOG (Free, Open-source Ghost) on a Linux system using Ansible automation.

---

## Installation Phases and Requirements

### Phase 1: Prerequisites & System Preparation
| Requirement | Criteria | Status |
|-------------|----------|--------|
| OS Compatibility | RHEL/CentOS 8+ (defined in template) | ✓ |
| Root/Sudo Access | Ansible `become: true` configured | ✓ |
| Internet Access | Ability to download FOG repository | ✓ |
| SELinux Status | Must be disabled before installation | ✓ |

### Phase 2: Package Installation
| Package | Purpose | Version | Required |
|---------|---------|---------|----------|
| wget | Downloading files | Latest | Yes |
| tar | Archive extraction | Latest | Yes |
| httpd | Web server (Apache) | Latest | Yes |
| php | Server-side scripting | Latest | Yes |
| mariadb-server | Database server | Latest | Yes |
| mariadb | MySQL client | Latest | Yes |

### Phase 3: Service Configuration
| Service | Action | State | Required |
|---------|--------|-------|----------|
| mariadb | Start & Enable | Running | Yes |
| httpd | Start & Enable | Running | Yes |

### Phase 4: FOG Installer Setup
| Step | Action | Details | Critical |
|------|--------|---------|----------|
| Download | Fetch from GitHub | Version: 1.5.10.41 (configurable) | Yes |
| Extract | Unarchive to directory | Location: /opt/fog | Yes |
| Configuration | Deploy .fogsettings | Template-based, encrypted secrets | Yes |
| Permissions | Verify script execution | installfog.sh must be executable | Yes |

### Phase 5: FOG Installation
| Parameter | Purpose | Setting |
|-----------|---------|---------|
| `-y` / `--autoaccept` | Enable non-interactive mode | **Required** |
| Working Directory | Directory where installfog.sh executes | fogproject-VERSION extracted folder |
| .fogsettings Location | Config file path | Must be in working directory |

### Phase 6: Configuration Parameters
| Parameter | Description | Source | Example |
|-----------|-------------|--------|---------|
| fog_installer_language | Installation language | defaults/main.yml | en |
| fog_installer_os | Target OS type | .fogsettings.j2 template | Redhat |
| fog_installer_version | OS version | .fogsettings.j2 template | 8 |
| fog_db_host | Database server | defaults/main.yml | localhost |
| fog_db_name | Database name | defaults/main.yml | fog |
| fog_db_user | DB user account | defaults/main.yml | fog_user |
| fog_db_password | DB password | vault/secrets.yml (encrypted) | *** |
| fog_webroot | Web installation path | .fogsettings.j2 template | /var/www/html/fog |
| fog_tftp_root | TFTP server root | .fogsettings.j2 template | /tftpboot |
| fog_storage_root | Image storage path | .fogsettings.j2 template | /images |
| fog_user_account | Admin user | defaults/main.yml | admin |
| fog_user_password | Admin password | vault/secrets.yml (encrypted) | *** |

### Phase 7: Post-Installation
| Task | Requirement | Notes |
|------|-------------|-------|
| Service Verification | FOG services running | Check HTTP/DHCP/TFTP |
| Database Check | FOG database accessible | Verify schema creation |
| Web Interface | UI accessible via browser | Default: http://hostname/fog |
| Client Communication | Imaging clients can register | Network verification |

---

## Validation Checklist

- [ ] All required packages installed
- [ ] MariaDB and httpd services are running and enabled
- [ ] SELinux is disabled
- [ ] FOG source downloaded and extracted to correct location
- [ ] .fogsettings file created with all required parameters
- [ ] Encrypted secrets loaded into variables
- [ ] installfog.sh called with `-y` flag for non-interactive execution
- [ ] Working directory is correct (extracted source folder)
- [ ] Script handles errors appropriately
- [ ] Installation completes without interactive prompts

---

## Known FOG Installer Flags

| Flag | Purpose | Use Case |
|------|---------|----------|
| `-y` | Auto-accept defaults | Non-interactive installation |
| `-o` | Copy back old data | Upgrade scenario |
| `-d` | No defaults | Manual parameter specification |
| `-U` | No upgrade | Fresh installation |
| `-H` | No htmldoc | Skip PDF generation |
| `-S` | Force HTTPS | Security requirement |
| `-C` | Recreate CA Keys | SSL certificate regeneration |
| `-K` | Recreate SSL Keys | SSL certificate regeneration |
| `-E` | Skip NFS build | Performance optimization |
| `-T` | Don't rebuild TFTPD | Performance optimization |
| `-F` | Don't overwrite vhost | Preserve existing Apache config |

---

## Critical Success Factors

1. **Non-Interactive Mode**: Must use `-y` flag to prevent installation hanging
2. **Configuration First**: .fogsettings must be deployed BEFORE running installer
3. **Working Directory**: Script must execute from extracted source folder
4. **Secrets Management**: Encrypted vault file must be loaded
5. **Service Dependencies**: MariaDB and httpd must be started before installation
6. **SELinux**: Must be disabled to prevent permission issues
7. **Idempotency**: Script should be runnable multiple times safely

---

## Error Scenarios & Mitigation

| Scenario | Cause | Solution |
|----------|-------|----------|
| Installation hangs | Missing `-y` flag | Always use `-y` for non-interactive |
| Config not found | Wrong .fogsettings location | Deploy to extracted source root |
| Database error | MariaDB not started | Ensure mariadb service is running |
| Permission denied | Script not executable | Set executable permissions |
| Path not found | Wrong working directory | Execute from fogproject-VERSION folder |

---

## Version Information

- **Template Created**: 2026-05-12
- **FOG Version**: 1.5.10.41
- **Supported OS**: RHEL/CentOS 8+
- **Ansible Version**: 2.9+
