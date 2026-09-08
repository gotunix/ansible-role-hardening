# Ansible Role — System Hardening

Applies comprehensive system hardening: auditd, `/proc` visibility, kernel sysctl, automatic security updates, rootkit scanning, file integrity monitoring, and log rotation.

## What It Does

1. **Auditd** — installs, configures, deploys baseline audit rules (identity, logins, network, time, modules, SSH, cron)
2. **Proc hardening** — remounts `/proc` with `hidepid=2` so users can only see their own processes
3. **Kernel sysctl** — hardens network stack (disables redirects, source routing, enables SYN cookies, ASLR, restricts dmesg)
4. **Unattended upgrades** — automatic daily security patches with optional auto-reboot
5. **Disable services** — stops and masks unnecessary services (rpcbind, avahi, cups, bluetooth)
6. **rkhunter** — rootkit scanner with daily cron checks
7. **AIDE** — file integrity monitoring with SHA256 checksums on binaries and configs
8. **Core dumps** — restricted via limits.conf and sysctl
9. **Logrotate** — configurable rotation for audit logs (7 days) and system logs (14 days)

## Quick Start

```bash
ansible-playbook -i inventory.ini site.yaml
```

## Variables

### Auditd

| Variable | Default | Description |
|---|---|---|
| `hardening_auditd_enabled` | `true` | Install and configure auditd |
| `hardening_auditd_max_log_file` | `50` | Max audit log file size (MB) |
| `hardening_auditd_max_log_file_action` | `rotate` | Action when max size reached |
| `hardening_auditd_num_logs` | `5` | Number of log files to retain |
| `hardening_auditd_buffer_size` | `8192` | Audit event buffer size |
| `hardening_auditd_failure_mode` | `1` | 0=silent, 1=printk, 2=panic |

### Proc Hardening

| Variable | Default | Description |
|---|---|---|
| `hardening_hidepid_enabled` | `true` | Enable /proc hidepid |
| `hardening_hidepid_value` | `2` | 1=restricted, 2=invisible to non-owners |
| `hardening_hidepid_gid` | `""` | GID exempt from hidepid (e.g. for monitoring) |

### Kernel Sysctl

| Variable | Default | Description |
|---|---|---|
| `hardening_sysctl_enabled` | `true` | Apply kernel sysctl hardening |
| `hardening_sysctl_settings` | *(see defaults)* | Dict of sysctl key/value pairs |

> [!TIP]
> Override `net.ipv4.ip_forward` to `1` on hosts running nspawn NAT:
> ```yaml
> # host_vars/container-host.yaml
> hardening_sysctl_settings:
>   net.ipv4.ip_forward: 1
>   # ... include other settings you want
> ```

### Unattended Upgrades

| Variable | Default | Description |
|---|---|---|
| `hardening_unattended_enabled` | `true` | Enable automatic security updates |
| `hardening_unattended_auto_reboot` | `false` | Auto-reboot after kernel updates |
| `hardening_unattended_reboot_time` | `02:00` | Reboot time (if auto-reboot enabled) |
| `hardening_unattended_mail` | `""` | Email for notifications (empty = disabled) |

### Disabled Services

| Variable | Default | Description |
|---|---|---|
| `hardening_services_enabled` | `true` | Disable unnecessary services |
| `hardening_disabled_services` | `[rpcbind, avahi-daemon, cups, bluetooth]` | Services to stop/mask |

### rkhunter

| Variable | Default | Description |
|---|---|---|
| `hardening_rkhunter_enabled` | `true` | Install rootkit scanner |
| `hardening_rkhunter_cron_hour` | `3` | Cron hour for daily scan |
| `hardening_rkhunter_cron_minute` | `30` | Cron minute for daily scan |

### AIDE

| Variable | Default | Description |
|---|---|---|
| `hardening_aide_enabled` | `true` | Install file integrity monitoring |
| `hardening_aide_cron_hour` | `4` | Cron hour for daily check |
| `hardening_aide_cron_minute` | `0` | Cron minute for daily check |

### Core Dumps

| Variable | Default | Description |
|---|---|---|
| `hardening_coredump_enabled` | `true` | Restrict core dumps |

### Logrotate

| Variable | Default | Description |
|---|---|---|
| `hardening_logrotate_enabled` | `true` | Manage logrotate configs |
| `hardening_logrotate_audit_days` | `7` | Audit log retention (days) |
| `hardening_logrotate_audit_frequency` | `daily` | Audit rotation frequency |
| `hardening_logrotate_audit_compress` | `true` | Compress rotated audit logs |
| `hardening_logrotate_syslog_days` | `14` | System log retention (days) |
| `hardening_logrotate_syslog_frequency` | `daily` | System log rotation frequency |
| `hardening_logrotate_syslog_compress` | `true` | Compress rotated system logs |

## Tags

| Tag | Controls |
|---|---|
| `auditd` | Auditd installation, config, and rules |
| `proc` | /proc hidepid remount |
| `sysctl` | Kernel sysctl hardening |
| `upgrades` | Unattended upgrades |
| `services` | Disable unnecessary services |
| `rkhunter` | Rootkit scanner |
| `aide` | File integrity monitoring |
| `coredump` | Core dump restrictions |
| `logrotate` | Log rotation policies |

```bash
# Only configure auditd
ansible-playbook -i inventory.ini site.yaml --tags auditd

# Skip AIDE (slow to initialize)
ansible-playbook -i inventory.ini site.yaml --skip-tags aide
```

## File Structure

```
hardening/
├── site.yaml
└── roles/
    └── hardening/
        ├── defaults/main.yaml
        ├── handlers/main.yaml
        ├── tasks/
        │   ├── main.yaml
        │   ├── auditd.yaml
        │   ├── proc.yaml
        │   ├── sysctl.yaml
        │   ├── unattended_upgrades.yaml
        │   ├── services.yaml
        │   ├── rkhunter.yaml
        │   ├── aide.yaml
        │   ├── misc.yaml
        │   └── logrotate.yaml
        └── templates/
            ├── auditd.conf.j2
            ├── audit.rules.j2
            ├── rkhunter.conf.j2
            ├── 20auto-upgrades.j2
            ├── 50unattended-upgrades.j2
            ├── logrotate-auditd.j2
            └── logrotate-syslog.j2
```

## Requirements

- Ansible ≥ 2.9
- `ansible.posix` collection (for `sysctl` and `mount` modules)
- Target hosts running Debian/Ubuntu

## Notes

- Audit rules are deployed as **immutable** (`-e 2`) — a reboot is required to modify them
- AIDE database initialization can take several minutes on first run (runs async with 10min timeout)
- rkhunter and AIDE scans are offset by 30 minutes (03:30 and 04:00) to avoid overlapping
