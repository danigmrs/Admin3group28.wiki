# Lab 4 – Active Directory FSMO roles · Group 28
 
**Authors:** <br> Daniel GUIMARAES <br> Emiliens HENSKENS <br> **Written on:** 29–30/11/2026
 
**Goal:** add a second domain controller and a second domain to the forest, observe what happens when each FSMO role holder is unavailable, and transfer FSMO roles from one domain controller to another.
 
---
 
## 1. Current state of the infrastructure
 
```mermaid
flowchart LR
    FW["pfSense fwns2801<br/>VLAN 280: 10.28.0.254<br/>+ alias 10.28.1.254"]
    subgraph FOREST["Forest groupe28.lab"]
        subgraph ROOT["Domain groupe28.lab"]
            DC1["dc2801 · 10.28.0.10<br/>(VM 102, hyps2801)<br/>Schema, Domain Naming, Infrastructure"]
            DC2["dc2802 · 10.28.1.10<br/>(VM 103, hyps2802)<br/>PDC, RID"]
        end
        subgraph CHILD["Child domain sub.groupe28.lab"]
            DC3["dc2803 · 10.28.0.11<br/>(VM 104, hyps2801)<br/>PDC, RID, Infrastructure"]
        end
    end
    FW --- DC1
    FW --- DC2
    FW --- DC3
```
*Figure 1 – Logical diagram of the Active Directory part of the infrastructure after Lab 4.*
 
### 1.1 Addressing and virtual machines
 
| Subnet | VLAN | Gateway | Machines |
|---|---|---|---|
| SERVERS 10.28.0.0/24 | 280 | 10.28.0.254 | dc2801 (10.28.0.10), dc2803 (10.28.0.11), Debian (10.28.0.50) |
| CLIENTS 10.28.1.0/24 | 280 | 10.28.1.254 (IP alias) | dc2802 (10.28.1.10) |
 
| VM | Node | Role | DNS servers (client side) |
|---|---|---|---|
| 102 dc2801 | hyps2801 | DC of `groupe28.lab`, Global Catalog, DNS | 10.28.1.10, 127.0.0.1 |
| 103 dc2802 *(former client cli2801)* | hyps2802 | DC of `groupe28.lab`, Global Catalog, DNS | 10.28.0.10, 127.0.0.1 |
| 104 dc2803 *(new)* | hyps2801 | DC of `sub.groupe28.lab`, Global Catalog, DNS | 10.28.1.10, 10.28.0.10 |
 
All three VMs use Windows Server 2025 Eval (Desktop Experience), q35, UEFI, TPM 2.0, 2 vCPU, 4 GB RAM, a 50 GB disk on `san-28` and a VirtIO NIC on bridge `vmnets` with tag 280. The noVNC clipboard is enabled (*Hardware → Display → Clipboard: VNC*).
 
### 1.2 Active Directory
 
| Element | Value |
|---|---|
| Forest | `groupe28.lab` |
| Domains | `groupe28.lab` (NetBIOS `GROUPE28`) and its child `sub.groupe28.lab` (NetBIOS `SUB`) |
| Domain controllers | dc2801, dc2802 (`groupe28.lab`), dc2803 (`sub.groupe28.lab`). All are Global Catalogs |
| Trust | Automatic two-way transitive parent–child trust |
| Test objects | `rid1`…`rid10` (OU-Users), domain local group `G28-DL-Test` (OU-Groups) containing `crossuser-moved` from `sub.groupe28.lab` (OU-Moved) |
 
### 1.3 FSMO roles (final state)
 
| Role | Scope | Holder |
|---|---|---|
| Schema Master | Forest | dc2801.groupe28.lab |
| Domain Naming Master | Forest | dc2801.groupe28.lab |
| PDC Emulator | `groupe28.lab` | **dc2802**.groupe28.lab *(transferred)* |
| RID Master | `groupe28.lab` | **dc2802**.groupe28.lab *(transferred)* |
| Infrastructure Master | `groupe28.lab` | dc2801.groupe28.lab |
| PDC, RID, Infrastructure | `sub.groupe28.lab` | dc2803.sub.groupe28.lab |
 
---
 
## 2. Procedure – Add a second domain controller (dc2802)
 
The client workstation `cli2801` was reused, as allowed by the assignment.
 
On cli2801, logged on as a domain administrator, in an elevated PowerShell:
```powershell
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.28.0.10,127.0.0.1
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Rename-Computer -NewName dc2802 -Restart
```
Renaming is done **before** the promotion, because renaming a DC is much more complex.
 
```powershell
Install-ADDSDomainController -DomainName groupe28.lab -InstallDns -Credential (Get-Credential GROUPE28\administrator)
```
- **Why `-Credential`?** Without it, the promotion fails with *"Verification of user credential permissions failed"*, for example when the session uses the local Administrator account.
- **DSRM password:** the promotion checks it against the domain password policy (12 characters minimum since Lab 3). A shorter password is refused with *"does not meet the minimum password length requirement"*. The DSRM password is stored offline.
- The DNS delegation warning is normal: there is no parent DNS zone above `.lab`.
**Verification** (after the automatic restart, logged on as `GROUPE28\administrator`; a DC has no local accounts):
```powershell
Get-ADDomainController -Filter * | Select Name, IPv4Address, IsGlobalCatalog
repadmin /replsummary
Get-SmbShare        # NETLOGON and SYSVOL must be present
```
![dc2802 verification](images/fig02-dc2802-ok.png)
*Figure 2 – Two DCs, both Global Catalogs, 0 replication failures, NETLOGON and SYSVOL shared.*
 
---
 
## 3. Procedure – Add a child domain (dc2803)
 
1. Create VM 104 like the other DCs. **All disks must be on `san-28`.** The `isos` storage only has ~9 GB free. A 50 GB disk created there fills it during the Windows installation and Proxmox pauses the VM with the status **io-error**.
2. Install Windows Server 2025 (*Load driver* → `vioscsi\2k25\amd64`), then `virtio-win-guest-tools.exe`.
3. Network and role (the machine is **not** joined to the domain):
```powershell
Rename-Computer -NewName dc2803
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.28.0.11 -PrefixLength 24 -DefaultGateway 10.28.0.254
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.28.1.10,10.28.0.10
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Restart-Computer
```
4. Promotion. The account must use the **FQDN** of the parent domain (`groupe28.lab\administrator`), because a workgroup machine cannot resolve the NetBIOS name `GROUPE28`:
```powershell
Install-ADDSDomain -NewDomainName sub -ParentDomainName groupe28.lab -DomainType ChildDomain -InstallDns -CreateDnsDelegation -Credential (Get-Credential groupe28.lab\administrator)
```
5. After the restart, log on as `SUB\Administrator` (the former local administrator password).
![FSMO of the child domain](images/fig03-child-domain-fsmo.png)
*Figure 3 – `netdom query fsmo` on dc2803: the child domain has its own domain-wide roles, while the forest-wide roles stay on dc2801.*
 
---
 
## 4. Observations – FSMO role holder unavailable
 
**Method:** before each test, `netdom query fsmo` showed that **dc2801** held all five roles of `groupe28.lab`. dc2801 was shut down cleanly from Proxmox (*Shutdown*), and the shutdown was checked in the VM *Task History*. The tests were then run from dc2802 or dc2803. dc2801 was started again after each test, and replication was checked with `repadmin /replsummary`.
 
![FSMO before the tests](images/fig04-fsmo-before.png)
*Figure 4 – Initial state: dc2801 holds the five roles.*
 
### 4.1 Schema Master
 
**Actions:** on dc2802, ADSI Edit → *Connect to → Schema* → on `CN=Schema,CN=Configuration,DC=groupe28,DC=lab`: *New → Object → attributeSchema* with `cn = g28TestAttr`, `attributeID = 1.2.840.113556.1.8000.2554.28.1` (Microsoft test OID branch), `attributeSyntax = 2.5.5.12`, `oMSyntax = 64` (Unicode string), `isSingleValued = TRUE`.
 
**Observation:** `dcdiag /test:fsmocheck` fails (*"The server holding the PDC role is down"*). It stops at the first unreachable role, and here dc2801 holds all of them. The creation of the attribute fails with **0x202b – "A referral was returned from the server"**. The referral points to `f3539520-…._msdcs.groupe28.lab`, which is the DSA GUID of DC2801.
 
![Schema error](images/fig05-schema-error.png)
*Figure 5 – dc2802 refers the schema write to the unreachable Schema Master.*
 
**Why?** The schema is replicated to every DC, but only **one DC in the forest** may modify it. The other DCs redirect writes to it. While the Schema Master is down, the schema cannot be extended (Exchange installation, functional level upgrade…). Authentication, account management and GPOs keep working.
 
### 4.2 Domain Naming Master
 
**Actions:**
1. On dc2802, *Active Directory Domains and Trusts → Operations Master*.
2. `Add-DnsServerDirectoryPartition -Name "test.groupe28.lab"`
> Note: the child domain `sub.groupe28.lab` was created while the Domain Naming Master was **online**, so the creation succeeded. To demonstrate the failure without a fourth VM, we used another operation that depends on the same role: the creation of an application directory partition.
 
**Observation:** the console states *"The current operations master is offline. The role cannot be transferred."* and the *Change* button is greyed out. The partition creation fails with **WIN32 9906** (`DNS_ERROR_DP_FSMO_ERROR`, confirmed with `certutil -error 9906`).
 
![Domain Naming Master offline](images/fig06-dnm-offline.png)
![Partition error](images/fig07-dnm-partition-error.png)
*Figures 6 and 7 – Role holder offline; creating a directory partition fails.*
 
**Why?** Adding or removing a domain or a directory partition modifies the *Partitions* container of the forest configuration. Only one DC may do it, which guarantees that every name is unique. Without it, no domain can be added to or removed from the forest.
 
### 4.3 RID Master
 
**Actions:** `dcdiag /test:ridmanager /v` on dc2802 (before), then creation of 10 users (`rid1`…`rid10`) on dc2802 with dc2801 off:
```powershell
1..10 | ForEach-Object { New-ADUser -Name "rid$_" -Path "OU=OU-Users,DC=groupe28,DC=lab" -AccountPassword (ConvertTo-SecureString "<password>" -AsPlainText -Force) -Enabled $true }
Get-ADUser -Filter 'Name -like "rid*"' | Select Name, SID
```
 
**Observation:** before the test, dc2802 had the pool **1600–2099** (500 RIDs), with `rIDNextRID = 1600`. The **10 users were created without error**, with SIDs ending in **1601 to 1610**. Afterwards, `dcdiag /test:ridmanager` **fails**, because the RID Master can no longer be contacted.
 
![RID before](images/fig08-rid-before.png)
![RID users](images/fig09-rid-users.png)
![RID after](images/fig10-rid-after.png)
*Figures 8 to 10 – RID pool of dc2802, users created during the outage, failed diagnostic.*
 
**Why?** A SID is made of the domain SID plus a RID. Each DC receives a **block of 500 RIDs** in advance from the RID Master and can create objects alone until the block is used up. The outage is therefore **not visible immediately**. Once a DC has exhausted its pool, the creation of users, groups and computers fails on that DC.
 
### 4.4 PDC Emulator
 
**Actions (dc2801 off, on dc2802):**
```powershell
Set-ADAccountPassword rid1 -Reset -NewPassword (ConvertTo-SecureString "<password>" -AsPlainText -Force)
repadmin /showobjmeta DC2802 "CN=rid1,OU=OU-Users,DC=groupe28,DC=lab" | findstr /i "pwd"
w32tm /query /source
```
We then opened the Group Policy Management console. After dc2801 was started again:
```powershell
repadmin /syncall DC2802 /Aed
repadmin /syncall DC2801 /Aed
repadmin /showobjmeta DC2801 "CN=rid1,OU=OU-Users,DC=groupe28,DC=lab" | findstr /i "pwd"
```
 
**Observations:**
- The password change **succeeds** on dc2802 (`unicodePwd` version 3, originating USN 12670, 03:55:07, originating DC: DC2802).
- **GPMC** cannot contact *"the domain controller with the Operations Master token for the PDC emulator"* and asks to choose another DC.
- **Time:** dc2802 still syncs with `be.pool.ntp.org`, because GPO-NTP (Lab 3) is linked to the *Domain Controllers* OU and therefore applies to every DC.
- After dc2801 came back, the change was replicated: on DC2801 we find the same version 3, the same originating USN and DC2802 as originating DC.
![Password change](images/fig11-pdc-password.png)
![GPMC](images/fig12-pdc-gpmc.png)
![Replication](images/fig13-pdc-replicated.png)
*Figures 11 to 13 – Password change without PDC, GPMC warning, propagation after the outage.*
 
**Why?** Password changes are forwarded in priority to the PDC Emulator. When an authentication fails, the other DCs check the password again against the PDC before refusing it. Without PDC, a user who has just changed his password can be refused by a DC that has not received the replication yet. Account lockouts are no longer centralised, GPO editing loses its reference DC, and the domain loses its time source: beyond 5 minutes of clock skew, Kerberos refuses authentication.
*Improvement:* GPO-NTP should target only the PDC Emulator (for example with a WMI filter), so that the time hierarchy follows the role.
 
### 4.5 Infrastructure Master
 
Moving an object **between two domains** is not possible with the native tools (ADUC): it requires a migration tool such as ADMT. The test therefore covered what the Infrastructure Master actually manages, which is **references to objects of another domain**.
 
**Actions:**
1. dc2801 on: user `crossuser` created in `sub.groupe28.lab`, and domain local group `G28-DL-Test` created in `groupe28.lab` with `crossuser` as member. Domain local is the only scope that accepts members from another domain.
2. dc2801 (Infrastructure Master of `groupe28.lab`) off.
3. On dc2803: `crossuser` moved to `OU-Moved` and renamed `crossuser-moved`.
4. On dc2802: replication of the `sub` partition, then check of the `member` attribute:
```powershell
repadmin /replicate DC2802 dc2803.sub.groupe28.lab "DC=sub,DC=groupe28,DC=lab" /readonly
Get-ADGroup G28-DL-Test -Properties member | Select -ExpandProperty member
```
   Then in ADSI Edit (*Default naming context* on dc2802 → `OU=OU-Groups` → `CN=G28-DL-Test` → *member*).
 
**Observation:** after replication, the `member` attribute shows the new DN `CN=crossuser-moved,OU=OU-Moved,DC=sub,DC=groupe28,DC=lab`, **without the Infrastructure Master**. ADSI Edit first showed the old DN because the console had been opened before the change. After a refresh (F5), it shows the new value.
 
![ADSI Edit](images/fig14-im-adsiedit.png)
*Figure 14 – The cross-domain reference is up to date while the Infrastructure Master is down.*
 
**Why?** The Infrastructure Master updates the *phantoms*: the references a DC keeps to objects of another domain that it does not store. Here **every DC is a Global Catalog**, so dc2802 stores a copy of every object of the forest and updates the reference itself. The Infrastructure Master has no work to do. Its outage only matters when some DCs are **not** Global Catalogs. References to moved or renamed objects then stay outdated (wrong names in group memberships) until it comes back.
 
### 4.6 Summary
 
| Role | Effect of the outage in our tests | Visible immediately? |
|---|---|---|
| Schema Master | Schema cannot be extended (0x202b) | Only when extending the schema |
| Domain Naming Master | Domains and partitions cannot be added or removed (9906) | Only for these operations |
| RID Master | Users are still created thanks to the local pool, but `dcdiag` fails | No, only once the pool is exhausted |
| PDC Emulator | Password change works locally, GPMC loses its reference DC | Partly |
| Infrastructure Master | No effect (all DCs are Global Catalogs) | No |
 
---
 
## 5. Failover – role transfer to dc2802
 
The **RID Master** and the **PDC Emulator** of `groupe28.lab` were transferred from dc2801 to dc2802, with both DCs online:
- RID Master with the graphical console: ADUC on dc2802 → right-click `groupe28.lab` → *Operations Masters* → *RID* tab → *Change* → *Yes*;
- PDC Emulator with PowerShell: `Move-ADDirectoryServerOperationMasterRole -Identity DC2802 -OperationMasterRole PDCEmulator`.
![Transfer RID](images/fig15-transfer-rid.png)
![netdom after](images/fig16-fsmo-after.png)
*Figures 15 and 16 – RID transfer in ADUC, and `netdom query fsmo` after the transfer.*
 
---
 
## 6. Procedure – Transfer FSMO roles from one domain controller to another
 
### 6.1 Prerequisites
- Domain-wide roles (PDC, RID, Infrastructure) can only move to a DC of the **same domain**. Forest-wide roles (Schema, Domain Naming) can move to any DC of the forest.
- Rights: *Domain Admins* for domain-wide roles, *Enterprise Admins* for Domain Naming, *Schema Admins* for Schema.
- Both DCs must be healthy and replicating:
```powershell
dcdiag /q
repadmin /replsummary      # 0 failures
netdom query fsmo          # current holders
```
 
### 6.2 Transfer (both DCs online)
 
**Graphical consoles**, opened **on the target DC**, or connected to it:
 
| Role | Console | Path |
|---|---|---|
| RID, PDC, Infrastructure | Active Directory Users and Computers | right-click the domain → *Operations Masters* → tab → *Change* |
| Domain Naming | Active Directory Domains and Trusts | right-click the root → *Operations Master* → *Change* |
| Schema | Active Directory Schema (`regsvr32 schmmgmt.dll` first, then add the snap-in in `mmc`) | right-click → *Operations Master* → *Change* |
 
**PowerShell** (one or several roles at once):
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity <TargetDC> -OperationMasterRole PDCEmulator, RIDMaster, InfrastructureMaster, SchemaMaster, DomainNamingMaster
```
 
**ntdsutil:**
```
ntdsutil
roles
connections
connect to server <TargetDC>
q
transfer pdc
transfer rid master
transfer infrastructure master
transfer naming master
transfer schema master
q
q
```
 
### 6.3 Verification and follow-up
1. `netdom query fsmo` shows the new holder; `repadmin /replsummary` shows 0 failures.
2. **After moving the PDC Emulator**, configure the new PDC as the time source, and the old one as a normal domain member:
```powershell
# new PDC
w32tm /config /manualpeerlist:"be.pool.ntp.org" /syncfromflags:manual /reliable:yes /update
# old PDC
w32tm /config /syncfromflags:domhier /reliable:no /update
```
3. Update the documentation (FSMO table of section 1.3).
### 6.4 Seizure (only if the holder is permanently lost)
If the holder will **never** come back (hardware failure, no backup), the role is **seized**:
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity <TargetDC> -OperationMasterRole <Role> -Force
```
or `seize <role>` in ntdsutil. The old DC must **never** be reconnected to the network. It is reinstalled, and its metadata is removed (*AD Users and Computers → Domain Controllers → Delete*, or `ntdsutil metadata cleanup`). Otherwise, two DCs would hold the same role, which corrupts the directory (duplicate RIDs, conflicting schema changes).
 
---
 
## 7. Troubleshooting
 
| Problem | Cause | Solution |
|---|---|---|
| *Verification of user credential permissions failed* | No domain account given to the promotion | Add `-Credential (Get-Credential GROUPE28\administrator)` |
| *You must supply a DNS resolvable domain name* | Workgroup machine, NetBIOS name `GROUPE28` unknown | Use `groupe28.lab\administrator` |
| DSRM password refused | Shorter than the domain policy minimum | Longer password |
| `repadmin` error 1908 on the Schema partition only | Replication attempted during the restart after promotion, never retried | `repadmin /replicate DC2802 DC2801 "CN=Schema,CN=Configuration,DC=groupe28,DC=lab"` |
| Errors 1722 / 8524 after restarting a DC | DCs not yet registered or found in DNS | Each DC points first to its partner, then to itself; `ipconfig /registerdns`, `Restart-Service netlogon`, `repadmin /syncall <DC> /Aed` |
| VM status **io-error** during installation | Disk created on the `isos` storage, which became full | Delete the disk, recreate it on `san-28`, add `scsi0` to the boot order |
| `\`, `@` or `[` cannot be typed in the noVNC console | AltGr not passed through | On-screen keyboard (`osk`), or noVNC clipboard (*Display → Clipboard: VNC* + SPICE agent from virtio-win-guest-tools, then cold start) |
 
---
 
## 8. Questions
 
**1. What are the impacts of each FSMO role crashing?**
 
- **Schema Master** (forest): the schema can no longer be modified. Schema extensions (Exchange, new Windows Server versions, functional level upgrades) are impossible. Day-to-day use is not affected.
- **Domain Naming Master** (forest): domains and application partitions can no longer be added, removed or renamed. Day-to-day use is not affected.
- **RID Master** (domain): DCs can no longer obtain new RID pools. Object creation keeps working until a DC has used its 500 RIDs, then the creation of users, groups and computers fails on that DC.
- **PDC Emulator** (domain): this has the most visible impact.
  - Recent password changes may be refused on other DCs.
  - Account lockout is no longer centralised.
  - GPO editing loses its reference DC.
  - The domain time source disappears: clocks drift and Kerberos fails beyond 5 minutes.
  - Legacy clients and some applications that require the PDC fail.
- **Infrastructure Master** (domain): references to objects of other domains are no longer updated (wrong names in group memberships). There is no impact when every DC is a Global Catalog, or in a single-domain forest.
**2. What strategies could you put in place to minimize these impacts in an organization?**
 
- **Redundancy:** at least two DCs per domain, all Global Catalogs, on different hosts or sites, so that a role can be moved quickly to a healthy DC.
- **Role placement:**
  - keep both forest roles together on a well-protected DC of the root domain;
  - put the PDC Emulator on the most reliable and best-connected DC;
  - keep PDC and RID together.
- **Monitoring:** check the DCs regularly (`dcdiag`, `repadmin /replsummary`, event logs, or a monitoring tool), to detect a failed role holder before its absence is felt.
- **Backups:** regular System State backups of the DCs. On Proxmox, keep the VM Generation ID (`vmgenid`) to avoid USN rollback if a DC snapshot is restored.
- **Documented procedures:** documented and tested transfer and seizure procedures (section 6), and the DSRM passwords stored securely offline.
- **Time configuration:** an NTP configuration that follows the PDC role (WMI-filtered GPO), so that moving the role does not break time synchronisation.
 