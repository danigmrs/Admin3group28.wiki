# Labo 5 – Supervision SNMP avec LibreNMS · Groupe 28
 
**Auteurs :** Daniel GUIMARAES · Emiliens HENSKENS · **Rédigé le :** 07/12/2026 · **Cours :** Administration réseau (3T)
 
**Objectif :** installer un serveur de supervision **LibreNMS** dans l'infrastructure du groupe 28 (pfSense + cluster Proxmox `cluster-28` + SAN), puis superviser les deux hyperviseurs **hyps2801** et **hyps2802** en **SNMP** (v2c et v3).
 
Ce document décrit d'abord l'**état final** de l'infrastructure (section 1), puis les **procédures** pour la reproduire (sections 2 à 8), et enfin les **problèmes rencontrés** (section 9). La synthèse théorique sur SNMP se trouve sur la page [Synthèse SNMP](https://github.com/danigmrs/Admin3group28/wiki/Synth%C3%A8se-SNMP-(fran%C3%A7ais)).

---
 
## 1. État de l'infrastructure
 
### 1.1 Schéma
 
```mermaid
flowchart LR
    JUMP["Serveur de rebond (RDP)<br/>193.190.65.82:33896"]
    FW["pfSense fwns2801<br/>MGM 172.31.80.228<br/>VLAN 280 : 10.28.0.254"]
    subgraph MGM["stuMgm – 172.31.80.0/24"]
        H1["hyps2801 · 172.31.80.28<br/>agent snmpd (UDP 161)"]
        H2["hyps2802 · 172.31.80.128<br/>agent snmpd (UDP 161)"]
    end
    subgraph V280["stuVmNet – VLAN 280 – 10.28.0.0/24"]
        NMS["nms2801 (VM 105) · 10.28.0.20<br/>LibreNMS (manager)"]
        DC["dc2801 (VM 102) · 10.28.0.10<br/>accès à l'interface web"]
    end
    JUMP --- MGM
    FW --- MGM
    FW --- V280
    NMS -- "requêtes SNMP → UDP 161" --> H1
    NMS -- "requêtes SNMP → UDP 161" --> H2
    H1 -. "traps → UDP 162" .-> NMS
```
*Figure 1 – Schéma logique de la supervision (seuls les éléments du labo 5 sont détaillés).*
 
### 1.2 Machines concernées
 
| Nom | Type | Hôte | IP | Rôle |
|---|---|---|---|---|
| **nms2801** (VM 105) | Debian 13 | hyps2801 | **10.28.0.20/24** (statique) | Serveur LibreNMS (manager SNMP) |
| hyps2801 | Proxmox VE 9.2 | – | 172.31.80.28 | Hyperviseur supervisé (agent SNMP) |
| hyps2802 | Proxmox VE 9.2 | – | 172.31.80.128 | Hyperviseur supervisé (agent SNMP) |
| dc2801 (VM 102) | Windows Server 2025 | hyps2801 | 10.28.0.10 | Poste utilisé pour ouvrir l'interface web de LibreNMS |
| fwns2801 | pfSense | – | 172.31.80.228 / 10.28.0.254 | Routeur entre le VLAN 280 et le réseau de management |
 
### 1.3 Caractéristiques de la VM nms2801
 
| Paramètre | Valeur |
|---|---|
| ID / nœud | 105 / hyps2801 |
| Système | Debian 13 (netinst), sans environnement graphique (*SSH server* + *standard system utilities*) |
| CPU / RAM | 2 cœurs / 4096 Mo |
| Disque | 20 Go, VirtIO Block, sur `san-28` |
| Réseau | VirtIO, bridge `vmnets`, **VLAN tag 280**, firewall Proxmox désactivé |
| IP / passerelle / DNS | 10.28.0.20/24 / 10.28.0.254 / 10.28.0.254 |
| Interface Linux | `ens18` |
 
### 1.4 Logiciels installés sur nms2801
 
| Composant | Version | Rôle |
|---|---|---|
| LibreNMS | 26.12 | Application de supervision |
| PHP / PHP-FPM | 8.4 | Exécution de LibreNMS |
| nginx | – | Serveur web (port 80) |
| MariaDB | 11.8 | Base de données `librenms` |
| RRDTool | 1.7.2 | Stockage des mesures et dessin des graphes |
| Net-SNMP (client) | 5.9.4 | Outils `snmpget` / `snmpwalk` |
| Python | 3.13 | Poller (`command_runner` installé pour l'utilisateur `librenms`) |
 
### 1.5 Configuration SNMP des hyperviseurs
 
Identique sur les deux nœuds (seule l'adresse d'écoute change).
 
| Paramètre | hyps2801 | hyps2802 |
|---|---|---|
| Adresse d'écoute | `udp:172.31.80.28:161` | `udp:172.31.80.128:161` |
| SNMPv2c | community `<COMMUNITY>`, **lecture seule**, depuis **10.28.0.20** uniquement | idem |
| SNMPv3 | utilisateur `librenms`, **authPriv**, SHA + AES, lecture seule | idem |
| Traps | `trap2sink 10.28.0.20 <COMMUNITY>` (UDP 162) | – |
| sysLocation / sysContact | `EPHEC - cluster-28` / `admin@groupe28.lab` | idem |
| Route de retour | `10.28.0.0/24 via 172.31.80.228` (permanente) | idem |
 
### 1.6 Équipements dans LibreNMS
 
| ID | Équipement | SNMP | Identifiants |
|---|---|---|---|
| 1 | 172.31.80.28 (hyps2801) | v3 authPriv | secret `snmpv3-cluster28` |
| 2 | 172.31.80.128 (hyps2802) | v3 authPriv | secret `snmpv3-cluster28` |
 
![Liste des équipements dans LibreNMS](images/fig02-librenms-devices.png)
*Figure 2 – Les deux hyperviseurs sont supervisés (statut vert).*
 
---
 
## 2. Créer la VM nms2801
 
1. Dans l'interface Proxmox (`https://172.31.80.28:8006`), cliquer sur **Créer une VM**.
2. **Général** : nœud `hyps2801`, VM ID `105`, nom `nms2801`.
3. **SE** : image ISO `debian-13.x-amd64-netinst.iso` (stockage `local`), type Linux 6.x.
4. **Système** : valeurs par défaut.
5. **Disques** : bus **VirtIO Block**, stockage **`san-28`**, **20 Go**.
6. **Processeur** : **2** cœurs. **Mémoire** : **4096** Mo.
7. **Réseau** : pont **`vmnets`**, étiquette VLAN **280**, modèle VirtIO, **pare-feu décoché**.
8. **Confirmation** : cocher *Démarrer après création*, puis **Terminer**.
 
> **Pourquoi `san-28` ?** Le stockage partagé permet de migrer la VM vers hyps2802 si besoin. **Pourquoi le tag 280 ?** C'est le VLAN des serveurs du groupe, routé par le pfSense.
 
## 3. Installer Debian 13
 
Dans la **Console** de la VM :
 
1. Choisir **Install** (mode texte). Dans ce mode, on répond en tapant le **numéro** de l'option.
2. Langue, pays et clavier au choix. Le réseau se configure en DHCP (on passera en IP fixe après).
3. **Hostname** : `nms2801`, domaine vide. Définir le mot de passe **root** et créer un utilisateur (ici `admin28`).
4. **Partitionnement** : *Guided – use entire disk* → `/dev/vda` → *All files in one partition* → écrire les changements (**Yes**).
5. **Miroir** : garder le pays proposé, puis `deb.debian.org` (il redirige vers un miroir proche), proxy vide.
6. **Sélection des logiciels** : taper uniquement les numéros de **SSH server** et **standard system utilities** (par ex. `11,12`). La saisie remplace toute la sélection.
7. **GRUB** : **Yes**, sur `/dev/vda`.
8. Avant de redémarrer : *Matériel* → *Lecteur CD/DVD (ide2)* → **Ne pas utiliser de média**.
 
## 4. Accès SSH et IP fixe
 
### 4.1 Se connecter en SSH à la VM
 
La console noVNC ne permet pas le copier-coller, et le serveur de rebond n'atteint pas le réseau 10.28.0.0/24. On passe donc par le **Shell du Proxmox**, qui accepte le copier-coller (*Ctrl+Shift+V* ou clic droit).
 
Le Proxmox a pour passerelle 172.31.80.254 et non le pfSense : sans route, les réponses vers le VLAN 280 se perdent. On ajoute d'abord une route (elle sera rendue permanente à la section 6.1) :
 
```
root@hyps2801:~# ip route add 10.28.0.0/24 via 172.31.80.228
root@hyps2801:~# ssh admin28@<IP DHCP de la VM>
admin28@nms2801:~$ su -
```
 
> Debian interdit la connexion SSH directe en root : on se connecte avec l'utilisateur, puis `su -`. Le prompt doit se terminer par **`#`**.
 
### 4.2 Configurer l'IP fixe
 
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
 
Après le redémarrage, depuis le Shell du Proxmox :
```
root@hyps2801:~# ssh admin28@10.28.0.20
admin28@nms2801:~$ su -
root@nms2801:~# ip -br a              # seule 10.28.0.20/24 doit apparaître sur ens18
root@nms2801:~# ping -c3 deb.debian.org
```
 
> ⚠️ Un simple `systemctl restart networking` laisse l'ancienne adresse DHCP active (le client DHCP de Debian 13, `dhcpcd`, continue de tourner). Le **redémarrage** est indispensable (voir section 9).
 
## 5. Installer LibreNMS
 
Toutes les commandes de cette section se lancent **en root sur nms2801**. Elles suivent la [documentation officielle](https://docs.librenms.org/Installation/Install-LibreNMS/) (onglet Debian).
 
### 5.1 Paquets
 
```
apt update
apt install -y acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-psutil python3-systemd python3-pip rrdtool snmp snmpd unzip whois cron
php -v    # doit afficher PHP 8.4
```
 
| Paquets | Rôle |
|---|---|
| `nginx-full` | Serveur web qui affiche l'interface |
| `php-*` | LibreNMS est écrit en PHP ; `php-fpm` exécute le code pour nginx |
| `mariadb-*` | Base de données (équipements, utilisateurs, alertes…) |
| `rrdtool` | Stocke les mesures dans le temps et dessine les graphes |
| `snmp`, `snmpd` | Outils pour interroger les équipements ; agent pour se superviser soi-même |
| `fping`, `nmap`, `mtr-tiny`, `whois` | Tests de disponibilité et de découverte réseau |
| `python3-*` | Le poller est en partie écrit en Python |
| `git`, `acl`, `cron`… | Téléchargement du code, permissions fines, tâches planifiées |
 
### 5.2 Utilisateur, code source et permissions
 
```
useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
cd /opt && git clone https://github.com/librenms/librenms.git
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```
 
### 5.3 Dépendances PHP et Python
 
```
su - librenms -c "./scripts/composer_wrapper.php install --no-dev"
su - librenms -c "pip3 install --user --break-system-packages -r /opt/librenms/requirements.txt"
```
 
> Debian 13 bloque `pip` au niveau du système. Avec `--user`, le module manquant (`command_runner`) est installé uniquement dans le dossier de l'utilisateur `librenms`, sans toucher aux paquets du système.
 
### 5.4 Fuseau horaire
 
```
sed -i 's|^;\?date.timezone =.*|date.timezone = Europe/Brussels|' /etc/php/8.4/fpm/php.ini /etc/php/8.4/cli/php.ini
timedatectl set-timezone Europe/Brussels
date
```
 
> LibreNMS horodate chaque mesure : une mauvaise heure décale tous les graphes.
 
### 5.5 Base de données
 
```
cat > /etc/mysql/mariadb.conf.d/99-librenms.cnf <<EOF
[mysqld]
innodb_file_per_table=1
lower_case_table_names=0
EOF
systemctl enable mariadb
systemctl restart mariadb
mysql -u root -e "CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -e "CREATE USER 'librenms'@'localhost' IDENTIFIED BY '<BDD_PASS>';"
mysql -u root -e "GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';"
```
 
> On place les réglages dans un fichier séparé, car le fichier `50-server.cnf` de Debian 13 ne contient pas de ligne `[mysqld]` à laquelle les ajouter.
 
### 5.6 PHP-FPM
 
```
cp /etc/php/8.4/fpm/pool.d/www.conf /etc/php/8.4/fpm/pool.d/librenms.conf
sed -i -e 's/^\[www\]/[librenms]/' \
       -e 's/^user = www-data/user = librenms/' \
       -e 's/^group = www-data/group = librenms/' \
       -e 's|^listen = .*|listen = /run/php-fpm-librenms.sock|' \
       /etc/php/8.4/fpm/pool.d/librenms.conf
```
 
> On crée un « pool » PHP dédié, qui tourne sous l'utilisateur `librenms` et écoute sur sa propre socket.
 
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
 
> Les apostrophes de `<<'EOF'` empêchent le shell de remplacer les `$uri` du fichier.
 
### 5.8 Commande `lnms`, cron, scheduler et logs
 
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
 
| Élément | Rôle |
|---|---|
| cron (`/etc/cron.d/librenms`) | Lance la découverte et le **polling** des équipements toutes les 5 minutes |
| scheduler (timer systemd) | Tâches internes de LibreNMS, chaque minute |
| logrotate | Empêche les logs de remplir le disque |
 
> ⚠️ Le `chmod 644` est obligatoire : cron **ignore** un fichier modifiable par le groupe (voir section 9).
 
### 5.9 Installateur web
 
Le serveur de rebond n'atteint pas 10.28.0.20 : on ouvre l'interface depuis **dc2801** (console Proxmox de la VM 102), qui est dans le même réseau.
 
1. Dans Edge, ouvrir `http://10.28.0.20/install`. Les trois vérifications (PHP, net-snmp, fping) doivent être vertes.
2. **Base de données** : host `localhost`, port `3306`, user `librenms`, mot de passe `<BDD_PASS>`, base `librenms` → *Check Credentials* → *Build Database*.
3. **Compte administrateur** : nom, mot de passe, e-mail (facultatif : aucun serveur d'envoi de mails n'est configuré).
4. **Finish Install** : canal de mise à jour **Monthly** (versions stables), puis *Finish Install*.
5. Sauvegarder le fichier `.env`, dont la clé `APP_KEY` chiffre les secrets SNMPv3 stockés en base :
   ```
   cp /opt/librenms/.env /root/librenms-env.backup
   ```
 
![Vérifications de l'installateur](images/fig03-install-checks.png)
*Figure 3 – Vérifications préalables de l'installateur web.*
 
## 6. Configurer l'agent SNMP sur les Proxmox
 
À faire sur **hyps2801**, puis sur **hyps2802** en remplaçant `172.31.80.28` par `172.31.80.128`.
 
### 6.1 Route de retour permanente
 
```
root@hyps2801:~# sed -i '/iface vmbr0 inet static/,/^$/ s|^\(\s*gateway .*\)$|\1\n\tpost-up ip route add 10.28.0.0/24 via 172.31.80.228 \|\| true|' /etc/network/interfaces
root@hyps2801:~# grep -A4 'iface vmbr0' /etc/network/interfaces
```
 
Résultat attendu :
```
iface vmbr0 inet static
        address 172.31.80.28/24
        gateway 172.31.80.254
        post-up ip route add 10.28.0.0/24 via 172.31.80.228 || true
```
 
> Sans cette route, les réponses SNMP partiraient vers 172.31.80.254, qui ne connaît pas le VLAN 280.
 
### 6.2 Installer et configurer snmpd
 
```
apt install -y snmpd snmp tcpdump
mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.orig
cat > /etc/snmp/snmpd.conf <<'EOF'
agentaddress udp:172.31.80.28:161
sysLocation  EPHEC - cluster-28
sysContact   admin@groupe28.lab
# SNMPv2c : lecture seule, uniquement depuis LibreNMS
rocommunity  <COMMUNITY> 10.28.0.20
# SNMPv3 : utilisateur en lecture seule, authentification + chiffrement
rouser       librenms authpriv
EOF
```
 
| Directive | Rôle |
|---|---|
| `agentaddress` | Par défaut, snmpd n'écoute que sur 127.0.0.1 : on l'ouvre sur l'IP de management |
| `rocommunity … 10.28.0.20` | Community v2c en lecture seule, acceptée uniquement depuis LibreNMS |
| `rouser librenms authpriv` | Utilisateur v3 en lecture seule, qui doit s'authentifier **et** chiffrer |
 
### 6.3 Créer l'utilisateur SNMPv3
 
```
set +H
systemctl stop snmpd
net-snmp-create-v3-user -ro -a SHA -A '<AUTH_PASS>' -x AES -X '<PRIV_PASS>' librenms
sed -i '$ {/^rouser librenms$/d}' /etc/snmp/snmpd.conf
systemctl enable --now snmpd
```
 
> - `set +H` désactive l'historique de bash, qui interprète le caractère `!` éventuel des mots de passe.
> - La commande ajoute une seconde ligne `rouser librenms` en fin de fichier : le `sed` supprime ce doublon.
> - Les mêmes mots de passe sont utilisés sur les deux nœuds, pour n'avoir qu'un seul secret dans LibreNMS.
 
### 6.4 Tester depuis nms2801
 
Le client SNMP de Debian ne charge pas de fichiers MIB : on utilise les **OID numériques** (`1.3.6.1.2.1.1` = groupe *system*).
 
```
admin28@nms2801:~$ snmpwalk -v2c -c <COMMUNITY> 172.31.80.28 1.3.6.1.2.1.1.5
admin28@nms2801:~$ snmpwalk -v3 -l authPriv -u librenms -a SHA -A '<AUTH_PASS>' -x AES -X '<PRIV_PASS>' 172.31.80.28 1.3.6.1.2.1.1.5
```
 
Les deux commandes doivent renvoyer `iso.3.6.1.2.1.1.5.0 = STRING: "hyps2801"`.
 
## 7. Ajouter les hyperviseurs dans LibreNMS
 
1. *Devices* → **Add Device**.
2. **Hostname** : `172.31.80.28`.
3. **Credentials** : **Create New Secret** (nom `snmpv3-cluster28`), SNMPv3, niveau **authPriv**, utilisateur `librenms`, `<AUTH_PASS>` en **SHA**, `<PRIV_PASS>` en **AES**.
4. **SNMP version** : **v3** → *Add Device*.
5. Recommencer avec `172.31.80.128`, en choisissant **Use Existing Secret** → `snmpv3-cluster28`.
 
Pour forcer une première mesure sans attendre le cron :
```
root@nms2801:~# su - librenms -c "lnms device:discover all"
root@nms2801:~# su - librenms -c "lnms device:poll all"
```
 
Après 5 à 10 minutes, les graphes (CPU, mémoire, trafic des interfaces) se remplissent.
 
![Graphes d'un hyperviseur](images/fig04-librenms-graphs.png)
*Figure 4 – Graphes de hyps2801 dans LibreNMS.*
 
## 8. Vérifications
 
### 8.1 Validation de LibreNMS
 
```
root@nms2801:~# su - librenms -c "./validate.php"
```
 
Toutes les lignes doivent être `[OK]`, en particulier *Active pollers found* et *Python poller wrapper is polling*. Un `[WARN]` sur l'âge de l'installation disparaît après la première exécution nocturne de `daily.sh`.
 
### 8.2 Tests réalisés
 
| Test | Résultat |
|---|---|
| `snmpwalk` v2c et v3 de nms2801 vers hyps2801 et hyps2802 | OK (`sysName` = hyps2801 / hyps2802) |
| Ajout des deux hyperviseurs dans LibreNMS (v3 authPriv) | OK, statut vert |
| Polling automatique toutes les 5 minutes | OK (`validate.php`) |
| Capture d'une requête v2c, d'une requête v3 et d'une trap | OK (voir la [Synthèse SNMP](Lab5-Synthese-SNMP)) |
 
### 8.3 Capture du trafic SNMP
 
```
root@hyps2801:~# tcpdump -n -i vmbr0 -w /root/snmp-lab5.pcap udp port 161 or udp port 162 &
root@hyps2801:~# ssh admin28@10.28.0.20 "snmpget -v2c -c <COMMUNITY> 172.31.80.28 1.3.6.1.2.1.1.5.0; snmpget -v3 -l authPriv -u librenms -a SHA -A '<AUTH_PASS>' -x AES -X '<PRIV_PASS>' 172.31.80.28 1.3.6.1.2.1.1.5.0"
root@hyps2801:~# echo "trap2sink 10.28.0.20 <COMMUNITY>" >> /etc/snmp/snmpd.conf
root@hyps2801:~# systemctl restart snmpd      # envoie une trap coldStart
root@hyps2801:~# kill %1
```
 
Le fichier est récupéré sur **dc2801** (`scp root@172.31.80.28:/root/snmp-lab5.pcap $HOME\Desktop\` dans PowerShell) et ouvert dans Wireshark.
 
---
 
## 9. Problèmes rencontrés et solutions
 
| Problème | Cause | Solution |
|---|---|---|
| Le serveur de rebond n'atteint pas la VM (SSH *timed out*) | Le rebond n'a pas de route vers le VLAN 280 | SSH depuis le Shell du Proxmox ; interface web ouverte depuis dc2801 |
| Les Proxmox ne répondent pas à la VM | Leur passerelle est 172.31.80.254, pas le pfSense : les réponses se perdent | Route `10.28.0.0/24 via 172.31.80.228`, rendue permanente avec `post-up` |
| Copier-coller impossible dans la console | La console noVNC ne transmet pas le presse-papiers | Travailler en SSH depuis le Shell du Proxmox |
| `snmpwalk … system` : *Unknown Object Identifier* | Debian n'installe pas de fichiers MIB pour le client SNMP | Utiliser l'OID numérique `1.3.6.1.2.1.1` |
| v3 fonctionne mais v2c répond *Timeout* | La VM gardait son ancienne IP DHCP (10.28.0.56) et l'utilisait comme source ; la community n'est autorisée que depuis 10.28.0.20 | Diagnostic avec `tcpdump`, puis redémarrage de la VM pour ne garder que l'IP fixe |
| `-bash: !': event not found` | Bash interprète le `!` des mots de passe entre guillemets doubles | `set +H` avant les commandes |
| `validate.php` : module Python `command_runner` manquant | Debian 13 bloque `pip` au niveau du système | `pip3 install --user --break-system-packages -r requirements.txt` en tant que `librenms` |
| Les équipements restent « Never polled » | `/etc/cron.d/librenms` en 664 : cron ignore les fichiers modifiables par le groupe | `chmod 644 /etc/cron.d/librenms`, cron installé et activé |
| Réglages MariaDB non appliqués | Pas de ligne `[mysqld]` dans `50-server.cnf` sous Debian 13 | Fichier dédié `99-librenms.cnf` |
 
---
 
## 10. Synthèse SNMP, bibliographie et utilisation de l'IA
 
Voir la page [Synthèse SNMP](https://github.com/danigmrs/Admin3group28/wiki/Synth%C3%A8se-SNMP-(fran%C3%A7ais)).
 