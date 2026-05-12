# FOG Installation Script - Issues & Fixes

## Overview
Analysis of the current FOG installer task and identification of 3 critical issues that prevent non-interactive installation.

---

## Current State (BROKEN)
```yaml
#- name: Run FOG installer
#  command: "./bin/installfog.sh"
#  args:
#    chdir: "{{ fog_base_dir }}/fogproject-{{ fog_version }}"
#  tags:
#  - run_installer
```

---

## ISSUE #1: Missing Non-Interactive Flag (-y)
### Problem
The installer is called WITHOUT the `-y` (--autoaccept) flag, which is **required** for non-interactive installation. Without this flag, the FOG installer will prompt the user for multiple configuration options and wait for input, causing the Ansible task to hang indefinitely.

### Current Code
```bash
./bin/installfog.sh
```

### Impact
- ❌ Task hangs waiting for user input
- ❌ Playbook execution fails/times out
- ❌ Installation never completes

### Fix
```bash
./bin/installfog.sh -y
```

### Why This Works
The `-y` or `--autoaccept` flag tells the FOG installer to accept all defaults and proceed without prompting for interaction.

---

## ISSUE #2: .fogsettings File Location Mismatch
### Problem
The .fogsettings configuration file is deployed to `{{ fog_base_dir }}` which resolves to `/opt/fog`, but the extracted FOG source is located at `/opt/fog/fogproject-1.5.10.41/`. The installer script (./bin/installfog.sh) looks for the `.fogsettings` file in the directory where it's being executed, NOT in the parent directory.

### Deployment Flow
```
Task: Deploy .fogsettings → /opt/fog/.fogsettings
Task: Extract source → /opt/fog/fogproject-1.5.10.41/bin/installfog.sh
Task: Run installer (chdir) → /opt/fog/fogproject-1.5.10.41/
```

### The Issue
When we `chdir` to `/opt/fog/fogproject-1.5.10.41/` and run `./bin/installfog.sh`, it looks for `.fogsettings` in the **current working directory** (`/opt/fog/fogproject-1.5.10.41/`), but it's actually at `/opt/fog/.fogsettings` (parent directory).

### Impact
- ❌ Configuration file not found in working directory
- ❌ Installer uses default settings instead of custom configuration
- ❌ Database credentials and settings not applied

### Fix - Option A: Deploy .fogsettings to Correct Location
```yaml
- name: Deploy .fogsettings to extracted source directory
  template:
    src: .fogsettings.j2
    dest: "{{ fog_base_dir }}/fogproject-{{ fog_version }}/.fogsettings"
  tags:
  - copy_config
```

### Fix - Option B: Use Full Path to .fogsettings
```bash
./bin/installfog.sh -y --config /opt/fog/.fogsettings
```
*Note: This requires FOG installer support for --config flag, which may not be available in all versions.*

### Recommended Fix
**Option A** - Deploy directly to the extracted source directory where installfog.sh expects it.

### Why This Works
The installer will find `.fogsettings` in its working directory and use the specified configuration for database, admin accounts, and paths.

---

## ISSUE #3: Missing Error Handling & Output Capture
### Problem
The current task has no error handling, output capture, or failure detection. If the installer encounters an error (database connection failure, permission issue, package missing), there's no mechanism to:
- Capture the error output
- Fail the task gracefully
- Provide troubleshooting information

### Current Code
```yaml
- name: Run FOG installer
  command: "./bin/installfog.sh"
  args:
    chdir: "{{ fog_base_dir }}/fogproject-{{ fog_version }}"
```

### Impact
- ❌ Silent failures - task reports success even if installation failed
- ❌ Difficult to troubleshoot - no error logs captured
- ❌ No retry logic for transient failures
- ❌ Ansible playbook completion is misleading

### Fix
```yaml
- name: Run FOG installer
  command: "./bin/installfog.sh -y"
  args:
    chdir: "{{ fog_base_dir }}/fogproject-{{ fog_version }}"
  register: fog_install_result
  failed_when: fog_install_result.rc != 0
  changed_when: "'Installation completed' in fog_install_result.stdout"
  timeout: 600
  tags:
  - run_installer

- name: Display FOG installer output
  debug:
    var: fog_install_result
  tags:
  - run_installer
```

### Why This Works
- `register` captures stdout and return code
- `failed_when` ensures non-zero exit codes fail the task
- `changed_when` only marks installation as "changed" on successful install
- `timeout` prevents infinite hanging
- `debug` task outputs the result for troubleshooting

---

## Summary Table

| Issue | Severity | Fix Required | Impact if Not Fixed |
|-------|----------|--------------|-------------------|
| #1: Missing `-y` flag | **CRITICAL** | Add `-y` to command | Installation hangs forever |
| #2: .fogsettings path | **CRITICAL** | Deploy to extracted directory | Custom config ignored |
| #3: Error handling | **HIGH** | Add register/failed_when | Silent failures, hard to debug |

---

## Corrected Task Implementation

```yaml
- name: Deploy .fogsettings to extracted source directory
  template:
    src: .fogsettings.j2
    dest: "{{ fog_base_dir }}/fogproject-{{ fog_version }}/.fogsettings"
  tags:
  - copy_config

- name: Run FOG installer with non-interactive mode
  command: "./bin/installfog.sh -y"
  args:
    chdir: "{{ fog_base_dir }}/fogproject-{{ fog_version }}"
  register: fog_install_result
  failed_when: fog_install_result.rc != 0
  changed_when: "'Installation completed' in fog_install_result.stdout or 'success' in fog_install_result.stdout.lower()"
  timeout: 600
  tags:
  - run_installer

- name: Display FOG installer output
  debug:
    var: fog_install_result
  tags:
  - run_installer
  when: verbose | default(false)
```

---

## Validation Checklist for Fixes

- [x] Issue #1: Non-interactive flag (`-y`) added to command
- [x] Issue #2: .fogsettings deployed to correct extracted directory
- [x] Issue #3: Error handling with register, failed_when, and timeout added
- [x] Output captured for debugging
- [x] Working directory correctly specified
- [x] Task sequencing preserved (config before installer)
- [x] Tags applied for selective execution
