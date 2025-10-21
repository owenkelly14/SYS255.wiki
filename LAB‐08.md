 Deliverable 8: Linux Domain Join – Tech Log
#  Linux Domain Join – Tech Log

## System Info
- Hostname: `web01-owen`
- OS: Red Hat-based Linux
- Domain: `owen.local`
- Domain Admin: `owen.kelly-adm@owen.local`

---

## Packages Installed
```bash
sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd adcli krb5-workstation -y



 Time Sync
Kerberos requires synchronized time. I installed and enabled Chrony:
sudo dnf install chrony -y
sudo systemctl enable --now chronyd


Verified with:
timedatectl status



Kerberos Configuration
Edited /etc/krb5.conf to match domain settings:
[libdefaults]
 default_realm = OWEN.LOCAL
 dns_lookup_realm = true
 dns_lookup_kdc = true

[realms]
 OWEN.LOCAL = {
  kdc = 10.0.5.6
  admin_server = 10.0.5.6
 }

[domain_realm]
 .owen.local = OWEN.LOCAL
 owen.local = OWEN.LOCAL



 Realm Discovery
realm discover owen.local



 Join Command
realm join --verbose --user=owen.kelly-adm@OWEN.LOCAL owen.local



 Troubleshooting
- Initial join failed with: KDC reply did not match expectations
- Resolved by:
- Correcting Kerberos realm case sensitivity (OWEN.LOCAL)
- Testing with kinit:
kinit owen.kelly-adm@OWEN.LOCAL
- Restarting sssd and oddjobd
- Ensuring home directories were created:
sudo authconfig --enablemkhomedir --update



Success
- SSH login as domain user confirmed
- id, whoami, and pwd returned expected results
- web01-owen appeared in Active Directory under Computers

---

