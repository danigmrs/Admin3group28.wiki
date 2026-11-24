# Lab 3 – Active Directory · Group 28
 
**Authors:** <br> Daniel GUIMARAES <br> Emiliens HENSKENS <br> **Written on:** 23–24/11/2026
 
**Goal:** add an Active Directory domain to the infrastructure (pfSense + Proxmox cluster `cluster-28` + SAN). The domain has a domain controller and a client workstation in two separate subnets, and uses GPOs for NTP, passwords and RDP.
 
---
 
## 1. Current state of the infrastructure
 
```mermaid
flowchart LR
    FW["pfSense fwns2801<br/>OPT2 VLAN 280: 10.28.0.254<br/>+ alias 10.28.1.254"]
    subgraph V280["stuVmNet – VLAN 280"]
        DC["dc2801 · 10.28.0.10<br/>(hyps2801)"]
        PC["cli2801 · 10.28.1.10<br/>(hyps2802)"]
    end
    FW --- DC
    FW --- PC
    FW --- MGM["stuMgm 172.31.80.0/24<br/>hyps2801 .28 · hyps2802 .128"]
```
*Figure 1 – Logical diagram (only the Lab 3 elements are detailed).*
 
| Subnet | VLAN | Gateway | Machines |
|---|---|---|---|
| SERVERS 10.28.0.0/24 | 280 | 10.28.0.254 | dc2801 (10.28.0.10), Debian (10.28.0.50) |
| CLIENTS 10.28.1.0/24 | 280 | 10.28.1.254 (IP alias) | cli2801 (10.28.1.10) |
 
| VM | Node | OS | Hardware | DNS |
|---|---|---|---|---|
| 102 dc2801 | hyps2801 | Windows Server 2025 Eval (Desktop Experience) | q35, UEFI, TPM 2.0, 2 vCPU, 4 GB, 50 GB disk on `san-28`, VirtIO NIC tag 280 | 127.0.0.1 |
| 103 cli2801 | hyps2802 | same | same | 10.28.0.10 |
 
**Storage:** VM disks are on `san-28` (LVM over iSCSI, shared). ISO images are on `isos` (an ext4 directory on `/dev/vdb`). Each node has its own `isos` directory, which is **not shared**.
 
**Active Directory:**
 
- the domain is `groupe28.lab` (NetBIOS name `GROUPE28`) on the DC `dc2801`, which holds all 5 FSMO roles;
- installed roles: AD DS, DNS (forwarder → 10.28.0.254), DHCP (authorized in AD, no scope configured), File Server;
- OUs: `OU-Users` (user `dguimaraes`), `OU-Groups` (group `students`, global, security), `OU-Computers` (CLI2801).
| GPO | Linked to | Effect |
|---|---|---|
| Default Domain Policy | domain | Passwords: complexity, 12 characters minimum, 90-day maximum age, history of 5 |
| GPO-NTP | Domain Controllers | The DC syncs with `be.pool.ntp.org` and provides time to the domain |
| GPO-RDP-Students | OU-Computers | Enables RDP, opens the firewall, adds `students` to *Remote Desktop Users* |
 
---
 
## 2. Procedures
 
### 2.1 Proxmox storage
 
1. Move any disks still on ZFS: *VM → Hardware → Disk → Move storage* → `san-28`, with *Delete source* checked.
2. *Datacenter → Storage*: remove the ZFS storage. Then *node → Disks → ZFS → More → Destroy*, with *Cleanup disks* checked.
3. On **each** node: *Disks → Directory → Create* (`/dev/vdb`, ext4, name `isos`, *Add Storage* **unchecked**).
4. Once only: *Datacenter → Storage → Add → Directory* (ID `isos`, path `/mnt/pve/isos`, content *ISO image* + *Disk image*, all nodes).
5. On each node: *isos → ISO Images → Download from URL* → the Windows Server 2025 ISO and `virtio-win.iso`.
> **Why?** A ZFS pool cannot store ISO images. We uncheck *Add Storage* so that we can declare a single `isos` storage that covers both nodes.
 
### 2.2 Second subnet
 
We first tried a **VLAN 281** in pfSense, but it did not work. With tag 281, the client never appeared in pfSense's ARP table. With tag 280, it reached its gateway. This shows that the EPHEC *stuVmNet* network only carries VLAN 280 for our group.
 
**Chosen solution:** *pfSense → Firewall → Virtual IPs → Add*, with type *IP Alias*, interface *OPT2* and address `10.28.1.254/24`. pfSense becomes the gateway of both subnets and routes traffic between them. The existing *pass any* rule on OPT2 is enough.
 
> **Limitation:** the two subnets are only separated at layer 3. In production, each subnet would have its own VLAN.
 
### 2.3 Windows VMs
 
1. *Create VM* with the settings from the table in section 1. Check *Add additional drive for VirtIO drivers*.
2. Start the VM and press a key at the *Press any key* message. Choose *Desktop Experience*.
3. If no disk appears, it is because Windows has no VirtIO driver: *Load driver* → `D:\vioscsi\2k25\amd64`.
4. After installation, run `virtio-win-guest-tools.exe` to install the network driver and the QEMU agent.
### 2.4 Domain controller
 
```powershell
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.28.0.10 -PrefixLength 24 -DefaultGateway 10.28.0.254
Rename-Computer -NewName dc2801 -Restart        # fixed name and IP BEFORE promotion
Install-WindowsFeature AD-Domain-Services,DNS,DHCP,FS-FileServer -IncludeManagementTools
Install-ADDSForest -DomainName groupe28.lab -DomainNetbiosName GROUPE28 -InstallDns
# after the reboot:
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 127.0.0.1
Add-DnsServerForwarder -IPAddress 10.28.0.254   # resolves Internet names
dcdiag ; dcdiag /test:DNS                       # every test must show "passed"
```
 
DHCP: *Server Manager → flag → Complete DHCP configuration*. This authorizes the DHCP server in AD.
 
![Figure 2](images/fig02-dcdiag.png)
*Figure 2 – `dcdiag /test:DNS`: the DC and the domain pass the tests.*
 
### 2.5 Directory (ADUC)
 
*Tools → Active Directory Users and Computers*:
 
1. Create the OUs `OU-Users`, `OU-Groups` and `OU-Computers`.
2. Create the user in `OU-Users`, and the `students` group (Global, Security) in `OU-Groups`.
3. Add the user to the group: right-click → *Add to a group*.
> The names `users` and `Computers` are rejected (*name already in use*), because default containers with these names already exist at the root of the domain. These containers are not real OUs, so GPOs cannot be linked to them.
 
![Figure 3](images/fig03-aduc.png)
*Figure 3 – The OUs and the members of the `students` group.*
 
### 2.6 Client workstation
 
```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.28.1.10 -PrefixLength 24 -DefaultGateway 10.28.1.254
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.28.0.10   # the DNS server MUST be the DC
nslookup groupe28.lab                                    # must return 10.28.0.10
Add-Computer -DomainName groupe28.lab -Credential administrator@groupe28.lab -Restart
Rename-Computer -NewName cli2801 -DomainCredential administrator@groupe28.lab -Restart
```
 
Then, in ADUC, move **CLI2801** from the `Computers` container to `OU-Computers`. Otherwise, its GPO does not apply. Finally, log in as `dguimaraes` and check with `whoami`.
 
### 2.7 GPOs (*Tools → Group Policy Management*)
 
- **Passwords**: *Default Domain Policy → Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy*. These settings only apply to domain accounts if they are in a GPO linked to the domain.
- **NTP**: a GPO on *Domain Controllers* → *Admin Templates → System → Windows Time Service → Time Providers*. Set *Configure Windows NTP Client* (`be.pool.ntp.org,0x9`, type NTP), and enable *Enable Windows NTP Client* and *Enable Windows NTP Server*. Check with `w32tm /query /source`. The DC is the **PDC Emulator**, so it is the time reference for the domain.
- **RDP**: a GPO on *OU-Computers* with three settings:
  1. *Remote Desktop Session Host → Connections → Allow users to connect remotely* = Enabled;
  2. firewall: the predefined *Remote Desktop* rule;
  3. *Preferences → Local Users and Groups*: add `students` to the *Remote Desktop Users (built-in)* group.
**Check:** on the client, run `gpupdate /force` then `gpresult /r /scope computer`. From the DC, run `mstsc` → `cli2801.groupe28.lab` with the student account: the connection works.
 
![Figure 4](images/fig04-rdp.png)
*Figure 4 – Successful RDP connection with a member of `students`.*
 
---
 
## 3. Troubleshooting
 
| Problem | Solution |
|---|---|
| Empty ISO list | The `isos` storage is local to each node: download the ISOs on this node |
| UEFI menu *Select boot device* | Choose DVD-ROM QM00003, then press Enter several times |
| No disk or no network in Windows | Load the `vioscsi` driver, then run `virtio-win-guest-tools.exe` |
| Domain join: *directory service is busy* | Join the domain, reboot, then rename separately |
| Domain join fails (Kerberos) | Client/DC clock difference > 5 min: fix it with `Set-Date` |
| `ping` to the DC fails | The Windows firewall blocks ICMP: test with `nslookup` instead |
| Cannot type `\` or `@` in noVNC | Use the UPN format, or Ctrl+Alt+é (`@`) |
| Cannot restart the client | The session belongs to a non-admin user: restart from Proxmox |
 
---
 
## 4. Questions
 
**1. FSMO** (*Flexible Single Master Operations*, also called "operations masters"): AD is multi-master, but some operations must stay unique, so they are assigned to a single DC. There are five roles:
 
- forest-wide: **Schema Master** and **Domain Naming Master**;
- per domain: **RID Master** (gives out RID pools used to build SIDs), **PDC Emulator** (passwords, GPOs, time) and **Infrastructure Master** (references to objects in other domains).
You can list them with `netdom query fsmo`.
 
**2. GPO** (*Group Policy Object*): a set of settings (security, software, scripts…) linked to a site, the domain or an OU. They apply automatically to the computers and users it contains. GPOs are applied in this order: Local → Site → Domain → OU. They allow central, consistent configuration of all machines.
 
**3. Groups:** a **security** group can be given permissions; a **distribution** group is only used for e-mail lists. The possible scopes are:
 
- **Domain Local**: members from the whole forest, permissions only in its own domain;
- **Global**: members from its own domain, permissions anywhere in the forest;
- **Universal**: members and permissions anywhere in the forest, but it is replicated to the Global Catalog.
Best practice (AGDLP): user accounts go into Global groups, Global groups go into Domain Local groups, and Domain Local groups receive the Permissions.
 