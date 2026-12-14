# Lab 00 | MOP-001: Lab Workstation Provisioning

**Change type:** Standard, pre-approved, low risk
**Asset:** Lenovo Legion laptop (Intel Core i7, 24 GB RAM, Windows 11)
**Outcome:** Workstation commissioned to a verified baseline; Linux server `lab-host-01` built, patched, validated and snapshotted, ready to host NetBox DCIM (Lab 6) and RAID simulation (Lab 2).

---

## Business & Operational Impact

Every later lab in this portfolio depends on this environment. Commissioning it the same way a data centre accepts new hardware (verify firmware settings, verify installation media integrity, validate the build, take a restore point before any change) removes avoidable failures before they reach production. Skipping these pre-checks is a common root cause of failed installs and extended change windows.

---

## Infrastructure & Tools Used

| Layer | Component |
|---|---|
| Physical host | Lenovo Legion, Intel Core i7 (VT-x enabled), 24 GB RAM, Windows 11 |
| Hypervisor (Type 2) | VMware Workstation Pro 26H1u1 (26.0.1) |
| Server OS | Ubuntu Server 26.04.1 LTS |
| Server VM | `lab-host-01`: 2 vCPU, 6 GB RAM, 40 GB thin-provisioned disk, NAT network |
| Storage | LVM (`ubuntu-vg` / `ubuntu-lv`), ext4 |
| Remote management | OpenSSH, Windows PowerShell SSH client |
| Network simulation | Cisco Packet Tracer (for Lab 3) |
| Integrity verification | SHA256 (`Get-FileHash`) |
| AI tooling | Claude, used as a technical mentor for planning and review |

---

## Technical Resolution Steps

### 1. Install the hypervisor from the official vendor portal
Installed VMware Workstation Pro 26H1u1 (free for personal use) from the Broadcom Support Portal only, avoiding third-party mirrors.

![VMware Workstation Pro version](screenshots/01-vmware-workstation-version.png)

### 2. Verify CPU virtualization (VT-x)
`systeminfo` did not display the firmware line because Windows Virtualization-Based Security already runs a hypervisor (which itself requires VT-x). Confirmed via Task Manager → Performance → CPU.

![Virtualization enabled](screenshots/02-virtualization-enabled.png)

### 3. Download and verify installation media
Selected Ubuntu Server **26.04.1 LTS** (5-year support window) over the 9-month interim release, to mirror production standards. Verified the ISO against Ubuntu's published SHA256SUMS before use.

```powershell
cd $HOME\Downloads
Get-FileHash .\ubuntu-26.04.1-live-server-amd64.iso -Algorithm SHA256
```

![ISO checksum verified](screenshots/03-iso-checksum-verified.png)

### 4. Install Cisco Packet Tracer
Staged for Lab 3 (VLAN and trunk troubleshooting).

![Packet Tracer version](screenshots/04-packet-tracer-version.png)

### 5. Build the server VM
Created `lab-host-01` with right-sized resources, removed unneeded virtual hardware (sound card, printer), and stored VM files on local disk (`C:\VMs`) rather than a cloud-sync folder. Installed Ubuntu Server with LVM and OpenSSH; no optional snaps (software is added only when a lab needs it).

![Storage layout at install](screenshots/05-storage-layout.png)

### 6. Post-install commissioning
Set the hostname to the naming convention, applied all pending updates, and extended the root logical volume online to use the full disk (18.5 GB → 38 GB, no reboot).

```bash
sudo hostnamectl set-hostname lab-host-01
sudo sed -i 's/<old-hostname>/lab-host-01/g' /etc/hosts
sudo apt update && sudo apt upgrade -y
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

Validated the build:

```bash
hostnamectl   # hostname, OS, virtualization platform
ip a          # ens33 UP, 192.168.171.129/24
free -h       # memory and swap
df -h         # root filesystem 38 GB
```

![Validation output](screenshots/06-validation-output.png)

### 7. Verify remote management
Connected from Windows over SSH and confirmed the server's ED25519 host key fingerprint matched the key generated at first boot (protection against man-in-the-middle).

```powershell
ssh rana_waleed1991@192.168.171.129
```

![SSH login from PowerShell](screenshots/07-ssh-login-from-powershell.png)

### 8. Take a baseline snapshot
Snapshot `baseline-clean-install` taken as a known-good restore point before any service is installed.

![Baseline snapshot](screenshots/08-baseline-snapshot.png)

---

## Key Decisions

- **Docker will run inside the Linux VM, not Docker Desktop on Windows.** Docker Desktop enables Hyper-V/WSL2, which degrades VMware performance and blocks nested virtualization. Services belong on a dedicated server, not the technician's workstation.
- **LTS over interim release** for a predictable, long support window.
- **Thin-provisioned 40 GB disk:** sized for NetBox (application, PostgreSQL, Redis) plus snapshot headroom, consuming only what is written.

---

## Thematic Takeaways

1. **Verify before you build.** Firmware settings and media integrity are checked before installation, the same discipline used for firmware updates and server reimaging in production.
2. **Design for change, not just for day one.** LVM allowed storage to be expanded on a running server with no downtime or reinstall.
3. **Restore points before every change.** A validated baseline snapshot turns a failed change into a quick rollback instead of a rebuild.
