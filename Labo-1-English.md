# Lab 1 — Proxmox and pfSense installation and configuration

**Authors:** Daniel Guimaraes, Emilien Henskens  
**Group:** 28 

Oct 9, 2026

## Introduction

This document describes the virtual infrastructure of group 28 as it stands after the first lab, together with the procedures needed to rebuild it and to operate it.

The infrastructure runs on three virtual machines hosted by the school's shared hypervisor: a pfSense firewall acting as a router, and two Proxmox hypervisors. Lab 1 covers the firewall, the first hypervisor and a test virtual machine with full internet access.

Every value derives from the group number (GID = 28).

## Current state of the infrastructure

<img width="1520" height="1112" alt="image" src="https://github.com/user-attachments/assets/b86e3a0f-4a20-4987-a5c2-a569aef92b98" />

### Layer 2 zones

Five layer 2 zones connect the equipment, three of which are used in this lab. They are shared across every group of the year, which is what makes the VLAN segmentation described below necessary.

| Zone | Role |
| --- | --- |
| stuWan | internet connectivity |
| stuMgm | management of the firewall and the hypervisors |
| stuVmNet | virtual machine network |

### Addressing plan

| Item | Address | Formula |
| --- | --- | --- |
| pfSense — WAN | `172.31.90.28/24` | 172.31.90.GID |
| WAN gateway and DNS | `172.31.90.254` | fixed |
| pfSense — MGM | `172.31.80.228/24` | 172.31.80.2GID |
| pfSense — VMNet | no address | physical port of the VLAN |
| pfSense — OPT2 (VLAN 280) | `10.28.0.254/24` | 10.GID.0.254 |
| VM DHCP range | `10.28.0.50` → `10.28.0.100` | — |
| Hypervisor hyps2801 | `172.31.80.28/24` | 172.31.80.GID |
| Management gateway and DNS | `172.31.80.254` | fixed |
| VLAN ID | `280` | GID followed by a zero |

### Equipment in place

| Name | Role | Access |
| --- | --- | --- |
| `fwns2801` | pfSense firewall and router | `https://172.31.80.228` |
| `hyps2801` | Proxmox VE hypervisor | `https://172.31.80.28:8006` |
| `hyps2802` | second hypervisor, not yet installed | — |
| `Labo1` | Debian test VM | Proxmox console |

### Access to the infrastructure

The `172.31.80.0/24` and `172.31.90.0/24` subnets are only reachable from the jump server, which is accessed over RDP at `193.190.65.82:33896` from an EPHEC machine or through the VDI.

The shared hypervisor at `https://hyp-01.lab.ephec-ti.be` remains reachable from any machine with the `stu28` account. It provides console access to the three virtual machines, which serves as a fallback whenever the network configuration is unusable.

## Procedure 1 — pfSense firewall

### Preparation

From `https://hyp-01.lab.ephec-ti.be`, open the `fwns2801` virtual machine and write down the MAC addresses of its three network cards, listed in the Hardware tab. In the pfSense console the interfaces appear as `vtnet0`, `vtnet1` and `vtnet2` with no indication of the bridge they belong to, so the MAC address is the only reliable way to tell them apart.

| Card | Bridge | Becomes |
| --- | --- | --- |
| net0 | stuWan | WAN |
| net1 | stuMgm | LAN, renamed MGM |
| net2 | stuVmNet | OPT1, renamed VMNet |

### Installation

Start the virtual machine and run the installer from the Console tab. On the *WAN Network Mode Setup* screen the default mode is DHCP and the addressing fields are hidden, so the mode must first be switched to static with the `M` key, then filled in:

- IP address: `172.31.90.28/24`
- Default gateway: `172.31.90.254`
- DNS server: `172.31.90.254`
- Use local resolver: `false`

No LAN interface is needed at this stage, so `none` is selected. The installation then completes and the machine reboots.

### Interface assignment

Option `1` of the console menu assigns the interfaces. Answer `n` to the VLAN question, since the VLAN is created from the web interface later, then name each interface explicitly. Simply pressing Enter at the LAN prompt means "no further interface" rather than "default value".

```
WAN  -> vtnet0
LAN  -> vtnet1
OPT1 -> vtnet2
```

Option `2` then addresses the LAN interface: `172.31.80.228`, prefix `24`, no gateway, no IPv6 and no DHCP server. Option `14` enables SSH, which is useful for testing.

### Web interface configuration

The GUI becomes reachable from the jump server at `https://172.31.80.228`, with the default credentials `admin` / `pfsense`. The certificate is self-signed, so the browser warning is expected.

The setup wizard asks for the host name, the DNS server `172.31.90.254` and a new administrator password. On the WAN screen, *Block RFC1918 Private Networks* and *Block bogon networks* must be unchecked: all traffic in this infrastructure uses private addressing and would otherwise be dropped.

The interface pfSense calls LAN is in fact the management network. To remove the ambiguity it is renamed MGM, and OPT1 becomes VMNet.

### VLAN segmentation

Because the `stuVmNet` zone is shared by every group, the virtual machines must be isolated in a dedicated VLAN. The identifier for group 28 is **280**.

1. **Interfaces → Assignments → VLANs**: create a VLAN with tag `280` on the parent interface `vtnet2`.
2. **Interfaces → Assignments**: add that VLAN as a new interface, which becomes OPT2.
3. **Interfaces → OPT2**: enable the interface, set it to *Static IPv4* with the address `10.28.0.254/24` and no upstream gateway. This address will be the gateway of the future virtual machines.
4. **Firewall → Rules → OPT2**: add an *allow any/any* rule. Without it pfSense blocks everything entering this interface and the virtual machines would not reach the internet.
5. **Services → DHCP Server → OPT2**: enable the service and set the range `10.28.0.50` → `10.28.0.100`.

The VMNet interface stays enabled but keeps no address: it only carries the VLAN sub-interface placed on top of it. Giving it an address would put it on the untagged segment shared with the other groups.

### Validation

Under **Diagnostics → Ping**, using WAN as the source, both `8.8.8.8` and `www.google.com` must answer. A failure on the IP address points to a default gateway problem, while a failure limited to the domain name points to DNS.

## Procedure 2 — Proxmox hypervisor

### Installation

The `hyps2801` virtual machine has four network cards; note beforehand the MAC addresses of the ones connected to `stuMgm` and `stuVmNet`.

Choose the graphical installation. The target disk is the **8 GB** one: the two 17 GB disks must be left untouched for the ZFS volume. The network settings apply to the management interface:

| Field | Value |
| --- | --- |
| Management interface | the one whose MAC matches stuMgm |
| FQDN | `hyps2801.lab.ephec-ti.be` |
| IP address | `172.31.80.28/24` |
| Gateway | `172.31.80.254` |
| DNS | `172.31.80.254` |

The low disk space warning can be ignored. The GUI is then reachable from the jump server at `https://172.31.80.28:8006`, with the `root` account and the Linux PAM realm.

### Bridge for the VM network

A Linux bridge is a virtual switch: attaching a virtual machine's interface to it is equivalent to plugging a cable into a switch. This one also extends connectivity beyond the hypervisor by including the physical port connected to `stuVmNet`.

**System → Network → Create → Linux Bridge**:

| Field | Value |
| --- | --- |
| Name | `vmnets` |
| IPv4/CIDR | empty |
| VLAN aware | enabled |
| Bridge ports | the interface connected to stuVmNet |

Under Proxmox 9 the interfaces are named `nic0` to `nic3`, with the system name (`enp0s18` and following) shown in the *Alternative Name* column. The short name is what must be entered in the *Bridge ports* field. On `hyps2801`, `nic1` corresponds to `stuVmNet`.

The **Apply Configuration** button is essential: without it the configuration is written to `/etc/network/interfaces.new` and stays inactive.

### Storage volume

**Disks → ZFS → Create: ZFS**: a volume named `ZFS` in RAID 1 (*Mirror*) across the two 17 GB disks, with compression enabled and ashift 12. The mirror provides redundancy for the VM disks should one of the two fail.

### Installation image

Under **local → ISO Images → Download from URL**, download the Debian *netinst* image:

```
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso
```

The *Query URL* button must be used before downloading: it queries the URL for the file name and size. The *netinst* edition is preferred given the limited disk space. A successful download also confirms that the hypervisor has internet access through the firewall.

## Procedure 3 — Validation and deployment

### VLAN validation

Before creating the first virtual machine, the whole chain is verified by temporarily attaching the hypervisor itself to the VM network.

Under **System → Network → Create → Linux VLAN**, create an interface named `vmnets.280` — the name alone is enough for Proxmox to infer the parent interface and the tag — and give it the address `10.28.0.253/24`. Apply the configuration, then from the shell:

```
ping -c4 10.28.0.254
```

A reply confirms that the bridge, the VLAN tag, the `stuVmNet` zone and the pfSense sub-interface are consistent with one another.

This address must then be **removed immediately**. Best practice is to leave no address on non-technical subnets: keeping one would expose the management interface on the virtual machine network.

### Creating the virtual machine

The default settings are suitable apart from three screens:

| Tab | Setting | Value |
| --- | --- | --- |
| OS | ISO | the downloaded netinst image |
| Disks | Bus/Device | VirtIO Block |
| Disks | Size and storage | 8 GB on `ZFS` |
| Network | Bridge | `vmnets` |
| Network | VLAN Tag | `280` |
| Network | Firewall | disabled |

The VLAN tag must match the one configured on the firewall. ISO images only appear under the `local` storage; the `ZFS` volume holds VM disks only.

### Debian installation

The installation follows the usual steps. The network configuration stage is the real test of the setup: the machine must automatically obtain an address between `10.28.0.50` and `10.28.0.100`. A failure here indicates an inconsistency upstream, and there is no point continuing.

Given the 8 GB disk, the software selection is limited to the SSH server and the standard utilities, with no desktop environment.

### Expected result

```
ping -c3 10.28.0.254      # VMNet gateway
ping -c3 8.8.8.8          # internet access
ping -c3 deb.debian.org   # DNS resolution
apt update
```

The lab is considered successful once the Debian machine has full internet access.

## Operation and maintenance

### Common changes

**Changing the VLAN identifier** requires three consistent changes: the tag in pfSense (Interfaces → Assignments → VLANs), the validation sub-interface on Proxmox if it still exists, and the *VLAN Tag* field of every virtual machine. The `vmnets` bridge is not affected: being declared *VLAN aware* over the 2–4094 range, it passes any tag without carrying one itself.

**Changing the VM subnet** is done in this order: the OPT2 interface address first, then the DHCP range — which must belong to the new subnet, otherwise it is rejected — then renewal of the leases on the VM side.

**Adding a second VM network** repeats the VLAN 280 procedure: new tag, new OPT3 interface, address, firewall rule and optionally DHCP. The Proxmox bridge is unchanged.

**Isolating two networks from each other** relies on rule order, since pfSense evaluates rules top to bottom and stops at the first match: a *Block* rule towards the network to isolate must sit above the *Pass* rule towards any destination.

### Troubleshooting

Diagnosis consists of walking back up the chain from the virtual machine; each successful test rules out everything upstream of it.

| Test | If the step fails |
| --- | --- |
| DHCP address obtained | VM VLAN tag, or DHCP service on OPT2 |
| Ping to `10.28.0.254` | bridge not *VLAN aware*, or inconsistent tag |
| Ping to `8.8.8.8` | firewall rule on OPT2, or WAN gateway not set as default |
| Name resolution | DNS configuration |

Two causes of failure come up consistently. The first is forgetting the *Apply Configuration* or *Apply Changes* button: both Proxmox and pfSense save changes without applying them, so a correct configuration can remain inactive. The second is identifying an interface by its number rather than its MAC address, since the card order on the hypervisor does not necessarily match the one seen inside the guest system.

### Fallback access

The Console tab of the virtual machines on `hyp-01.lab.ephec-ti.be` is equivalent to physical access and stays available whatever the network configuration. In the pfSense console, option `15` restores an earlier configuration and option `3` resets the administrator account without touching the rest of the configuration.
