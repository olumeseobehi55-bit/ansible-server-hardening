# Server Hardening Ansible Playbook

An Ansible playbook to harden a Linux server (Ubuntu/Debian) following security best practices. Secures SSH daemon, sets up host-based firewalls, configures automated security patching, and optimizes network kernel variables.

## Action Checklist
1. **User Accounts**: Creates a non-root `deployer` group/user with passwordless sudo rights.
2. **SSHD Security**: Disables Root logging, blocks password auth, closes X11 forwarding, and secures connection limits.
3. **Firewall (UFW)**: Configures incoming deny by default, allows SSH, HTTP, and HTTPS ports.
4. **Intrusion Prevention**: Installs `fail2ban` to monitor SSH log entries and block attackers.
5. **System Updates**: Configures `unattended-upgrades` to pull and install security updates daily.
6. **Kernel Security (`sysctl`)**: Hardens network parameters against IP spoofing, source routing, SYN flooding, and ICMP redirects.

## Usage

Configure your target host(s) in `hosts.ini`:
```ini
[production]
web-server-1 ansible_host=203.0.113.100 ansible_user=root
```

### Syntax check
```bash
ansible-playbook playbook.yml -i hosts.ini --syntax-check
```

### Run dry-run (simulation check)
```bash
ansible-playbook playbook.yml -i hosts.ini --check
```

### Apply playbook
```bash
ansible-playbook playbook.yml -i hosts.ini --ask-become-pass
```

### Run locally (targets execution host machine)
```bash
ansible-playbook playbook.yml -i localhost, -c local --ask-become-pass
```
