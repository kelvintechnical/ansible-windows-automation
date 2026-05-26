# Lab: Automating Windows with Ansible — WinRM, Kerberos, `ansible.windows`

- **Series:** linux-ops-mastery — RHCE EX294 / Extended Ansible
- **Subjects covered:** Why Ansible runs on a Linux control node but can manage Windows targets, WinRM (Windows Remote Management) transport instead of SSH, HTTP/5985 (unencrypted) vs. HTTPS/5986 (TLS), the `ConfigureRemotingForAnsible.ps1` bootstrap script, the `ansible.windows` collection, `win_ping`, `win_command` vs. `win_shell`, `win_feature`, `win_service`, basic NTLM vs. Kerberos vs. CredSSP authentication, `ansible_connection: winrm` inventory variables, the `become_method: runas` privilege escalation model, and the WSL recommendation for control-from-Windows scenarios
- **Career arcs covered:** RHCE (EX294 is Linux-only but knowing Windows + Ansible is a major differentiator for the broader Red Hat / Ansible workforce), SRE / Platform (manage mixed Windows + Linux estates with one tool), DevOps (deploy IIS / .NET apps with the same playbook patterns as Apache / Tomcat), Identity / Security (Kerberos integration with Active Directory), Migrations (lift-and-shift from PowerShell DSC or Group Policy to versioned Ansible playbooks)
- **Prerequisite:** Lab 01 (Architecture & Inventory) and Lab 02 (Collections & Migration)
- **Time Estimate:** 45 to 60 minutes
- **Difficulty arc:** Task 1 prepare the Windows host with WinRM · Task 2 install `ansible.windows` and define WinRM inventory · Task 3 first `win_ping` and `win_command` · Task 4 capstone — install IIS and start the service via `win_feature` / `win_service`

---

## Objective

Stop pretending Ansible is "Linux-only." Configure one Windows Server (or Windows 10/11 Pro) to be managed by an Ansible control node over WinRM, install the `ansible.windows` collection, and run the canonical Windows smoke test (`win_ping`) followed by a real workload: install IIS and confirm the service is running. By the end of this lab you can drop a Windows host into your inventory and treat it like every other server in your fleet.

The capstone is the realistic prompt: *"From my Linux control node, install IIS on `win01.example.com` and make sure the `W3SVC` service is running and set to auto-start. Use Kerberos or NTLM auth and prove the playbook is idempotent (second run reports no changes)."*

> **Lab safety note:** The unencrypted HTTP/5985 WinRM listener is for *test environments only*. Production WinRM must use HTTPS/5986 with a valid certificate (self-signed is fine for internal use). Never expose port 5985 to the public internet — credentials would cross the wire in clear text.

---

## Concept: Linux Control Node, Windows Managed Node, WinRM Transport

Ansible itself cannot run *natively* on Windows because it uses POSIX `fork()`, which has no Windows equivalent. The control node is *always* Linux (or macOS, BSD, WSL/WSL2 on Windows). What Ansible *can* do is reach *out* to a Windows host over WinRM — a SOAP-over-HTTP(S) management protocol that ships with every modern Windows installation.

```
   ┌────────────────────────┐                                ┌───────────────────────┐
   │  CONTROL NODE (Linux)  │      WinRM over HTTPS:5986     │  MANAGED NODE         │
   │                        │ ─────────────────────────────► │  (Windows Server)     │
   │  ansible-playbook      │                                │                       │
   │  ansible.windows.*     │ ◄──── SOAP/XML response ────── │  WinRM service        │
   │  pywinrm (Python)      │                                │  + PowerShell modules │
   │                        │                                │  (executed locally)   │
   │  Reads:                │                                │                       │
   │   • inventory (winrm)  │                                │  No agent installed!  │
   │   • Kerberos / NTLM    │                                │                       │
   │     credentials        │                                │                       │
   └────────────────────────┘                                └───────────────────────┘
```

Each Ansible task against a Windows host is a small chunk of PowerShell code that Ansible's `ansible.windows.win_*` modules generate, ship over WinRM, run, and read JSON back from. The PowerShell modules live on the *Linux* control node; only the generated script is shipped to Windows for each task.

> **Why this matters:** A Windows admin who has been writing `Invoke-Command` and Group Policy for a decade can switch to declarative, idempotent Ansible playbooks. The same playbook idioms (`tasks`, `handlers`, `roles`, `vault`) work — only the module prefix changes from `ansible.builtin.service` to `ansible.windows.win_service`.

---

## 📜 Why Ansible Manages Windows This Way — The Story

Ansible 1.7 (2014) added the first Windows support. The team had to pick a transport that was (a) built into Windows by default, (b) firewall-friendly, (c) supported credential handling. SSH was a non-starter at the time (Windows SSH is a recent addition and historically required third-party installs). WinRM met all three criteria — it ships with Windows since Vista/Server 2008, runs over HTTP/HTTPS on standard ports, and integrates with Active Directory authentication.

The catch: WinRM is *off* or *restricted* by default on most Windows hosts. So Ansible ships a bootstrapping PowerShell script — `ConfigureRemotingForAnsible.ps1` — that enables and opens up WinRM for management. You run it *once* on each Windows target (manually, via Group Policy, or via an MDM) and from that point forward the host is reachable from Ansible like any Linux box.

The Windows module family lived inside `ansible-core` until 2.10. With Collections, it moved to `ansible.windows` (the supported set) plus `community.windows` (broader, community-maintained). Most modern playbooks need both, and AD-bound environments add `microsoft.ad` (for `microsoft.ad.user`, `microsoft.ad.group`, etc.).

> **The point of the story:** Cross-platform Ansible is not a hack — it is a first-class feature designed in from 2014 onward. The cost is one bootstrap step per Windows host and a willingness to learn the `win_*` module names.

---

## 👪 The `ansible.windows` Family — Who Lives There

### Transport and authentication

| Setting | Value | Notes |
|---|---|---|
| `ansible_connection` | `winrm` | Tells Ansible to use the pywinrm transport (not SSH) |
| `ansible_winrm_transport` | `kerberos` / `ntlm` / `basic` / `credssp` | Auth method; Kerberos for AD environments, NTLM for workgroup |
| `ansible_port` | `5985` (HTTP) or `5986` (HTTPS) | HTTPS is mandatory for production |
| `ansible_winrm_server_cert_validation` | `validate` (default) or `ignore` | `ignore` for self-signed certs in labs |
| `ansible_user` | `Administrator` or domain `user@DOMAIN.LOCAL` | Match the auth method |
| `ansible_password` | password string (Vault this!) | Or use Kerberos with `kinit` for passwordless |

### Common Windows modules (from `ansible.windows`)

| Module | What it does | Equivalent on Linux |
|---|---|---|
| `ansible.windows.win_ping` | Connectivity check | `ansible.builtin.ping` |
| `ansible.windows.win_command` | Run a CLI command (no shell parsing) | `ansible.builtin.command` |
| `ansible.windows.win_shell` | Run a PowerShell script | `ansible.builtin.shell` |
| `ansible.windows.win_copy` | Copy a file to the host | `ansible.builtin.copy` |
| `ansible.windows.win_file` | Create/modify/delete files & directories | `ansible.builtin.file` |
| `ansible.windows.win_user` | Manage local users | `ansible.builtin.user` |
| `ansible.windows.win_group` | Manage local groups | `ansible.builtin.group` |
| `ansible.windows.win_service` | Manage Windows services | `ansible.builtin.service` |
| `ansible.windows.win_feature` | Install / remove Windows roles & features | `ansible.builtin.package` (sort of) |
| `ansible.windows.win_reboot` | Reboot and wait for the host to return | `ansible.builtin.reboot` |
| `ansible.windows.win_updates` | Apply Windows Update | `ansible.builtin.dnf upgrade` (sort of) |
| `ansible.windows.win_regedit` | Manage the registry | (no Linux equivalent) |

### Privilege escalation

| Token | Meaning |
|---|---|
| `become: true` + `become_method: runas` | Re-launch the task as a different Windows user (often "SYSTEM" or a different admin) |
| `become_user: SYSTEM` | Run as Local System (full admin) |
| `become_user: Administrator` | Run as the local Administrator |

> **The point of the family tree:** Every Linux module you know has a Windows twin with a `win_` prefix. The mental model is identical; the implementation underneath is PowerShell.

---

## 🔬 The Anatomy of a Windows Play — In One Diagram

```
- hosts: windows
  vars:
    ansible_connection: winrm
    ansible_user: Administrator
    ansible_password: "{{ vault_winadmin }}"
    ansible_winrm_transport: ntlm
    ansible_port: 5986
    ansible_winrm_server_cert_validation: ignore
  tasks:
    - name: install IIS
      ansible.windows.win_feature:
        name: Web-Server
        state: present
        include_management_tools: yes

What happens under the hood:
  1. Control node reads inventory, finds `windows` group.
  2. For each host, pywinrm opens a WinRM session over HTTPS:5986.
  3. NTLM challenge/response authenticates the user.
  4. Ansible generates a PowerShell script for win_feature.
  5. Script is sent over the wire, runs locally on Windows.
  6. JSON result returned; control node parses it; idempotency check.
```

> **Reading rule:** A Windows play is *structurally identical* to a Linux play — only the connection vars and module prefixes change.

---

## 📚 Windows Automation Reference Table

| Task | Command or syntax | Notes |
|---|---|---|
| Bootstrap WinRM on a Windows host | Run `ConfigureRemotingForAnsible.ps1` as Administrator | Opens 5985/5986, enables WinRM service, opens firewall |
| Verify WinRM listener (on Windows) | `winrm enumerate winrm/config/Listener` | Should show Transport=HTTP or HTTPS |
| Install Ansible's Windows collection | `ansible-galaxy collection install ansible.windows` | Add to `requirements.yml` |
| Install Python WinRM library on control node | `pip install pywinrm[kerberos]` | `[kerberos]` extra for AD auth |
| Smoke test connectivity | `ansible windows -m ansible.windows.win_ping` | The Windows equivalent of `-m ping` |
| Run a CLI command | `ansible.windows.win_command: whoami` | No shell parsing — safer for arguments |
| Run a PowerShell script | `ansible.windows.win_shell: Get-Service \| ...` | Full PowerShell, including pipes |
| Install IIS | `ansible.windows.win_feature: name=Web-Server state=present` | Add `include_management_tools: yes` for the GUI |
| Reboot a host | `ansible.windows.win_reboot:` | Blocks until the host comes back up |

> **Rule one of Windows automation:** `win_command` for binaries and CLI tools (better quoting); `win_shell` only when you need full PowerShell features (pipes, variables, control flow).

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCE candidate** | EX294 is Linux-only, but Red Hat sells Ansible Automation Platform to mixed-OS enterprises. Knowing the Windows side makes you more hireable post-cert. |
| **SRE / Platform** | One playbook structure for Linux + Windows means one runbook for incident response across the whole fleet. |
| **DevOps** | IIS, MSSQL, .NET deployments become git-tracked, peer-reviewed, idempotent playbooks instead of click-ops or ad-hoc PowerShell. |
| **Identity / Security** | `microsoft.ad.user`, `microsoft.ad.group`, and Kerberos auth let you manage Active Directory declaratively, the same way you manage `/etc/sudoers`. |
| **Migration teams** | Lifting a 200-line PowerShell DSC script to a 50-line Ansible playbook is a normal week's work, and it makes the result usable by a Linux SRE team. |

---

## 🔧 The 4 Tasks

> Four exam-realistic phases that build the **bootstrap → install → ping → workload** habit.

---

### Task 1 — Prepare the Windows host for WinRM management

**Purpose:** On the Windows target, enable WinRM, open the firewall, and create an HTTPS listener — the one-time bootstrap that turns a Windows host into an Ansible-manageable node.

```powershell
# Run on the WINDOWS host as Administrator, in PowerShell:
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$url = "https://raw.githubusercontent.com/ansible/ansible-documentation/devel/examples/scripts/ConfigureRemotingForAnsible.ps1"
$file = "$env:TEMP\ConfigureRemotingForAnsible.ps1"
Invoke-WebRequest -Uri $url -OutFile $file
powershell.exe -ExecutionPolicy Bypass -File $file -CertValidityDays 365 -EnableCredSSP

winrm enumerate winrm/config/Listener
Test-NetConnection -ComputerName localhost -Port 5986
```

**Human-Readable Breakdown:** Download the official `ConfigureRemotingForAnsible.ps1` script from the Ansible documentation repo, execute it elevated, and watch it (a) start the WinRM service, (b) create both HTTP and HTTPS listeners, (c) generate a self-signed certificate for the HTTPS listener, (d) open Windows Firewall rules for ports 5985 and 5986. Then verify both with `winrm enumerate` and `Test-NetConnection`.

**Reading it left to right:** `[Net.ServicePointManager]::SecurityProtocol = Tls12` forces TLS 1.2 (older PowerShells default to TLS 1.0, which GitHub rejects). `Invoke-WebRequest` is PowerShell's `curl`. `-ExecutionPolicy Bypass -File $file` runs the script without prompting. `winrm enumerate winrm/config/Listener` confirms both listeners are live.

**The story:** This step is the *only* manual touch a Windows host ever needs. In a real environment, you would do it via Group Policy (for a domain) or MDM (Intune) so that every newly-joined Windows host comes Ansible-ready. After that, every change is via Ansible from your Linux control node.

**Expected output:**

```text
Listener
    Address = *
    Transport = HTTP
    Port = 5985
    ...
Listener
    Address = *
    Transport = HTTPS
    Port = 5986
    Hostname = WIN01
    CertificateThumbprint = AB12CD34EF56...
    ...

ComputerName     : localhost
RemoteAddress    : ::1
RemotePort       : 5986
TcpTestSucceeded : True
```

**Switches**

| Token | Meaning |
|---|---|
| `ConfigureRemotingForAnsible.ps1` | Official Ansible bootstrap script |
| `-CertValidityDays 365` | Self-signed cert expires in a year |
| `-EnableCredSSP` | Allow CredSSP auth (for second-hop scenarios) |
| `winrm enumerate winrm/config/Listener` | List configured WinRM listeners |
| `Test-NetConnection -Port 5986` | TCP probe |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Invoke-WebRequest` fails with TLS error | Force TLS 1.2 with the `[Net.ServicePointManager]` line above |
| `winrm enumerate` shows only HTTP | Re-run the script — possibly an admin permission issue |
| `Test-NetConnection` returns False on 5986 | Firewall rule missing; manually run `Enable-NetFirewallRule -Name WINRM-HTTPS-In-TCP` |
| WinRM service not running | `Start-Service WinRM; Set-Service WinRM -StartupType Automatic` |

---

### Task 2 — Install `ansible.windows` and define the WinRM inventory

**Purpose:** On the *Linux control node*, install the collection plus the pywinrm Python library, and declare the Windows host in your inventory with the correct connection variables.

```bash
mkdir -p ~/win-lab && cd ~/win-lab

pip install --user "pywinrm>=0.4.3"

cat > requirements.yml <<'EOF'
collections:
  - name: ansible.windows
    version: ">=1.13.0"
EOF
ansible-galaxy collection install -r requirements.yml -p ./collections

cat > inventory <<'EOF'
[windows]
win01.example.com

[windows:vars]
ansible_connection=winrm
ansible_user=Administrator
ansible_password=ChangeMe!2026
ansible_port=5986
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=ignore
EOF

cat > ansible.cfg <<'EOF'
[defaults]
inventory = ./inventory
collections_paths = ./collections
host_key_checking = False
EOF

ansible-inventory --graph
ansible-galaxy collection list -p ./collections
```

**Human-Readable Breakdown:** Install `pywinrm` (the Python library Ansible uses to speak WinRM). Pin `ansible.windows` in `requirements.yml`. Write an inventory that declares the Windows host with `ansible_connection=winrm`, NTLM authentication (workgroup-friendly; use `kerberos` if domain-joined), HTTPS on 5986, and `validate` set to `ignore` because the cert from Task 1 is self-signed. Pin everything via project-local `ansible.cfg`.

**Reading it left to right:** `[windows:vars]` is the INI syntax for "variables that apply to every host in `[windows]`." Those `ansible_*` variables are special — Ansible reads them at connection time. `ansible_port=5986` forces HTTPS. `server_cert_validation=ignore` accepts the self-signed cert (do NOT do this in prod with a real cert).

**The story:** In production, you would put `ansible_password` in a Vault-encrypted vars file (Lab 03) and you would replace `transport=ntlm` with `kerberos` plus a valid TGT from `kinit`. The lab uses NTLM + cleartext password for simplicity.

**Expected output:**

```text
@all:
  |--@ungrouped:
  |--@windows:
  |  |--win01.example.com

# /home/kelvin/win-lab/collections/ansible_collections
Collection      Version
--------------- -------
ansible.windows 1.14.0
```

**Switches**

| Token | Meaning |
|---|---|
| `ansible_connection=winrm` | Use the pywinrm transport |
| `ansible_winrm_transport=ntlm` | Auth method; valid options: `basic`, `ntlm`, `kerberos`, `credssp`, `certificate` |
| `ansible_port=5986` | HTTPS port |
| `ansible_winrm_server_cert_validation=ignore` | Lab-only; accept self-signed |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `ImportError: No module named winrm` | `pip install --user pywinrm` |
| `ssl.SSLCertVerificationError` | Set `ansible_winrm_server_cert_validation=ignore` (lab) or install the cert into trust store (prod) |
| `kerberos: Cannot find KDC` | Switch to `ntlm` or configure `/etc/krb5.conf` |
| `inventory --graph` shows nothing | INI section header typo |

---

### Task 3 — Smoke test with `win_ping` and `win_command`

**Purpose:** Prove end-to-end connectivity with `win_ping`, then run a real Windows binary (`whoami`) through `win_command`.

```bash
cd ~/win-lab

ansible windows -m ansible.windows.win_ping

ansible windows -m ansible.windows.win_command -a 'whoami'
ansible windows -m ansible.windows.win_command -a 'ipconfig /all' | head -n 30

ansible windows -m ansible.windows.win_shell \
    -a 'Get-Service | Where-Object Status -eq "Running" | Select-Object -First 5'
```

**Human-Readable Breakdown:** `win_ping` is the canonical "is the WinRM transport up and credentials valid?" test. `win_command` runs an external binary with no shell parsing (safer). `win_shell` pipes into full PowerShell when you need it.

**Reading it left to right:** `ansible windows -m ansible.windows.win_ping` resolves `windows` to the inventory group, opens WinRM to each host, runs the Windows ping module (which is just `return @{ ping = "pong" }` in PowerShell), and prints the JSON. `-a 'cmd'` passes the argument string to the module's `_raw_params`.

**The story:** This is the same `ansible all -m ping` muscle memory you built in Lab 01, just with the Windows-flavored module. If `win_ping` succeeds, the rest of the playbook will succeed — if it fails, *fix the transport before writing playbooks*.

**Expected output:**

```text
win01.example.com | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

win01.example.com | CHANGED | rc=0 >>
win01\administrator

win01.example.com | CHANGED | rc=0 >>
Windows IP Configuration
   Host Name . . . . . . . . . . . . : WIN01
...

win01.example.com | CHANGED | rc=0 >>
Status   Name               DisplayName
------   ----               -----------
Running  AppHostSvc         Application Host Helper Service
Running  BFE                Base Filtering Engine
Running  BITS               Background Intelligent Transfer Ser...
...
```

**Switches**

| Token | Meaning |
|---|---|
| `ansible.windows.win_ping` | Connectivity + credential check |
| `ansible.windows.win_command` | Run a binary; no shell features |
| `ansible.windows.win_shell` | Full PowerShell, including pipes |
| `-a 'arguments'` | Module arguments shorthand |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `the specified credentials were rejected` | Wrong password, or NTLM disabled — try `transport=basic` (HTTPS only) |
| `kerberos: Server not found in Kerberos database` | DNS / SPN mismatch in AD; use NTLM in non-AD labs |
| `ssl: certificate verify failed` | `server_cert_validation=ignore` in inventory |
| `ConnectionRefused` | WinRM service stopped on the Windows host; re-run Task 1 |

---

### Task 4 — Capstone: Install IIS with `win_feature` and start with `win_service`

**Task statement:** *"From the Linux control node, install IIS on `win01.example.com` and make sure the `W3SVC` service is running and set to auto-start. Use NTLM auth (or Kerberos if domain-joined) and prove the playbook is idempotent — second run reports zero changes."*

**Purpose:** Run an end-to-end Windows workload using the canonical `win_feature` + `win_service` pair, then verify idempotency by running it twice.

```bash
cd ~/win-lab

cat > site.yml <<'EOF'
---
- name: configure IIS on windows hosts
  hosts: windows
  gather_facts: true
  tasks:
    - name: install IIS feature
      ansible.windows.win_feature:
        name: Web-Server
        state: present
        include_management_tools: yes
      register: iis_install

    - name: start and enable W3SVC
      ansible.windows.win_service:
        name: W3SVC
        state: started
        start_mode: auto

    - name: confirm IIS is serving on port 80
      ansible.windows.win_uri:
        url: http://localhost/
        return_content: false
      register: iis_check

    - name: report
      ansible.builtin.debug:
        msg: "IIS status_code = {{ iis_check.status_code }}"
EOF

ansible-playbook site.yml

ansible-playbook site.yml | tail -n 8
```

**Human-Readable Breakdown:** `win_feature: name=Web-Server state=present` installs IIS (and optionally its management tools). `win_service: name=W3SVC state=started start_mode=auto` makes sure the service is running and persistent. `win_uri` is the Windows port-knock equivalent of `uri:` — it does an HTTP GET against the local IIS to prove it serves. The second run will report `changed=0` because every module is idempotent.

**Layer stack you built:**

```text
~/win-lab/
  ├── ansible.cfg                  ← inventory + collection paths
  ├── inventory                    ← windows group + winrm vars
  ├── requirements.yml             ← ansible.windows pinned
  ├── collections/                 ← project-local collections
  └── site.yml                     ← IIS install + service start + smoke test
```

**The story:** The flow is identical to a Linux LAMP install — only the module names change:

```text
LINUX                         WINDOWS
ansible.builtin.dnf       →   ansible.windows.win_feature
ansible.builtin.service   →   ansible.windows.win_service
ansible.builtin.uri       →   ansible.windows.win_uri
```

Senior engineers stop seeing "Windows automation" and "Linux automation" as two separate disciplines — they see *one playbook discipline* with two module families.

**Expected output:**

```text
PLAY [configure IIS on windows hosts] *****************************************

TASK [Gathering Facts] ********************************************************
ok: [win01.example.com]

TASK [install IIS feature] ****************************************************
changed: [win01.example.com]

TASK [start and enable W3SVC] *************************************************
changed: [win01.example.com]

TASK [confirm IIS is serving on port 80] **************************************
ok: [win01.example.com]

TASK [report] *****************************************************************
ok: [win01.example.com] => {
    "msg": "IIS status_code = 200"
}

PLAY RECAP ********************************************************************
win01.example.com          : ok=5    changed=2    unreachable=0    failed=0

(Second run:)
PLAY RECAP ********************************************************************
win01.example.com          : ok=5    changed=0    unreachable=0    failed=0
```

**Cleanup**

```bash
cd ~ && rm -rf ~/win-lab
# Optional: on Windows, uninstall IIS with PowerShell:
# Uninstall-WindowsFeature Web-Server -IncludeManagementTools
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `win_feature: Web-Server is not a valid feature name` | Wrong OS edition; on Windows 10 use `IIS-WebServer` from `win_optional_feature` |
| `win_service: W3SVC not found` | IIS feature install failed; check Task above |
| `win_uri` returns connection refused | IIS installed but firewall blocks 80 — `win_firewall_rule` to allow |
| Second run still shows `changed` | A module is non-idempotent for that parameter set — check module docs |

---

## 🔍 Windows Automation Decision Guide

```
Need to manage a Windows host with Ansible?
  │
  ├── "It's not WinRM-enabled yet"
  │       └── ✅ Run ConfigureRemotingForAnsible.ps1 once (manual or via Group Policy)
  │
  ├── "It's in an Active Directory domain"
  │       └── ✅ transport=kerberos + kinit on control node
  │
  ├── "It's a workgroup host or lab"
  │       └── ✅ transport=ntlm + ansible_password (Vault it!)
  │
  ├── "I need second-hop credentials (run as another AD user)"
  │       └── ✅ transport=credssp
  │
  ├── "I need to install an MSI"
  │       └── ✅ ansible.windows.win_package
  │
  ├── "I need to apply Windows Update"
  │       └── ✅ ansible.windows.win_updates
  │
  └── "I need to manage AD users / groups / OUs"
          └── ✅ microsoft.ad.user / microsoft.ad.group / microsoft.ad.ou
```

---

## ✅ Lab Checklist (4 Tasks)

- [ ] 01 Run `ConfigureRemotingForAnsible.ps1` on the Windows host and confirm HTTPS:5986 listener exists
- [ ] 02 Install `ansible.windows` collection and `pywinrm`; define WinRM inventory vars in `inventory`
- [ ] 03 Run `win_ping`, `win_command whoami`, and `win_shell Get-Service` — all succeed
- [ ] 04 Run the `site.yml` capstone twice — second run shows `changed=0` (idempotent)

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Plain HTTP (5985) in production | Credentials cross the wire in cleartext | Always use HTTPS:5986 |
| `cert_validation=validate` with self-signed | TLS error | `ignore` in lab, install real cert in prod |
| `transport=basic` over HTTP | Insecure; sometimes disabled by default | Use NTLM or Kerberos |
| Forgot `become_method: runas` for elevated tasks | "Access denied" | Add the privilege escalation block |
| Plaintext password in `inventory` committed to git | Credential leak | Vault the password (Lab 03) |
| Used `win_command` for a PowerShell one-liner | Parses arguments wrong | Use `win_shell` for PowerShell features |
| Used `command` instead of `win_command` | Module not found on Windows | Always prefix with `win_` on Windows |
| Forgot `ansible_connection=winrm` | Ansible tries SSH and fails | Add to `[windows:vars]` |
| Self-signed cert expired | Sudden TLS errors a year later | Rotate; `-CertValidityDays` on bootstrap |
| Missing `include_management_tools` on `win_feature` | IIS installed but no `inetmgr` GUI | Add the flag |

---

## 🎯 Career & Interview Strategy

**RHCE / Ansible engineer**
- "We manage mixed Linux + Windows estates with one playbook codebase — Ansible's `win_*` modules give us idempotent Windows automation we can review in git the same way as our Linux code."

**SRE / Platform interview**
- "How would you onboard 1,000 Windows servers to Ansible?" → Push the `ConfigureRemotingForAnsible.ps1` bootstrap via Group Policy or MDM, generate per-host inventory from AD via the `community.windows.win_domain_*` modules, and add the new group to your standard playbook.

**DevOps / Migration**
- IIS, MSSQL, .NET deployments port well to Ansible. Demonstrate it by showing a 200-line DSC config rewritten as a 50-line Ansible role.

**Identity / Security**
- "Managing AD via `microsoft.ad.*` modules means every user/group change is in git, peer-reviewed, and reversible. We caught a malicious group membership change by reviewing a Pull Request that did not look right."

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 01 — Architecture & Inventory | Same inventory model; just different `ansible_connection` |
| Lab 02 — Collections & Migration | You needed `ansible.windows` from Galaxy |
| Lab 03 — Vault | `ansible_password` belongs in a vault file |
| Lab 07 — Task Conditions & Loops | `when:`, `failed_when:`, `loop:` work identically on Windows tasks |
| Lab 08 — Roles | Build a `webserver` role that installs IIS or Apache depending on `ansible_os_family` |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
