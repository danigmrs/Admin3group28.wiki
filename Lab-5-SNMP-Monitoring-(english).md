# Lab 5 – SNMP Monitoring with LibreNMS · Group 28
 
**Authors:** Daniel GUIMARAES · Emiliens HENSKENS · **Written on:** 07/12/2026 · **Course:** Network Administration (3T)
 
**Goal:** install a **LibreNMS** monitoring server in the group 28 infrastructure (pfSense + Proxmox cluster `cluster-28` + SAN), then monitor both hypervisors **hyps2801** and **hyps2802** with **SNMP** (v2c and v3).
 
This document first describes the **final state** of the infrastructure (section 1), then the **procedures** to rebuild it (sections 2 to 8), and finally the **problems encountered** (section 9). The theoretical synthesis on SNMP is on the [SNMP Synthesis](https://github.com/danigmrs/Admin3group28/wiki/SNMP-Synthesis-(English)) page.
 
---
 
## 1. Infrastructure state
 
### 1.1 Diagram
 
```mermaid
flowchart LR
    JUMP["Jump server (RDP)<br/>193.190.65.82:33896"]
    FW["pfSense fwns2801<br/>MGM 172.31.80.228<br/>VLAN 280: 10.28.0.254"]
    subgraph MGM["stuMgm – 172.31.80.0/24"]
        H1["hyps2801 · 172.31.80.28<br/>snmpd agent (UDP 161)"]
        H2["hyps2802 · 172.31.80.128<br/>snmpd agent (UDP 161)"]
    end
    subgraph V280["stuVmNet – VLAN 280 – 10.28.0.0/24"]
        NMS["nms2801 (VM 105) · 10.28.0.20<br/>LibreNMS (manager)"]
        DC["dc2801 (VM 102) · 10.28.0.10<br/>access to the web interface"]
    end
    JUMP --- MGM
    FW --- MGM
    FW --- V280
    NMS -- "SNMP requests → UDP 161" --> H1
    NMS -- "SNMP requests → UDP 161" --> H2
    H1 -. "traps → UDP 162" .-> NMS
```
*Figure 1 – Logical diagram of the monitoring setup (only the lab 5 elements are detailed).*
 
### 1.2 Machines involved
 
| Name | Type | Host | IP | Role |
|---|---|---|---|---|
| **nms2801** (VM 105) | Debian 13 | hyps2801 | **10.28.0.20/24** (static) | LibreNMS server (SNMP manager) |
| hyps2801 | Proxmox VE 9.2 | – | 172.31.80.28 | Monitored hypervisor (SNMP agent) |
| hyps2802 | Proxmox VE 9.2 | – | 172.31.80.128 | Monitored hypervisor (SNMP agent) |
| dc2801 (VM 102) | Windows Server 2025 | hyps2801 | 10.28.0.10 | Machine used to open the LibreNMS web interface |
| fwns2801 | pfSense | – | 172.31.80.228 / 10.28.0.254 | Router between VLAN 280 and the management network |
 
### 1.3 nms2801 VM specifications
 
| Parameter | Value |
|---|---|
| ID / node | 105 / hyps2801 |
| System | Debian 13 (netinst), no desktop environment (*SSH server* + *standard system utilities*) |
| CPU / RAM | 2 cores / 4096 MB |
| Disk | 20 GB, VirtIO Block, on `san-28` |
| Network | VirtIO, bridge `vmnets`, **VLAN tag 280**, Proxmox firewall disabled |
| IP / gateway / DNS | 10.28.0.20/24 / 10.28.0.254 / 10.28.0.254 |
| Linux interface | `ens18` |
 
### 1.4 Software installed on nms2801
 
| Component | Version | Role |
|---|---|---|
| LibreNMS | 26.12 | Monitoring application |
| PHP / PHP-FPM | 8.4 | Runs LibreNMS |
| nginx | – | Web server (port 80) |
| MariaDB | 11.8 | `librenms` database |
| RRDTool | 1.7.2 | Stores measurements and draws graphs |
| Net-SNMP (client) | 5.9.4 | `snmpget` / `snmpwalk` tools |
| Python | 3.13 | Poller (`command_runner` installed for the `librenms` user) |
 
### 1.5 SNMP configuration of the hypervisors
 
Identical on both nodes (only the listening address changes).
 
| Parameter | hyps2801 | hyps2802 |
|---|---|---|
| Listening address | `udp:172.31.80.28:161` | `udp:172.31.80.128:161` |
| SNMPv2c | community `<COMMUNITY>`, **read-only**, from **10.28.0.20** only | same |
| SNMPv3 | user `librenms`, **authPriv**, SHA + AES, read-only | same |
| Traps | `trap2sink 10.28.0.20 <COMMUNITY>` (UDP 162) | – |
| sysLocation / sysContact | `EPHEC - cluster-28` / `admin@groupe28.lab` | same |
| Return route | `10.28.0.0/24 via 172.31.80.228` (persistent) | same |
 
### 1.6 Devices in LibreNMS
 
| ID | Device | SNMP | Credentials |
|---|---|---|---|
| 1 | 172.31.80.28 (hyps2801) | v3 authPriv | secret `snmpv3-cluster28` |
| 2 | 172.31.80.128 (hyps2802) | v3 authPriv | secret `snmpv3-cluster28` |
 
![Device list in LibreNMS](images/fig02-librenms-devices.png)
*Figure 2 – Both hypervisors are monitored (green status).*
 
---
 
## 2. Create the nms2801 VM
 
1. In the Proxmox interface (`https://172.31.80.28:8006`), click **Create VM**.
2. **General**: node `hyps2801`, VM ID `105`, name `nms2801`.
3. **OS**: ISO image `debian-13.x-amd64-netinst.iso` (storage `local`), type Linux 6.x.
4. **System**: default values.
5. **Disks**: bus **VirtIO Block**, storage **`san-28`**, **20 GB**.
6. **CPU**: **2** cores. **Memory**: **4096** MB.
7. **Network**: bridge **`vmnets`**, VLAN tag **280**, VirtIO model, **firewall unchecked**.
8. **Confirm**: check *Start after created*, then **Finish**.
 
> **Why `san-28`?** The shared storage makes it possible to migrate the VM to hyps2802 if needed. **Why tag 280?** It is the group's server VLAN, routed by pfSense.
 
## 3. Install Debian 13
 
In the VM **Console**:
 
1. Choose **Install** (text mode). In this mode, you answer by typing the **number** of the option.
2. Language, country and keyboard of your choice. The network is configured with DHCP (we switch to a static IP afterwards).
3. **Hostname**: `nms2801`, empty domain. Set the **root** password and create a user (here `admin28`).
4. **Partitioning**: *Guided – use entire disk* → `/dev/vda` → *All files in one partition* → write the changes (**Yes**).
5. **Mirror**: keep the suggested country, then `deb.debian.org` (it redirects to a nearby mirror), empty proxy.
6. **Software selection**: type only the numbers of **SSH server** and **standard system utilities** (e.g. `11,12`). The input replaces the whole selection.
7. **GRUB**: **Yes**, on `/dev/vda`.
8. Before rebooting: *Hardware* → *CD/DVD Drive (ide2)* → **Do not use any media**.
 
## 4. SSH access and static IP
 
### 4.1 Connect to the VM with SSH
 
The noVNC console does not support copy-paste, and the jump server cannot reach the 10.28.0.0/24 network. We therefore use the **Proxmox Shell**, which supports copy-paste (*Ctrl+Shift+V* or right-click).
 
The Proxmox gateway is 172.31.80.254, not pfSense: without a route, replies to VLAN 280 are lost. We first add a route (it is made persistent in section 6.1):
 
```
root@hyps2801:~# ip route add 10.28.0.0/24 via 172.31.80.228
root@hyps2801:~# ssh admin28@<VM DHCP IP>
admin28@nms2801:~$ su -
```
 
> Debian forbids direct SSH login as root: log in with the user, then `su -`. The prompt must end with **`#`**.
 
### 4.2 Configure the static IP
 
```
root@nms2801:~# cat > /etc/network/interfaces <<EOF
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback
auto ens18
iface ens18 inet static
address 10.28.0.20/24
gateway 10.28.0.254
EOF
root@nms2801:~# echo "nameserver 10.28.0.254" > /etc/resolv.conf
root@nms2801:~# reboot
```
 
After the reboot, from the Proxmox Shell:
```
root@hyps2801:~# ssh admin28@10.28.0.20
admin28@nms2801:~$ su -
root@nms2801:~# ip -br a              # only 10.28.0.20/24 must appear on ens18
root@nms2801:~# ping -c3 deb.debian.org
```
 
> ⚠️ A simple `systemctl restart networking` leaves the old DHCP address active (Debian 13's DHCP client, `dhcpcd`, keeps running). The **reboot** is required (see section 9).
 
## 5. Install LibreNMS
 
All commands in this section are run **as root on nms2801**. They follow the [official documentation](https://docs.librenms.org/Installation/Install-LibreNMS/) (Debian tab).
 
### 5.1 Packages
 
```
apt update
apt install -y acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-psutil python3-systemd python3-pip rrdtool snmp snmpd unzip whois cron
php -v    # must show PHP 8.4
```
 
| Packages | Role |
|---|---|
| `nginx-full` | Web server that displays the interface |
| `php-*` | LibreNMS is written in PHP; `php-fpm` runs the code for nginx |
| `mariadb-*` | Database (devices, users, alerts…) |
| `rrdtool` | Stores measurements over time and draws the graphs |
| `snmp`, `snmpd` | Tools to query devices; agent to monitor the server itself |
| `fping`, `nmap`, `mtr-tiny`, `whois` | Availability tests and network discovery |
| `python3-*` | The poller is partly written in Python |
| `git`, `acl`, `cron`… | Downloading the code, fine-grained permissions, scheduled tasks |
 
### 5.2 User, source code and permissions
 
```
useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
cd /opt && git clone https://github.com/librenms/librenms.git
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```
 
### 5.3 PHP and Python dependencies
 
```
su - librenms -c "./scripts/composer_wrapper.php install --no-dev"
su - librenms -c "pip3 install --user --break-system-packages -r /opt/librenms/requirements.txt"
```
 
> Debian 13 blocks system-wide `pip`. With `--user`, the missing module (`command_runner`) is installed only in the `librenms` user's folder, without touching the system packages.
 
### 5.4 Time zone
 
```
sed -i 's|^;\?date.timezone =.*|date.timezone = Europe/Brussels|' /etc/php/8.4/fpm/php.ini /etc/php/8.4/cli/php.ini
timedatectl set-timezone Europe/Brussels
date
```
 
> LibreNMS timestamps every measurement: a wrong time shifts all the graphs.
 
### 5.5 Database
 
```
cat > /etc/mysql/mariadb.conf.d/99-librenms.cnf <<EOF
[mysqld]
innodb_file_per_table=1
lower_case_table_names=0
EOF
systemctl enable mariadb
systemctl restart mariadb
mysql -u root -e "CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -e "CREATE USER 'librenms'@'localhost' IDENTIFIED BY '<DB_PASS>';"
mysql -u root -e "GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';"
```
 
> The settings go in a separate file, because Debian 13's `50-server.cnf` has no `[mysqld]` line to add them to.
 
### 5.6 PHP-FPM
 
```
cp /etc/php/8.4/fpm/pool.d/www.conf /etc/php/8.4/fpm/pool.d/librenms.conf
sed -i -e 's/^\[www\]/[librenms]/' \
       -e 's/^user = www-data/user = librenms/' \
       -e 's/^group = www-data/group = librenms/' \
       -e 's|^listen = .*|listen = /run/php-fpm-librenms.sock|' \
       /etc/php/8.4/fpm/pool.d/librenms.conf
```
 
> We create a dedicated PHP "pool" that runs as the `librenms` user and listens on its own socket.
 
### 5.7 nginx
 
```
cat > /etc/nginx/sites-enabled/librenms.vhost <<'EOF'
server {
  listen      80;
  server_name 10.28.0.20;
  root        /opt/librenms/html;
  index       index.php;
  charset utf-8;
  gzip on;
  gzip_types text/css application/javascript text/javascript image/svg+xml text/plain text/xml;
  location / {
    try_files $uri $uri/ /index.php?$query_string;
  }
  location ~ [^/]\.php(/|$) {
    fastcgi_pass unix:/run/php-fpm-librenms.sock;
    fastcgi_split_path_info ^(.+\.php)(/.+)$;
    include fastcgi.conf;
  }
  location ~ /\.(?!well-known).* {
    deny all;
  }
}
EOF
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl restart nginx php8.4-fpm
```
 
> The quotes in `<<'EOF'` prevent the shell from replacing the `$uri` variables in the file.
 
### 5.8 `lnms` command, cron, scheduler and logs
 
```
ln -s /opt/librenms/lnms /usr/bin/lnms
cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/
cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
chmod 644 /etc/cron.d/librenms
systemctl enable --now cron
cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/
systemctl enable --now librenms-scheduler.timer
cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms
```
 
| Element | Role |
|---|---|
| cron (`/etc/cron.d/librenms`) | Runs device discovery and **polling** every 5 minutes |
| scheduler (systemd timer) | LibreNMS internal tasks, every minute |
| logrotate | Prevents the logs from filling the disk |
 
> ⚠️ The `chmod 644` is mandatory: cron **ignores** a file that is group-writable (see section 9).
 
### 5.9 Web installer
 
The jump server cannot reach 10.28.0.20: the interface is opened from **dc2801** (Proxmox console of VM 102), which is on the same network.
 
1. In Edge, open `http://10.28.0.20/install`. The three checks (PHP, net-snmp, fping) must be green.
2. **Database**: host `localhost`, port `3306`, user `librenms`, password `<DB_PASS>`, database `librenms` → *Check Credentials* → *Build Database*.
3. **Admin account**: name, password, e-mail (optional: no mail server is configured).
4. **Finish Install**: update channel **Monthly** (stable releases), then *Finish Install*.
5. Back up the `.env` file, whose `APP_KEY` encrypts the SNMPv3 secrets stored in the database:
   ```
   cp /opt/librenms/.env /root/librenms-env.backup
   ```
 
![Installer checks](images/fig03-install-checks.png)
*Figure 3 – Pre-install checks of the web installer.*
 
## 6. Configure the SNMP agent on the Proxmox nodes
 
Do this on **hyps2801**, then on **hyps2802**, replacing `172.31.80.28` with `172.31.80.128`.
 
### 6.1 Persistent return route
 
```
root@hyps2801:~# sed -i '/iface vmbr0 inet static/,/^$/ s|^\(\s*gateway .*\)$|\1\n\tpost-up ip route add 10.28.0.0/24 via 172.31.80.228 \|\| true|' /etc/network/interfaces
root@hyps2801:~# grep -A4 'iface vmbr0' /etc/network/interfaces
```
 
Expected result:
```
iface vmbr0 inet static
        address 172.31.80.28/24
        gateway 172.31.80.254
        post-up ip route add 10.28.0.0/24 via 172.31.80.228 || true
```
 
> Without this route, SNMP replies would go to 172.31.80.254, which does not know VLAN 280.
 
### 6.2 Install and configure snmpd
 
```
apt install -y snmpd snmp tcpdump
mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.orig
cat > /etc/snmp/snmpd.conf <<'EOF'
agentaddress udp:172.31.80.28:161
sysLocation  EPHEC - cluster-28
sysContact   admin@groupe28.lab
# SNMPv2c: read-only, from LibreNMS only
rocommunity  <COMMUNITY> 10.28.0.20
# SNMPv3: read-only user, authentication + encryption
rouser       librenms authpriv
EOF
```
 
| Directive | Role |
|---|---|
| `agentaddress` | By default, snmpd only listens on 127.0.0.1: we open it on the management IP |
| `rocommunity … 10.28.0.20` | Read-only v2c community, accepted only from LibreNMS |
| `rouser librenms authpriv` | Read-only v3 user that must authenticate **and** encrypt |
 
### 6.3 Create the SNMPv3 user
 
```
set +H
systemctl stop snmpd
net-snmp-create-v3-user -ro -a SHA -A '<AUTH_PASS>' -x AES -X '<PRIV_PASS>' librenms
sed -i '$ {/^rouser librenms$/d}' /etc/snmp/snmpd.conf
systemctl enable --now snmpd
```
 
> - `set +H` disables bash history expansion, which interprets any `!` in the passwords.
> - The command adds a second `rouser librenms` line at the end of the file: the `sed` removes this duplicate.
> - The same passwords are used on both nodes, so that LibreNMS only needs one secret.
 
### 6.4 Test from nms2801
 
Debian's SNMP client does not load MIB files: we use **numeric OIDs** (`1.3.6.1.2.1.1` = *system* group).
 
```
admin28@nms2801:~$ snmpwalk -v2c -c <COMMUNITY> 172.31.80.28 1.3.6.1.2.1.1.5
admin28@nms2801:~$ snmpwalk -v3 -l authPriv -u librenms -a SHA -A '<AUTH_PASS>' -x AES -X '<PRIV_PASS>' 172.31.80.28 1.3.6.1.2.1.1.5
```
 
Both commands must return `iso.3.6.1.2.1.1.5.0 = STRING: "hyps2801"`.
 
## 7. Add the hypervisors to LibreNMS
 
1. *Devices* → **Add Device**.
2. **Hostname**: `172.31.80.28`.
3. **Credentials**: **Create New Secret** (name `snmpv3-cluster28`), SNMPv3, level **authPriv**, user `librenms`, `<AUTH_PASS>` with **SHA**, `<PRIV_PASS>` with **AES**.
4. **SNMP version**: **v3** → *Add Device*.
5. Repeat with `172.31.80.128`, choosing **Use Existing Secret** → `snmpv3-cluster28`.
 
To force a first measurement without waiting for cron:
```
root@nms2801:~# su - librenms -c "lnms device:discover all"
root@nms2801:~# su - librenms -c "lnms device:poll all"
```
 
After 5 to 10 minutes, the graphs (CPU, memory, interface traffic) fill up.
 
![Graphs of a hypervisor](images/fig04-librenms-graphs.png)
*Figure 4 – Graphs of hyps2801 in LibreNMS.*
 
## 8. Checks
 
### 8.1 LibreNMS validation
 
```
root@nms2801:~# su - librenms -c "./validate.php"
```
 
All lines must be `[OK]`, especially *Active pollers found* and *Python poller wrapper is polling*. A `[WARN]` about the age of the install disappears after the first nightly run of `daily.sh`.
 
### 8.2 Tests performed
 
| Test | Result |
|---|---|
| v2c and v3 `snmpwalk` from nms2801 to hyps2801 and hyps2802 | OK (`sysName` = hyps2801 / hyps2802) |
| Both hypervisors added to LibreNMS (v3 authPriv) | OK, green status |
| Automatic polling every 5 minutes | OK (`validate.php`) |
| Capture of a v2c request, a v3 request and a trap | OK (see the [SNMP Synthesis](https://github.com/danigmrs/Admin3group28/wiki/SNMP-Synthesis-(English))) |
 
### 8.3 SNMP traffic capture
 
```
root@hyps2801:~# tcpdump -n -i vmbr0 -w /root/snmp-lab5.pcap udp port 161 or udp port 162 &
root@hyps2801:~# ssh admin28@10.28.0.20 "snmpget -v2c -c <COMMUNITY> 172.31.80.28 1.3.6.1.2.1.1.5.0; snmpget -v3 -l authPriv -u librenms -a SHA -A '<AUTH_PASS>' -x AES -X '<PRIV_PASS>' 172.31.80.28 1.3.6.1.2.1.1.5.0"
root@hyps2801:~# echo "trap2sink 10.28.0.20 <COMMUNITY>" >> /etc/snmp/snmpd.conf
root@hyps2801:~# systemctl restart snmpd      # sends a coldStart trap
root@hyps2801:~# kill %1
```
 
The file is retrieved on **dc2801** (`scp root@172.31.80.28:/root/snmp-lab5.pcap $HOME\Desktop\` in PowerShell) and opened in Wireshark.
 
---
 
## 9. Problems encountered and solutions
 
| Problem | Cause | Solution |
|---|---|---|
| The jump server cannot reach the VM (SSH *timed out*) | The jump server has no route to VLAN 280 | SSH from the Proxmox Shell; web interface opened from dc2801 |
| The Proxmox nodes do not answer the VM | Their gateway is 172.31.80.254, not pfSense: replies are lost | Route `10.28.0.0/24 via 172.31.80.228`, made persistent with `post-up` |
| Copy-paste impossible in the console | The noVNC console does not pass the clipboard | Work over SSH from the Proxmox Shell |
| `snmpwalk … system`: *Unknown Object Identifier* | Debian does not install MIB files for the SNMP client | Use the numeric OID `1.3.6.1.2.1.1` |
| v3 works but v2c returns *Timeout* | The VM kept its old DHCP IP (10.28.0.56) and used it as source; the community is only allowed from 10.28.0.20 | Diagnosis with `tcpdump`, then VM reboot to keep only the static IP |
| `-bash: !': event not found` | Bash interprets the `!` in passwords inside double quotes | `set +H` before the commands |
| `validate.php`: Python module `command_runner` missing | Debian 13 blocks system-wide `pip` | `pip3 install --user --break-system-packages -r requirements.txt` as `librenms` |
| Devices stay "Never polled" | `/etc/cron.d/librenms` was 664: cron ignores group-writable files | `chmod 644 /etc/cron.d/librenms`, cron installed and enabled |
| MariaDB settings not applied | No `[mysqld]` line in `50-server.cnf` on Debian 13 | Dedicated `99-librenms.cnf` file |
 
---
 
## 10. SNMP synthesis, bibliography and use of AI
 
See the [SNMP Synthesis](https://github.com/danigmrs/Admin3group28/wiki/SNMP-Synthesis-(English)) page.
 