## Read-only audit scripts

The `scripts/` directory contains inventory scripts for Fedora Linux, Windows PowerShell, and macOS.

| File | Platform | Purpose |
|---|---|---|
| `scripts/backdoor_audit_fedora.sh` | Fedora | Accounts, privileged group, SSH, services, cron, sockets, processes and selected logs |
| `scripts/backdoor_audit_windows.ps1` | Windows | Local users/admins, services, scheduled tasks, startup entries, listening ports, Defender and selected events |
| `scripts/backdoor_audit_macos.sh` | macOS | Local users/admin group, remote login, launchd jobs, cron, listening sockets, processes and selected logs |

### Usage

**Fedora**
```bash
chmod +x scripts/backdoor_audit_fedora.sh
./scripts/backdoor_audit_fedora.sh
```
For additional system logs and root-owned task details, run with `sudo` only if needed:
```bash
sudo ./scripts/backdoor_audit_fedora.sh
```

**Windows (PowerShell)**
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\scripts\backdoor_audit_windows.ps1
```
Run PowerShell as Administrator for the broadest read access to security logs and system inventory.

**macOS**
```bash
chmod +x scripts/backdoor_audit_macos.sh
./scripts/backdoor_audit_macos.sh
```
Some details may require administrator privileges.

### Safety and limitations

These scripts are **read-only inventory tools**: they do not delete files, disable services, change firewall rules, or remediate findings. They collect indicators that need manual review. Legitimate software can create services, scheduled tasks, startup entries, and network listeners. An unfamiliar entry is not proof of a backdoor.

The scripts are not forensic-grade scanners and cannot guarantee detection of malware, kernel-level implants, firmware compromise, or every persistence mechanism. Preserve original logs and investigate unexpected entries before making changes. Review reports for usernames, hostnames, IP addresses, paths, and other private information before publishing them.
