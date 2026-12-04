# Nocturnal: Active Directory Home Lab (Samba AD on Ubuntu ARM64)

A small Active Directory domain for a fictional company, **Nocturnal**, built on a Linux VM with Samba 4. No paid software or cloud account needed. It runs on an Apple Silicon Mac, where Windows Server's x86 evaluation ISO can't run.

The lab covers two things: building a domain controller from scratch, and handling the kind of account tickets a help desk technician sees every day.

## Scenario

Nocturnal is a small apparel startup. Its employees are organized into groups that need separate access to their own resources:

| Group        | Members                         |
|--------------|---------------------------------|
| Finance      | harold                          |
| Art          | jalen, Kendall                  |
| MentalHealth | alex                            |

The goal was to stand up a domain controller, create the company's users and groups, confirm that authentication works, and work through common help desk tickets.

## Environment

| Item | Value |
|------|-------|
| Host | MacBook (Apple Silicon) |
| Hypervisor | Oracle VirtualBox |
| Guest OS | Ubuntu Server 26.04 LTS (arm64) |
| VM resources | 4 GB RAM, 2 CPUs, 25 GB disk |
| Network | NAT (10.0.2.15) |
| Domain controller | `dc1.corp.local` |
| Realm / NetBIOS | `CORP.LOCAL` / `CORP` |
| Software | Samba 4.23 as an Active Directory domain controller |
| DNS | Samba internal DNS (`SAMBA_INTERNAL`) |

## Why Samba instead of Windows Server?

VirtualBox on Apple Silicon can only run ARM64 guests, and Microsoft's free Windows Server evaluation ISO is x86. Samba 4 provides the same core Active Directory pieces (LDAP directory, Kerberos authentication, DNS, and group-based access), so the concepts carry over to a Windows environment.

## Build steps

### 1. Create the VM
- Created an ARM64 Ubuntu Server VM in VirtualBox (Type: Linux, Version: Ubuntu 64-bit ARM).
- Installed Ubuntu Server with OpenSSH enabled and took a clean-install snapshot.

### 2. Set the hostname
The domain controller needs a fully qualified name that resolves locally:

```bash
sudo hostnamectl set-hostname dc1.corp.local
sudo sed -i '/127.0.1.1/d' /etc/hosts
echo "10.0.2.15 dc1.corp.local dc1" | sudo tee -a /etc/hosts
hostname -f
```

### 3. Install packages

```bash
sudo apt update
sudo apt install -y samba smbclient winbind krb5-user krb5-config dnsutils acl attr
sudo apt install -y samba-ad-dc samba-ad-provision samba-dsdb-modules samba-vfs-modules
```

Kerberos prompts: realm `CORP.LOCAL`, servers `dc1.corp.local`.

### 4. Stop the default file-server services

```bash
sudo systemctl disable --now smbd nmbd winbind systemd-resolved
sudo systemctl mask smbd nmbd winbind
sudo systemctl unmask samba-ad-dc
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.orig
```

`systemd-resolved` is disabled because Samba's DNS server needs port 53.

### 5. Provision the domain

```bash
sudo samba-tool domain provision \
  --use-rfc2307 \
  --realm=CORP.LOCAL \
  --domain=CORP \
  --server-role=dc \
  --dns-backend=SAMBA_INTERNAL \
  --adminpass='<choose-a-strong-password>'
```

### 6. Start the domain controller

```bash
sudo cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
printf "nameserver 10.0.2.15\nsearch corp.local\n" | sudo tee /etc/resolv.conf
sudo systemctl enable --now samba-ad-dc
```

### 7. Verify

```bash
smbclient -L localhost -U administrator
host -t SRV _ldap._tcp.corp.local
kinit administrator@CORP.LOCAL
klist
```

The share list shows `sysvol` and `netlogon`, which confirms the domain is serving requests.

> Screenshot: `screenshots/01-smbclient-shares.png`

### 8. Create groups and users

```bash
sudo samba-tool group add Finance
sudo samba-tool group add Art
sudo samba-tool group add MentalHealth
sudo samba-tool user create harold
sudo samba-tool user create jalen
sudo samba-tool user create Kendall
sudo samba-tool user create alex
sudo samba-tool group addmembers Finance harold
sudo samba-tool group addmembers Art jalen,Kendall
sudo samba-tool group addmembers MentalHealth alex
sudo samba-tool user list
sudo samba-tool group listmembers Finance
```

> Screenshot: `screenshots/02-users-and-groups.png`

## Help desk scenarios

Each ticket below was worked through on the domain controller with `samba-tool`.

### Ticket 1: Forgotten password
**Request:** Kendall can't log in and needs her password reset.
**Action:** Set a temporary password and required a change at next login.
**Command:**
```bash
sudo samba-tool user setpassword Kendall --newpassword='<temporary-password>' --must-change-at-next-login
sudo samba-tool user show Kendall
```
**Result:** The account shows a password-last-set value of 0, so Kendall must choose a new password at her next login.
**Screenshot:** `screenshots/ticket1-password-reset.png`

### Ticket 2: Suspected compromised account
**Request:** Security reports unusual activity on harold's account.
**Action:** Disabled the account, checked its status, then re-enabled it after the review.
**Command:**
```bash
sudo samba-tool user disable harold
sudo samba-tool user show harold | grep userAccountControl
sudo samba-tool user enable harold
sudo samba-tool user show harold | grep userAccountControl
```
**Result:** The `userAccountControl` value changed between the disabled and enabled states, confirming the account was locked and then restored.
**Screenshot:** `screenshots/ticket2-disable-enable.png`

### Ticket 3: Employee transfer
**Request:** jalen is moving from the Art team to Finance.
**Action:** Removed him from Art and added him to Finance.
**Command:**
```bash
sudo samba-tool group listmembers Art
sudo samba-tool group removemembers Art jalen
sudo samba-tool group addmembers Finance jalen
sudo samba-tool group listmembers Finance
```
**Result:** jalen no longer appears in Art and now appears in Finance.
**Screenshot:** `screenshots/ticket3-transfer.png`

### Ticket 4: Offboarding
**Request:** A temporary employee has left and their access must be removed.
**Action:** Created a test account, then deleted it and confirmed it was gone.
**Command:**
```bash
sudo samba-tool user create tempworker
sudo samba-tool user list
sudo samba-tool user delete tempworker
sudo samba-tool user list
```
**Result:** `tempworker` appeared in the user list after creation and was absent after deletion.
**Screenshot:** `screenshots/ticket4-offboarding.png`

## Verification checklist

| Test | Expected result | Result |
|------|-----------------|--------|
| `smbclient -L localhost -U administrator` | Lists `sysvol`, `netlogon` | Pass |
| `host -t SRV _ldap._tcp.corp.local` | Returns `dc1.corp.local` | _fill in_ |
| `kinit administrator@CORP.LOCAL` | Ticket issued | _fill in_ |
| `samba-tool user list` | Shows the created users | Pass |
| `smbclient -L localhost -U harold` | Authenticates as a domain user | _fill in_ |

## Troubleshooting log

Real problems hit during this build, and how each was diagnosed.

| Problem | Symptom | Cause | Fix |
|---------|---------|-------|-----|
| VM wouldn't start | `VBOX_E_PLATFORM_ARCH_NOT_SUPPORTED` (x86 not supported on ARM) | VM was created as x86 on an Apple Silicon Mac | Deleted it and recreated as ARM64 with the arm64 Ubuntu ISO |
| Provision command printed usage text | `Usage: samba-tool domain provision [options]` | A stray space after `--` and a misspelled option (`--server-roles`) | Retyped the command as one line with correct option names |
| Provision crashed on schema file | `File ... AD_DS_Attributes_Windows_Server_v1903.ldif not found. Please install samba-ad-provision package` | Ubuntu ships the schema files in a separate package | `sudo apt install samba-ad-provision` |
| Provision crashed on database | `Module [samba_secrets] not found - do you need to set LDB_MODULES_PATH?` | Missing `samba-dsdb-modules` | Installed `samba-dsdb-modules` and `samba-ad-dc`, confirmed with `find /usr/lib -name 'samba_secrets*'`, cleaned up partial database files, and re-ran provisioning |
| `samba-ad-dc.service does not exist` | `systemctl enable` failed | Service comes from the `samba-ad-dc` package | Installed the package |
| `NT_STATUS_LOGON_FAILURE` | Login failed repeatedly | Username typed as `adminstrator` (missing "i"), not a wrong password | Retyped `administrator` |
| `NXDOMAIN` on the SRV lookup | `Host _ldap.tcp.corp.local not found` | Missing underscore in `_tcp` | Used `_ldap._tcp.corp.local` |
| Terminal stuck at `>` prompt | Commands produced no output | Mismatched quotes left the shell waiting for input | Pressed Ctrl+C and retyped without quotes |
| `sudo` rejected the password | `Authentication failed, try again` | Used the domain password instead of the Linux account password | Used the Linux login password for `sudo` |
| `group addmembers` error | `Either listofmembers or --member-dn must be specified` | Command was missing the username | Added the username after the group name |

## What I learned

- A domain controller depends on correct DNS and hostname resolution before provisioning.
- Ubuntu splits Samba's Active Directory support across several packages, so installing `samba` alone isn't enough.
- Most failures here were typos or missing packages, and the error message pointed to the cause once I read it closely.
- Snapshots make it cheap to roll back a failed provisioning attempt.
- Reading exact error text (`NXDOMAIN`, `LOGON_FAILURE`, `not found`) narrows a problem quickly.
- Common help desk tasks (password resets, disabling accounts, group changes, offboarding) map directly to a few directory commands.

## Next steps

- Join a second VM (an Ubuntu client) to the `CORP.LOCAL` domain over an internal network.
- Create file shares with per-group permissions.
- Add a backup and restore test with `samba-tool domain backup`.
- Script user creation from a CSV file to onboard many employees at once.

## Notes

- No passwords are stored in this repository. Use your own for any lab you build from it.
- `corp.local` is a lab-only domain name.
